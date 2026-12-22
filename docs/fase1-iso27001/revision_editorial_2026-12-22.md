# Revisión editorial 2.1 — 22/12/2026

> **Sustituida el mismo día por la [línea base 3.0](linea_base_2026-12-22.md)**, que corrige los problemas de fondo que esta revisión dejó pendientes. Los ficheros 2.1 están en el [histórico](../../deliverables/fase1/historico/2026-12-22_v2_1/README.md).

Los documentos de la línea base 2.0 eran demasiado largos: repetían reglas de otros documentos y mezclaban la norma con su explicación. La versión 2.1 deja la regla y quita la repetición. La aprobación del Comité es parte del escenario ficticio.

**El estado del caso no cambia: sigue siendo el de 13/11/2026.** Esta revisión no informa de lo ocurrido desde entonces. Los plazos que vencen entre ambas fechas (NC-2026-001 y HD-11) aparecen tal como se aprobaron en noviembre; su seguimiento no se ha hecho aquí.

## Qué no cambia

Escenarios, valoraciones, controles, estados, planes, umbrales, responsables y aplicabilidad de los 93 controles. `riesgos.csv` y `controles.csv` son idénticos y el validador da los mismos resultados.

## Qué cambia además de la longitud

| Cambio | Controles o cláusulas | RGPD / RAT | Documentos |
|---|---|---|---|
| La lista de no conformidades y deuda de diseño queda solo en REG-006; antes se repetía en DOC-010 §4.1 y §4.2 | Cláusula 10.2 | T-10 | DOC-010, REG-006 (regla 7), REG-008 |
| El Comité revisa los plazos cada mes también en DOC-003; DOC-010 §2.3 ya lo decía | Cláusulas 5.3 y 9.1 | — | DOC-003 §6.1 |
| Las reglas sobre datos penales quedan solo en DOC-009 §5; los demás remiten a él | A 5.34 | Art. 10; T-04 | DOC-009, DOC-011, DOC-012 |
| La definición de «Posible» en la hoja «Criterios» se iguala a la de DOC-004 §4.2. Ninguna probabilidad cambia | Cláusula 6.1.2 | — | REG-001/002 |
| La definición de «PARCIAL» pierde la lista de controles de ejemplo | Cláusula 6.1.3 | — | REG-001/002 |
| Se retira la afirmación de que el registro de visitas habría elevado el cuasi-incidente en la semana 4: no está demostrado (DOC-009, REG-004) | A 7.2 | T-03 | DOC-006 §8 |
| La traza del registro de contratas pasa de A 8.15 a A 5.33 | A 5.33 | T-02 | DOC-006, Anexo A |
| El consultor deja de figurar como excepción para la auditoría, que debe ser independiente | Cláusula 9.2 | — | DOC-001 |
| Las referencias a deuda ya convertida apuntan a su no conformidad | A 5.20, A 5.34 | Art. 28; T-10 | REG-003, REG-008, DOC-012 |
| Se retiran figuras y anexos que repetían una tabla o un diagrama del repositorio | Cláusula 7.5 | — | DOC-001, DOC-004, DOC-007 |

## Lo que queda pendiente

Al acortar se han visto problemas de fondo que esta versión no corrige. Se tratarán en una revisión aparte, para no mezclar redacción y criterio.

## Comprobaciones

- `pytest` (44 pruebas) y `check_corpus.py` sobre los Excel 2.1: sin fallos.
- Los PDF de los seis registros son vistas de lectura generadas desde el Excel.
- La versión 2.0 se conserva en el [histórico](../../deliverables/fase1/historico/2026-11-13/README.md).
