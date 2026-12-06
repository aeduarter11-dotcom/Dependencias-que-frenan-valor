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
