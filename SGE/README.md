# GUÍA DEL ALUMNADO Y DISEÑO INSTRUCCIONAL

## Sistemas de Gestión Empresarial (SGE)

**Curso Académico**: 2026/2027  
**Docente**: Willman José Acosta Lugo

# 1\. Ficha Técnica y Marco Normativo

| Campo | Información |
| ----- | ----- |
| **Código y Denominación** | 0491 – Sistemas de Gestión Empresarial |
| **Titulación** | Técnico Superior en Desarrollo de Aplicaciones Multiplataforma (DAM) |
| **Curso y Carga Horaria Oficial** | 2.º Curso \| 6 créditos ECTS \| 140 horas totales |
| **Horario de Clases Presenciales** | Miércoles y jueves, de 13:00 a 14:55 (4 horas semanales) |
| **Inicio de la Formación DUAL en Empresa** | 22 de febrero de 2027 (hasta el 28 de mayo de 2027\) |
| **Marco Normativo** | Real Decreto 405/2023, de 29 de mayo (modificado por el Real Decreto 500/2024, de 21 de mayo), y Orden de 16 de junio de 2011 de la Junta de Andalucía |

# 2\. Bienvenida y Hoja de Ruta del Curso

Esta guía recoge la planificación detallada del módulo **0491: Sistemas de Gestión Empresarial** para el tramo lectivo comprendido entre diciembre de 2026 y febrero de 2027, momento en el que iniciarás tu estancia de Formación DUAL en empresa (del 22 de febrero al 28 de mayo de 2027).

Tras haber completado la fundamentación teórica de la Unidad Didáctica 1 (mercado ERP/CRM, tipologías, modelos de despliegue, licencias y arquitecturas), retomamos el trabajo en el cierre práctico de dicha unidad (*Sistemas gestores de bases de datos compatibles con el software*) para avanzar de forma progresiva por las unidades **UD02, UD03, UD04 y UD05**.

## ¿Cómo vamos a trabajar? (Metodología ABP Incremental)

Para aprovechar al máximo las **19 sesiones presenciales (38 horas lectivas)** restantes antes de la DUAL, el módulo se articula en torno a un **único proyecto empresarial continuo** basado en el despliegue, explotación, adaptación y extensión de un sistema ERP-CRM real (**Odoo Community \+ PostgreSQL sobre Docker Compose**).

* **Continuidad técnica**. El entorno que configures al cerrar la UD01 y durante la UD02 será la misma plataforma que explotarás en la UD03, personalizarás en la UD04 y extenderás mediante código Python y XML en la UD05.  
* **Aula práctica (enfoque Flipped Classroom)**. Dispondrás con antelación de los apuntes y guías de lectura en la plataforma virtual para que al menos el 80 % del tiempo en aula se dedique a laboratorio práctico, resolución de incidencias y desarrollo evaluable.  
* **Repositorio único en GitHub**. Mantendrás un repositorio estructurado por fases (ud01-entorno, ud02-despliegue, ud03-explotacion, ud04-adaptacion, ud05-modulo-custom), aplicando buenas prácticas de control de versiones (incluyendo un archivo .gitignore adecuado y commits descriptivos).

# 3\. Resultados de Aprendizaje, Unidades Didácticas y Entregables

