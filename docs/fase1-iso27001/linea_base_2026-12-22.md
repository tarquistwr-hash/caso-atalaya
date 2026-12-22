# Línea base 3.0 — 22/12/2026

Corrige los problemas de fondo que se vieron al acortar la documentación en la [revisión editorial 2.1](revision_editorial_2026-12-22.md). Es línea base y no ajuste menor porque cambia los criterios de riesgo (SGSI-DOC-002 §3). La sesión del Comité es parte del escenario ficticio; no se simula ninguna evidencia de operación.

## Qué corrige

| N.º | Antes | Ahora | Controles o cláusulas | RGPD / RAT | Documentos |
|---|---|---|---|---|---|
| 1 | A los invitados no se les informaba del registro de visitas, y REG-005 lo exige | Regla N4: aviso en la entrada, sin firma. Al personal de contratas se le informa al identificarlo (O2) | A 5.34 | Arts. 13 y 14; T-02 y T-03 | DOC-006 §7 y §8, DOC-011 §4.3, REG-005, REG-008, INF-001 |
| 2 | PT-06 y PT-13 los firmaba un solo propietario de los dos que tienen sus riesgos | Firman todos. Alta de NC-2026-005 | 6.1.3 f) | — | DOC-004 §6, REG-001/002, REG-006 |
| 3 | PT-03, PT-06, PT-07 y PT-12 cerraban con probabilidad 1 | Probabilidad 2. Pasan de Moderado (4) a Alto (8): dieciséis de dieciséis planes en Alto | 6.1.3, 8.3 | — | DOC-004 §6, REG-001/002, INF-001 |
| 4 | Los riesgos Críticos exigían tratamiento «inmediato», con planes de hasta seis meses | Contención hasta el 21/01/2027 con un control que ya estaba en el plan | 6.1.3 | — | DOC-004 §4.4, REG-001/002 |
| 5 | L-04, L-05, L-06, L-08 y C-02 figuraban como «Cumple» sin evidencia | «En implantación» | A 5.31 | — | REG-005 |
| 6 | A 8.14 figuraba IMPLEMENTADO | PARCIAL: el contrato solo cubre la nube. Quedan 0 implementados, 12 parciales y 71 planificados | A 8.14 | — | REG-003, `check_corpus.py` |
| 7 | A 7.4 decía «existente y eficaz» y estaba PLANIFICADO | Se aclara qué opera y qué falta, también en A 7.2. El estado no cambia | A 7.2, A 7.4 | — | REG-003 |
| 8 | DOC-004 anunciaba los recursos en cada plan, y no estaban | Remite a DOC-005 §2 | 6.2, 7.1 | — | DOC-004 §6 |
| 9 | «Jefe de seguridad», figura propia de las empresas de seguridad | «Director de seguridad», habilitado | A 5.2, A 5.31 | — | Todos los que lo citan; ESC-001 v2.5; ACU-004 v0.4 |

## Qué no cambia

La valoración inicial de los 25 riesgos, los 64 controles y sus estados, las excepciones de cobertura, los plazos de los planes y los objetivos. El validador da los mismos resultados: en `riesgos.csv` solo cambia el nombre del cargo.

## Lo que esta línea base no revisa

**El estado de implantación sigue siendo el de 13/11/2026.** Desde entonces han vencido dos plazos: NC-2026-001 (contrato con el proveedor informático, 20/11/2026) y HD-11 (dominios pendientes de justificar, 27/11/2026). Esta línea base no recoge su seguimiento y no los da por cerrados. Es lo primero que tiene que resolver la siguiente revisión, con la regla de conversión de SGSI-REG-006.

## Comprobaciones

- `pytest` (44 pruebas) y `check_corpus.py` sobre los Excel 3.0: sin fallos.
- Fórmulas de REG-001/002 y REG-003 recalculadas: coinciden con los valores guardados.
- Las versiones 2.0 y 2.1 se conservan en el [histórico](../../deliverables/fase1/historico/README.md).
