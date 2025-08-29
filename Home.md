1. Contexto del Proyecto

Forestal, como compañía regional con operaciones en distintos países, utiliza SAP ECC PRD como su principal ERP. Debido a su gran cantidad de usuarios y roles, existe el riesgo de que personas posean combinaciones de transacciones incompatibles (ejemplo: crear una orden de compra y también aprobarla), lo que afecta la seguridad y el cumplimiento de auditorías internas y externas.

2. Problema Identificado

Ausencia de una herramienta automatizada para detectar riesgos de Segregación de Funciones (SoD).

Dificultad en manejar un gran volumen de datos (miles de roles, usuarios y transacciones).

Requerimiento de la empresa de cumplir con controles de auditoría y normativas corporativas.


3. Objetivo General

Implementar una solución para identificar y gestionar riesgos SoD en SAP ECC PRD, utilizando tecnologías de Google Cloud Platform (GCP) y Power BI para el procesamiento y visualización de datos.

4. Objetivos Específicos

Extraer información desde las tablas AGR_1251 (roles-transacciones) y AGR_USERS (roles-usuarios).

Construir una Matriz SoD que contenga combinaciones de transacciones de riesgo.

Desarrollar un proceso ETL en GCP para preparar los datos.

Implementar dashboards en Power BI para la visualización de riesgos.

Entregar reportes de hallazgos al equipo de seguridad y auditoría.


5. Alcance del Proyecto

Incluye: análisis de roles y usuarios, definición de riesgos, construcción de dashboards, entrega de reportes.

Excluye: remediación técnica de roles, creación o modificación de autorizaciones en SAP (actividad que queda a cargo del área funcional).


6. Stakeholders Involucrados

Cliente (Forestal): equipo de seguridad, auditoría interna, área de control.

Proveedor (IBM Consulting): equipo de Basis, equipo de seguridad, Project Manager.

Rol: Gestor de proyecto / Analista de seguridad SAP / soporte técnico en la implementación del modelo SoD.

