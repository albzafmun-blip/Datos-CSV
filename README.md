# Apéndice A: Conjunto de Datos y Señales de Mercado

**Trabajo Fin de Grado:** Análisis tecno-económico del modelo de negocio del agregador en España  
**Autor:** Alberto Zafra Muñoz | Universidad de Sevilla (2026)  

Este repositorio contiene las series temporales físicas y económicas (en formato `.csv`) utilizadas para alimentar el modelo de optimización lineal entera mixta (MILP) desarrollado en este TFG. Los datos permiten replicar el caso de estudio de la gestión coordinada de Recursos Energéticos Distribuidos (DERs) operados por un Agregador Independiente bajo el marco normativo del RD 88/2026.

---

## 📂 Estructura de los Datos

Los archivos se dividen en dos categorías principales: **Datos Crudos (Raw)**, extraídos directamente de fuentes oficiales (ESIOS, OMIE, Simbench, Renewables.ninja), y **Datos Limpios (Cleaned)**, que han sido preprocesados, remuestreados a resolución horaria y normalizados para la ingesta directa del algoritmo en Python.

### 1. Perfiles Físicos (Demanda y Generación)
* **Demanda Inelástica:**
    * `Datos_Demanda_P_BASE.csv`: Dataset original bruto con los perfiles de consumo histórico.
    * `Demanda_P_BASE_Limpios.csv`: Perfiles de consumo normalizados en tanto por uno (p.u.) para el clúster piloto (residencial, comercial y agrícola).
* **Generación Fotovoltaica:**
    * `Generación_Fotovoltaica_Sevilla_2016.csv`: Datos meteorológicos y de irradiancia brutos de la zona de estudio.
    * `Generacion_P_G_Limpios.csv`: Curva de producción solar normalizada adaptada a la jornada de simulación.

### 2. Mercados Mayoristas y Minoristas (OMIE y PVPC)
* **Mercado Diario (DAM):**
    * `Precio_DAM_3_4_2026.csv`: Archivo original de casación marginalista de OMIE para la jornada de estudio.
    * `Precios_DAM_Limpios.csv`: Serie temporal procesada del precio horario del *pool*.
* **Tarifa Minorista:**
    * `Tarifa_Demanda_PVPC_3_4_2026.csv`: Evolución horaria del Precio Voluntario para el Pequeño Consumidor indexado a la sesión de estudio.

### 3. Servicios de Ajuste: Regulación Secundaria (aFRR)
* **Mercado de Banda (Disponibilidad de Capacidad):**
    * `Precio_Regulación_Secundaria_Subir_3_4_2026.csv` y `Precio_Regulación_Secundaria_Bajar_3_4_2026.csv`: Datos originales de retribución por reserva de REE.
    * `Precios_aFRR_Limpios_Horarios.csv`: Archivo consolidado con los precios horarios limpios de disponibilidad en ambas bandas.
* **Mercado de Energía Activada:**
    * `Precios_Activación_Potencia_Subir_3_4_2026.csv`
    * `Precios_Activación_Potencia_Bajar_3_4_2026.csv`

---

## ⚙️ Notas de Uso para el Modelo de Optimización

Los scripts de optimización programados en Pyomo (disponibles en el repositorio del Apéndice B) están diseñados para leer directamente los archivos terminados en `_Limpios` y los .csv específicos de activación (aFRR) y PVPC. 

Asegúrese de que todos estos archivos se encuentren alojados en el mismo directorio de ejecución que el código principal para evitar errores de ruta (`FileNotFoundError`) durante la instanciación del modelo.