| Unidad Didáctica | Resultado de Aprendizaje (RA) | Criterios de Evaluación (CE) | Evidencia / Entregable Evaluable |
| ----- | ----- | ----- | ----- |
| **UD01 (Cierre): Identificación de sistemas ERP-CRM** | **RA1:** Identifica sistemas ERP-CRM reconociendo sus características y verificando la plataforma base. | CE 1.e (cierre), 1.f, 1.g, 1.h | Informe de verificación de SO \+ PostgreSQL y bitácora de incidencias. |
| **UD02: Instalación y configuración de sistemas ERP-CRM** | **RA2:** Implanta sistemas ERP-CRM interpretando la documentación técnica e identificando opciones y módulos. | CE 2.a, 2.b, 2.c, 2.d, 2.e, 2.f | Despliegue Dockerizado (Odoo \+ PostgreSQL), configuración de módulos base y manual técnico de instalación. |
| **UD03: Organización y consulta de la información** | **RA3:** Realiza operaciones de gestión y consulta de la información siguiendo las especificaciones de diseño. | CE 3.a, 3.b, 3.c, 3.d, 3.e, 3.f, 3.g, 3.h | Simulación del ciclo comercial completo, consultas SQL/ORM, informes, exportación de datos y análisis BI básico. |
| **UD04: Implantación de sistemas ERP-CRM en una empresa** | **RA4:** Adapta sistemas ERP-CRM a las necesidades de una empresa identificando sus posibilidades de personalización e integración. | CE 4.a a 4.j | Adaptación a caso empresarial: personalización de vistas e informes QWeb, panel de control (Dashboard) e integración externa vía API. |
| **UD05: Desarrollo de componentes** | **RA5:** Desarrolla componentes para un sistema ERP-CRM analizando y utilizando el lenguaje de programación incorporado. | CE 5.a a 5.g | Módulo personalizado en Odoo (Python/XML), pruebas funcionales, documentación técnica y defensa oral. |

# 4\. Cronograma de Impartición y Entregas (Diciembre 2026 – Febrero 2027\)

| Sesión | Fecha | Contenidos Clave | Actividad / Hito Evaluable |
| ----- | ----- | ----- | ----- |
| **S01** | Mié 02/12/2026 | SGBD compatibles (PostgreSQL vs. MySQL/Oracle). Aprovisionamiento del entorno base (SO \+ Docker \+ PostgreSQL). | Práctica guiada: despliegue y verificación de conectividad del SGBD. |
| **S02** | Jue 03/12/2026 | Verificación de configuraciones de SO y SGBD. Documentación técnica de operaciones e incidencias. | **Entrega evaluable RA1:** checklist de verificación y bitácora técnica. |
| **—** | 07–08/12/2026 | Día de la Constitución (lunes 7\) e Inmaculada (martes 8). Sin afectación al horario del módulo. | — |
| **S03** | Mié 09/12/2026 | Tipos de instalación (monopuesto, cliente/servidor, cloud). Tipología e interconexión de módulos ERP-CRM. | Diseño de la arquitectura del proyecto empresarial. |
| **S04** | Jue 10/12/2026 | Instalación de Odoo con Docker Compose, archivo de configuración (`odoo.conf`) y servicios de acceso. | Laboratorio: levantamiento del stack ERP-CRM y parametrización inicial. |
| **S05** | Mié 16/12/2026 | Instalación y configuración de módulos (CRM, Ventas, Compras, Inventario, Facturación). Gestión de actualizaciones. | Configuración funcional adaptada al supuesto empresarial. |
| **S06** | Jue 17/12/2026 | Entornos de desarrollo, pruebas y explotación. Verificación de funcionamiento y registro de incidencias. | **Entrega evaluable RA2:** despliegue reproducible \+ manual de instalación. |
| **S07** | Mié 23/12/2026 | Definición de campos, tablas/vistas del sistema y consultas de acceso a datos (SQL sobre PostgreSQL y filtros ORM). | Laboratorio: exploración del esquema relacional y consultas de negocio. |
| **—** | 24/12/2026 – 08/01/2027 | Vacaciones de Navidad (24 dic – 7 ene) y día no lectivo provincial (8 ene). | Repaso opcional y consolidación del entorno local. |
| **S08** | Mié 13/01/2027 | Interfaces de entrada de datos y procesos. Formularios. Gestión de pedidos, albaranes, facturas y trazabilidad. | Simulación del circuito completo Lead → Pedido → Albarán → Factura. |
| **S09** | Jue 14/01/2027 | Generación de informes, listados y gráficos. Exportación de datos e informes (CSV, XLSX, PDF). | Taller práctico: reportes comerciales y exportación estructurada. |
| **S10** | Mié 20/01/2027 | Extracción automatizada de datos, fundamentos de Business Intelligence (BI), monitorización de rendimiento e incidencias. | **Entrega evaluable RA3:** paquete de informes, script de extracción y análisis BI. |
| **S11** | Jue 21/01/2027 | Análisis de necesidades empresariales. Selección de módulos y posibilidades de adaptación (tablas, vistas, consultas). | Especificación funcional de requisitos de adaptación del caso base. |
| **S12** | Mié 27/01/2027 | Adaptación de campos, formularios e interfaces de procesos. Personalización de informes mediante plantillas QWeb/XML. | Laboratorio: personalización de vistas e informes corporativos. |
| **S13** | Jue 28/01/2027 | Creación de paneles de control (Dashboards) y adaptación de acciones y procedimientos de servidor. | Construcción del cuadro de mando de dirección y reglas automatizadas. |
| **S14** | Mié 03/02/2027 | Integración con un sistema externo vía API (XML-RPC / JSON-RPC), plan de pruebas y documentación técnica. | **Entrega evaluable RA4:** script de integración externa \+ dossier de pruebas. |
| **S15** | Jue 04/02/2027 | Arquitectura interna del ERP (ORM, MVC en Odoo). Entorno de desarrollo y estructura base (scaffolding) de un módulo. | Creación del esqueleto del módulo propio y registro en addons\_path. |
| **S16** | Mié 10/02/2027 | Lenguaje incorporado (Python/XML): declaración de modelos, campos, lógica de negocio y permisos (ir.model.access.csv). | Codificación de modelos, operaciones CRUD y seguridad de acceso. |
| **S17** | Jue 11/02/2027 | Desarrollo de formularios, vistas e informes propios. Herencia y modificación de componentes estándar. | Extensión funcional de un módulo estándar (Ventas o CRM). |
| **S18** | Mié 17/02/2027 | Integración del componente en el ERP, llamadas a APIs internas, depuración de logs y tratamiento de errores. | Pruebas funcionales, depuración y revisión final del repositorio GitHub. |
| **S19** | Jue 18/02/2027 | Documentación final de componentes, defensa técnica del módulo desarrollado y cierre de evaluación. | **Entrega y defensa evaluable RA5.** Cierre de calificaciones previo a DUAL. |
| **—** | 22/02/2027 – 28/05/2027 | Periodo de Formación DUAL en empresa (2.º DAM). Entrega de notas del 2.º trimestre: del 8 al 11 de marzo de 2027\. | Consolidación de competencias profesionales en entorno real. |

