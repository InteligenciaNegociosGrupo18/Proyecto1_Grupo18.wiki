## Proyecto 1 – Analítica de Textos (ODS – UNFPA)

Este proyecto implementa un modelo de analítica de textos para clasificar automáticamente opiniones ciudadanas en tres Objetivos de Desarrollo Sostenible (ODS):

* ODS 1: Fin de la pobreza

* ODS 3: Salud y bienestar

* ODS 4: Educación de calidad

El trabajo se desarrolla en el marco de la Agenda 2030 de Naciones Unidas y busca apoyar al UNFPA en la identificación de problemáticas sociales a partir de la voz ciudadana.

Objetivo:

* Aplicar técnicas de procesamiento de lenguaje natural (NLP) y machine learning supervisado para:

* Preprocesar y vectorizar textos en español.

* Construir modelos de clasificación (ODS 1, 3 y 4).

* Evaluar su desempeño mediante métricas estándar (precision, recall, F1-score, accuracy).

* Extraer vocabulario relevante por clase para explicar los resultados y apoyar estrategias de intervención.

Autores: Isabella Caputi - 202122075 Mario Velasquez - 202020502 Sofia Vasquez - 202123910

# Etapa 1:
## Sección 1. (20%) Documentación del proceso de aprendizaje automático. 
Se encuentra en el repositorio ocmo CanvasML_Proyecto1.pdf: https://github.com/sofiavasqueztoro/Proyecto_Grupo18.git

O este enlace de documento:
https://uniandes-my.sharepoint.com/:w:/r/personal/i_caputi_uniandes_edu_co/Documents/CanvasML%20Proyecto%201.docx?d=w4abd8e8e3b3b4bfbab94f22059d5ae59&csf=1&web=1&e=jjyBjY

## Sección 2. (20%) Entendimiento y preparación de los datos.
En el notebook Final_Proyecto_1.ipynb en el repositorio: https://github.com/sofiavasqueztoro/Proyecto_Grupo18.git

## Sección 3. (20%) Modelado y evaluación.
En el notebook Final_Proyecto_1.ipynb en el repositorio: https://github.com/sofiavasqueztoro/Proyecto_Grupo18.git

BONO de modelo de embeddings: notebook P1_BERT.ipynb en el repositorio: https://github.com/sofiavasqueztoro/Proyecto_Grupo18.git

## Sección 4. (20%) Resultados. 

a. Descripción de los resultados obtenidos, que permita a la organización comprenderlos,
haciendo énfasis en el análisis de las métricas de calidad arrojadas por los modelos
utilizados y cómo aportan en la consecución de los objetivos del negocio.

En el notebook Final_Proyecto_1.ipynb en el repositorio: https://github.com/sofiavasqueztoro/Proyecto_Grupo18.git

b. Incluir el análisis de las palabras identificadas para relacionar las opiniones con los ODS
y posibles estrategias que la organización debe plantear utilizando los resultados
obtenidos en los modelos analíticos y una justificación de por qué esa información es
útil para ellos.

En el notebook Final_Proyecto_1.ipynb en el repositorio: https://github.com/sofiavasqueztoro/Proyecto_Grupo18.git

c. Entregar los datos de prueba compartidos, en formato excel, con una columna adicional
que contiene la etiqueta asignada por el modelo que seleccionaron. Este archivo se
utiliza para determinar el f1-score de su modelo analítico y compararlo con los de los
diferentes grupos para asignar parte de la nota del grupo. 

En el archivo prediccionesRandomForest_prueba.xlsx en el repositorio: https://github.com/sofiavasqueztoro/Proyecto_Grupo18.git

d. Generar un video de máximo 5 minutos explicando su proyecto y resultados. El video
debe estar en la wiki respectiva.

Link del video: https://youtu.be/UvVduBh19RQ

En el repositorio: https://github.com/sofiavasqueztoro/Proyecto_Grupo18.git

O en este link: https://www.canva.com/design/DAGyrtD3Y_Y/zrkBFva_3LasQTYU5w3y7w/edit?utm_content=DAGyrtD3Y_Y&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton


