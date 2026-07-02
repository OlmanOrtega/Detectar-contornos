# Documentación técnica

Explicación de cómo funciona internamente el detector de objetos perdidos. Toda la lógica descrita acá vive en la clase `Motor`, y el flujo completo ocurre en el método `detectar()`.

## 1. Preprocesamiento con CLAHE

Antes de extraer características, cada imagen en escala de grises pasa por **CLAHE** (*Contrast Limited Adaptive Histogram Equalization*), que mejora el contraste local dividiendo la imagen en bloques y ecualizando el histograma de cada uno por separado. Esto hace que el detector de características funcione de forma más consistente incluso con iluminación desigual.

## 2. Extracción de características con ORB

Se usa **ORB** (*Oriented FAST and Rotated BRIEF*) para detectar puntos clave (esquinas, bordes distintivos) en ambas imágenes y describirlos con un vector binario que permite compararlos entre sí. Por cada imagen se obtienen:

- `kp` (*keypoints*): coordenadas, escala y orientación de cada punto detectado.
- `des` (*descriptors*): el vector que identifica a cada punto y permite compararlo con puntos de otra imagen.

La escena de búsqueda cachea sus descriptores por `id(img)` para no recalcularlos si se presiona "Actualizar" sin cambiar de imagen.

## 3. Emparejamiento con filtro de ratio de Lowe

Los descriptores del template y de la escena se comparan con un `BFMatcher` (fuerza bruta) usando distancia de Hamming, adecuada para descriptores binarios como los de ORB. Para cada punto del template se buscan sus **2 vecinos más cercanos** en la escena, y se aplica el **ratio test de Lowe**: una coincidencia solo se acepta si el mejor vecino es notablemente más cercano que el segundo mejor. Esto descarta emparejamientos ambiguos, típicos en zonas con textura repetitiva.

Si el número de "buenas" coincidencias es insuficiente, se descarta la detección de inmediato.

## 4. Verificación geométrica con homografía y RANSAC

Tener muchas coincidencias no garantiza que el objeto esté realmente ahí (puede haber falsos positivos por textura similar). Por eso se calcula una **homografía**: la transformación proyectiva que mapea los puntos del template a sus correspondientes en la escena, asumiendo que el objeto es (aproximadamente) plano.

`RANSAC` (*Random Sample Consensus*) prueba subconjuntos aleatorios de correspondencias, calcula la homografía candidata y cuenta cuántos puntos totales son consistentes con ella (**inliers**), descartando los que no encajan (**outliers**, coincidencias erróneas). Solo si hay suficientes inliers se considera que el objeto fue encontrado.

Este paso es la clave del sistema: filtra coincidencias que pasaron el filtro anterior pero que no corresponden a una disposición espacial coherente del objeto.

## 5. Dibujo del contorno del objeto

Si la homografía es válida, se muestrea el borde completo del template, se proyecta a la escena usando la homografía calculada, y se dibuja el contorno resultante (convex hull) sobre la imagen. Si no se alcanza el mínimo de inliers, se dibuja como respaldo el contorno directo de los keypoints emparejados, únicamente como referencia visual de dónde se concentraron las coincidencias.

Adicionalmente, `detectar()` devuelve una imagen de emparejamientos generada con `cv2.drawMatches`, que muestra lado a lado el template y la escena con líneas conectando los puntos correspondientes — útil para depurar visualmente la calidad del matching.