# 5\. Sistema de Evaluación, Ponderación y Criterios de Calificación

La evaluación del módulo es **continua y competencial**, fundamentada en rúbricas analíticas asociadas a los Criterios de Evaluación de cada Resultado de Aprendizaje.

| RA | Peso en la Nota Final | Alcance y Logro Esperado en el Aula | Evidencia Principal |
| :---: | :---: | ----- | ----- |
| **RA1** | **15 %** | Consolidación completa (95 % – 100 %): identificación de soluciones de mercado, arquitectura y verificación práctica del SGBD. | Caso de consultoría ERP/CRM \+ Informe de verificación de entorno. |
| **RA2** | **20 %** | Cobertura completa (95 % – 100 %): despliegue reproducible en contenedores, parametrización, módulos y entornos dev/prod. | Stack Docker Compose funcional \+ Manual de instalación y configuración. |
| **RA3** | **20 %** | Cobertura alta (85 % – 90 %): circuito operativo completo, consultas SQL/ORM, informes, exportación y análisis BI funcional. | Paquete de consultas, informes exportados y análisis BI. |
| **RA4** | **25 %** | Cobertura sólido-funcional (80 % – 85 %): adaptación de vistas/informes QWeb, cuadros de mando e integración controlada vía API. | Dossier de personalización \+ Script de integración API \+ Plan de pruebas. |
| **RA5** | **20 %** | Cobertura nuclear (70 % – 75 %): creación de un módulo CRUD funcional en Python/XML, herencia básica, depuración y defensa técnica. | Código del módulo propio en GitHub \+ Memoria técnica \+ Defensa oral. |
| **TOTAL** | **100 %** | **Adquisición garantizada de todos los Resultados de Aprendizaje del módulo antes del inicio de la DUAL.** | **Evaluación continua de las 5 entregas.** |

