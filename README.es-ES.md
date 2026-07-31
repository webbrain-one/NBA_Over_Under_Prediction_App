

[![Makefile CI](https://github.com/abzdel/NBA_Over_Under_Prediction_App/actions/workflows/makefile.yml/badge.svg)](https://github.com/abzdel/NBA_Over_Under_Prediction_App/actions/workflows/makefile.yml)

# Descripción
Este repositorio contiene una aplicación de predicción de over/under de la NBA construida con Python y Streamlit. Utiliza un modelo de regresión lineal para hacer predicciones sobre las apuestas over/under de los partidos de la NBA. El usuario simplemente elige sobre qué partido desea recibir predicciones, y la aplicación extrae automáticamente nuevos datos sobre los equipos, realiza las predicciones y devuelve el puntaje total previsto para el usuario.

# Arquitectura del Proyecto
![final_architecture drawio](https://user-images.githubusercontent.com/55398496/207462993-51db9219-bf31-4d77-922f-ae36cd092ced.png)


# ¿Cómo Funciona el Código?
Aquí hay un diagrama secundario que muestra lo que ocurre cuando se selecciona un equipo desde el menú desplegable en nuestra aplicación:
![final_code_diagram drawio](https://user-images.githubusercontent.com/55398496/207474113-96efe05e-0a53-47d5-9e3a-22df7743bfba.png)


Como se puede ver arriba, nuestra función main() llama a varios archivos y funciones de Python adicionales para realizar una variedad de tareas. Estas incluyen:
1) Extraer automáticamente los datos más recientes de los equipos en nuestro enfrentamiento
2) Volver a entrenar el modelo para garantizar que tengamos características actualizadas<br>
  Por ejemplo, el **weekly power ranking** de nuestros equipos es una característica en el modelo.<br>
  Esto no será de mucha utilidad si no está completamente actualizado
3) Devolver las predicciones a la aplicación
<br>
También podrías notar que hay dos lugares donde esto se puede desplegar: en nuestra instancia EC2 o en nuestra aplicación local. No planeo dejar esto ejecutándose en un servicio de despliegue como App Runner, por lo que el siguiente tutorial se centrará en ejecutarlo de manera local por tu cuenta.

# Cómo Ejecutar la Aplicación

1) Clona el repositorio
```python
git clone https://github.com/abzdel/NBA_Over_Under_Prediction_App.git
```
2) Configuración - Instala los paquetes requeridos
```python
make all
```
3) Ejecuta la aplicación (extrae datos automáticamente + entrena el modelo)
```python
streamlit run app.py --server.enableCORS=false
```
<br>
Después de esto, simplemente seleccionamos el enfrentamiento que deseamos y obtenemos nuestro puntaje total previsto (suma de los puntajes de ambos equipos)

## Descargo de Responsabilidad
Por favor, no utilicen la regresión lineal para realizar apuestas reales en los partidos; el enfoque principal de este proyecto es el despliegue de la aplicación y la capacidad de construir un sistema básico de MLOps. Dediqué muy poco tiempo a la ingeniería de características y al trabajo con las métricas de rendimiento de los modelos. Sin embargo, si alguien está interesado en modificar el modelo y hacerlo más viable para su uso, estaré encantado de ayudar en el proceso de la mejor manera posible, así que no duden en contactarme.
