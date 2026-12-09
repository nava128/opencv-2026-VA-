# **15 ejemplos prácticos de OpenCV con Python en Visual Studio Code**

**Asignatura:** Soluciona problemas de Visión Artificial\
**Especialidad:** Inteligencia Artificial\
**Nivel:** De cero a principiante\
**Herramientas:** Python, Visual Studio Code (VS Code) y OpenCV\
**Enfoque:** Prácticas demostrativas, guiadas y autónomas.

OpenCV (*Open Source Computer Vision Library*) es una biblioteca de Python que permite trabajar con imágenes y videos mediante técnicas de visión artificial. Se utiliza para procesar imágenes, detectar objetos, reconocer rostros, identificar colores, analizar movimientos y mucho más.

A continuación se presentan **15 ejemplos frecuentes de OpenCV**, organizados de los más sencillos a los que requieren un poco más de conocimiento.

## **1. Preparación del entorno de trabajo en VS Code**

Antes de comenzar, vamos a crear una carpeta para guardar todos los ejercicios.

### **Paso 1. Crear la carpeta del proyecto**

Crea una carpeta con el siguiente nombre:

```
curso-opencv-0777
```

Ábrela desde Visual Studio Code.

### **Paso 2. Crear un entorno virtual**

Abre la terminal de VS Code y ejecuta:

```
python -m venv venv
```

Activa el entorno virtual en Windows:

```
venv\Scripts\activate
```

### **Paso 3. Instalar las bibliotecas**

```
pip install opencv-python numpy matplotlib
```

Explicación:

| Biblioteca    | Función                             |
| ------------- | ----------------------------------- |
| opencv-python | Procesamiento de imágenes y videos. |
| numpy         | Operaciones matemáticas y matrices. |
| matplotlib    | Mostrar imágenes y gráficos.        |

### **Paso 4. Crear el archivo de requerimientos**

```
pip freeze > requirements.txt
```

### **Paso 5. Seleccionar el intérprete**

En VS Code:

1. Presiona `Ctrl + Shift + P`.
2. Busca `Python: Select Interpreter`.
3. Selecciona el intérprete de la carpeta `venv`.

### **Paso 6. Organizar los archivos**

Utilizaremos esta estructura:

```
curso-opencv-0777/
│
├── venv/
├── imagenes/
│   └── gato.jpg
│
├── resultados/
│
├── 01_leer_imagen.py
├── 02_mostrar_imagen.py
├── 03_convertir_grises.py
├── 04_redimensionar.py
├── 05_recortar_imagen.py
├── 06_dibujar_figuras.py
├── 07_dibujar_texto.py
├── 08_desenfoque.py
├── 09_detectar_bordes.py
├── 10_umbralizacion.py
├── 11_detectar_contornos.py
├── 12_detectar_colores.py
├── 13_voltear_imagen.py
├── 14_rotar_imagen.py
├── 15_capturar_video.py
│
└── requirements.txt
```

**Importante:** Guarda una fotografía llamada `gato.jpg` dentro de la carpeta `imagenes`. Puedes utilizar otra fotografía para experimentar.

## **2. Ejemplos prácticos paso a paso**

Cada ejercicio tendrá:

- Objetivo de aprendizaje.
- Código Python.
- Explicación de las instrucciones.
- Resultado esperado.

### **Ejemplo 1. Leer una imagen con OpenCV**



Principiante

Lectura de imágenes



**Objetivo:** Aprender a cargar una imagen desde una carpeta utilizando `cv2.imread()`.

Archivo: `01_leer_imagen.py`

```
import cv2# 1. Indicar la ubicación de la imagenruta = "imagenes/gato.jpg"# 2. Leer la imagenimagen = cv2.imread(ruta)# 3. Comprobar si se cargó correctamenteif imagen is None:    print("Error: no se encontró la imagen")else:    print("Imagen cargada correctamente")    # 4. Mostrar las dimensiones    print("Tamaño de la imagen:", imagen.shape)
```

**Explicación paso a paso:**

1. `import cv2`: importa la biblioteca OpenCV.
2. `ruta`: indica dónde está guardada la fotografía.
3. `cv2.imread()`: carga la imagen en memoria.
4. `imagen is None`: comprueba si ocurrió un error al cargarla.
5. `imagen.shape`: obtiene alto, ancho y número de canales.

**Resultado esperado:** En la terminal aparecerá un mensaje indicando si la imagen se cargó correctamente y sus dimensiones.

