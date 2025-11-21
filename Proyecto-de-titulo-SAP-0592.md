**Contexto del Proyecto**

Forestal, como compañía regional con presencia en distintos países, utiliza SAP ECC PRD como su principal ERP. Debido a su amplia estructura organizacional y al elevado número de usuarios, roles y transacciones, existe una alta probabilidad de que algunos colaboradores posean combinaciones de actividades incompatibles.
Estas combinaciones pueden derivar en riesgos de Segregación de Funciones (SoD), afectando directamente la seguridad del sistema, la correcta operación de los procesos y el cumplimiento de auditorías internas y externas.
Como punto crítico, durante el levantamiento inicial se identificó que 202 usuarios en producción presentan uno o más riesgos SoD activos, lo que evidencia la necesidad de contar con un sistema de control automatizado.

**Problema Identificado**

* Falta de una herramienta automatizada que permita detectar y monitorear riesgos SoD en SAP ECC PRD.
* Dificultad para manejar grandes volúmenes de información provenientes de roles, usuarios, objetos y transacciones.
* Imposibilidad de entregar visibilidad continua y trazable al área de seguridad y auditoría.
* Procesos manuales que retrasan la identificación de riesgos y dificultan la toma de decisiones.

**Objetivo General**

Implementar una solución que permita detectar, analizar y gestionar riesgos de Segregación de Funciones en SAP ECC PRD utilizando servicios de Google Cloud Platform (GCP) para el procesamiento de datos y Power BI para la visualización ejecutiva y operativa.

Objetivos Específicos
* Extraer información desde las tablas AGR_1251 (roles–transacciones) y AGR_USERS (roles–usuarios), entre otras.
* Construir una Matriz SoD con combinaciones de riesgo definidas según las políticas corporativas.
* Desarrollar un proceso ETL en GCP mediante Cloud Storage, Cloud Scheduler, Cloud Functions y BigQuery.
* Diseñar dashboards en Power BI que permitan visualizar los riesgos SoD, usuarios críticos, roles críticos y tendencias.
* Entregar reportes y hallazgos al equipo de seguridad y auditoría para apoyar el cumplimiento normativo.

**Alcance del Proyecto**

**Incluye:**
* Análisis de roles, usuarios y transacciones del ambiente SAP ECC PRD.
* Definición de riesgos y validación con el área de seguridad y auditoría.
* Construcción de la arquitectura en GCP y publicación del modelo en Power BI.
* Desarrollo de visualizaciones e informes ejecutivos.

**Excluye:**
* Remediación técnica de roles o transacciones.
* Diseño o modificación de autorizaciones en SAP.
* Cambios funcionales dentro del ERP.

**Stakeholders Involucrados**

* Cliente: Forestal Multinacional
* Equipo de Seguridad SAP
* Auditoría Interna
* Área de Control
* Líderes de procesos

* Proveedor: IBM Consulting
* Equipo de Seguridad SAP
* Especialistas GCP
* Project Manager

**Rol desempeñado:**
Gestor del proyecto y analista responsable del diseño del modelo de riesgo SoD, implementación del proceso ETL en GCP y construcción del dashboard de análisis en Power BI.