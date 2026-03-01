*Este proyecto ha sido creado como parte del currículo de 42 por jose-mg2.*
# FdF
## Descripción
FdF es un proyecto gráfico pensado como primera toma de contacto con MiniLibX (mlx). Su objetivo es representar un mapa en 3D a partir de un mapa contenido en un archivo de datos en formato `fdf` proyectandolo en una ventana en 2D utilizando proyección isométrica.

El archivo de entrada contiene una matriz de valores numéricos que representan alturas (`z`) de cada coordenada. Las lineas horizontales se consideran las abcisas y las verticales las ordenadas. El programa transforma los datos en una malla de puntos conectados por lineas, generando una representación visual tipo wireframe.

En el proyecto aparecen conceptos como:

- Parseo y validación de archivos
- Proyección matemática de coordenadas 3D a 2D
- Algoritmos de dibujo de líneas: utilizamos el algoritmo de Bresenham
- Uso de la librería gráfica MiniLibX
- Manejo de eventos (teclado y cierre de ventana)

### Características

- Lectura y validación de mapas `.fdf`
- Proyección isométrica
- Escalado automático (zoom y z_scale son dinámicos)
- Centrado automático del mapa en la ventana (offset)
- Interpolación de colores según altura y según distáncia a los vertices
- Cierre limpio mediante tecla `ESC`o botón de cierre de ventana
- Gestión completa de memoria (sin memory leaks)

---
## Instrucciones

### Requisitos
- Sistema Linux
- cc / gcc
- make
- X11

### Compilación

El programa se compila mediante el comando:

```bash
make
```

Esto generará un ejecutable `fdf`.

Para eliminar los archivos object utilizamos:
```bash
make clean
```

Para eliminar archivos objeto y el ejecutable utilizamos:
```bash
make fclean
```

### Ejecución

Para ejecutar el programa debemos pasarle un archivo en formato *.fdf*.
```bash
./fdf <filename.fdf>
```

Por ejemplo:
```bash
./fdf maps/42.fdf
```

Al ejecutarlo en programa abrirá una ventana gráfica mostrando el mapa contenido en el archivo *42.fdf* en proyección isométrica.

### Controles

- Tecla `ESC`&rarr; Cerrar el programa de manera limpia
- Botón de cerrar ventana &rarr; Cerrar el programa de manera limpia

### Formato del archivo

El archivo `.fdf` debe contener una matriz de números separados por espacios. Por ejemplo:
```c
0 0 0 0
0 1 2 3
3 2 1 0
0 0 0 0
```

También puede, opcionalmente, incluir colores:
```c
3,0xFF0000 2 1
4 5,0x00FF00 6
```

### Decisiones técnicas

- Se utilizó una estructura `t_map` para almacenar dimensiones, valores mínimos/máximos y la matriz de puntos.
- La proyección isométrica se aplica en el momento del renderizado.
- El escalado vertical (`z_scale`) se calcula dinámicamente en función del rango de alturas.
- El centrado se realiza calculando el *bounding box* proyectado para calcular el offset más adecuado.
- Las lineas entre 2 puntos se dibujan mediante el algoritmo de Bresenham.
- Para la proyección isométrica se ha utilizado una simplificación en la que se utilizan números enteros y se aproxima el valor de los cosenos y senos de las rotaciones, ganando velocidad de cálculo.

---

## Recursos

### Documentación y referencias
- Documentación oficila de MiniLibX
- Algoritmo de Bresenham:
  - https://es.wikipedia.org/wiki/Algoritmo_de_Bresenham
  - video tutorial: https://www.youtube.com/watch?v=CceepU1vIKo
- Proyección isométrica
  - https://es.wikipedia.org/wiki/Proyecci%C3%B3n_isom%C3%A9trica
  - video tutorial: https://www.youtube.com/watch?v=go1qrWFw_bs

### Uso de Inteligencia Artificial

Se ha utilizado IA como herramienta de apoyo para:

- Reforzar la comprensión matemática de la proyección isométrica
- Ayudar a comparar diferentes algoritmos de pintado de líneas: Bresenham, DDA y Xiaolin Wu.
- Agilizar la resolución de algunos errores y de dudas sobre gestión de memoria en algunos puntos del programa.
- Ha servido de apoyo en la redacción de este README y su supervisión.

No se ha utilizado IA para generar código final entregado sin comprensión previa. Todo el código ha sido escrito manualmente.

---

## Aprendizajes

Este proyecto ha permitido profundizar en:

- Uso de mlx &rarr; representación gráfica de datos
- Transformaciones geométricas
- Manejo preciso de memoria dinámica
- Debugging avanzado con Valgrind