### **Ejemplo 2. Mostrar una imagen en pantalla**



Principiante

Visualización



**Objetivo:** Mostrar una fotografía en una ventana utilizando OpenCV.

Archivo: `02_mostrar_imagen.py`

```
import cv2# 1. Cargar la imagenimagen = cv2.imread("imagenes/gato.jpg")# 2. Comprobar que existeif imagen is None:    print("No se pudo cargar la imagen")else:    # 3. Mostrar la imagen    cv2.imshow("Mi primera imagen con OpenCV", imagen)    # 4. Esperar una tecla    cv2.waitKey(0)    # 5. Cerrar las ventanas    cv2.destroyAllWindows()
```

**Explicación paso a paso:**

1. `cv2.imread()`: lee la fotografía.
2. `cv2.imshow()`: abre una ventana y muestra la imagen.
3. `cv2.waitKey(0)`: espera hasta que el usuario presione una tecla.
4. `cv2.destroyAllWindows()`: cierra las ventanas abiertas por OpenCV.

**Resultado esperado:** Aparecerá una ventana con la fotografía del gato.

### **Ejemplo 3. Convertir una imagen a escala de grises**



Principiante

Procesamiento de imágenes



**Objetivo:** Convertir una imagen a blanco y negro.

Archivo: `03_convertir_grises.py`

```
import cv2# 1. Cargar la imagen originalimagen = cv2.imread("imagenes/gato.jpg")if imagen is None:    print("No se encontró la imagen")else:    # 2. Convertir a escala de grises    gris = cv2.cvtColor(imagen, cv2.COLOR_BGR2GRAY)    # 3. Mostrar imagen original    cv2.imshow("Imagen original", imagen)    # 4. Mostrar imagen en grises    cv2.imshow("Imagen en escala de grises", gris)    # 5. Guardar resultado    cv2.imwrite("resultados/gato_gris.jpg", gris)    cv2.waitKey(0)    cv2.destroyAllWindows()
```

**Explicación paso a paso:**

1. Cargamos la fotografía original.
2. `cv2.cvtColor()`: cambia el espacio de color.
3. `cv2.COLOR_BGR2GRAY`: indica la conversión de BGR a escala de grises.
4. `cv2.imshow()`: permite comparar las dos imágenes.
5. `cv2.imwrite()`: guarda la imagen procesada.

**Resultado esperado:** Una fotografía original y otra en escala de grises.

