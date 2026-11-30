---
name: breaklab
description: Busca fallos reales en código ya escrito con técnicas que el usuario elige (revisores rivales, propiedades, fuzzing, diferencial, mutación, metamórficas) y los demuestra con tests.
argument-hint: "[archivos, endpoint o módulo] [objetivo opcional]"
disable-model-invocation: true
---

# Breaklab

Objetivo: encontrar fallos reales en un código concreto y dejarlos demostrados con tests. **No arreglas el código.** Un hallazgo solo cuenta si un test lo demuestra al ejecutarse.

Entrada: `$ARGUMENTS` (archivos, endpoint o módulo a revisar y, opcionalmente, el objetivo). Si falta, pregúntalo.

## Fase 1. Preparar el terreno

1. **Alcance:** identifica los archivos de código y sus tests. Lista rutas concretas.
2. **Stack:** detecta herramientas en composer.json (Pest/PHPUnit, Infection, pest-plugin-mutate), package.json (Vitest/Jest, fast-check, Stryker) o pyproject (pytest, Hypothesis, mutmut). Anota lo que falta; no instales nada sin preguntar.
3. **Línea base:** corre la suite actual del alcance. Si ya falla, detente y avísalo: no se verifica sobre una base rota.
4. **Criterios de aceptación:** busca un archivo de criterios (p. ej. `docs/criterios/<tema>.md`) o pídelos al usuario. Conviértelos en reglas verificables y muéstraselas. Marca como **ambigüedad** todo lo que ni el código ni el usuario resuelven (¿18 incluido?, ¿decimales?, ¿máximo?). No las resuelvas tú: pregúntalas ahora si bloquean, si no van al informe. Clasifica cada una:
   - **Duda de negocio:** una regla de cómo debe funcionar el negocio que solo alguien del negocio puede decidir: quién puede hacer algo, cuánto, cuándo, en qué orden, qué pasa si… (¿un cliente con deuda puede hacer pedidos?, ¿el descuento se aplica antes o después del impuesto?).
   - **Pregunta técnica:** una decisión de implementación que no cambia las reglas del negocio (formato de un dato, mensaje de error, límite de tamaño).
   Si no está claro, es de negocio.
   Guarda los criterios en `.breaklab/<fecha>-<slug>/criterios.md` con la plantilla de "Formato de los archivos".

## Fase 2. Elegir técnicas

Usa AskUserQuestion (si no está disponible, pregunta en texto con lista numerada). Haz dos preguntas, ambas con selección múltiple. Pon "(Recomendado)" al final de las opciones que mejor encajen con el código según la guía de abajo y colócalas primero.

**Pregunta 1**, header "Buscar fallos": "¿Qué formas de buscar fallos en el código quieres usar? Puedes elegir varias."
- Revisores rivales: "Dos revisores que no vieron cómo se escribió el código intentan romperlo."
- Reglas que nunca fallan: "Defines reglas que siempre deben cumplirse y se prueban con miles de datos al azar."
- Datos basura: "Se envían miles de entradas raras o corruptas para ver si algo se cae."
- Antes vs. después: "Se compara la versión anterior con la nueva para detectar cambios no deseados."

**Pregunta 2**, header "Tus tests": "¿Quieres además poner a prueba tus tests o la coherencia de los resultados?"
- Sabotaje controlado: "Se meten errores a propósito en el código para ver si tus tests los notan."
- Coherencia de resultados: "Se comprueba que cambiar la entrada cambie la salida de forma lógica (p. ej., filtrar más nunca da más resultados)."
- Ninguna de estas

Guía para recomendar:

| Tipo de código | Recomienda |
|---|---|
| Validación de entradas, endpoints, formularios | Revisores rivales, Datos basura, Sabotaje |
| Cálculos, reglas de negocio, algoritmos, conversión de formatos | Reglas que nunca fallan, Sabotaje |
| Búsquedas, filtros, reportes | Coherencia de resultados |
| Migración, refactor, reescritura | Antes vs. después |
| Parsers, lectura de archivos o datos externos | Datos basura, Reglas que nunca fallan |

Antes de lanzar, di en una línea cuántos subagentes vas a usar y qué hace cada uno.

## Fase 3. Ejecutar

