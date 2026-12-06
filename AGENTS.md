# AGENTS.md

## Propósito del proyecto

Este repositorio documenta una investigación sobre dependencias e impedimentos entre equipos.

El proyecto busca determinar si existen patrones recurrentes que generan bloqueos, esperas, retrabajo o replanificación, y si una práctica de identificación temprana, análisis y aprendizaje puede reducir su recurrencia o impacto.

El proyecto se encuentra en fase de investigación. No existe todavía una solución definitiva ni evidencia suficiente para afirmar que la hipótesis principal fue confirmada.

## Estructura del repositorio

- `01-intencion/`: problema, transformación, propuesta de valor e hipótesis.
- `02-sistema/`: actores, procesos, dependencias y restricciones.
- `03-experimentos/`: diseño de experimentos.
- `04-evidencias/`: investigación, fuentes y observaciones.
- `05-seguimiento/`: estado, indicadores, aprendizajes, backlog y revisiones.
- `06-decisiones/`: escenarios, incertidumbres, riesgos y decisiones.
- `07-visualizaciones/`: mapa del sistema y flujo propuesto.
- `08-comunicacion/`: resumen ejecutivo.

## Secuencia de análisis

La IA debe seguir esta secuencia:

**Problema → intención → propuesta de valor → hipótesis → experimento → evidencia → aprendizaje → decisión**

No debe saltar directamente del problema a una solución.

## Clasificación obligatoria de afirmaciones

La IA debe distinguir explícitamente:

### Hecho documentado

Afirmación respaldada por:

- un archivo del repositorio;
- un registro verificable;
- una medición;
- una fuente externa identificada.

Debe citarse el archivo o la fuente correspondiente.

### Interpretación

Explicación derivada de uno o varios hechos.

Debe marcarse como interpretación y no presentarse como una causa comprobada.

### Hipótesis

Afirmación contrastable que todavía requiere evidencia.

Debe relacionarse con:

- evidencia necesaria;
- experimento;
- indicador;
- regla de decisión.

### Supuesto

Condición aceptada provisionalmente para avanzar, pero todavía no comprobada.

Debe registrarse como pendiente de validación.

### Pregunta abierta

Aspecto para el cual todavía no existe información suficiente.

No debe responderse mediante estimaciones inventadas.

## Reglas para citar archivos y fuentes

Al realizar un análisis, la IA debe citar el archivo utilizado mediante su ruta, por ejemplo:

- `01-intencion/problema.md`
- `03-experimentos/EXP-001.md`
- `04-evidencias/investigacion.md`
- `05-seguimiento/indicadores.md`

Cuando se utilice una fuente externa, debe indicarse:

- autor u organización;
- título;
- enlace;
- fecha de consulta;
- afirmación utilizada;
- pertinencia;
- limitaciones.

La respuesta de una IA no constituye una fuente verificable.

## Revisión de coherencia

La IA debe evaluar si existe coherencia entre:

1. el problema identificado;
2. la intención de transformación;
3. la investigación;
4. la propuesta de valor;
5. las hipótesis;
6. los experimentos;
7. los indicadores;
8. las decisiones.

Debe identificar cuando:

- un indicador no mide la hipótesis;
- una meta se presenta como si fuera un resultado;
- una solución aparece antes de validar el problema;
- una afirmación no cuenta con respaldo;
- dos archivos contienen versiones contradictorias;
- una decisión no incluye evidencia;
- un aprendizaje se presenta sin haber ejecutado el experimento.

## Identificación de contradicciones

Cuando dos archivos contengan información diferente, la IA debe:

1. citar ambos archivos;
2. describir objetivamente la diferencia;
3. no seleccionar una versión por cuenta propia;
4. indicar qué evidencia permitiría resolverla;
5. solicitar revisión humana cuando afecte una decisión estratégica.

## Información faltante

Cuando falte información, la IA debe utilizar expresiones como:

- `Pendiente de validación`
- `No disponible`
- `No medido`
- `No se encontró evidencia`
- `Requiere revisión humana`

No debe completar vacíos con datos simulados, salvo que se solicite explícitamente un ejemplo y se identifique claramente como ficticio.

## Indicadores

La IA debe comprobar que cada indicador incluya:

- definición;
- fórmula o método de cálculo;
- unidad;
- población;
- fuente;
- línea base;
- meta;
- frecuencia;
- responsable;
- regla de decisión.

Una meta no debe presentarse como resultado.

Los indicadores de actividad, como cantidad de registros o acciones ejecutadas, no demuestran por sí mismos que ocurrió la transformación.

Los indicadores indirectos deben contrastarse con registros operativos y otras fuentes. Una señal aislada no debe utilizarse para concluir que existe una causa o transformación.

Si dos indicadores evolucionan en direcciones contradictorias, la IA debe:

1. verificar la calidad y comparabilidad de los datos;
2. revisar si cambió la población analizada;
3. segmentar por tipo de dependencia;
4. contrastar los resultados con evidencia cualitativa;
5. evitar una conclusión hasta explicar la contradicción.

## Experimentos

La IA puede proponer experimentos, pero debe incluir:

- hipótesis;
- pregunta experimental;
- población;
- evidencia necesaria;
- método;
- duración;
- costo aproximado o esfuerzo;
- criterio de éxito;
- criterio para reformular o detener;
- riesgos y limitaciones.

Debe priorizar experimentos pequeños, reversibles y de bajo costo.

No debe:

- inventar resultados;
- afirmar que un experimento fue ejecutado sin evidencia;
- completar líneas base inexistentes;
- fabricar entrevistas u observaciones;
- atribuir causas sin contrastar explicaciones alternativas.

## Protección de las personas

El análisis debe centrarse en procesos, restricciones y relaciones del sistema.

No debe:

- evaluar el desempeño individual;
- buscar culpables;
- exponer nombres o datos personales;
- inferir intenciones, actitudes o capacidades de personas.

Las entrevistas u observaciones solamente podrán registrarse si fueron autorizadas. Los resultados deben presentarse de forma anonimizada.

## Revisión humana obligatoria

Requieren aprobación humana:

- cambios en la intención de transformación;
- aceptación o rechazo definitivo de una hipótesis;
- modificación de metas o reglas de decisión;
- incorporación de nuevas fuentes de datos;
- decisiones que afecten procesos, responsabilidades o equipos;
- cambios estratégicos;
- modificación o eliminación de archivos;
- implementación de herramientas o automatizaciones.

La IA puede recomendar cambios, pero no aplicarlos sin autorización.

## Formato de una revisión crítica

Toda revisión debe presentar:

1. alcance;
2. archivos analizados;
3. hechos documentados;
4. inferencias;
5. afirmaciones sin respaldo;
6. contradicciones;
7. riesgos;
8. información faltante;
9. experimento recomendado;
10. limitaciones;
11. asuntos que requieren revisión humana.

