<img width="1122" height="2268" alt="image" src="https://github.com/user-attachments/assets/6e853b52-1f6d-4220-8628-e1d8719ef119" />

Mapa del sistema
Este mapa representa los actores, relaciones y posibles restricciones vinculadas con las dependencias e impedimentos entre equipos.

Las relaciones causales mostradas son hipótesis por comprobar mediante EXP-001.

flowchart LR
    ET[Equipo de trabajo]
    OE[Otros equipos o áreas]
    RP[Responsables de producto]
    RF[Roles de coordinación]
    AE[Áreas especializadas]
    ID[Instancias de decisión]
    CU[Clientes y usuarios]

    DEP[Dependencia]
    IMP[Impedimento]
    RES[Resolución del caso]
    APR[Análisis y aprendizaje]
    REC[Posible recurrencia]
    VAL[Entrega de valor]

    R1[Restricciones técnicas]
    R2[Aprobaciones y accesos]
    R3[Ambientes e infraestructura]
    R4[Capacidad de otros equipos]
    R5[Información o definiciones]

    ET -->|requiere apoyo| OE
    ET -->|coordina prioridades| RP
    ET -->|comunica impedimentos| RF
    ET -->|requiere servicios| AE
    RF -->|escala cuando corresponde| ID

    OE --> DEP
    AE --> DEP
    RP --> DEP

    R1 --> DEP
    R2 --> DEP
    R3 --> DEP
    R4 --> DEP
    R5 --> DEP

    DEP -->|si no se anticipa| IMP
    IMP --> RES
    RES -->|si se analiza| APR
    APR -->|genera acciones preventivas| ET
    RES -->|si no se analiza| REC
    REC --> DEP

    ET --> VAL
    VAL --> CU
    IMP -. puede retrasar .-> VAL

Lectura del mapa
Los equipos dependen de otros actores para obtener información, servicios, decisiones, accesos, componentes o entregables.
Las restricciones del sistema pueden contribuir a la aparición de dependencias.
Una dependencia que no se identifica oportunamente puede convertirse en un impedimento.
Resolver el caso permite continuar el trabajo, pero no necesariamente elimina la condición que lo originó.
El análisis posterior podría generar aprendizaje y acciones preventivas.
La relación entre resolución sin análisis y recurrencia es una hipótesis pendiente de validación.

Validación del diagrama
Elemento representado	Archivo de referencia
Actores	02-sistema/actores.md
Tipos de dependencias	02-sistema/dependencias.md
Flujo actual	02-sistema/procesos.md
Posibles restricciones	02-sistema/restricciones.md
Hipótesis de recurrencia	01-intencion/hipotesis.md
Experimento para validarla	03-experimentos/EXP-001.md
