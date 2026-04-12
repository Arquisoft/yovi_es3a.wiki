# 🚀 Pruebas de carga con Gatling

Las pruebas de carga de la aplicación se realizan utilizando **Gatling**, una herramienta especializada en la simulación de usuarios concurrentes y el análisis de rendimiento.

---

## ⚙️ Proceso de ejecución

El flujo seguido para realizar las pruebas es el siguiente:

### 1️⃣ Inicio de Gatling
Se lanza Gatling desde el entorno de desarrollo.

### 2️⃣ Grabación de acciones (Recorder)
Se utiliza el modo *Recorder* para capturar el comportamiento real de un usuario.

### 3️⃣ Acciones simuladas
Durante la grabación se realizan las operaciones clave de la aplicación:

- 📝 Registro de usuario (*register*)
- 🔐 Inicio de sesión (*login*)

### 4️⃣ Guardado del script
Se almacena automáticamente el script generado por Gatling.

### 5️⃣ Modificación del test
El script se ajusta manualmente para aumentar la carga:

- 👥 Incremento de usuarios simulados  
- 🔁 Repetición de escenarios  
- ⚡ Ajuste de parámetros de carga  

### 6️⃣ Ejecución de la simulación
Se lanza el test con la configuración definida para evaluar el rendimiento.

---

# 📊 Resultados de las pruebas: Escenario Base (10 Usuarios)

## 📈 Métricas generales
Basado en los resultados obtenidos durante la simulación de aproximadamente 10 segundos:
- **Tasa de éxito:** 100% (todas las peticiones fueron procesadas correctamente).
- **Número de errores (KO):** 0 errores registrados.
- **Tiempos de respuesta:** Aproximadamente el 45% de las peticiones se resolvieron de forma muy rápida (~73 ms), mientras que el resto se distribuyó en picos de ~542 ms, ~777 ms y unos pocos superando los 1000 ms.
- **Carga máxima:** Se alcanzaron picos de hasta 10 peticiones por segundo.

---

## 🔍 Rendimiento por endpoint
Análisis detallado de los tiempos de respuesta por funcionalidad:

| Endpoint  | Peticiones | T. Mínimo | 50th pct | 95th pct | T. Máximo | Media |
|-----------|------------|-----------|----------|----------|-----------|-------|
| Login     | 10         | 166 ms    | 734 ms   | 1240 ms  | 1240 ms   | 693 ms|
| Register  | 10         | 67 ms     | 71 ms    | 83 ms    | 83 ms     | 72 ms |

<img width="1307" height="595" alt="image" src="https://github.com/user-attachments/assets/17cb2965-62d5-4e17-ba10-5692620faae6" />


---

## 📉 Gráficas de rendimiento
Gatling proporciona visualizaciones clave del comportamiento del sistema:

### 1. Distribución del tiempo de respuesta (Response Time Distribution)
Muestra que la gran mayoría de las peticiones (cerca del 45%) respondieron en aproximadamente 73 ms. Se observan otros grupos menores de respuestas alrededor de los 542 ms y 777 ms, indicando que ciertas operaciones (posiblemente el registro o el inicio de sesión) requieren más procesamiento. Todas las respuestas fueron exitosas (OK en verde).

### 2. Peticiones por segundo (Number of requests per second)
Se evidencia un patrón de prueba en ráfagas, con un pico inicial de 10 peticiones/segundo al comienzo de la prueba, seguido de una pausa, y un repunte final de 9 peticiones/segundo al cierre de la simulación.

### 3. Respuestas por segundo (Number of responses per second)
La gráfica de respuestas sigue fielmente a la de peticiones, confirmando que el servidor procesó y respondió a la misma velocidad que ingresaron las solicitudes, sin registrarse tiempos muertos excesivos o respuestas fallidas (KO).

<img width="1307" height="363" alt="image" src="https://github.com/user-attachments/assets/1b8badc0-18f9-450d-be78-da76c03590a5" />

<img width="1307" height="362" alt="image" src="https://github.com/user-attachments/assets/76b63333-9bbf-41f4-a1f4-364081f69420" />

<img width="1308" height="363" alt="image" src="https://github.com/user-attachments/assets/9b7ffcbb-e2e0-400f-b9b3-499128453916" />

---

# 📊 Resultados de las pruebas: Escenario Alta Carga (100 Usuarios)