## Requisitos de Superación y Normas de Calidad

* **Nota mínima por RA:** Para superar el módulo es imprescindible obtener una calificación igual o superior a **5,0 sobre 10 en cada uno de los cinco Resultados de Aprendizaje**.  
* **Recuperación y mejora:** La sesión S19 (18 de febrero de 2027\) incluye un espacio de revisión y recuperación de evidencias pendientes antes del inicio de la Formación DUAL.  
* **Rigor técnico y autoría:** Todas las entregas deben reflejar autoría propia y comprensión técnica demostrable. El uso no declarado o la copia acrítica de salidas generadas por herramientas de Inteligencia Artificial, así como la negligencia en el repositorio (por ejemplo, subir archivos temporales o credenciales sin .gitignore), serán penalizados según la rúbrica de cada actividad.  
* **Referencias bibliográficas:** Cualquier informe o documentación técnica deberá citar sus fuentes siguiendo el formato **IEEE**.

# 6\. Atención a la Diversidad y Apoyo al Aprendizaje (DUA)

El módulo incorpora medidas de **Diseño Universal para el Aprendizaje (DUA)** para garantizar que todo el alumnado pueda alcanzar los Resultados de Aprendizaje:

* **Andamiaje técnico:** Se facilitará un archivo docker-compose.yml base verificado en la UD02 y una plantilla mínima (*boilerplate*) de módulo Odoo en la UD05, evitando bloqueos por incidencias de configuración inicial.  
* **Itinerarios de ampliación:** Para quienes completen las tareas nucleares con antelación, se ofrecerán retos voluntarios de profundización en la UD04 (sincronización bidireccional mediante API) y la UD05 (pruebas automatizadas o informes QWeb personalizados).

# 7\. Recursos de Consulta

* Ministerio de Educación y Formación Profesional, *"Real Decreto 405/2023, de 29 de mayo, por el que se actualizan los títulos de la formación profesional del sistema educativo de Técnico Superior en Desarrollo de Aplicaciones Multiplataforma y Técnico Superior en Desarrollo de Aplicaciones Web, y se fijan sus enseñanzas mínimas"*, Boletín Oficial del Estado, núm. 132, 3 de junio de 2023\. Disponible en: [BOE-A-2023-13221](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2023-13221)

* Ministerio de Educación, Formación Profesional y Deportes, *"Real Decreto 500/2024, de 21 de mayo, por el que se modifican determinados reales decretos por los que se establecen títulos de Formación Profesional de grado superior y se fijan sus enseñanzas mínimas"*, Boletín Oficial del Estado, núm. 129, 28 de mayo de 2024\. Disponible en: [BOE-A-2024-10685](https://www.boe.es/buscar/doc.php?id=BOE-A-2024-10685)

* Ministerio de Educación, *"Real Decreto 450/2010, de 16 de abril, por el que se establece el título de Técnico Superior en Desarrollo de Aplicaciones Multiplataforma y se fijan sus enseñanzas mínimas"*, Boletín Oficial del Estado, 2010\. Disponible en: [BOE-A-2010-8067](https://www.boe.es/buscar/doc.php?id=BOE-A-2010-8067)

* Consejería de Educación de la Junta de Andalucía, *"Orden de 16 de junio de 2011, por la que se desarrolla el currículo correspondiente al título de Técnico Superior en Desarrollo de Aplicaciones Multiplataforma"*, Boletín Oficial de la Junta de Andalucía (BOJA), núm. 142, 21 de julio de 2011\. Disponible en: [BOJA núm. 142/2011](https://www.juntadeandalucia.es/boja/2011/142/20)

* Odoo S.A., *"Documentación oficial de Odoo 18.0 (Instalación, administración y desarrollo de módulos)"*, Odoo Documentation. Disponible en: [Odoo 18.0 Documentation](https://www.odoo.com/documentation/18.0/es_419/)

* Odoo S.A., *"Odoo Documentation Index (Tutoriales de usuario, desarrollador e instalación)"*, Odoo. Disponible en: [Odoo Docs](https://www.odoo.com/page/docs)
