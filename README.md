# mediaPlaces · Radar de negocios (v1.1)

Aplicación web estática, en un único archivo HTML (`index.html`, unos 220 KB, con Leaflet 1.9.4 incrustado), que sitúa negocios de Sevilla en un mapa libre de cualquier ciudad (Sevilla por defecto), los colorea según su **puntuación**, su **presencia digital** o su **oportunidad comercial**, y genera una ficha con argumentos para ofrecerles servicios (página web, mejora de la calidad de servicio, gestión de reseñas). No requiere servidor ni instalación: basta con abrir el archivo con doble clic en Chrome, Edge o Firefox.

## Fuentes de datos: tres alternativas viables

| | A. OpenStreetMap (recomendada para la clase) | B. Google Places API oficial | C. CSV propio |
|---|---|---|---|
| Coste | Gratuito, sin clave | De pago por uso, con un cupo mensual gratuito por SKU; exige cuenta de facturación | Gratuito |
| Negocios y ubicación | Sí (Overpass API) | Sí | Lo que aporte el usuario |
| Web, teléfono, horario | Si constan en OSM (cobertura desigual) | Sí | Opcional |
| Puntuación y nº de reseñas | **No existen en OSM** | Sí (campos de nivel superior) | Opcional |
| Reseñas | No | Máximo **5** por negocio | Las que se carguen (10, 15 o más) |
| Exportación | Libre, citando ODbL | Las condiciones prohíben almacenar sus datos: el CSV exportado omite puntuación y reseñas | Libre |

**Modo demostración**: 60 a 140 negocios **ficticios** según la ciudad (nombres inventados, teléfonos `+34 900 000 …`, webs `.example`), con puntuaciones y 10 a 15 reseñas **simuladas**, distribuidos en sus barrios. Funciona sin conexión; sin teselas de mapa se dibuja un esquema de barrios y del Guadalquivir.

Recomendación para mañana: abrir en **modo demostración** (garantiza la sesión aunque falle la red del aula) y, después, pasar a **OpenStreetMap** en directo con «Ferreterías» o «Mercerías» en un barrio, activar «Solo negocios sin página web» y exportar el CSV. Ese recorrido muestra datos reales y la oportunidad comercial sin coste ni claves. Google Places solo si se dispone de una clave propia configurada con antelación.

## Qué hace

- **Selector de ciudad**: Sevilla, Madrid, Barcelona, Valencia, Málaga, Granada, Córdoba, Bilbao y Zaragoza con barrios predefinidos (coordenadas y radios **aproximados**), más un buscador de **cualquier otra ciudad** mediante Nominatim, que genera cinco zonas (centro, norte, sur, este, oeste). El río solo se dibuja en el esquema de Sevilla.
- Búsqueda por 14 categorías (restaurantes, bares, mercerías, ferreterías, peluquerías…) y por palabra clave en el nombre.
- Búsqueda por barrio o distrito (11 zonas aproximadas), toda la ciudad (radio de 5 km) o el área visible del mapa; centrado por dirección con Nominatim.
- Marcadores numerados y coloreados (escala rojo-azul apta para daltonismo); los negocios **sin web** se dibujan como **cuadrados discontinuos**, de modo que la información no depende solo del color.
- Indicadores: número de negocios, puntuación media, negocios por debajo de 3,5, porcentaje sin web, oportunidades altas.
- Filtros por rango de puntuación, «solo sin web» y oportunidad mínima; listado ordenable; resúmenes por barrio y por categoría.
- Ficha: web, teléfono, horario, dirección, enlace a la fuente y a Google Maps (enlace de búsqueda, sin extraer datos), **índice de presencia digital** (web 40, teléfono 20, horario 15, correo 10, redes 15) y **oportunidad comercial** (0 a 100) con sus motivos.
- Análisis de reseñas: con **Ollama local** (modelo a elegir, salida JSON: sentimiento, puntos fuertes y débiles, servicios ofrecibles, argumento comercial) o, sin IA, con un **análisis por diccionario** claramente rotulado.
- Exportación del listado filtrado a CSV (separador `;`, UTF-8 con BOM para Excel) y plantilla CSV descargable.

## Ollama

1. `ollama pull llama3.2` (o cualquier otro modelo) y `ollama serve`.
2. En la aplicación, sección 7, pulse «Probar» para listar los modelos.
3. Abierto como archivo local, Ollama suele aceptar la petición. Si se sirve desde una web (GitHub Pages, artefacto), arranque Ollama con `OLLAMA_ORIGINS="*"` (Windows: `setx OLLAMA_ORIGINS "*"` y reinicie Ollama).

## Formato del CSV propio

`nombre;categoria;lat;lon;puntuacion;num_resenas;web;telefono;horario;direccion;zona;resenas`

Obligatorias: `nombre`, `lat`, `lon`. Las reseñas van separadas por `||`, opcionalmente con las estrellas delante: `[4] Buen trato || [2] No cogen el teléfono`. Se admiten coma o punto decimal. Véase `plantilla_negocios.csv`.

## Uso responsable

- No se hace **scraping** de Google Maps ni de sus reseñas: lo prohíben sus condiciones de servicio. Solo se usa su API oficial, con clave del usuario, que se guarda únicamente en memoria.
- OpenStreetMap: licencia **ODbL**, atribución «© colaboradores de OpenStreetMap»; Overpass y Nominatim son servicios comunitarios: consultas puntuales, sin descargas masivas ni geocodificación por lotes.
- **RGPD**: se tratan datos de empresas. No se guardan autores de reseñas. Si el negocio es de un autónomo, su nombre y teléfono son datos personales: la prospección comercial debe apoyarse en el interés legítimo (art. 6.1.f), informar y respetar el derecho de oposición, y la LSSI prohíbe enviar comunicaciones comerciales electrónicas no solicitadas.
- Las puntuaciones y reseñas del modo demostración son simuladas y no describen negocios reales.

## Qué se probó y qué no

Probado en Chromium sin interfaz (Playwright), 2 de diciembre de 2026 (v1.1 añade el selector de ciudad, probado con Madrid, Barcelona, Granada y Sevilla en modo demostración): carga sin errores de JavaScript; modo demostración (48 negocios con las categorías por defecto); cambio de color; filtro «sin web»; ficha; análisis por diccionario; caída controlada al análisis sin IA cuando Ollama no responde; carga de CSV (incluida una fila sin coordenadas, omitida y notificada); exportación CSV; esquema de barrios sin teselas; ausencia de desplazamiento horizontal a 390 px.

**No probado** (el entorno de construcción no tiene acceso a esos servidores): consultas reales a Overpass, Nominatim (incluida la búsqueda de ciudad) y teselas de OpenStreetMap; Google Places API (sin clave); análisis con un modelo real de Ollama. El código sigue la documentación pública de cada API. Conviene ensayar los tres en el ordenador del aula antes de la sesión.

## Publicación

Repositorio: `majesus/mediaPlaces`. Con GitHub Pages (rama `main`, carpeta raíz) la aplicación queda en `https://majesus.github.io/mediaPlaces/`. Los guiones del curso no se incluyen en este repositorio.