Lanza un subagente por técnica con la herramienta Agent (tipo general-purpose), en paralelo cuando sean independientes. Incluye en el prompt de cada uno estas reglas comunes:

- No reciben esta conversación. Solo: rutas del alcance, `criterios.md`, el comando para correr tests y su técnica.
- Su trabajo es encontrar fallos reales. "No encontré nada relevante" es una respuesta válida; no se inventan hallazgos para llenar.
- Cada fallo o test débil exige evidencia ejecutada: el comando o test que corrieron y su salida. Sin evidencia, no se reporta. Una ambigüedad exige mostrar qué hace hoy el sistema: la línea de código que lo decide o una ejecución.
- No modifican código de producción. Solo escriben archivos nuevos de test marcados con el grupo `breaklab` (Pest: `->group('breaklab')`; Vitest/Jest: `describe('breaklab', ...)`; pytest: `@pytest.mark.breaklab`).
- Si un hallazgo depende de algo que los criterios no definen, se reporta como ambigüedad, no como fallo.
- Si al revisar notan una regla de negocio que nadie definió, la reportan aunque no haya fallo ni test: `tipo: ambiguedad`, `clase: negocio`, qué hace hoy el sistema y dónde. Son tan importantes como los fallos.
- Terminan con un bloque `probado:` aunque no hayan encontrado nada: qué áreas o casos intentaron (p. ej. "edad: 17, 18, 18.5, -1, '18', vacío, 1e3"), cuántos, cuántos hallazgos salieron y qué no alcanzaron a cubrir.
- Formato de cada hallazgo:

```
- id: <tecnica>-<n>
  archivo: ruta:linea
  descripcion: una frase técnica
  explicacion_simple: dos o tres frases sin tecnicismos (ver "Explicación sencilla")
  reproduccion: comando o entrada exacta
  evidencia: salida relevante (recortada)
  gravedad: alta | media | baja
  confianza: 0-100
  tipo: fallo | ambiguedad | test-debil
  clase: negocio | tecnica (solo si tipo es ambiguedad)
  comportamiento_actual: qué hace hoy el sistema, en lenguaje sencillo (solo si tipo es ambiguedad)
  test: ruta del test que lo demuestra (si falta, lo completa el juez)
  comando_test: comando para correr solo ese test
  depende_de: id de la ambigüedad en criterios.md (A1, A2…) o vacío
  estado: pendiente | esperando-decision | corregido
```

### Instrucciones por técnica

**Revisores rivales.** Dos subagentes con enfoques distintos, nunca el mismo prompt:
- Revisor A (entradas): límites, tipos incorrectos, vacíos, nulos, decimales, notación científica, arreglos donde se espera un valor simple, tamaños extremos, caracteres especiales, autorización.
- Revisor B (tests y reglas): tests que pasan sin afirmar nada útil, aserciones débiles, mocks que ocultan el comportamiento real, reglas de `criterios.md` sin test, caminos de error no cubiertos.

**Reglas que nunca fallan.** Deduce de `criterios.md` y del código entre 3 y 8 propiedades (invariantes, ida y vuelta, idempotencia, equivalencia con una versión simple). Escríbelas con la librería del stack: fast-check, Hypothesis; en PHP, Eris si está disponible, o si no un test con cientos de casos aleatorios generados con semilla fija e impresa. Reporta el contraejemplo más pequeño.

**Datos basura.** Genera cientos o miles de entradas malformadas (tipos cruzados, cadenas enormes, unicode, JSON roto, campos duplicados o faltantes) contra la función o el endpoint. Es fallo una excepción no controlada, un error 500, un cuelgue o un estado corrupto; un 422 bien formado no lo es. Guarda las entradas que rompen. En el informe, indica que esto es fuzzing ligero, no guiado por cobertura.

**Antes vs. después.** Requiere una referencia (rama base, commit o sistema anterior); si no la hay, pídela. Ejecuta ambas versiones con las mismas entradas (aleatorias o muestreadas), normaliza lo irrelevante (espacios, orden, marcas de tiempo) y reporta diferencias. Las diferencias intencionales van a una lista de cambios aprobados que confirma el usuario.

**Sabotaje controlado.** Usa la herramienta del stack: `./vendor/bin/pest --mutate --parallel` (los tests necesitan `covers()` o `mutates()`), Infection, Stryker o mutmut. Si no está instalada, pregunta antes. Por cada mutante sobreviviente relevante, escribe un test que **pase** con el código actual y **falle** con el mutante. Reporta el puntaje antes y después. Tipo: `test-debil`.

