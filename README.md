# 🎵 Análisis de Popularidad Musical y Modelo Predictivo de Spotify

## Descripción del Proyecto
Este proyecto realiza un análisis de datos sobre un conjunto de más de 200,000 canciones de Spotify para descubrir los factores sónicos que definen la popularidad de una canción. Se exploraron las relaciones entre características como la energía, la "bailabilidad" y la valencia. Finalmente, se construyó y evaluó un modelo de Machine Learning (Random Forest) para predecir si una canción tiene el potencial de pertenecer al 25% más popular del dataset.

---

## Hallazgos Clave del Análisis Exploratorio
El análisis reveló patrones claros en las características de la música disponible en Spotify.

### 1. La Huella Digital de los Géneros Musicales
Cada género tiene un perfil sónico distintivo. El gráfico de radar a continuación compara las características promedio de géneros clave, mostrando visualmente cómo, por ejemplo, el Pop y el Hip-Hop son altamente "bailables", mientras que la música Clásica es predominantemente acústica y menos energética.

![Gráfico Radar Comparando Géneros Musicales](images/grafico_radar_comparacion_caracteristicas_por_genero.png)

### 2. Correlaciones Entre Atributos Sónicos
La música tiene relaciones internas lógicas. El siguiente mapa de calor muestra las correlaciones entre todas las características. Se observa una fuerte relación positiva entre la energía y el volumen (`loudness`), así como una relación negativa entre la energía y la `acousticness`, indicando que las canciones más energéticas tienden a ser menos acústicas.

![Matriz de Correlación de Características Musicales](images/matriz_correlacion_caracteristicas_musicales.png)

---

## Modelo de Machine Learning: Predicción de Popularidad
Se utilizó un modelo **Random Forest Classifier** para clasificar las canciones como "Populares" (pertenecientes al 25% superior) o "No Populares". Este modelo demostró ser superior al modelo base de Regresión Logística.

### Resultados
El modelo final alcanzó una **exactitud (accuracy) general del 93%** sobre los datos de prueba. La principal mejora se observa en la capacidad del modelo para identificar correctamente canciones populares (mayor `recall`), aunque todavía existe un margen de mejora.

A continuación se muestra el reporte de clasificación final:

| Clase | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: |
| **No Popular (0)** | **0.93** | **0.98** | **0.96** |
| **Popular (1)** | **0.92** | **0.77** | **0.84** |

---

## Conclusión y Aprendizajes
La principal conclusión de este proyecto es la profunda comprensión de cómo plataformas como Spotify utilizan la ciencia de datos para entender y moldear los gustos musicales. El análisis detallado de los atributos sónicos de cada canción no solo alimenta los algoritmos de recomendación personalizados, sino que también, como se demuestra aquí, permite construir modelos predictivos sobre la popularidad de una canción. Este trabajo es una ventana al poder del Machine Learning en la industria musical.

---

## Cómo Usar este Repositorio
1.  Clona el repositorio: `git clone https://github.com/CesarSalazar09/analisis-popularidad-spotify.git`
2.  Instala las dependencias: `pip install -r requirements.txt`
3.  Abre el notebook en la carpeta `notebooks/` para ver el análisis completo.