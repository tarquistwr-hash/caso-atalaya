# Caso Atalaya — Seguridad convergente para un family office

![Caso Atalaya: seguridad convergente. Ilustración conceptual de una residencia ficticia.](assets/readme/atalaya-portada.png)

[![Pruebas y coherencia](https://github.com/tarquistwr-hash/caso-atalaya/actions/workflows/pruebas.yml/badge.svg)](https://github.com/tarquistwr-hash/caso-atalaya/actions/workflows/pruebas.yml)

**Diseño completo de un sistema de gestión de seguridad ISO/IEC 27001 para una familia de gran patrimonio, y un programa en Python que comprueba si cada riesgo grave está cubierto en lo físico y en lo digital.**

> ⚠️ **Escenario íntegramente ficticio.** Personas, sociedades y hechos son inventados. La verosimilitud procede de experiencia profesional real en protección ejecutiva y patrimonial; los datos, no.

## Cómo trabajo en este proyecto

Atalaya es mi laboratorio: aquí aplico lo que voy aprendiendo, lo pruebo, lo cambio y dejo constancia de por qué. La IA forma parte de ese trabajo.

He usado Claude (Anthropic) sobre todo como revisor: para buscar errores, datos incorrectos e incoherencias entre documentos, registros y código. También ha aplicado parte de las correcciones, incluidos cambios en el validador y sus pruebas, y ha pasado los documentos a una plantilla común. El escenario, los criterios de riesgo y las decisiones de diseño son míos.

## El problema

Los grandes patrimonios se protegen por silos: una empresa lleva la seguridad física, un proveedor lleva la informática y nadie es dueño del espacio entre ambos. Los ataques reales no respetan esa división.

En el caso, alguien se gana al hijo adolescente y le saca rutinas, viajes y detalles de la finca. Se descubre **por azar**: una persona del servicio de seguridad reconoce un coche y semanas después lo vuelve a ver en las fotos que publica el chico. Atalaya diseña un sistema que no dependa de esa suerte.

![RSC-001: encargo, delegación, aproximación, extracción, confirmación y ejecución prevista. La detección del relato fue fortuita; no se acredita eficacia operativa.](assets/readme/atalaya-cadena-rsc001.svg)

## Qué hay hecho

- **Sistema de gestión ISO/IEC 27001:** 20 documentos, 25 escenarios de riesgo, 64 controles y los 93 controles del Anexo A justificados uno a uno.
- **Validador en Python:** aplica la regla de cobertura a cada riesgo Alto o Crítico, con pruebas automáticas.
- **Protección de datos:** registro de tratamientos, ponderación del interés legítimo y evaluación de impacto.

**Qué no hay:** el sistema está diseñado, no implantado. A fecha de corte ningún control está implantado y ningún escenario alcanza cobertura. El caso lo declara y no simula evidencias. La herramienta de IA y su gobernanza ISO/IEC 42001 están planificadas y sin iniciar.

## El validador en marcha

```
$ cd tool/convergence-check
$ python project.py riesgos.csv controles_junio.csv 30/06/2027

RSC-001 Cumple cobertura de los dominios aplicables
RSC-004 Falta cobertura física
RSC-006 Falta cobertura digital
RSC-014 Evaluación pendiente de dominios
RSC-018 Sin cobertura en los dominios aplicables
...
```

*Extracto.* Con estos datos **simulados y con defectos deliberados**, 16 escenarios cumplen, 7 presentan carencias y 1 está pendiente de evaluar. [Salida completa](tool/convergence-check/ejemplo_demo.txt) · [Uso y limitaciones](tool/convergence-check/README.md)

<details>
<summary>Ver el resultado de los 24 escenarios</summary>

```
RSC-001 Cumple cobertura de los dominios aplicables
RSC-002 Cumple cobertura de los dominios aplicables
RSC-003 Cumple cobertura de los dominios aplicables
RSC-004 Falta cobertura física
RSC-005 Cumple cobertura de los dominios aplicables
RSC-006 Falta cobertura digital
RSC-007 Cumple cobertura de los dominios aplicables
RSC-008 Cumple cobertura de los dominios aplicables
RSC-009 Cumple cobertura de los dominios aplicables
RSC-010 Falta cobertura digital
RSC-011 Cumple cobertura de los dominios aplicables
RSC-012 Cumple cobertura de los dominios aplicables
RSC-013 Cumple cobertura de los dominios aplicables
RSC-014 Evaluación pendiente de dominios
RSC-015 Cumple cobertura de los dominios aplicables
RSC-016 Falta cobertura digital
RSC-018 Sin cobertura en los dominios aplicables
RSC-019 Cumple cobertura de los dominios aplicables
RSC-020 Falta cobertura digital
RSC-021 Cumple cobertura de los dominios aplicables
RSC-022 Falta cobertura física
RSC-023 Cumple cobertura de los dominios aplicables
RSC-024 Cumple cobertura de los dominios aplicables
RSC-025 Cumple cobertura de los dominios aplicables
```

</details>

## Por dónde empezar

| Si tienes | Lee |
|---|---|
| Para situarte | [La ficha del escenario](docs/escenario/00_escenario_caso_convergente.md): la familia, su patrimonio y quién la protege |
| 5 minutos | [Informe ejecutivo para la propiedad](deliverables/fase1/vigente/SGSIINF001_Informe_Ejecutivo_Propiedad_v2_0.pdf) |
| 10 minutos | [La regla de convergencia](docs/fase1-iso27001/regla_convergencia.md) y [la cadena del riesgo principal](docs/fase1-iso27001/cadena_rsc001.md) |
| Más tiempo | [Decisiones de diseño y su porqué](docs/fase1-iso27001/decisiones.md) |
| Interés en un documento concreto | [Contenido detallado](docs/fase1-iso27001/contenido.md) y [todos los entregables](deliverables/fase1/README.md) |

[Vídeo de la herramienta](https://youtu.be/0B5Mc03_dyg): muestra la primera versión; la regla y los resultados han cambiado.

## In English

Fictional case study of converged physical and digital security for a family office: an ISO/IEC 27001 management system design (25 risk scenarios, 64 controls, 93-control Statement of Applicability) and a Python validator that checks coverage of each serious risk. Designed, not implemented. An AI monitoring tool and its ISO/IEC 42001 governance are planned. Documentation in Spanish.

## Licencia y aviso

Código: [MIT](LICENSE). Documentación (`docs/`, `deliverables/`): CC BY-NC 4.0. Caso ficticio con fines demostrativos y formativos; no constituye asesoramiento. No reproduce el texto de la norma ISO/IEC 27001, propiedad de ISO/IEC.