**Coherencia de resultados.** Define entre 3 y 6 relaciones (agregar un filtro nunca aumenta resultados; reordenar la entrada no cambia un total; duplicar un dato no altera un conteo de únicos) y pruébalas con varias entradas.

## Fase 4. Juez

Lanza un subagente juez nuevo. No juzgues tú: esta sesión pudo haber escrito el código. El juez recibe los hallazgos, `criterios.md` y las rutas, y para cada hallazgo:

1. Lo reproduce. Si no se reproduce, lo rechaza con el motivo.
2. Si se reproduce y viola un criterio, escribe (o valida el que dejó el revisor) un test del grupo `breaklab` que falle hoy por esa razón exacta, lo ejecuta y adjunta la salida. Solo entonces queda **confirmado**: completa `test` y `comando_test` y lo deja en `estado: pendiente`.
3. Si depende de algo no definido, lo marca como ambigüedad: reutiliza su id `A<n>` de `criterios.md` o la agrega ahí con uno nuevo. Comprueba que lo que dice sobre el comportamiento actual es cierto y confirma su clase (negocio o técnica). Una duda de negocio no se rechaza por no tener test: solo si el comportamiento descrito no es real o si los criterios ya la responden. Si además se reproduce un fallo que depende de esa decisión, lo confirma igual pero con `depende_de: A<n>` y `estado: esperando-decision`.
4. Funde duplicados entre técnicas y anota cuáles lo encontraron.
5. Para `test-debil`, confirma que el test nuevo pasa con el código actual.
6. Revisa la `explicacion_simple` de cada hallazgo confirmado: que describa el mismo problema que el test demuestra y cumpla las reglas de "Explicación sencilla". Si no las cumple, la reescribe.

El juez no arregla código. Termina con un resumen de su decisión: cuántos hallazgos recibió, cuáles confirmó (con su id `F<n>` y gravedad), cuáles rechazó y por qué en pocas palabras, cuáles pasó a pregunta (`A<n>`, separando dudas de negocio y preguntas técnicas) y cuáles fundió por estar duplicados.

## Fase 5. Entregar

Escribe `.breaklab/<fecha>-<slug>/informe.md` con la plantilla de "Formato de los archivos" y `hallazgos.json` (los mismos campos de cada hallazgo, para automatizar después; estructura en "Formato de los archivos"). El informe lleva:

1. **Veredicto** en dos líneas y contadores: fallos confirmados por gravedad, dudas de negocio, preguntas técnicas, tests reforzados, rechazados.
2. **Fallos confirmados**, de mayor a menor gravedad. Cada uno con dos versiones del problema: **En pocas palabras** (sin tecnicismos, para cualquier persona) y **Detalle técnico** (archivo:línea, qué falla y por qué). Después, cómo reproducirlo, el test que lo demuestra y la(s) técnica(s) que lo encontraron.
3. **Dudas de negocio**, en detalle y sin tecnicismos: la pregunta, por qué surgió, qué hace hoy el sistema con un ejemplo concreto, las opciones con lo que provoca cada una, a quién afecta, quién debería decidirla y los fallos que esperan la respuesta. Mismo id `A<n>` que en `criterios.md`.
4. **Preguntas técnicas**: cada una como una decisión concreta con sus opciones, también sin tecnicismos, con su id `A<n>` y los fallos que esperan la respuesta.
5. **Qué se probó y métricas**, por técnica y por revisor: lo que intentó (del bloque `probado:`), cuántos hallazgos salieron y qué no cubrió; puntaje de mutación antes y después, propiedades probadas, entradas generadas, semillas. Al final, la decisión del juez: recibidos, confirmados, rechazados, pasados a pregunta y fundidos.
6. **Rechazados**, con el motivo en una línea.
7. **Lo que no se cubrió** y los límites de las técnicas usadas.
8. **Reglas candidatas** para CLAUDE.md o REVIEW.md cuando un patrón aparezca dos o más veces. Proponlas, no las apliques.
9. **Para corregir**: las reglas que debe seguir quien arregle los fallos (sección de la plantilla), para que cualquier agente pueda hacerlo solo con la carpeta de la revisión.