## 📈 Métricas generales (100 Usuarios)
Basado en la ejecución de prueba con 100 usuarios concurrentes, lanzados simultáneamente al inicio de la prueba:
- **Total de peticiones:** 200 peticiones en total (100 para login, 100 para register).
- **Tasa de éxito:** 100% (200 OK, 0 KO). A pesar del incremento de carga, el sistema no devolvió errores.
- **Tiempo medio de respuesta (General):** 4723 ms.
- **Distribución de tiempos (Response Time Ranges):**
  - ~100 peticiones se resolvieron en menos de 800 ms.
  - ~100 peticiones tardaron más de 1200 ms.

## 🔍 Rendimiento por endpoint (100 Usuarios)
Análisis detallado de la degradación del rendimiento bajo carga:

| Endpoint  | Peticiones | T. Mínimo | 50th pct | 95th pct | T. Máximo | Media |
|-----------|------------|-----------|----------|----------|-----------|-------|
| Login     | 100        | 4700 ms   | 8300 ms  | 14200 ms | 14200 ms  | 8300 ms|
| Register  | 100        | 84 ms     | 78 ms    | 870 ms   | 870 ms    | 104 ms |

<img width="1307" height="593" alt="image" src="https://github.com/user-attachments/assets/f44bbfe7-9827-4765-81c7-2a3889d0311b" />

*Observación clave: Existe una disparidad extrema entre los dos endpoints. Mientras el registro se mantiene sumamente rápido (media de 104 ms), el inicio de sesión sufre una degradación severa bajo concurrencia masiva (media de 8.3 segundos).*

## 📉 Gráficas de rendimiento (100 Usuarios)

### 1. Usuarios concurrentes (Number of concurrent users)
Muestra cómo los 100 usuarios inician la prueba simultáneamente. Se mantienen activos durante varios segundos esperando respuestas (debido al cuello de botella en el login) antes de empezar a finalizar progresivamente hacia el final de la ventana de tiempo.

### 2. Distribución del tiempo de respuesta (Response Time Distribution)
La gráfica ilustra claramente la bifurcación del rendimiento: un pico muy concentrado a la izquierda (tiempos muy bajos, correspondientes a los registros) y una cola larga y dispersa hacia la derecha (tiempos altos, correspondientes a los logins encolados).

<img width="1308" height="360" alt="image" src="https://github.com/user-attachments/assets/4e4f2ab7-8e83-4d85-bd06-87277bba2774" />

<img width="1308" height="749" alt="image" src="https://github.com/user-attachments/assets/a48ea4c5-f772-44ea-968b-5917d2ea8c31" />

---

## 🧠 Conclusiones Globales

> 📌 A partir de la comparativa de ambos escenarios, se extraen las siguientes conclusiones:

- **Fiabilidad Absoluta:** El sistema es extremadamente robusto frente a caídas; incluso bajo estrés severo (100 usuarios simultáneos), mantiene un 100% de tasa de éxito sin devolver errores (0 KO).
- **Cuello de Botella Crítico Identificado:** Se ha detectado un problema grave de escalabilidad en el endpoint de **Login**. En carga baja (10 usuarios) ya es el proceso más lento (~693 ms de media), pero bajo alta carga (100 usuarios) se degrada exponencialmente, pasando a promediar más de 8 segundos (con picos de hasta 14 segundos). El registro (`register`) en cambio mantiene tiempos excelentes en ambos escenarios.
- **Contención de Recursos:** El comportamiento observado en el login bajo alta concurrencia sugiere un problema de bloqueo (lock), contención en la base de datos, o un algoritmo de hashing de contraseñas excesivamente pesado y sincrónico que bloquea los hilos del servidor.

---

## 🛠️ Notas adicionales y Propuestas de Mejora

- **Urgente:** Investigar el endpoint de Login. Revisar la configuración del pool de conexiones a la base de datos y optimizar la consulta de verificación de usuarios.
- **Procesamiento Asíncrono:** Si el cuello de botella es el algoritmo de hashing (ej. bcrypt), asegurar que se esté ejecutando de manera no bloqueante (asíncrona) o delegarlo a workers especializados.
- Se recomienda realizar un perfilado (profiling) del servidor durante la prueba de 100 usuarios para identificar la línea de código exacta donde se acumulan los hilos en espera.