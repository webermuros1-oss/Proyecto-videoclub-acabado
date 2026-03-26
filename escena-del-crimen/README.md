# Escena del Crimen – Videoclub (Frontend)

Aplicación web tipo videoclub especializada en cine negro, thriller y mafias. Catálogo de más de 100 películas con carruseles dinámicos, panel de administración CRUD y diseño responsive.

![Vista previa](<src/images/films/README (2).jpeg>)

---

## Tabla de contenidos

- [Descripción](#descripción)
- [Tecnologías](#tecnologías)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Requisitos previos](#requisitos-previos)
- [Instalación y ejecución](#instalación-y-ejecución)
- [Scripts disponibles](#scripts-disponibles)
- [Páginas y rutas](#páginas-y-rutas)
- [Componentes principales](#componentes-principales)
- [Comunicación con el backend](#comunicación-con-el-backend)
- [Variables de entorno](#variables-de-entorno)
- [Licencia](#licencia)
- [Autor](#autor)

---

## Descripción

**Escena del Crimen** es una SPA (Single Page Application) desarrollada con React y Vite que simula la web de un videoclub temático. El usuario puede:

- Explorar el catálogo completo de películas con carrusel destacado en la portada
- Filtrar películas por categoría
- Ver detalle de cada película (título, director, reparto, puntuación FilmAffinity, tráiler)
- Añadir, editar y eliminar películas desde el panel de administración
- Consultar páginas informativas: Sobre nosotros, Contacto/Ubicación, Avisos Legales, Política de Privacidad y Términos de Uso

---

## Tecnologías

| Tecnología | Versión | Uso |
|---|---|---|
| React | 18+ | Librería de UI principal |
| Vite | 5+ | Bundler y servidor de desarrollo |
| React Router DOM | 6+ | Enrutado SPA |
| Axios | Latest | Peticiones HTTP al backend |
| CSS Modules / CSS plano | — | Estilos por componente y globales |
| Java / Spring Boot | 3.3.5 | Backend REST (ver carpeta `EscenaDelCrimenVideoclub`) |

---

## Estructura del proyecto

```
escena-del-crimen/
├── public/
│   ├── images/
│   │   ├── aboutUs/        # Fotos del equipo
│   │   ├── background/     # Imágenes de fondo
│   │   ├── films/          # Portadas de películas
│   │   └── logos/          # Iconos y logotipos
│   ├── media/
│   │   └── trailers/       # Vídeos .mp4 de tráileres
│   └── db.json             # Datos de respaldo (JSON Server)
│
├── server/
│   ├── films.json          # Base de datos JSON Server
│   └── sync.js             # Script de sincronización de datos
│
├── src/
│   ├── components/
│   │   ├── AppPromo/           # Sección promocional de la app
│   │   ├── carrusel/           # Carrusel de películas
│   │   ├── FeaturedMovie/      # Película destacada
│   │   ├── footer/             # Pie de página
│   │   ├── formMovies/         # Formulario añadir/editar película
│   │   ├── header/             # Cabecera y navegación
│   │   ├── HeroCarrousel/      # Carrusel hero de portada
│   │   ├── MovieCrud/          # Panel CRUD de películas
│   │   └── Ubication/          # Mapa y formulario de contacto
│   │
│   ├── config/
│   │   └── api.js              # URL base de la API
│   │
│   ├── images/                 # Imágenes importadas en componentes
│   │
│   ├── pages/
│   │   ├── Home.jsx            # Página principal
│   │   ├── CatalogPage.jsx     # Catálogo completo
│   │   ├── AdminPanel.jsx      # Panel de administración
│   │   ├── AddFilmPage.jsx     # Añadir película
│   │   ├── AddMoviesPage.jsx   # Variante de añadir película
│   │   ├── AboutUs.jsx         # Sobre nosotros
│   │   ├── UbicationPage.jsx   # Ubicación y contacto
│   │   ├── AvisosLegales.jsx   # Avisos legales
│   │   ├── PoliticasDePrivacidad.jsx
│   │   └── TerminosUso.jsx
│   │
│   ├── services/
│   │   ├── MovieServices.js    # Llamadas a la API REST (Spring Boot)
│   │   └── MovieServes.jsx     # Variante / legado
│   │
│   ├── style/
│   │   ├── global.css
│   │   ├── layout.css
│   │   ├── Home.css
│   │   ├── Catalog.css
│   │   ├── CatalogPage.css
│   │   ├── AdminPanel.css
│   │   ├── AddFilm.css
│   │   ├── AboutUs.css
│   │   ├── UbicationPage.css
│   │   ├── AvisosLegales.css
│   │   ├── PoliticasPrivacidad.css
│   │   └── TerminosUso.css
│   │
│   ├── App.jsx
│   ├── App.css
│   ├── main.jsx
│   └── index.css
│
├── index.html
├── vite.config.js
├── eslint.config.js
├── package.json
└── package-lock.json
```

---

## Requisitos previos

Antes de ejecutar el frontend asegúrate de tener instalado:

- **Node.js** v18 o superior → [nodejs.org](https://nodejs.org)
- **npm** v9 o superior (viene con Node.js)
- El **backend Spring Boot** en ejecución en `http://localhost:8080` (ver `EscenaDelCrimenVideoclub/README.md`)

---

## Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/webermuros1-oss/Proyecto-videoclub-acabado.git
cd Proyecto-videoclub-acabado
git checkout dev
```

### 2. Acceder a la carpeta del frontend

```bash
cd escena-del-crimen
```

### 3. Instalar dependencias

```bash
npm install
```

### 4. Arrancar el backend primero

> El frontend se comunica con el backend Spring Boot en el puerto **8080**.
> Sigue las instrucciones del archivo `EscenaDelCrimenVideoclub/README.md` para arrancar la API y la base de datos MySQL antes de continuar.

### 5. Iniciar el servidor de desarrollo

```bash
npm run dev
```

### 6. Abrir en el navegador

```
http://localhost:5173
```

> El proxy de Vite redirige automáticamente las llamadas a `/movies` hacia `http://localhost:8080`, por lo que no es necesario configurar CORS manualmente en el frontend.

---

## Scripts disponibles

| Comando | Descripción |
|---|---|
| `npm run dev` | Inicia el servidor de desarrollo en `localhost:5173` |
| `npm run build` | Genera la build optimizada en `dist/` |
| `npm run preview` | Previsualiza la build de producción localmente |
| `npm run lint` | Ejecuta ESLint sobre el código fuente |

---

## Páginas y rutas

| Ruta | Página | Descripción |
|---|---|---|
| `/` | Home | Portada con hero carrusel y película destacada |
| `/catalog` | CatalogPage | Catálogo completo filtrable por categoría |
| `/admin` | AdminPanel | Panel CRUD para gestión de películas |
| `/add-film` | AddFilmPage | Formulario para añadir nueva película |
| `/about` | AboutUs | Información sobre el equipo |
| `/ubication` | UbicationPage | Mapa, dirección y formulario de contacto |
| `/legal` | AvisosLegales | Avisos legales |
| `/privacy` | PoliticasDePrivacidad | Política de privacidad |
| `/terms` | TerminosUso | Términos de uso |

---

## Componentes principales

### `HeroCarrousel`
Carrusel de gran formato en la portada que muestra las películas destacadas con efecto de transición automática.

### `Carrusel`
Carrusel de fichas de película reutilizable. Acepta un array de películas y muestra portada, título y puntuación.

### `FeaturedMovie`
Sección que resalta una película seleccionada con tráiler embebido, descripción completa y reparto.

### `MovieCrud`
Panel de administración completo. Permite listar, buscar, editar y eliminar películas mediante llamadas a la API REST.

### `FormMovies`
Formulario controlado para crear o actualizar una película. Valida los campos antes de enviar la petición.

### `Header`
Barra de navegación responsiva con enlaces a todas las secciones del videoclub.

### `Footer`
Pie de página con enlaces legales y redes sociales.

---

## Comunicación con el backend

El frontend utiliza **Axios** y llama a los siguientes endpoints REST expuestos por Spring Boot:

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/movies` | Obtener todas las películas |
| `GET` | `/movies/ASC` | Obtener películas ordenadas alfabéticamente |
| `GET` | `/movies/category/{category}` | Filtrar por categoría |
| `POST` | `/movies` | Crear nueva película |
| `PUT` | `/movies/{id}` | Actualizar película existente |
| `DELETE` | `/movies/{id}` | Eliminar película por ID |

El proxy de Vite (`vite.config.js`) redirige `/movies` → `http://localhost:8080` en desarrollo, por lo que las peticiones del frontend no necesitan incluir el host.

---

## Variables de entorno

El archivo `src/config/api.js` centraliza la URL base de la API. En desarrollo el proxy de Vite gestiona la redirección automáticamente. Si se despliega en producción, ajustar la variable `VITE_API_URL` en un archivo `.env`:

```env
VITE_API_URL=https://tu-backend.com
```

---

## Licencia

MIT License

Copyright (c) 2025 Heber Paris Caamaño

Se concede permiso, de forma gratuita, a cualquier persona que obtenga una copia de este software y de los archivos de documentación asociados (el "Software"), para tratar el Software sin restricciones, incluidos, sin limitación, los derechos de uso, copia, modificación, fusión, publicación, distribución, sublicencia y/o venta de copias del Software, y para permitir a las personas a quienes se les proporcione el Software que lo hagan, sujeto a las siguientes condiciones:

El aviso de copyright anterior y este aviso de permiso deberán incluirse en todas las copias o partes sustanciales del Software.

EL SOFTWARE SE PROPORCIONA "TAL CUAL", SIN GARANTÍA DE NINGÚN TIPO, EXPRESA O IMPLÍCITA, INCLUYENDO PERO NO LIMITADO A LAS GARANTÍAS DE COMERCIABILIDAD, IDONEIDAD PARA UN PROPÓSITO PARTICULAR Y NO INFRACCIÓN.

---

## Autor

**Heber Paris Caamaño**

Desarrollado como proyecto final del curso de Desarrollo Web Full Stack en colaboración con Inditex / ONCE.

> Repositorio: [github.com/webermuros1-oss/Proyecto-videoclub-acabado](https://github.com/webermuros1-oss/Proyecto-videoclub-acabado)