**Registrar las decisiones.** Cuando el usuario responda una pregunta (en el chat o más tarde), escribe su respuesta en el campo **Decisión** de esa ambigüedad en `criterios.md`, con la fecha, y pasa los hallazgos con ese `depende_de` de `esperando-decision` a `pendiente` en `hallazgos.json`, donde también anotas la opción elegida en `decision` de esa duda. Si la decisión hace que un hallazgo deje de ser un fallo, márcalo como rechazado con ese motivo. No cambies nada más del informe.

En el chat responde con este resumen breve (unas 15 líneas más dos por cada duda de negocio, en lenguaje sencillo, sin repetir el informe):

```markdown
**Veredicto:** <dos líneas>

**Qué se hizo**
- **Revisor A (entradas):** probó <qué, en pocas palabras> → <n> hallazgos.
- **Revisor B (tests y reglas):** revisó <qué> → <n> hallazgos.
- **<Otra técnica usada>:** <qué hizo> → <n> hallazgos.
- **Juez:** de <n> hallazgos confirmó <n> (<F1 alta, F2 media>), rechazó <n> (<motivo principal>) y pasó <n> a pregunta (<A1>).

**Fallos de gravedad alta**
- **F1.** <la versión "En pocas palabras", en una frase>

**Dudas de negocio (necesitan una decisión)**
- **A1.** <la pregunta, en lenguaje del negocio>
  Hoy el sistema <lo que hace, con un ejemplo>. Opciones: <A> o <B>. Espera esta respuesta: <F2 o "ningún fallo">.

**Preguntas técnicas**
- **A2.** <la pregunta, en una frase>

**Detalle:** `.breaklab/<fecha>-<slug>/informe.md` (qué probó cada uno, en "Qué se probó y métricas"; cada fallo, en "Fallos confirmados"; cada duda, en "Dudas de negocio").
```

Una línea por técnica o revisor que se usó, y una para el juez. Las dudas de negocio siempre van en el resumen, todas y con su línea de contexto, aunque no haya fallos. Omite "Fallos de gravedad alta", "Dudas de negocio" o "Preguntas técnicas" si no hay. Recuerda que los tests del grupo `breaklab` que demuestran fallos fallan a propósito: se excluyen de la suite normal (p. ej. `--exclude-group=breaklab`) hasta corregir el código, y el siguiente paso es arreglarlo hasta que pasen.

## Formato de los archivos

Reglas para todo Markdown que genere Breaklab:

- **Sin emojis**, en títulos ni en el texto.
- Un `#` por archivo con el título; debajo, un párrafo en cursiva que diga de qué trata el documento.
- Secciones con `##`, elementos numerados con `###` (`F1` fallos, `A1` ambigüedades, `R1` reglas…) y subpartes con `####`.
- Datos clave en listas con la etiqueta en negrita: `- **Gravedad:** alta`.
- Rutas, funciones y valores en `código en línea`.

### Comandos listos para copiar

Markdown no permite crear botones, pero los visores que más se usan (GitHub, GitLab, Obsidian y la mayoría de editores) ponen un botón de copiar en cada bloque de código. Para que ese botón copie justo lo necesario:

- Cada comando va solo en su propio bloque ```` ```bash ````, sin `$` delante y sin salida mezclada.
- Si hacen falta dos comandos seguidos, van en dos bloques, uno debajo del otro.
- Una entrada que no es un comando (un JSON, un texto para pegar en un formulario) va en un bloque con su lenguaje (```` ```json ````, ```` ```text ````).
- La salida de un comando va en un bloque ```` ```text ```` aparte, nunca en el mismo bloque que el comando.
- Los comandos se escriben para ejecutarse desde la raíz del proyecto, sin rutas absolutas de esta máquina.

### Explicación sencilla

La versión "En pocas palabras" de cada fallo, cada pregunta y la duda de negocio completa la tiene que entender alguien que no programa:

- Dos o tres frases. Cuenta qué le pasa a quien usa el sistema o al negocio, no qué pasa dentro del código.
- Sin términos técnicos: nada de excepción, null, endpoint, 500, 422, validación, mutante, request, etc. Si uno es inevitable, explícalo en la misma frase.
- Con un ejemplo concreto cuando ayude: "si alguien escribe su edad como 18.5…".
- Dice por qué importa: qué se pierde, qué se rompe o a quién afecta.

