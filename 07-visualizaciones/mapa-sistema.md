# Mapa del sistema

El siguiente mapa representa los principales actores y relaciones vinculadas con las dependencias e impedimentos entre equipos.

```mermaid
graph TD
    A[Equipo de trabajo]
    B[Otros equipos]
    C[Areas especializadas]
    D[Dependencia]
    E[Impedimento]
    F[Gestion del caso]
    G[Resolucion]
    H[Analisis de recurrencia]
    I[Aprendizaje]
    J[Accion preventiva]
    K[Posible recurrencia]

    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> A
    G --> K
    K --> D
```

## Lectura del mapa

Los equipos pueden requerir informacion, entregables, accesos, aprobaciones o servicios de otros equipos y areas.

Cuando una dependencia afecta el avance del trabajo, puede convertirse en un impedimento que requiere gestion y resolucion.

### Camino de aprendizaje

**Resolucion → Analisis de recurrencia → Aprendizaje → Accion preventiva**

Este camino busca utilizar lo aprendido para prevenir situaciones similares o reducir su impacto.

### Camino de recurrencia

**Resolucion → Posible recurrencia → Dependencia**

Este camino representa la hipotesis de que una situacion similar podria volver a presentarse.

## Estado

La recurrencia todavia es una hipotesis pendiente de validacion mediante EXP-001. El mapa no representa causas comprobadas.
