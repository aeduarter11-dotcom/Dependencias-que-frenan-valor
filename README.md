## Presentación del proyecto

- [Presentación HTML](presentacion.html)
- [Registro de elaboración con IA](registro.md)


# Transformación de la gestión de dependencias e impedimentos

## Integrantes

- Andrea Eduarte Ramírez
- [Agregar otros integrantes, si corresponde]

## Descripción

Este proyecto investiga la posible recurrencia de dependencias e impedimentos entre equipos y su relación con bloqueos, tiempos de espera, retrabajo y replanificación.

La iniciativa busca comprender primero el problema y sus condiciones antes de definir una solución o incorporar tecnología.

## Problema

Los equipos requieren información, decisiones, accesos, ambientes, componentes o entregables de otros actores para avanzar.

Aunque las dependencias son parte del trabajo coordinado, algunas pueden identificarse durante la ejecución y convertirse en impedimentos. Todavía debe comprobarse si existen patrones recurrentes y qué condiciones explican su repetición o impacto.

Más información: [`01-intencion/problema.md`](01-intencion/problema.md)

## Intención de transformación

Pasar de una gestión principalmente reactiva y caso por caso hacia una práctica de:

**identificación temprana → análisis de recurrencia → aprendizaje → prevención**

El objetivo no es eliminar todas las dependencias, sino distinguir cuáles pueden anticiparse, cuáles presentan recurrencia y cuáles se relacionan con restricciones estructurales.

Más información: [`01-intencion/transformacion.md`](01-intencion/transformacion.md)

## Propuesta de valor

Facilitar que los equipos y la organización identifiquen oportunamente las dependencias, reconozcan casos similares y utilicen la evidencia disponible para prevenir bloqueos o reducir su impacto.

El valor esperado incluye:

- menor recurrencia;
- mayor identificación anticipada;
- reducción de tiempos de bloqueo;
- menor retrabajo y replanificación;
- mejor coordinación;
- mayor predictibilidad de las entregas.

Estos resultados todavía no han sido demostrados.

Más información: [`01-intencion/propuesta-valor.md`](01-intencion/propuesta-valor.md)

## Hipótesis prioritarias

| ID | Tipo | Hipótesis | Estado |
|---|---|---|---|
| H-01 | Valor | Analizar dependencias recurrentes permitirá definir acciones que reduzcan su recurrencia o impacto. | Pendiente |
| H-02 | Adopción | Una práctica común y sencilla será utilizada por los equipos para registrar y analizar dependencias. | Pendiente |
| H-03 | Viabilidad | Los registros existentes permitirán identificar patrones sin una nueva solución tecnológica. | Pendiente |

Más información: [`01-intencion/hipotesis.md`](01-intencion/hipotesis.md)

## Trazabilidad

| Hipótesis | Experimento | Evidencia | Indicadores | Decisión |
|---|---|---|---|---|
| H-01 — Valor | EXP-001 | EV-001 — Pendiente | IND-01, IND-03, IND-04, IND-05 | DEC-001 |
| H-02 — Adopción | Experimento de adopción pendiente de diseñar | Evidencia pendiente | Indicador de adopción pendiente | DEC-001 |
| H-03 — Viabilidad | Piloto de calidad de datos asociado a EXP-001 | EV-002 — Pendiente | Indicador de calidad pendiente | DEC-001 |

### Significado de los identificadores

- **H:** hipótesis.
- **EXP:** experimento.
- **EV:** evidencia.
- **IND:** indicador.
- **DEC:** decisión.

Los identificadores `EV-001` y `EV-002
## Experimento prioritario

### EXP-001 — Análisis de recurrencia

Se analizarán registros de dependencias e impedimentos de un periodo de 8 a 12 semanas para determinar:

- porcentaje de casos recurrentes;
- tipos más frecuentes;
- momento de identificación;
- impacto;
- duración;
- posibles restricciones asociadas.

Antes del análisis completo se realizará una muestra piloto para comprobar la calidad y suficiencia de los registros.

Más información: 03-experimentos/EXP-001.md

## Indicadores prioritarios

| ID | Indicador | Estado |
|---|---|---|
| IND-01 | Porcentaje de dependencias recurrentes | Línea base pendiente |
| IND-02 | Porcentaje de identificación anticipada | Línea base pendiente |
| IND-03 | Tiempo promedio de bloqueo | Línea base pendiente |
| IND-04 | Casos con retrabajo o replanificación | Línea base pendiente |
| IND-05 | Acciones preventivas efectivas | Pendiente de intervención |

Una meta no se considera un resultado. Los indicadores serán interpretados conjuntamente y contrastados con evidencia operativa.

Más información: 05-seguimiento/indicadores.md

## Decisión inicial

### DEC-001 — Mantener la propuesta en investigación

Se decidió no avanzar todavía hacia una solución tecnológica ni hacia una intervención a gran escala.

Primero se evaluará la calidad de los registros y se ejecutará EXP-001. La decisión será revisada cuando exista evidencia interna suficiente.

Más información: 06-decisiones/registro-decisiones.md

## Estado actual

**Fase:** investigación y validación.

### Completado

- Definición inicial del problema.
- Intención de transformación.
- Propuesta de valor.
- Hipótesis de valor, adopción y viabilidad.
- Mapa inicial del sistema.
- Diseño de EXP-001.
- Investigación externa inicial.
- Revisión crítica inicial con IA.
- Exploración de riesgos y escenarios.

### Pendiente

- Evaluación de calidad de los registros.
- Línea base de indicadores.
- Ejecución de EXP-001.
- Registro de evidencia interna.
- Contraste de hipótesis.
- Selección y prueba de acciones preventivas.
- Medición de resultados.

Consultar: 05-seguimiento/estado-proyecto.md

## Preguntas pendientes

- ¿Qué porcentaje de las dependencias es recurrente?
- ¿Cuáles generan mayor impacto?
- ¿Cuándo suelen identificarse?
- ¿Qué tipos pueden anticiparse?
- ¿La resolución caso por caso limita el aprendizaje?
- ¿Qué peso tienen las restricciones estructurales?
- ¿Los registros actuales contienen información suficiente?
- ¿Los equipos adoptarían una práctica común?
- ¿Qué acciones reducen efectivamente la recurrencia o el impacto?
- ¿Se requiere apoyo tecnológico?

Consultar: 06-decisiones/incertidumbres.md

## Visualizaciones

- 07-visualizaciones/mapa-sistema.md
- 07-visualizaciones/flujo-propuesto.md

## Estructura principal

| Sección | Contenido |
|---|---|
| 01-intencion/ | Problema, transformación, propuesta de valor e hipótesis |
| 02-sistema/ | Actores, dependencias, procesos y restricciones |
| 03-experimentos/ | Experimentos para contrastar las hipótesis |
| 04-evidencias/ | Investigación, fuentes y observaciones |
| 05-seguimiento/ | Estado, indicadores, backlog, aprendizajes y revisión inicial |
| 06-decisiones/ | Riesgos, incertidumbres, escenarios y decisiones |
| 07-visualizaciones/ | Mapa del sistema y flujo propuesto |
| 08-comunicacion/ | Resumen ejecutivo |

## Próximo paso

Ejecutar una muestra piloto con entre 15 y 20 registros anonimizados para determinar si contienen información suficiente y si pueden clasificarse de manera consistente.

Según esos resultados se decidirá si se continúa con EXP-001, se ajusta el método o se reformula la hipótesis de viabilidad.

