
<img width="1342" height="501" alt="image" src="https://github.com/user-attachments/assets/26ed4f37-b483-49a3-ac56-da80c0d6b13c" />

Explicación de la Arquitectura PowerBI SAP-0592

La arquitectura muestra el flujo completo de datos desde SAP y la matriz SoD hasta su consumo final en Power BI, utilizando servicios de Google Cloud Platform como intermediarios para la automatización y transformación.

1. Origen de datos
**SAP**
El sistema SAP entrega datos relacionados con seguridad, roles, usuarios, autorizaciones, objetos sensibles, logs, entre otros.
Estos datos se exportan periódicamente y se envían a un repositorio intermedio.

**Matriz SoD**
La matriz de segregación de funciones, que está en formato Excel, define qué combinaciones de funciones se consideran riesgosas.
Se almacena en la nube para ser consumida por el flujo automatizado.

**2. Orígenes en la nube**
Los archivos provenientes de SAP y la matriz SoD son almacenados en SharePoint u otro repositorio equivalente.
Esto permite:

* Mantener versiones centralizadas.
* Integrar con procesos automáticos de extracción.

**3. Google Cloud Platform**
El núcleo de la arquitectura se basa en tres servicios principales de GCP:

**GCP Cloud Storage**
Recibe automáticamente los archivos desde SharePoint o desde procesos internos.
Aquí quedan almacenados los archivos crudos que luego serán procesados.

**GCP Cloud Function**
Es una función programada que toma los archivos desde Cloud Storage, los transforma, limpia y estructura.
La función convierte la información en datasets aptos para análisis.

**GCP BigQuery**
Almacena las tablas finales procesadas por la Cloud Function.
Aquí se consolida toda la data del modelo:

* Roles
* Usuarios
* Transacciones
* Matriz SoD
* Relaciones de riesgo
* BigQuery se convierte en la fuente de datos directa para Power BI.

**GCP Cloud Scheduler**
Es el componente que automatiza todo el proceso.
Define cuándo se ejecutan las cargas (por ejemplo, diariamente o semanalmente).
Orquesta la ejecución de Cloud Functions y la actualización de los datos.

**4. Power BI Services**
Power BI consume directamente las tablas almacenadas en BigQuery.

**Power BI Dataset**
Los datasets se configuran en un espacio de trabajo para análisis.
Desde aquí se programan las actualizaciones y se gestionan las conexiones con BigQuery.

**Power BI Reports**
Los reportes utilizan el dataset para mostrar indicadores como:

Riesgos SoD
* Usuarios con altos niveles de privilegio
* Transacciones críticas
* Matrices comparativas
* Análisis de roles y autorizaciones