[Niti Bagh Pet Clinic - Best Veterinary Care in Delhi NCR](https://images.openai.com/static-rsc-4/8gI2NaqdPCqKb9J9dxF0DosmQlFnF3pk1S8U94SEdwHASqADZ7hhGY3124oiCs_yOqwtfCGWn87i0n_epolEgRfot4ibz5w9U1ydY1DTjHzfuX32rwfDUbvw5_rNTW4AA43GvGaRkohyHTm7zOgmDNnDoxJNtqrdw4h47MpCDGE?purpose=inline)

[Cat portrait](https://images.openai.com/static-rsc-4/0cU8FsBI4W3HY9VCe2VxdpMCbyKkCEnxlXlfhYkpNvJGtqzKvv8X0l9YpjJzksTTVxVjLsHpKvo9SwckwXM_j_lgQkqx8XnkTduTXBizUTBqyzBvRAi8nfOOvjEmTLYj0sHYgTq5OSnzESkR2Q8xEusCVYV8OPdK8eqV9JdTLWwpeMLjF7EwgMQKAKqU5pSs?purpose=inline)

### **Ejemplo 4. Cambiar el tamaño de una imagen**



Principiante

Redimensionamiento



**Objetivo:** Modificar el ancho y alto de una fotografía.

Archivo: `04_redimensionar.py`

```
import cv2# 1. Cargar imagenimagen = cv2.imread("imagenes/gato.jpg")if imagen is None:    print("No se encontró la imagen")else:    # 2. Cambiar dimensiones    nueva = cv2.resize(imagen, (400, 300))    # 3. Mostrar original    cv2.imshow("Imagen original", imagen)    # 4. Mostrar imagen redimensionada    cv2.imshow("Imagen 400 x 300", nueva)    # 5. Guardar resultado    cv2.imwrite("resultados/gato_redimensionado.jpg", nueva)    cv2.waitKey(0)    cv2.destroyAllWindows()
```

**Explicación paso a paso:**

1. Cargamos la imagen.
2. `cv2.resize()`: modifica sus dimensiones.
3. `(400, 300)`: establece 400 píxeles de ancho y 300 de alto.
4. Mostramos las dos imágenes.
5. Guardamos el resultado.

**Resultado esperado:** Una fotografía con dimensiones de 400 × 300 píxeles.

### **Ejemplo 5. Recortar una parte de una imagen**



Principiante

Regiones de interés (ROI)



**Objetivo:** Seleccionar una parte específica de una fotografía.

Archivo: `05_recortar_imagen.py`

```
import cv2# 1. Cargar imagenimagen = cv2.imread("imagenes/gato.jpg")if imagen is None:    print("No se encontró la imagen")else:    # 2. Recortar una región    recorte = imagen[50:250, 100:300]    # 3. Mostrar imagen original    cv2.imshow("Imagen original", imagen)    # 4. Mostrar recorte    cv2.imshow("Imagen recortada", recorte)    # 5. Guardar recorte    cv2.imwrite("resultados/gato_recortado.jpg", recorte)    cv2.waitKey(0)    cv2.destroyAllWindows()
```

**Explicación paso a paso:**

1. Cargamos la fotografía.
2. `imagen[50:250, 100:300]`: selecciona una región de la imagen.
3. Los primeros valores representan las coordenadas verticales (Y).
4. Los segundos valores representan las coordenadas horizontales (X).
5. Guardamos la región seleccionada.

**Resultado esperado:** Una nueva imagen que contiene solamente una parte de la fotografía.

### **Ejemplo 6. Dibujar figuras geométricas**



Principiante

Geometría en imágenes



**Objetivo:** Dibujar líneas, rectángulos y círculos sobre una fotografía.

Archivo: `06_dibujar_figuras.py`

```
import cv2# 1. Crear una imagen negraimagen = 255 * (cv2.UMat(400, 600, cv2.CV_8UC3).get() * 0)# 2. Dibujar una líneacv2.line(imagen, (50, 50), (300, 50), (255, 0, 0), 3)# 3. Dibujar un rectángulocv2.rectangle(imagen, (50, 100), (250, 250), (0, 255, 0), 3)# 4. Dibujar un círculocv2.circle(imagen, (400, 180), 70, (0, 0, 255), 3)# 5. Mostrar resultadocv2.imshow("Figuras geometricas", imagen)cv2.waitKey(0)cv2.destroyAllWindows()
```

**Explicación paso a paso:**

1. Creamos un espacio de trabajo negro de 600 × 400 píxeles.
2. `cv2.line()`: dibuja una línea.
3. `cv2.rectangle()`: dibuja un rectángulo.
4. `cv2.circle()`: dibuja un círculo.
5. Los valores `(255, 0, 0)` representan azul en OpenCV, porque utiliza el orden BGR.
6. El último número indica el grosor del contorno.

**Resultado esperado:** Una ventana con tres figuras geométricas de diferentes colores.

### **Ejemplo 7. Agregar texto a una imagen**



Principiante

Manipulación de imágenes



**Objetivo:** Insertar texto sobre una fotografía.

Archivo: `07_dibujar_texto.py`

```
import cv2# 1. Cargar imagenimagen = cv2.imread("imagenes/gato.jpg")if imagen is None:    print("No se encontró la imagen")else:    # 2. Agregar texto    cv2.putText(        imagen,        "Mi primer proyecto OpenCV",        (20, 50),        cv2.FONT_HERSHEY_SIMPLEX,        0.8,        (0, 255, 0),        2    )    # 3. Mostrar imagen    cv2.imshow("Imagen con texto", imagen)    # 4. Guardar imagen    cv2.imwrite("resultados/gato_texto.jpg", imagen)    cv2.waitKey(0)    cv2.destroyAllWindows()
```

**Explicación paso a paso:**

1. Cargamos la imagen.
2. `cv2.putText()`: inserta texto.
3. `"Mi primer proyecto OpenCV"`: es el mensaje que aparecerá.
4. `(20, 50)`: indica la posición del texto.
5. `cv2.FONT_HERSHEY_SIMPLEX`: establece el tipo de letra.
6. `0.8`: determina el tamaño.
7. `(0, 255, 0)`: establece el color verde.
8. `2`: establece el grosor.

**Resultado esperado:** La fotografía tendrá un mensaje de color verde.

### **Ejemplo 8. Aplicar desenfoque a una imagen**



Principiante

Filtros



**Objetivo:** Aplicar un filtro para suavizar los detalles de una fotografía.

Archivo: `08_desenfoque.py`

```
import cv2# 1. Cargar imagenimagen = cv2.imread("imagenes/gato.jpg")if imagen is None:    print("No se encontró la imagen")else:    # 2. Aplicar desenfoque    desenfocada = cv2.GaussianBlur(imagen, (15, 15), 0)    # 3. Mostrar original    cv2.imshow("Imagen original", imagen)    # 4. Mostrar imagen desenfocada    cv2.imshow("Imagen desenfocada", desenfocada)    # 5. Guardar resultado    cv2.imwrite("resultados/gato_desenfocado.jpg", desenfocada)    cv2.waitKey(0)    cv2.destroyAllWindows()
```

**Explicación paso a paso:**

1. Cargamos la imagen.
2. `cv2.GaussianBlur()`: aplica un filtro Gaussiano.
3. `(15, 15)`: define el tamaño de la ventana del filtro.
4. `0`: permite que OpenCV calcule automáticamente la desviación estándar.
5. Comparamos la imagen original con la procesada.

**Resultado esperado:** Una fotografía con apariencia borrosa o suavizada.

### **Ejemplo 9. Detectar bordes con Canny**



Principiante

Detección de bordes



**Objetivo:** Identificar los bordes y contornos visibles de los objetos.

Archivo: `09_detectar_bordes.py`

```
import cv2# 1. Cargar imagenimagen = cv2.imread("imagenes/gato.jpg")if imagen is None:    print("No se encontró la imagen")else:    # 2. Convertir a escala de grises    gris = cv2.cvtColor(imagen, cv2.COLOR_BGR2GRAY)    # 3. Detectar bordes    bordes = cv2.Canny(gris, 100, 200)    # 4. Mostrar resultados    cv2.imshow("Imagen original", imagen)    cv2.imshow("Deteccion de bordes", bordes)    # 5. Guardar resultado    cv2.imwrite("resultados/gato_bordes.jpg", bordes)    cv2.waitKey(0)    cv2.destroyAllWindows()
```

**Explicación paso a paso:**

1. Cargamos la fotografía.
2. Convertimos la imagen a escala de grises.
3. `cv2.Canny()`: identifica cambios importantes de intensidad que representan bordes.
4. `100`: umbral inferior.
5. `200`: umbral superior.
6. Guardamos el resultado.

**Resultado esperado:** Una imagen donde los bordes de los objetos aparecen principalmente en blanco sobre un fondo negro.

[canny edge detection algorithm - G'MIC - discuss.pixls.us](https://images.openai.com/static-rsc-4/uf1rtYIGSxIYcgwI8X9B36ogARLv5y87qMf9tWe1YGWqFpzJMYhLs0up8QW29fUER3PoopMlU7s7HAXYOiDm2704tkkXB8K-BUotg-SqCvYeeB3wm60jkUPTcxAPa2UYB0HGdVqjYEPM5aE-mlTvslC7LHQOUIY_eQ_LyU4cd8U?purpose=inline)

[Brown and white tabby cat photo – Free Grey Image on Unsplash](https://images.openai.com/static-rsc-4/CqkOQU7Z3GM4ZUoFNU3LajPhpymkpL2JjFN0oDUikOWAqIASWnJ8ZiCqQHa-oEgMOK8uHVC90OBISINF23qhJnqGcVp6x4SEHjCIdMbD-2EpJ2LgVOX0laxVCg1Alx82czns2-m15aQAoM2oDgn2lJ7YdrBcCbbxJgmIsAYo-uY?purpose=inline)

[Unlocking Image Processing with scikit-image | by Dr. Shouke Wei | Medium](https://images.openai.com/static-rsc-4/VYNYdG5hvb5klEWbyVMG6xnwzbIgqVR1s3smEavPCO54n2z_O3rA2qC9e3rt1SNVaKDxt5grKfgSxrKNDUc6TB9jjkPVCyavk6c6WqCsWT92WD2ZBcE22_FvBNcwdhOP9jblJ4oyQ3jMZwF12GMV92xNlcMQGd2JMx_aLCxmCQQ?purpose=inline)

4

### **Ejemplo 10. Aplicar umbralización (Threshold)**



Principiante

Segmentación básica



**Objetivo:** Convertir una imagen en escala de grises a una imagen binaria.

Archivo: `10_umbralizacion.py`

```
import cv2# 1. Cargar imagenimagen = cv2.imread("imagenes/gato.jpg")if imagen is None:    print("No se encontró la imagen")else:    # 2. Convertir a grises    gris = cv2.cvtColor(imagen, cv2.COLOR_BGR2GRAY)    # 3. Aplicar umbralización    valor, binaria = cv2.threshold(        gris, 127, 255, cv2.THRESH_BINARY    )    # 4. Mostrar resultados    cv2.imshow("Imagen en grises", gris)    cv2.imshow("Imagen binaria", binaria)    # 5. Guardar resultado    cv2.imwrite("resultados/gato_binario.jpg", binaria)    cv2.waitKey(0)    cv2.destroyAllWindows()
```

**Explicación paso a paso:**

1. Cargamos la fotografía.
2. Convertimos a escala de grises.
3. `cv2.threshold()`: establece un límite de intensidad.
4. `127`: es el umbral de comparación.
5. `255`: es el valor máximo de intensidad.
6. `cv2.THRESH_BINARY`: convierte los píxeles en blanco o negro.

**Resultado esperado:** Una imagen compuesta por píxeles blancos y negros.

### **Ejemplo 11. Detectar contornos de objetos**



Principiante avanzado

Contornos



**Objetivo:** Identificar los límites de objetos presentes en una imagen.

Archivo: `11_detectar_contornos.py`

```
import cv2# 1. Cargar imagenimagen = cv2.imread("imagenes/gato.jpg")if imagen is None:    print("No se encontró la imagen")else:    # 2. Convertir a grises    gris = cv2.cvtColor(imagen, cv2.COLOR_BGR2GRAY)    # 3. Aplicar umbralización    _, binaria = cv2.threshold(        gris, 127, 255, cv2.THRESH_BINARY    )    # 4. Encontrar contornos    contornos, jerarquia = cv2.findContours(        binaria,        cv2.RETR_EXTERNAL,        cv2.CHAIN_APPROX_SIMPLE    )    # 5. Dibujar contornos    cv2.drawContours(imagen, contornos, -1, (0, 255, 0), 2)    # 6. Mostrar cantidad de contornos    print("Contornos encontrados:", len(contornos))    # 7. Mostrar imagen    cv2.imshow("Contornos detectados", imagen)    cv2.waitKey(0)    cv2.destroyAllWindows()
```

**Explicación paso a paso:**

1. Cargamos la imagen.
2. La convertimos a escala de grises.
3. Aplicamos umbralización para facilitar la identificación de regiones.
4. `cv2.findContours()`: busca los contornos.
5. `cv2.RETR_EXTERNAL`: recupera los contornos externos.
6. `cv2.CHAIN_APPROX_SIMPLE`: simplifica los puntos que forman los contornos.
7. `cv2.drawContours()`: dibuja los contornos en verde.
8. `len(contornos)`: cuenta los contornos encontrados.

**Resultado esperado:** La imagen mostrará líneas verdes alrededor de las regiones detectadas.

*Nota:* Los resultados dependen del fondo, la iluminación y la separación entre objetos. Una fotografía compleja puede producir contornos adicionales.

### **Ejemplo 12. Detectar un color específico**



Principiante avanzado

Espacios de color HSV



**Objetivo:** Identificar objetos de color verde en una imagen.

Archivo: `12_detectar_colores.py`

```
import cv2import numpy as np# 1. Cargar imagenimagen = cv2.imread("imagenes/gato.jpg")if imagen is None:    print("No se encontró la imagen")else:    # 2. Convertir de BGR a HSV    hsv = cv2.cvtColor(imagen, cv2.COLOR_BGR2HSV)    # 3. Definir rango del color verde    inferior = np.array([35, 50, 50])    superior = np.array([85, 255, 255])    # 4. Crear una máscara    mascara = cv2.inRange(hsv, inferior, superior)    # 5. Obtener solamente el color detectado    resultado = cv2.bitwise_and(imagen, imagen, mask=mascara)    # 6. Mostrar resultados    cv2.imshow("Imagen original", imagen)    cv2.imshow("Mascara verde", mascara)    cv2.imshow("Color detectado", resultado)    cv2.waitKey(0)    cv2.destroyAllWindows()
```

**Explicación paso a paso:**

1. Importamos OpenCV y NumPy.
2. Cargamos la imagen.
3. `cv2.cvtColor()`: transforma BGR a HSV.
4. `inferior` y `superior`: establecen el intervalo del color verde.
5. `cv2.inRange()`: crea una máscara de los píxeles que están dentro del intervalo.
6. `cv2.bitwise_and()`: conserva las zonas seleccionadas.

**Resultado esperado:** Se visualizarán las regiones verdes detectadas en la fotografía.

*Actividad sugerida:* Cambiar los valores HSV para detectar objetos rojos, azules o amarillos. Los rangos deben ajustarse de acuerdo con la iluminación y el tono del objeto.

### **Ejemplo 13. Voltear una imagen**



Principiante

Transformaciones geométricas



**Objetivo:** Voltear una fotografía horizontal o verticalmente.

Archivo: `13_voltear_imagen.py`

```
import cv2# 1. Cargar imagenimagen = cv2.imread("imagenes/gato.jpg")if imagen is None:    print("No se encontró la imagen")else:    # 2. Voltear horizontalmente    horizontal = cv2.flip(imagen, 1)    # 3. Voltear verticalmente    vertical = cv2.flip(imagen, 0)    # 4. Mostrar resultados    cv2.imshow("Original", imagen)    cv2.imshow("Horizontal", horizontal)    cv2.imshow("Vertical", vertical)    # 5. Guardar resultados    cv2.imwrite("resultados/gato_horizontal.jpg", horizontal)    cv2.imwrite("resultados/gato_vertical.jpg", vertical)    cv2.waitKey(0)    cv2.destroyAllWindows()
```

**Explicación paso a paso:**

1. Cargamos la imagen original.
2. `cv2.flip(imagen, 1)`: realiza un volteo horizontal.
3. `cv2.flip(imagen, 0)`: realiza un volteo vertical.
4. Mostramos las tres versiones.
5. Guardamos las imágenes modificadas.

**Resultado esperado:** Una fotografía original, otra invertida horizontalmente y otra verticalmente.

### **Ejemplo 14. Rotar una imagen**



Principiante avanzado

Transformaciones geométricas



**Objetivo:** Girar una imagen utilizando una matriz de rotación.

Archivo: `14_rotar_imagen.py`

```
import cv2# 1. Cargar imagenimagen = cv2.imread("imagenes/gato.jpg")if imagen is None:    print("No se encontró la imagen")else:    # 2. Obtener dimensiones    alto, ancho = imagen.shape[:2]    # 3. Calcular el centro    centro = (ancho // 2, alto // 2)    # 4. Crear matriz de rotación    matriz = cv2.getRotationMatrix2D(centro, 45, 1.0)    # 5. Aplicar rotación    rotada = cv2.warpAffine(        imagen, matriz, (ancho, alto)    )    # 6. Mostrar imágenes    cv2.imshow("Original", imagen)    cv2.imshow("Rotada 45 grados", rotada)    # 7. Guardar resultado    cv2.imwrite("resultados/gato_rotado.jpg", rotada)    cv2.waitKey(0)    cv2.destroyAllWindows()
```

**Explicación paso a paso:**

1. Cargamos la imagen.
2. `imagen.shape[:2]`: obtiene alto y ancho.
3. Calculamos el centro de la imagen.
4. `cv2.getRotationMatrix2D()`: genera la matriz de rotación.
5. `45`: representa los grados de rotación.
6. `1.0`: mantiene la escala original.
7. `cv2.warpAffine()`: aplica la transformación.

**Resultado esperado:** Una imagen girada 45 grados respecto a su centro. Algunas partes podrían quedar fuera del área visible porque conservamos las dimensiones originales.

### **Ejemplo 15. Capturar video desde una cámara web**



Principiante avanzado

Procesamiento de video



**Objetivo:** Utilizar OpenCV para acceder a la cámara web y visualizar video en tiempo real.

Archivo: `15_capturar_video.py`

```
import cv2# 1. Activar cámara webcamara = cv2.VideoCapture(0)# 2. Comprobar conexiónif not camara.isOpened():    print("No se pudo abrir la cámara")else:    print("Presiona ESC para salir")    # 3. Crear ciclo de captura    while True:        # 4. Leer cada fotograma        correcto, fotograma = camara.read()        if not correcto:            print("No se pudo obtener el fotograma")            break        # 5. Mostrar video        cv2.imshow("Mi primera camara con OpenCV", fotograma)        # 6. Salir al presionar ESC        if cv2.waitKey(1) & 0xFF == 27:            break# 7. Liberar cámaracamara.release()# 8. Cerrar ventanascv2.destroyAllWindows()
```

**Explicación paso a paso:**

1. `cv2.VideoCapture(0)`: activa la cámara predeterminada.
2. `camara.isOpened()`: comprueba si se pudo abrir.
3. `while True`: mantiene la captura en funcionamiento.
4. `camara.read()`: obtiene un fotograma del video.
5. `cv2.imshow()`: muestra el fotograma.
6. `cv2.waitKey(1)`: espera brevemente y permite detectar teclas.
7. `27`: representa la tecla ESC.
8. `camara.release()`: libera la cámara.
9. `cv2.destroyAllWindows()`: cierra las ventanas.

**Resultado esperado:** Una ventana que muestra en tiempo real lo que captura la cámara web.

*Importante:* Antes de ejecutar, permite el acceso a la cámara en Windows y cierra otras aplicaciones que puedan estar utilizándola.

## **3. Resumen de los 15 ejemplos**

La siguiente tabla permite identificar qué aprenderán los estudiantes en cada práctica.

| Núm. | Ejemplo             | Función principal    | Aprendizaje             |
| ---- | ------------------- | -------------------- | ----------------------- |
| 1    | Leer imágenes       | `cv2.imread()`       | Cargar imágenes         |
| 2    | Mostrar imágenes    | `cv2.imshow()`       | Visualizar imágenes     |
| 3    | Escala de grises    | `cv2.cvtColor()`     | Convertir colores       |
| 4    | Redimensionar       | `cv2.resize()`       | Cambiar dimensiones     |
| 5    | Recortar            | ROI                  | Seleccionar regiones    |
| 6    | Figuras geométricas | `cv2.line()`         | Dibujar objetos         |
| 7    | Agregar texto       | `cv2.putText()`      | Insertar información    |
| 8    | Desenfoque          | `cv2.GaussianBlur()` | Aplicar filtros         |
| 9    | Detectar bordes     | `cv2.Canny()`        | Identificar bordes      |
| 10   | Umbralización       | `cv2.threshold()`    | Crear imágenes binarias |
| 11   | Contornos           | `cv2.findContours()` | Identificar regiones    |
| 12   | Detectar colores    | `cv2.inRange()`      | Segmentar colores       |
| 13   | Voltear imágenes    | `cv2.flip()`         | Transformar imágenes    |
| 14   | Rotar imágenes      | `cv2.warpAffine()`   | Aplicar rotaciones      |
| 15   | Capturar video      | `cv2.VideoCapture()` | Trabajar con video      |

## **4. ¿Cómo ejecutar los ejercicios en VS Code?**

Para ejecutar cualquiera de los ejemplos:

1. Abre Visual Studio Code.
2. Abre la carpeta `curso-opencv-0777`.
3. Activa el entorno virtual.
4. Selecciona el intérprete de Python.
5. Abre el archivo que deseas ejecutar.
6. Presiona el botón de ejecutar o utiliza la terminal.

Ejemplo para ejecutar el primer ejercicio:

```
python 01_leer_imagen.py
```

Para ejecutar el ejercicio 15:

```
python 15_capturar_video.py
```

**Importante:** Crea previamente la carpeta `resultados`, ya que OpenCV no crea automáticamente las carpetas de destino al guardar imágenes.

## **5. Actividades adicionales para los estudiantes**

Después de completar los 15 ejercicios, puedes proponer los siguientes retos:

| Actividad | Instrucción                                               | Evidencia          |
| --------- | --------------------------------------------------------- | ------------------ |
| Reto 1    | Convertir tres fotografías diferentes a escala de grises. | 3 imágenes         |
| Reto 2    | Redimensionar una imagen a 200 × 200 y 800 × 600.         | 2 imágenes         |
| Reto 3    | Dibujar 5 figuras geométricas de diferentes colores.      | 1 imagen           |
| Reto 4    | Aplicar desenfoque con valores 5, 15 y 25.                | 3 imágenes         |
| Reto 5    | Detectar los bordes de una fotografía utilizando Canny.   | 1 imagen           |
| Reto 6    | Detectar objetos de color rojo, verde y azul.             | 3 resultados       |
| Reto 7    | Crear un programa que capture video desde la cámara web.  | Programa funcional |

## **6. Otros ejemplos de OpenCV para continuar aprendiendo**

Una vez dominados los primeros 15 ejercicios, recomiendo continuar con estos temas:

[GitHub - cpatrickalves/cv-realtime-face-detection: In this project I use OpenCV to build a simple face detection system that works on real-time · GitHub](https://images.openai.com/static-rsc-4/JOaAJhvxDM8YwbnnHUvJcrNZjW8QjzlY1lMzj_SIne1zK4tOn616LFw_vR8TG5b6iAU-r775dqYZ1yLR69MaU8WpogViuYTV3p4440e8GHpiYUxpd10UNkOC_TdJ5E3Y85AGPbaqakHKVosYS0Iug-qKeiaEmb3wBzqbXDVU1Ak?purpose=inline)

**16. Detección de rostros**

Identificar rostros humanos utilizando clasificadores Haar Cascade.

Función: `cv2.CascadeClassifier()`.

[OpenCV: YOLO DNNs](https://images.openai.com/static-rsc-4/uN_rx_cK_gtIsp5PLICpmS2OW-dcASRRuEz2LAAdnIUIVG7GxlzQULYRa5zXC1-2j2aHs1kaVJvAILpbWMacYtv2nx9Nf5DuwQrwTU0ZZD6yEA4yb32jRlbn3J0q9mzhgfc1s-rTA8xWhoAquZzybJ4xEh8KH8ElKQrPxrlaL4o?purpose=inline)

**17. Detección de objetos**

Identificar objetos mediante modelos de detección previamente entrenados.

Herramientas: OpenCV DNN, YOLO.

[Motion Detection In OpenCV Explained In-Depth - DEV Community](https://images.openai.com/static-rsc-4/QT-z0_Q7THGZtcU6GCteK_iM3oKkfX4tz3jGX6MBATXu5mjUiGhOskpFvBpiWISwG8lDkL68eAwT4Ad8rlrmSbAM_gIHXXYu3a_W4jwq5nQWNAIS4Yb_dbyYyV1T-tXDpPxdXXXiFGd6afP3QU1kpMswKNxmGGWmtPzhi2kX57w?purpose=inline)

**18. Detección de movimiento**

Identificar cambios entre fotogramas de un video.

Función: `cv2.absdiff()`.

[Histogram Calculation — OpenCV Documentation](https://images.openai.com/static-rsc-4/WOjZAwT1Ep0Wo5OvRR4yXcZudaHFsdZM8eWIj63uU_JZk3yVr91PPsva5wC6kpS5hb9UQtZwu68-ldLN7V4fK8u9DBkVAdjHsmn5RbDvWpkwwNOXb6tnh2ENvY2ECt8zbceO2W774-V-_4wXJUhawl3-C4nl4MWaxT-H7Kim92g?purpose=inline)

**19. Histograma de imágenes**

Analizar la distribución de intensidades y colores.

Función: `cv2.calcHist()`.

[OpenCV Python Morphological Transformations - Codeloop](https://images.openai.com/static-rsc-4/zs8vFU8Pg3bgGkfe_fbr4hPePi_E0jF2I-G33VVW3UTfWDAlRwF3GsHZ1mk3_DSrTzmIV6j7NCmvP709UkQRAeTnT3UAeu8Y0g3vEJsXBmJSXhbWiY9ULOSJ2s_LuosHJo5Skj7W-6nWKyhjT49fssl6UYC9m6ToHLxzwhGB_-I?purpose=inline)

**20. Operaciones morfológicas**

Eliminar ruido y modificar regiones de una imagen.

Funciones: `cv2.erode()` y `cv2.dilate()`.

## **7. Recomendación de organización didáctica**

Para estudiantes que comienzan desde cero, sugiero distribuir los ejercicios en cuatro bloques:

| Bloque                    | Ejercicios | Contenido                                     |
| ------------------------- | ---------- | --------------------------------------------- |
| I. Fundamentos            | 1–5        | Lectura, visualización y manipulación         |
| II. Dibujo y filtros      | 6–8        | Figuras, texto y desenfoque                   |
| III. Análisis de imágenes | 9–14       | Bordes, contornos, colores y transformaciones |
| IV. Video                 | 15         | Captura y visualización en tiempo real        |

**Producto final sugerido:** desarrollar un pequeño proyecto llamado *Laboratorio de Procesamiento de Imágenes con OpenCV*, donde cada estudiante utilice una fotografía propia, aplique al menos cinco técnicas diferentes y presente las imágenes originales y procesadas.

**Mi recomendación docente:** comenzar con los ejercicios 1 al 5 hasta que los estudiantes comprendan cómo OpenCV carga, representa y modifica una imagen. Después avanzar hacia filtros, segmentación y detección de objetos. Así se construye una base sólida antes de trabajar con inteligencia artificial y visión artificial más avanzada.