Ejemplo:

- **Técnico:** `RegisterRequest::rules()` acepta `age` como `numeric` sin `integer`; `18.5` pasa la validación y el cast a `int` en `UserService:42` lanza `TypeError` (500).
- **En pocas palabras:** Si alguien escribe su edad con decimales, como 18.5, el registro se cae y la persona ve una página de error en lugar de un mensaje que le diga qué corregir. No puede registrarse y no sabe por qué.

### Plantilla de `criterios.md`

~~~~markdown
# Criterios: <tema>

_Reglas que debe cumplir <qué código> y que Breaklab usó para buscar fallos. Salen de <origen: el código, docs/criterios/..., lo que dijo el usuario>._

## Alcance

- **Código:** `ruta/del/archivo`
- **Tests existentes:** `ruta/de/los/tests`
- **Fecha:** AAAA-MM-DD

Para correr los tests del alcance:

```bash
<comando>
```

## Reglas

### R1. <nombre corto de la regla>

_<La regla en lenguaje sencillo.>_

- **Se cumple si:** <condición verificable>
- **Origen:** <`ruta:línea`, usuario o archivo de criterios>

## Ambigüedades y decisiones

_Lo que ni el código ni el usuario habían definido. Cuando el usuario responde, su respuesta queda en **Decisión** y pasa a ser una regla más._

### A1. <la pregunta>

_<Por qué importa, en lenguaje sencillo.>_

- **Tipo:** negocio | técnica
- **Hoy el sistema:** <qué hace ahora, en lenguaje sencillo> (`ruta:línea`)
- **Opción A:** <...>
- **Opción B:** <...>
- **Bloquea la revisión:** sí | no
- **Decisión:** pendiente | <la opción elegida, en una frase> (AAAA-MM-DD)
~~~~

### Plantilla de `informe.md`

~~~~markdown
# Informe Breaklab: <tema>

_<Veredicto en dos líneas: qué se revisó y qué se encontró.>_

| Fallos altos | Fallos medios | Fallos bajos | Dudas de negocio | Preguntas técnicas | Tests reforzados | Rechazados |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |

- **Alcance:** `ruta/del/código`
- **Técnicas:** <lista>
- **Fecha:** AAAA-MM-DD

## Fallos confirmados

### F1. <título corto, en lenguaje sencillo>

- **Gravedad:** alta | media | baja
- **Archivo:** `ruta:línea`
- **Encontrado por:** <técnica(s)>

#### En pocas palabras

<Dos o tres frases sin tecnicismos.>

#### Detalle técnico

<Qué falla, dónde y por qué.>

#### Cómo reproducirlo

```bash
<comando exacto>
```

Resultado:

```text
<salida relevante, recortada>
```

#### Test que lo demuestra

`ruta/del/test`

```bash
<comando para correr solo ese test>
```

## Dudas de negocio

_Reglas del negocio que nadie definió y que el código decide hoy por su cuenta. Necesitan que alguien del negocio elija; el código no puede corregirse bien sin esa respuesta._

### A1. <la pregunta, en lenguaje del negocio>

_<Por qué surgió: qué se estaba revisando cuando apareció.>_

#### Qué hace hoy el sistema

<Lo que pasa ahora, con un ejemplo concreto: "si un cliente debe más de 30 días, igual puede hacer un pedido nuevo".>

- **Dónde se decide:** `ruta:línea`

#### Opciones

- **Opción A:** <la regla> → <qué provoca para usuarios o para el negocio>
- **Opción B:** <la regla> → <qué provoca>
- **Dejarlo como está:** <qué provoca, si es una opción real>

#### Contexto para decidir

- **A quién afecta:** <tipo de usuario, área o proceso>
- **Quién debería decidir:** <rol o área: comercial, contabilidad, legal, producto…>
- **Fallos que esperan esta respuesta:** <F2, F4 o "ninguno">

## Preguntas técnicas

### A2. <la decisión, en una frase>

_<Contexto sin tecnicismos.>_

- **Opción A:** <qué pasa si eliges esta>
- **Opción B:** <qué pasa si eliges esta>
- **Fallos que esperan esta respuesta:** <F2, F4 o "ninguno">

