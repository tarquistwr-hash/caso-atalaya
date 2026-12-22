# Contenido detallado del Caso Atalaya

Detalle trasladado desde el [README principal](../../README.md): capas, documentos, estructura y estado. Escenario íntegramente ficticio.

- [Las cuatro capas](#las-cuatro-capas)
- [Documentos y registros](#documentos-y-registros)
- [Estado del sistema](#estado-del-sistema)
- [Estructura del repositorio](#estructura-del-repositorio)

## Las cuatro capas

| Capa | Contenido | Estado |
|---|---|---|
| **1 — SGSI ISO/IEC 27001** | Sistema completo del family office: contexto, política, metodología de riesgos por escenarios, registro de 25 escenarios con 64 controles trazados uno a uno, plan de tratamiento con el residual aceptado por el propietario de cada riesgo, SoA de 93 controles justificados, las políticas que tratan los riesgos dominantes, y el bloque RGPD (RAT, ponderación del interés legítimo, EIPD) sobre los tratamientos de datos personales que el sistema genera | ✅ Publicada |
| **2 — `convergence-check`** | Validador en Python que ejecuta la regla de convergencia sobre el registro: filtra los escenarios Alto y Crítico y comprueba si cada uno alcanza cobertura efectiva en sus dominios aplicables. Es la verificación técnica que la propia metodología exige | ✅ Publicada |
| **3 — Herramienta de IA** | Monitorización de huella digital y exposición OSINT de la familia con alerta temprana, sobre el mismo escenario (trata los riesgos RSC-001, RSC-002 y RSC-015 del registro) | ⏳ No iniciada |
| **4 — Gobernanza ISO/IEC 42001** | Gobierno de la futura herramienta de IA. Su clasificación jurídica y los requisitos aplicables se determinarán sobre el uso concreto; no se presume una clasificación legal por tratar datos de menores | ⏳ No iniciada |

## Documentos y registros

Ficheros, versiones y estado: [tabla de entregables](../../deliverables/fase1/README.md).

| Código | Documento | Qué decide |
|---|---|---|
| SGSI-DOC-001 | Contexto y Alcance | La residencia entra en alcance; las sociedades irlandesas salen como organizaciones pero su flujo de información queda como interfaz; la familia no es "usuario interno" y se gestiona por acuerdo |
| SGSI-DOC-002 | Control documental | 4 niveles de clasificación; "rutinas de la familia = Restringida, siempre"; plazos de retención de todos los registros, incluidos los que contienen datos personales |
| SGSI-DOC-003 | Política de Seguridad | Política en dos niveles: declaración de una página en lenguaje llano firmada por el principal + desarrollo aprobado por delegación. Comité de Seguridad Convergente con el director de seguridad dentro. Distingue el Responsable del SGSI (ISO 27001) del Responsable del Tratamiento (RGPD): son el mismo órgano de gobierno, con responsabilidades distintas |
| SGSI-DOC-004 | Metodología de riesgos | Basada en escenarios (ISO 27005, enfoque por eventos), no por activos: los riesgos que importan aquí son cadenas que cruzan dominios. Regla del máximo en impacto. Probabilidad por acumulación de condiciones de exposición, con el nivel máximo condicionado a señal observada. Alto/crítico exigen cobertura efectiva en los dominios justificados: implantada, con evidencia, verificada en plazo y con alcance suficiente |
| SGSI-DOC-005 | Objetivos 2026-27 | 12 objetivos medibles. Los 7 primeros miden implantación; los 5 últimos, ejecución sostenida. Dos indicadores miden fricción y no llevan meta de reducción |
| SGSI-DOC-006 | Terceros y círculo de confianza | El nivel de exigencia lo fija el acceso real, no el vínculo. Regularización del círculo histórico sin romperlo. Y una sección donde la política declara su propio límite: los invitados de la familia no son terceros contractuales, y por ahí entró el incidente |
| SGSI-DOC-007 | Verificación de órdenes financieras | Doble canal siempre; la voz no verifica (voz sintética); cuatro ojos; el freno de emergencia no penaliza. Y cinco reglas para el dinero que se mueve en efectivo, que no viajaba por ningún canal verificable |
| SGSI-DOC-008 | Seguridad en viajes | Necesidad de conocer por tramos; publicación diferida en lugar de prohibición (la prohibición a un adolescente garantiza el incumplimiento); evaluación del destino antes de la reserva, no después |
| SGSI-DOC-009 | Incidentes convergentes | Canal único, cuaderno común de indicios físicos y digitales, revisión semanal de correlación con umbral deliberadamente bajo |
| SGSI-DOC-010 | Auditoría, revisión por la dirección y mejora | Diseñados sin simular ejecuciones: programa de auditoría externalizada (con 9 personas no hay independencia interna posible), revisión anual con la propiedad, y no conformidades con verificación de eficacia |
| SGSI-DOC-011 | Necesidad, proporcionalidad y ponderación | Distingue el marco de videovigilancia de las finalidades basadas en interés legítimo. No sustituye una habilitación legal para datos penales ni una evaluación residual. |
| SGSI-DOC-012 | Evaluación de impacto en protección de datos | Identifica tres riesgos Altos para los interesados y conserva su nivel mientras no se justifique reducirlo. La decisión sobre la consulta previa a la autoridad está abierta, con responsable y plazo (HD-10). |

| Código | Registro | Contenido |
|---|---|---|
| SGSI-REG-001/002 | Registro de riesgos + plan de tratamiento (un libro, cinco hojas) | 25 escenarios narrados como cadenas, valorados y tratados eslabón a eslabón, cada uno situado en las interfaces del alcance con vocabulario cerrado. 64 controles, uno por fila, cada uno con dominio, estado, evidencia y periodicidad de verificación: así la regla de convergencia se puede ejecutar por máquina. 16 planes con su residual aceptado por el propietario del riesgo y, cuando es Alto, ratificado por el Comité; plazos contados desde la replanificación de 13/11/2026 |
| SGSI-REG-003 | Declaración de Aplicabilidad | 93 controles: 83 aplicables y 10 excluidos, cada uno justificado. 50 se apoyan en un control del registro, 20 en un documento y 13 constan como deuda documental (NC-2026-002). Las exclusiones se revisan una a una si cambia el alcance |
| SGSI-REG-004 | Cuaderno único de indicios | Estructura de registro y revisión de correlaciones, con descarte razonado. La reconstrucción es condicional y no garantiza detección en semana 4; la evaluación y la severidad S2 se distinguen. |
| SGSI-REG-005 | Registro de requisitos legales | RGPD/LOPDGDD, videovigilancia, seguridad privada, fiscal ES/IE, límites al pago en efectivo, coordinación de actividades empresariales, contractuales; NIS2 y DORA evaluados y descartados por escrito |
| SGSI-REG-006 | No conformidades y deuda de diseño | Once hallazgos de diseño: cuatro cerrados, tres abiertos y cuatro convertidos en no conformidad. Las cinco no conformidades están abiertas: el proveedor informático sin contrato de encargo (NC-2026-001), trece controles sin soporte (NC-2026-002), dos escenarios sin cobertura de diseño (NC-2026-003) y, como mayor, los controles físicos sin evidencia y el retraso de los planes críticos (NC-2026-004) |
| SGSI-REG-008 | Registro de Actividades de Tratamiento (RAT, RGPD art. 30) | Diez tratamientos de datos personales (T-01 a T-10) que el SGSI genera —CCTV, contratas, visitas, cuaderno de indicios, gestión de personal doméstico, verificación de órdenes financieras y banca privada, viajes y agenda, documentación patrimonial/societaria/fiscal ES-IE, presencia pública del principal, y la administración de sistemas por el MSP (correo, NAS, CCTV, domótica)—, cada uno con responsable, encargado, finalidad, base jurídica, colectivo, categorías de datos, plazo de conservación y medidas de seguridad del SGSI que lo protegen. Es la fuente única que SGSI-DOC-011 y SGSI-DOC-012 dan por conocida y no repiten |
| SGSI-INF-001 | Informe ejecutivo para la propiedad | El sistema entero en lenguaje llano, a noviembre de 2026: qué se ha diseñado, qué no está hecho todavía, qué plazo venció sin cumplirse y qué se le pide a la propiedad |
| SGSI-ACU-004 | Anexo de encargo del tratamiento con el MSP (RGPD art. 28) | Texto aprobado por la Dirección General y pendiente de firma: sigue en Borrador porque un contrato sin firmar no está en vigor |

## Estado del sistema

- **Línea base 2.0, aprobada el 13/11/2026.** Diecinueve documentos vigentes; el anexo del proveedor informático, en Borrador hasta su firma. Qué se aprobó y qué cambió: [línea base de cierre de la Fase 1](linea_base_2026-11-13.md).
- **Revisión editorial 2.1, aprobada el 22/12/2026.** Los mismos diecinueve documentos, con los textos acortados y sin cambio en el estado del caso: [qué cambió](revision_editorial_2026-12-22.md).
- **Línea base 3.0, aprobada el 22/12/2026.** Corrige firmas, riesgo residual, plazos de los riesgos Críticos y estados sin evidencia: [qué cambió](linea_base_2026-12-22.md).
- **En implantación.** Los datos de estado de los controles son los del corte de 24/07/2026, confirmados sin variación el 13/11/2026: ningún control del registro está implantado, y por tanto ningún escenario alcanza todavía cobertura efectiva. El sistema lo dice en lugar de disimularlo.
- **Plazos.** Los de los planes de tratamiento y los objetivos se cuentan desde la replanificación de 13/11/2026. Los de la deuda de diseño y las no conformidades son fechas ciertas y están en SGSI-REG-006.
- **Qué es ficción y qué no se simula.** Las sesiones del Comité y sus aprobaciones son decisiones narrativas del escenario, igual que la familia. Lo que no se simula son las evidencias de operación: no hay actas con contenido, informes de auditoría, registros de cierre ni formación impartida, porque nada de eso ha ocurrido.

Las entregas anteriores a la línea base se conservan en [`deliverables/fase1/historico/`](../../deliverables/fase1/historico/README.md), y las notas de cada revisión, en [`docs/fase1-iso27001/historial/`](historial/).

## Estructura del repositorio

```
.
├── README.md                             ← esto
├── LICENSE                               ← MIT para el código; la documentación, CC BY-NC 4.0
├── assets/readme/                        ← portada y diagramas del README, con fuentes e historial
├── docs/
│   ├── escenario/
│   │   └── 00_escenario_caso_convergente.md
│   └── fase1-iso27001/
│       ├── index.md                      ← índice comentado de la documentación
│       ├── contenido.md                  ← este detalle de capas, documentos y estado
│       ├── decisiones.md                 ← las decisiones de diseño y su porqué
│       ├── linea_base_2026-11-13.md      ← qué se aprobó al cerrar la Fase 1 y qué cambió
│       ├── linea_base_2026-12-22.md      ← qué corrige la línea base 3.0
│       ├── revision_editorial_2026-12-22.md ← qué acortó la versión 2.1
│       ├── cadena_rsc001.md              ← el riesgo estrella, dibujado
│       ├── mapa_interfaces.md            ← las diez interfaces del alcance, dibujadas
│       ├── regla_convergencia.md         ← la regla de convergencia como árbol de decisión
│       ├── flujo_verificacion_ordenes.md ← el circuito antifraude de DOC-007
│       └── historial/                    ← notas de las revisiones anteriores a la línea base
├── deliverables/fase1/
│   ├── README.md                         ← tabla de los veinte documentos vigentes
│   ├── vigente/                          ← línea base 3.0: Word/Excel editables y su PDF
│   └── historico/                        ← entregas anteriores, obsoletas
└── tool/convergence-check/               ← capa 2: el validador
    ├── project.py
    ├── test_project.py
    ├── check_corpus.py                   ← coherencia entre los Excel, los CSV y la SoA
    ├── README.md                         ← uso, esquema de los CSV y limitaciones conocidas
    ├── requirements.txt
    ├── riesgos.csv                       ← registro real a fecha de corte
    ├── controles.csv                     ← controles reales a fecha de corte
    └── controles_junio.csv               ← estado simulado a fecha futura, con defectos deliberados
```
