<img width="2609" height="902" alt="Captura de pantalla 2025-10-17 192651" src="https://github.com/user-attachments/assets/311f712a-b97c-4a49-aa08-69ee20b457a3" />
1. Orígenes en la Nube
El proceso parte desde SharePoint, donde se alojan los archivos de extracción o respaldo provenientes de sistemas SAP u otras fuentes operacionales. Estos archivos (por ejemplo, CSV o XLSX) contienen los datos que luego serán procesados y cargados en la nube de Google.

2. Capa de Procesamiento en Google Cloud Platform (GCP)
Dentro de GCP, se implementa un flujo automatizado compuesto por cuatro servicios principales:
a. GCP Cloud Scheduler
Actúa como un planificador automático (cron job) que ejecuta tareas en horarios definidos.
Su función es activar la Cloud Function periódicamente, sin intervención manual, asegurando la actualización continua de datos.

b. GCP Cloud Function
Es el componente de procesamiento sin servidor (serverless).
Ejecuta código que descarga los archivos desde SharePoint, los transforma y los sube al entorno de análisis.
En algunos casos, valida el formato o estructura de los datos antes de cargarlos a BigQuery o Cloud Storage.

c. GCP Cloud Storage
Es el repositorio intermedio donde se guardan los archivos de datos procesados.
Funciona como una “zona de aterrizaje” (landing zone) para almacenar versiones históricas o respaldos antes del análisis.

d. GCP BigQuery
Constituye la base de datos analítica central.
Recibe los datos desde Cloud Function y los organiza en tablas optimizadas para consulta.
Permite realizar transformaciones SQL avanzadas y entregar los datos listos para el consumo en Power BI.

3. Capa de Visualización en Power BI Services
Una vez que los datos se encuentran en BigQuery, se conectan con el servicio Power BI Services, donde se genera un espacio de trabajo dividido en dos niveles:
a. Power BI DataSets
Son los modelos semánticos que consolidan y relacionan la información proveniente de BigQuery.
Incluyen medidas, cálculos DAX y estructuras de relación que preparan los datos para su análisis.

b. Power BI Reports
Representan la capa visual e interactiva de la arquitectura.
Los reportes conectados a los DataSets permiten el análisis en tiempo casi real de los indicadores del proyecto SAP-0592, como ventas, costos, tiempos de respuesta, entre otros.

4. Flujo General del Proceso
SharePoint → contiene los archivos base exportados de SAP.
Cloud Scheduler → activa periódicamente la Cloud Function.
Cloud Function → extrae, transforma y envía los datos a Cloud Storage y BigQuery.
Power BI Services → se conecta a BigQuery para actualizar los DataSets y reportes automáticamente.