## Sección 5. (8%) Trabajo en equipo

### Roles y Tareas

* **Mario Velásquez – Líder de Proyecto e Ingeniero de Software Responsable del Desarrollo de la Aplicación (10 horas)**

  * **Rol:** Como líder de proyecto, asumió la coordinación general del equipo, definiendo los cronogramas, organizando las reuniones, asignando responsabilidades y garantizando la entrega oportuna de los entregables. Además, fue responsable del desarrollo técnico de la aplicación, asegurando la correcta integración con el modelo analítico.
  * **Tareas realizadas:** Diseño y desarrollo de la aplicación web para la interacción del usuario con el modelo analítico, implementación de funcionalidades para la predicción y reentrenamiento del modelo mediante los *endpoints* definidos en la API REST, y documentación técnica del despliegue de la aplicación.
  * **Retos enfrentados:** Integrar correctamente la aplicación con la API y el modelo reentrenado, garantizando la estabilidad del sistema y la correcta visualización de los resultados.
  * **Uso de ChatGPT:** Apoyo en la definición de la arquitectura de la aplicación, la configuración de los *endpoints* en el *frontend* y la depuración de errores durante el proceso de desarrollo.

* **Sofía Vásquez – Ingeniera de Software Responsable del Proceso de Automatización (10 horas)**

  * **Rol:** Encargada del diseño y desarrollo del proceso de automatización completo, que incluyó la preparación de datos, construcción, persistencia y exposición del modelo analítico mediante una API REST.
  * **Tareas realizadas:** Implementación de *pipelines* para la preparación de datos, entrenamiento y reentrenamiento del modelo; desarrollo de los dos *endpoints* de la API REST —uno para la generación de predicciones y otro para el reentrenamiento—; y documentación de las tres definiciones evaluadas de reentrenamiento, con su respectivo análisis de ventajas y desventajas.
  * **Retos enfrentados:** Garantizar la correcta ejecución de los *pipelines* y la comunicación entre el modelo y la API, así como la gestión del archivo binario actualizado tras el reentrenamiento.
  * **Uso de ChatGPT:** Apoyo en la estructuración del *pipeline*, validación del formato JSON en los *requests* y *responses* de la API, y revisión conceptual de las definiciones de reentrenamiento.

* **Isabella Caputi – Ingeniera de Datos Responsable del Aumento y Reentrenamiento del Modelo (10 horas)**

  * **Rol:** Responsable de aplicar técnicas de aumentación de datos y reentrenamiento del modelo, utilizando el nuevo conjunto de datos (*Datos_etapa 2*) y los ejemplos sintéticos generados mediante técnicas de *prompting* para mejorar el equilibrio de clases.
  * **Tareas realizadas:** Evaluación del rendimiento del modelo anterior con el nuevo conjunto de datos, generación de datos sintéticos para la clase minoritaria, incorporación de estos al conjunto original, reentrenamiento del modelo con el algoritmo que presentó el mejor desempeño en la etapa 1, y elaboración de una tabla comparativa de métricas (precisión, *recall*, F1-score) antes y después del reentrenamiento. Además, colaboró con Sofía en la interpretación de resultados y en la grabación del video de presentación de resultados.
  * **Retos enfrentados:** Lograr mejoras significativas en las métricas del modelo tras la aumentación, así como asegurar la coherencia entre los nuevos datos sintéticos y el conjunto de datos original.
  * **Uso de ChatGPT:** Asistencia en la generación de ejemplos sintéticos mediante técnicas de *prompting*, ajuste de hiperparámetros durante el reentrenamiento y comparación de métricas entre los modelos antes y después de la intervención.

### Distribución de Puntos (100)

* Mario Velásquez: **33,33 puntos**
* Sofía Vásquez: **33,33 puntos**
* Isabella Caputi: **33,33 puntos**

### Reuniones Etapa 2

