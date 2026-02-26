
# Introducción a la Graficación por Computadora

La graficación por computadora es el campo de la informática centrado en la generación, procesamiento y manipulación de imágenes e información visual mediante el uso de algoritmos y hardware especializado (como las GPUs).

![ejemplo](https://cdn-blog.superprof.com/blog_cl/wp-content/uploads/2025/08/blender-interfaz-modelado-animacion-3d-clases-chile-superprof.jpg)

**## 1.1. Historia y evolución de la graficación por computadora**

El desarrollo de los gráficos por computadora está íntimamente ligado a la evolución del hardware:
* **Años 50s (Los Inicios):** Las primeras computadoras usaban osciloscopios y pantallas de tubo de rayos catódicos (CRT) para mostrar datos de radares militares (Proyecto SAGE).
* **Años 60s (El Nacimiento del CAD):** Ivan Sutherland desarrolla *Sketchpad* (1963) en el MIT, el primer sistema de interacción gráfica con un lápiz óptico, sentando las bases del dibujo vectorial y la Interfaz Gráfica de Usuario.
* **Años 70s y 80s (Rasterización y 3D):** Transición de gráficos vectoriales a gráficos *Raster* (mapas de bits). Surgen los primeros algoritmos de iluminación (Gouraud, Phong) y modelado 3D.
* **Años 90s a la actualidad (Aceleración por Hardware):** La invención de la GPU (Graphics Processing Unit) revoluciona la industria, permitiendo el renderizado en tiempo real, *Ray Tracing* (trazado de rayos) y gráficos fotorrealistas.

**## 1.2. Áreas de aplicación**

La graficación trasciende el entretenimiento y se aplica en sectores críticos:
* **CAD/CAM (Diseño y Manufactura Asistidos):** Arquitectura, ingeniería civil y diseño automotriz.
* **Simulación y Entrenamiento:** Simuladores de vuelo, simuladores médicos y entornos de Realidad Virtual (VR).
* **Imágenes Médicas:** Reconstrucción 3D a partir de tomografías computarizadas (CT) y resonancias magnéticas (MRI).
* **Entretenimiento:** Videojuegos, efectos visuales (CGI) en cine y animación digital.
* **Visualización de Datos:** Representación de big data, topografía y meteorología.

**## 1.3. Aspectos matemáticos de la graficación**

El motor detrás de cualquier gráfico en pantalla son las matemáticas puras, específicamente:
* **Álgebra Lineal:** Uso intensivo de vectores y matrices para representar puntos en el espacio (2D y 3D).
* **Geometría Analítica y Trigonometría:** Cálculo de ángulos, intersecciones y proyecciones.
* **Transformaciones Afines:** Operaciones matemáticas que permiten mover los objetos en la pantalla mediante multiplicación de matrices:
  * *Traslación:* Mover un objeto de un punto $A$ a un punto $B$.
  * *Rotación:* Girar un objeto sobre un eje (usando senos y cosenos).
  * *Escalamiento:* Cambiar el tamaño del objeto.

**## 1.4. Modelos del color: RGB, CMY, HSV y HSL**

Un modelo de color es un modelo matemático abstracto que describe la forma en que los colores pueden representarse como tuplas de números.
* **RGB (Red, Green, Blue):** Modelo *aditivo* usado en monitores y pantallas. La suma de los tres colores al 100% produce luz blanca.
* **CMY/CMYK (Cyan, Magenta, Yellow, Key/Black):** Modelo *sustractivo* usado en impresión. La mezcla de pigmentos absorbe la luz; su combinación produce color negro (o marrón oscuro, por lo que se añade la tinta negra 'K').
* **HSV (Hue, Saturation, Value):** Define el color por su Tono (matiz), Saturación (pureza del color) y Valor (brillo o intensidad de la luz). Es muy intuitivo para los artistas digitales.
* **HSL (Hue, Saturation, Lightness):** Similar al HSV, pero el eje de luminosidad va desde el negro puro (0%) hasta el blanco puro (100%), dejando el color puro en el 50%.

---

**_### Iluminación de un Cubo y sus caras en Blender_**

*Blender es el estándar de código abierto para la creación de gráficos 3D.*

**_Paso 1: Preparación de la Escena_**
1. Abre Blender. Por defecto, aparecerá una escena con una Cámara, una Luz (Point Light) y un Cubo en el centro `(Shift + A -> Mesh -> Cube si no está)`.
2. Cambia a la vista de renderizado (Rendered View) presionando `Z` y seleccionando `Rendered` para ver la luz en tiempo real.

**_Paso 2: Configuración de Materiales (Las caras del cubo)_**
1. Selecciona el cubo dando clic izquierdo.
2. Ve al panel de **Material Properties** (el ícono del globo terráqueo rojo en la derecha).
3. Cambia el *Base Color* a un tono azul o el que prefieras, y reduce el *Roughness* (rugosidad) a 0.2 para que el cubo refleje mejor la luz.

**_Paso 3: Iluminación de las caras_**
1. Selecciona la luz de la escena (Light) desde el *Outliner* (panel superior derecho).
2. Ve a **Object Data Properties** (ícono del foco verde).
3. Experimenta con los 4 tipos de luces sobre el cubo:
   * **Point (Punto):** Emite luz en todas direcciones. Acércala a una cara del cubo presionando `G` (Mover).
   * **Sun (Sol):** Emite luz direccional paralela. Cambia la rotación presionando `R` para iluminar la cara superior.
   * **Spot (Foco):** Crea un cono de luz. Ajusta el parámetro *Blend* para suavizar los bordes sobre la cara iluminada.
   * **Area:** Ideal para simular ventanas. Escálala presionando `S` frente a una cara lateral.
4. Ajusta el parámetro **Power** (ej. 1000 W) y el color de la luz para observar cómo los fotones interactúan con el material del cubo según el modelo RGB.

---

**## 1.5. Representación y trazo de líneas y polígonos**

En la pantalla, las líneas no son continuas, son una aproximación hecha de píxeles cuadrados. El proceso de convertir vectores matemáticos a píxeles se llama **Rasterización**. Algoritmos como el de *Bresenham* son fundamentales para decidir qué píxeles encender para trazar una línea recta de la forma más eficiente posible.

**### 1.5.1 Formatos de imagen**

* **Imágenes Rasterizadas (Mapas de bits):** Están compuestas por una cuadrícula de píxeles. Pierden calidad al escalarse. Formatos comunes: `JPEG` (con pérdida), `PNG` (sin pérdida, soporta transparencia), `GIF` y `BMP`.
* **Imágenes Vectoriales:** Basadas en fórmulas matemáticas. Pueden escalarse infinitamente sin perder calidad. Formatos comunes: `SVG` (estándar web), `EPS`.

---

### Práctica en aula: Dibujo de un Polígono y la Flor de la Vida

Para esta práctica de representación de polígonos y curvas matemáticas (círculos), utilizaremos la biblioteca estándar de gráficos vectoriales bidimensionales de Python: `turtle`.



**## 1.6. Procesamiento de mapas de bits**

El procesamiento de mapas de bits (Digital Image Processing) consiste en manipular los valores numéricos de los píxeles de una imagen para mejorarla o extraer información.
Se realiza aplicando Filtros de Convolución, que son matrices matemáticas (kernels) que recorren la imagen píxel por píxel.

_Filtros de Suavizado (Blur):_ Promedian el valor de un píxel con el de sus vecinos para reducir el ruido.

_Detección de Bordes:_ Encuentran cambios bruscos en el contraste (como el operador de Sobel o Canny) para identificar la silueta de los objetos en la imagen.

***


# **Fuentes Consultadas**
* Blender Foundation. (2024). Blender 4.0 Reference Manual: Lights and Rendering. https://docs.blender.org/manual/en/latest/render/lights/index.html

* Hughes, J. F., Van Dam, A., McGuire, M., Sklar, D. F., Foley, J. D., Feiner, S. K., & Akeley, K. (2013). Computer Graphics: Principles and Practice (3ra ed.). Pearson Education. [Documento en línea]. (Versión electrónica consultada para teoría matemática de gráficos).

* Python Software Foundation. (2024). Turtle graphics — Python 3.12 documentation. https://docs.python.org/3/library/turtle.html

* Shirley, P., & Marschner, S. (2021). Fundamentals of Computer Graphics (5ta ed.). A K Peters/CRC Press. [Documento en línea].

* W3C. (2023). Scalable Vector Graphics (SVG) 2 Specification. World Wide Web Consortium. https://www.w3.org/TR/SVG2/




## **Dibujo de un Polígono Regular (Hexágono)**

```python
import turtle

pantalla = turtle.Screen()
pantalla.bgcolor("white")
lapiz = turtle.Turtle()
lapiz.pensize(3)
lapiz.color("blue")

lados = 6
longitud_lado = 100
angulo = 360 / lados

for _ in range(lados):
    lapiz.forward(longitud_lado)
    lapiz.right(angulo)

pantalla.mainloop()

### ** Dibujo Flor de la Vida**
Este ejercicio demuestra el posicionamiento matricial (traslación) y el trazo de circunferencias para generar patrones complejos.

Python

import turtle

lapiz = turtle.Turtle()
lapiz.speed(0) # Velocidad máxima
lapiz.color("purple")
lapiz.pensize(2)
radio = 50

# Función para dibujar los pétalos interiores
for i in range(6):```
    lapiz.circle(radio)
    lapiz.right(60)

# Traslación para anillos exteriores
lapiz.penup()
lapiz.goto(0, -radio)
lapiz.pendown()
lapiz.circle(radio * 2)
turtle.done()
