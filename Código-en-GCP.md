1. Contexto general

El código desarrollado en Google Cloud Function cumple la función de automatizar el proceso de integración de datos desde SharePoint hacia BigQuery, eliminando la necesidad de ejecución manual.
Esta automatización forma parte de la arquitectura Power BI SAP-0592, en la cual los datos de origen (exportados desde SAP o archivos auxiliares) son procesados en GCP y luego consumidos por Power BI.

El código es invocado automáticamente mediante GCP Cloud Scheduler, lo que permite mantener actualizados los datasets y reportes sin intervención humana.

2. Flujo funcional del código

Lectura de configuración y credenciales
El script inicia validando los parámetros de conexión y credenciales almacenadas de forma segura (por ejemplo, en Secret Manager o variables de entorno).
Esto garantiza la autenticación con los servicios de SharePoint, Cloud Storage y BigQuery.

Extracción de archivos desde SharePoint
Mediante la API de Microsoft Graph o peticiones HTTP, el código descarga el archivo fuente (por ejemplo, Ventas_SAP.xlsx o Clientes_MM.csv) ubicado en una carpeta compartida de SharePoint.
Aquí se controla la autenticación y se valida que el archivo cumpla con la estructura esperada.

Transformación o validación de datos
Una vez descargado, la Cloud Function realiza un procesamiento básico:

Limpieza de cabeceras o columnas no requeridas.

Validación de tipos de datos.

Conversión de formatos (por ejemplo, de Excel a CSV).

Registro de logs de ejecución en Cloud Logging.

Carga del archivo en Cloud Storage
El archivo transformado se sube a un bucket designado (gs://sap0592-data/landing/) dentro de Cloud Storage, sirviendo como repositorio temporal o “zona de aterrizaje”.

Carga a BigQuery
Finalmente, el código inserta o reemplaza los datos en una tabla de BigQuery (por ejemplo, dataset_sap0592.Ventas_Actualizadas), habilitando su uso directo en Power BI Services.
Aquí se pueden definir esquemas, particiones y modos de carga (append, truncate, replace).

Estructura avanzada del codigo:

WITH 
COINCIDENCIA_TRANSACCIONES AS (
  SELECT
    AU.uname AS usuario,
    A1.Valor_LOW AS transaccion,
    IF(COUNT(MS.transaccion2) > 0, 'Sí', 'No') AS coincidencia,
    ARRAY_AGG(MS.transaccion2 IGNORE NULLS) AS valores_coincidentes
  FROM 
    `(Confidencial).AGR_USERS` AS AU
  JOIN 
    `(Confidencial).AGR_1251` AS A1
      ON AU.agr_name = A1.Rol_AGR_NAME
  LEFT JOIN 
    `(Confidencial).matriz_sod` AS MS
      ON MS.transaccion1 = A1.Valor_LOW
  WHERE 
    MS.transaccion2 IN (
      SELECT A1_sub.Valor_LOW
      FROM `(Confidencial).AGR_1251` AS A1_sub
    )
    AND (AU.agr_name LIKE ('%CO%') OR AU.agr_name LIKE ('%MM%') OR AU.agr_name LIKE ('%FI%'))
    AND A1.NombreCampo_FIELD IN ('TCD')
    AND (A1.Valor_LOW IS NOT NULL AND A1.Valor_LOW != '' AND A1.Valor_LOW != "''")
  GROUP BY 1, 2
),

TRANSACCION_USUARIO AS (
  SELECT
    AU.uname AS usuario,
    A1.Valor_LOW AS transaccion
  FROM 
    `(Confidencial).AGR_USERS` AS AU
  JOIN 
    `(Confidencial).AGR_1251` AS A1
      ON AU.agr_name = A1.Rol_AGR_NAME
  WHERE 1=1
    AND (AU.agr_name LIKE ('%CO%') OR AU.agr_name LIKE ('%MM%') OR AU.agr_name LIKE ('%FI%'))
    AND A1.NombreCampo_FIELD IN ('TCD')
    AND (A1.Valor_LOW IS NOT NULL AND A1.Valor_LOW != '' AND A1.Valor_LOW != "''")
)

SELECT DISTINCT 
   CT.usuario,
   CT.transaccion,
   CT.coincidencia,
   valor_coincidente,
   MS.justificacion
FROM 
  COINCIDENCIA_TRANSACCIONES AS CT,
  UNNEST(valores_coincidentes) AS valor_coincidente
LEFT JOIN
  `(Confidencial).matriz_sod` AS MS
    ON CT.transaccion = MS.transaccion1
    AND valor_coincidente = MS.transaccion2
WHERE
  valor_coincidente IN (
    SELECT 
      TU.transaccion 
    FROM 
      TRANSACCION_USUARIO AS TU
    WHERE CT.usuario = TU.usuario
  );