1. **Reunión de lanzamiento y planeación (6 de octubre de 2025):** Definición de roles específicos (Isabella: aumentación y reentrenamiento; Sofía: automatización; Mario: desarrollo de aplicación; resultados: Sofía e Isabella) y revisión de los requerimientos técnicos del proyecto.
2. **Reunión de ideación (7 de octubre de 2025):** Discusión sobre el enfoque metodológico del reentrenamiento, diseño de los *pipelines* y definición de la arquitectura general de la aplicación.
3. **Reuniones de seguimiento:** Comunicación continua por medio de WhatsApp para monitorear avances, resolver inconvenientes técnicos y coordinar entregas parciales.
4. **Reunión de finalización (12 de octubre de 2025):** Validación de resultados finales, revisión de métricas comparativas, verificación del funcionamiento completo de la aplicación y consolidación de los entregables en GitHub.

### Puntos a Mejorar

* Fortalecer la planificación del tiempo para permitir mayor margen de prueba e iteración.
* Incrementar la frecuencia de reuniones sincrónicas para mejorar la comunicación técnica entre las etapas del proyecto.
* Estandarizar la documentación técnica (API, modelo y aplicación) para asegurar la trazabilidad de los procesos y facilitar futuras actualizaciones.


# Etapa 2:
## Sección 1. (20%) Aumentación de datos y reentrenamiento del modelo 
Se encuentra en el repositorio [https://github.com/InteligenciaNegociosGrupo18/Proyecto1_Grupo18/](https://github.com/InteligenciaNegociosGrupo18/Proyecto1_Grupo18/)


## Sección 2. (15%) Proceso de automatización del proceso de preparación de datos, construcción del modelo, persistencia del modelo y acceso por medio de API
[https://github.com/InteligenciaNegociosGrupo18/Proyecto1_Grupo18/](https://github.com/InteligenciaNegociosGrupo18/Proyecto1_Grupo18/)
Se prueba el Fast API de la siguiente forma:
C:\Users\Sofia Toro\Documents\GitHub\Proyecto1_Grupo18\Etapa 2>uvicorn API:app --reload --port 8000

y en el navegador abrir:
http://127.0.0.1:8000/docs#/default/retrain_retrain_post


## Sección 3. (25%) Desarrollo de la aplicación y justificación. 
[https://github.com/InteligenciaNegociosGrupo18/Proyecto1_Grupo18/](https://github.com/InteligenciaNegociosGrupo18/Proyecto1_Grupo18/)

**Video demostrativo (5 min):** https://www.youtube.com/watch?v=8AefGNa8y-k

### Usuario/rol y conexión con el proceso
El usuario final es el analista de programas del UNFPA (monitoreo y evaluación). La aplicación clasifica opiniones ciudadanas en tres ODS: ODS 1 – Fin de la pobreza, ODS 3 – Salud y bienestar y ODS 4 – Educación de calidad.  
La aplicación se integra con el proceso de negocio en tres puntos: (i) ingesta y clasificación de textos (individual ó masiva), (ii) priorización programática con base en probabilidades por ODS, y (iii) mejora continua mediante reentrenamiento con nuevos ejemplos validados.

### Diseño funcional (web)
- Pestaña “Usuario”:
  - Predicción individual** ó por CSV (`textos`).  
  - Resultado con nombre del ODS y gráfica de probabilidades.  
  - Descarga de resultados para tableros/reportes.
- Pestaña “Experto (retrain)”:  
  - Carga de `CSV` o `JSON` con `textos` y `labels` (1, 3, 4).  
  - Reentrenamiento estratificado 70/30, retorno de precisión, recall y F1 macro y versión del modelo activo.  
  - Persistencia del artefacto (`pipeline_model.joblib`) y metadatos (timestamp/ruta) para auditoría.

### Arquitectura técnica
- Backend: `FastAPI + Uvicorn` (Python). Pipeline `scikit-learn` (TF-IDF + clasificador), preprocesamiento con `nltk` y limpieza de HTML.  
- **Endpoints:**

| Ruta        | Método | Entrada                                                               | Salida                               |
|-------------|--------|------------------------------------------------------------------------|--------------------------------------|
| `/health`   | GET    | –                                                                      | estado + metadatos de versión        |
| `/predict`  | POST   | `{ "instances":[{ "textos": "..." }, ...] }`                           | `predictions` + `probabilities`      |
| `/retrain`  | POST   | `{ "instances":[{ "textos":"...", "labels":1 \| 3 \| 4 }, ...] }`      | `metrics` (precision, recall, f1)    |

- Persistencia: volumen `/data` con `MODEL_DIR` y `MODEL_FILENAME`.  
- Frontend: `Streamlit` consumiendo la API vía `API_BASE`.  
- Contenedores: imagen Docker con recursos `nltk` precargados (`stopwords`, `punkt`, `punkt_tab`).  
- Calidad y trazabilidad: logs de solicitudes/errores, normalización de etiquetas (evita mezclar “ODS 1” y `1`), metadatos de versión para rollback.

### Despliegue y operación
- Requisitos (modelo actual): 1–2 vCPU, 1–2 GB RAM, <1 GB de disco para modelo, `nltk` y logs.  
- Local:
```bash
# API
uvicorn API:app --host 0.0.0.0 --port 8000
# Front
streamlit run app_streamlit.py
´´´

Docker (API)
```bash
Copy code
docker build -t ods-api .
docker run -p 8000:8000 -v ./data:/data \
  -e MODEL_DIR=/data -e MODEL_FILENAME=pipeline_model.joblib \
  -e NLTK_DATA=/app/nltk_data ods-api
´´´

Nube: la API puede hospedarse en Render/Railway (HTTPS) y el front en Streamlit Cloud o contenedor propio. La API_BASE apunta al dominio público de la API.

Justificación de valor

La aplicación reduce tiempos de lectura manual, entrega probabilidades para priorización basada en evidencia y permite adaptar el modelo a nuevos contextos mediante reentrenamientos. Para el analista, esto se traduce en decisiones más oportunas y eficientes de clasificación de textos.

Riesgos y mitigaciones

Sesgo del modelo: mitigado al usar métricas macro por clase, definir umbrales mínimos, realizar reentrenamiento con datos curados y capacidad de rollback.

Interpretación (sobreconfianza): mitigado con exposición explícita de probabilidades y señalización de baja confianza.

Seguridad/privacidad: mitigado usando HTTPS, autenticación para /retrain, anonimización previa de textos sensibles.

Disponibilidad: mitigado usando un volumen persistente /data, health checks y backups.

Evidencia de usabilidad

Se realizaron pruebas con 4 usuarios (estudiantes) en tareas de: clasificación individual, carga de CSV y reentrenamiento. Ajustes resultantes: etiquetas con nombre completo de ODS, gráfica con (recomendaron título/ejes/ticks a 45°) y mensajes de éxito/falla más claros. Resultado: tareas completadas en <2 min por usuario y comprensión inmediata de la salida (etiqueta + probabilidad).


## Sección 4. (18%) Resultados. 
[https://github.com/InteligenciaNegociosGrupo18/Proyecto1_Grupo18/](https://github.com/InteligenciaNegociosGrupo18/Proyecto1_Grupo18/)


## Sección 5. (10%) Trabajo en equipo

### Roles y Tareas

* **Mario Velásquez – Líder de Proyecto e Ingeniero de Software Responsable del Desarrollo de la Aplicación (10 horas)**

  * **Rol:** Como líder de proyecto, asumió la coordinación general del equipo, definiendo los cronogramas, organizando las reuniones, asignando responsabilidades y garantizando la entrega oportuna de los entregables. Además, fue responsable del desarrollo técnico de la aplicación, asegurando la correcta integración con el modelo analítico.
  * **Tareas realizadas:** Diseño y desarrollo de la aplicación web para la interacción del usuario con el modelo analítico, implementación de funcionalidades para la predicción y reentrenamiento del modelo mediante los *endpoints* definidos en la API REST, y documentación técnica del despliegue de la aplicación.
  * **Retos enfrentados:** Integrar correctamente la aplicación con la API y el modelo reentrenado, garantizando la estabilidad del sistema y la correcta visualización de los resultados.
  * **Uso de ChatGPT:** Apoyo en la definición de la arquitectura de la aplicación, la configuración de los *endpoints* en el *frontend* y la depuración de errores durante el proceso de desarrollo.

* **Sofía Vásquez – Ingeniera de Software Responsable del Proceso de Automatización (10 horas)**

  * **Rol:** Encargada del diseño y desarrollo del proceso de automatización completo, que incluyó la preparación de datos, construcción, persistencia y exposición del modelo analítico mediante una API REST.
  * **Tareas realizadas:** Implementación de *pipelines* para la preparación de datos, entrenamiento y reentrenamiento del modelo; desarrollo de los dos *endpoints* de la API REST —uno para la generación de predicciones y otro para el reentrenamiento—; y documentación de las tres definiciones evaluadas de reentrenamiento, con su respectivo análisis de ventajas y desventajas.
  * **Retos enfrentados:** Garantizar la correcta ejecución de los *pipelines* y la comunicación entre el modelo y la API, así como la gestión del archivo binario actualizado tras el reentrenamiento.
  * **Uso de ChatGPT:** Apoyo en la estructuración del *pipeline*, validación del formato JSON en los *requests* y *responses* de la API, y revisión conceptual de las definiciones de reentrenamiento.

* **Isabella Caputi – Ingeniera de Datos Responsable del Aumento y Reentrenamiento del Modelo (10 horas)**

  * **Rol:** Responsable de aplicar técnicas de aumentación de datos y reentrenamiento del modelo, utilizando el nuevo conjunto de datos (*Datos_etapa 2*) y los ejemplos sintéticos generados mediante técnicas de *prompting* para mejorar el equilibrio de clases.
  * **Tareas realizadas:** Evaluación del rendimiento del modelo anterior con el nuevo conjunto de datos, generación de datos sintéticos para la clase minoritaria, incorporación de estos al conjunto original, reentrenamiento del modelo con el algoritmo que presentó el mejor desempeño en la etapa 1, y elaboración de una tabla comparativa de métricas (precisión, *recall*, F1-score) antes y después del reentrenamiento. Además, colaboró con Sofía en la interpretación de resultados y en la grabación del video de presentación de resultados.
  * **Retos enfrentados:** Lograr mejoras significativas en las métricas del modelo tras la aumentación, así como asegurar la coherencia entre los nuevos datos sintéticos y el conjunto de datos original.
  * **Uso de ChatGPT:** Asistencia en la generación de ejemplos sintéticos mediante técnicas de *prompting*, ajuste de hiperparámetros durante el reentrenamiento y comparación de métricas entre los modelos antes y después de la intervención.

### Distribución de Puntos (100)

* Mario Velásquez: **33,33 puntos**
* Sofía Vásquez: **33,33 puntos**
* Isabella Caputi: **33,33 puntos**

### Reuniones Etapa 2

1. **Reunión de lanzamiento y planeación (6 de octubre de 2025):** Definición de roles específicos (Isabella: aumentación y reentrenamiento; Sofía: automatización; Mario: desarrollo de aplicación; resultados: Sofía e Isabella) y revisión de los requerimientos técnicos del proyecto.
2. **Reunión de ideación (7 de octubre de 2025):** Discusión sobre el enfoque metodológico del reentrenamiento, diseño de los *pipelines* y definición de la arquitectura general de la aplicación.
3. **Reuniones de seguimiento:** Comunicación continua por medio de WhatsApp para monitorear avances, resolver inconvenientes técnicos y coordinar entregas parciales.
4. **Reunión de finalización (12 de octubre de 2025):** Validación de resultados finales, revisión de métricas comparativas, verificación del funcionamiento completo de la aplicación y consolidación de los entregables en GitHub.

### Puntos a Mejorar

* Fortalecer la planificación del tiempo para permitir mayor margen de prueba e iteración.
* Incrementar la frecuencia de reuniones sincrónicas para mejorar la comunicación técnica entre las etapas del proyecto.
* Estandarizar la documentación técnica (API, modelo y aplicación) para asegurar la trazabilidad de los procesos y facilitar futuras actualizaciones.
