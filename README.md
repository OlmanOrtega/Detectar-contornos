# Detección de Objetos Perdidos

Aplicación de escritorio en Python que permite localizar un objeto de referencia dentro de una imagen de escena, usando emparejamiento de características locales (ORB) y verificación geométrica por homografía. Incluye una interfaz gráfica construida con Tkinter.

## Descripción general

El programa recibe dos imágenes:

1. **Objeto de referencia (template):** una foto recortada del objeto que se busca.
2. **Escena de búsqueda:** una foto donde se quiere comprobar si el objeto está presente.

A partir de ahí, extrae puntos característicos de ambas imágenes, los empareja, y si encuentra suficiente evidencia geométrica consistente, dibuja el contorno del objeto sobre la escena y reporta `OK — N inliers`. Si no encuentra evidencia suficiente, reporta `NO` junto con el número de coincidencias encontradas.

[Documentación técnica detallada](DETALLES_TECNICOS.md)

## Captura

![Captura de la aplicación mostrando un cuaderno detectado como objeto perdido en una escena](assets/captura.png)

## Requisitos

- Python 3.10 o superior
- Un entorno con soporte gráfico (Tkinter requiere una interfaz de ventanas; no funciona en un servidor sin entorno gráfico/X11 a menos que se use un display virtual)

### Dependencias de Python

```
opencv-python>=4.5.5
numpy>=1.20.0
Pillow>=9.0.0
```

> **Nota:** `tkinter` y `os` son parte de la librería estándar de Python y no requieren instalación con `pip`. En algunas distribuciones de Linux, `tkinter` debe instalarse aparte a nivel de sistema operativo (por ejemplo `sudo apt install python3-tk` en Debian/Ubuntu).

## Instalación

```bash
# Clonar el repositorio
git clone <url-del-repositorio>
cd <nombre-del-repositorio>

# (Opcional pero recomendado) crear un entorno virtual
python3.10 -m venv venv
source venv/bin/activate      # Linux/Mac
venv\Scripts\activate         # Windows

# Instalar dependencias
pip install -r requirements.txt
```

## Uso

```bash
python main.py
```

Pasos dentro de la interfaz:

1. **Cargar objeto**: seleccioná una imagen recortada del objeto que buscás.
2. **Buscar en imagen**: seleccioná la escena donde querés comprobar si el objeto está presente.
3. El panel de **Visualización** muestra tres imágenes:
   - **Referencia**: el objeto cargado.
   - **Resultado**: la escena con el contorno del objeto (si fue encontrado) y el texto `OK`/`NO`.
   - **Matches**: la visualización de las coincidencias entre template y escena.
4. **Actualizar**: vuelve a correr la detección sobre la misma escena.

## Estructura del código

| Componente | Responsabilidad |
|---|---|
| `C` (dict de configuración) | Parámetros de ORB, matching, visualización y tamaño de imágenes, centralizados en un solo lugar. |
| `to_tk()` / `txt()` | Utilidades para convertir imágenes de OpenCV a formato Tkinter y para escribir el estado (`OK`/`NO`) sobre la imagen. |
| `Motor` | Toda la lógica de visión por computadora: preprocesamiento, extracción, matching y verificación geométrica. |
| `App` | Interfaz gráfica (Tkinter): controles, carga de archivos y panel de visualización. |

## Limitaciones conocidas

- Asume que el objeto es aproximadamente plano; objetos muy tridimensionales pueden dar homografías inestables.
- Sensible a objetos con muy poca textura (superficies lisas de un solo color), ya que ORB depende de esquinas y bordes detectables.
- El umbral de inliers para aceptar la homografía es un valor heurístico fijo; en escenas muy grandes o con mucho ruido puede requerir ajuste.