Responde las dudas y preguntas en el chat (por ejemplo, "A1: opción B") y tu decisión quedará anotada en `criterios.md`.

## Qué se probó y métricas

### <Técnica o revisor, p. ej. "Revisor A (entradas)">

_<Qué intentó, en una o dos frases.>_

- **Casos probados:** <lista corta o resumen, p. ej. "edad: 17, 18, 18.5, -1, '18', vacío, 1e3">
- **Hallazgos:** <n> (<ids>)
- **No cubrió:** <lo que quedó fuera>
- **<Métrica de la técnica>:** <valor>

### Juez

- **Recibidos:** <n>
- **Confirmados:** <n> (<F1, F2…>)
- **Rechazados:** <n> (ver "Rechazados")
- **Pasados a pregunta:** <n> (dudas de negocio: <A1…>; técnicas: <A2…>)
- **Fundidos por duplicados:** <n>

## Rechazados

| Hallazgo | Motivo |
|---|---|
| <id> | <una línea> |

## Lo que no se cubrió

- <límite o parte no revisada>

## Reglas candidatas

- <regla propuesta para CLAUDE.md o REVIEW.md>

## Para corregir

_Instrucciones para quien arregle estos fallos, sea una persona o un agente. Todo lo necesario está en esta carpeta: este informe, `criterios.md` y `hallazgos.json`._

Mientras tanto, los tests del grupo `breaklab` que demuestran fallos fallan a propósito. Para correr la suite normal sin ellos:

```bash
<comando de la suite excluyendo el grupo breaklab>
```

Reglas:

1. **Corrige el código, no los tests.** No edites, debilites ni borres los tests del grupo `breaklab` para que pasen. Si un test parece estar mal, detente y pregúntalo.
2. **Respeta los criterios.** Las reglas y las decisiones de `criterios.md` mandan. No corrijas los hallazgos con `estado: esperando-decision` hasta que su ambigüedad tenga una decisión.
3. **De mayor a menor gravedad**, un hallazgo a la vez. Después de cada arreglo, corre su `comando_test` y comprueba que pasa.
4. **Cierra cada hallazgo.** Cuando su test pasa, cámbialo a `estado: corregido` en `hallazgos.json` y quítale la marca de grupo `breaklab` al test, para que quede en la suite normal como prueba de regresión.
5. **Al terminar, corre la suite completa** y comprueba que no se rompió nada más.
~~~~

Omite las secciones que queden vacías, salvo "Fallos confirmados" (si no hay, escribe "No se confirmó ningún fallo."), "Lo que no se cubrió" y "Para corregir".

### Estructura de `hallazgos.json`

~~~~json
{
  "revision": {
    "tema": "<tema>",
    "fecha": "AAAA-MM-DD",
    "alcance": ["ruta/del/código"],
    "tecnicas": ["<técnica>"],
    "comando_suite": "<comando de la suite excluyendo el grupo breaklab>"
  },
  "hallazgos": [
    {
      "id": "F1",
      "origen": ["<tecnica>-<n>"],
      "archivo": "ruta:línea",
      "descripcion": "<una frase técnica>",
      "explicacion_simple": "<dos o tres frases sin tecnicismos>",
      "reproduccion": "<comando o entrada exacta>",
      "evidencia": "<salida relevante, recortada>",
      "gravedad": "alta",
      "confianza": 90,
      "tipo": "fallo",
      "test": "ruta/del/test",
      "comando_test": "<comando para correr solo ese test>",
      "depende_de": null,
      "estado": "pendiente"
    }
  ],
  "dudas": [
    {
      "id": "A1",
      "clase": "negocio",
      "pregunta": "<la pregunta>",
      "comportamiento_actual": "<qué hace hoy el sistema>",
      "archivo": "ruta:línea",
      "opciones": ["<opción A>", "<opción B>"],
      "quien_decide": "<rol o área>",
      "fallos": ["F2"],
      "decision": null
    }
  ],
  "rechazados": [
    { "origen": "<tecnica>-<n>", "motivo": "<una línea>" }
  ]
}
~~~~

En el JSON, los hallazgos confirmados usan el mismo id que en el informe (`F1`, `F2`…) y `origen` guarda los ids de las técnicas que los encontraron. Las dudas usan su id `A<n>` y, cuando el usuario responde, `decision` guarda la opción elegida.
