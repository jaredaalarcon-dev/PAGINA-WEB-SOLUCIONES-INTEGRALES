<a id="inicio"></a>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/readme/banner-light.svg">
  <img alt="Soluciones Integrales JB — Plataforma web corporativa" src="docs/readme/banner-dark.svg" width="100%">
</picture>

<br>

<a href="https://solucionesintegralesjb.com/"><img alt="Sitio de la empresa" src="docs/readme/badges/sitio.svg" height="40"></a>
<a href="#ejecutar-en-local"><img alt="Instalar en local" src="docs/readme/badges/instalar.svg" height="40"></a>

<br>

<img alt="React 19" src="docs/readme/badges/react.svg" height="26">
<img alt="TypeScript" src="docs/readme/badges/typescript.svg" height="26">
<img alt="Vite 7" src="docs/readme/badges/vite.svg" height="26">
<img alt="Express 5" src="docs/readme/badges/express.svg" height="26">
<img alt="MySQL" src="docs/readme/badges/mysql.svg" height="26">
<img alt="Ollama, IA local" src="docs/readme/badges/ollama.svg" height="26">
<img alt="Vercel" src="docs/readme/badges/vercel.svg" height="26">

<br><br>

**Sitio web corporativo de [Soluciones Integrales JB S.A.C.](https://solucionesintegralesjb.com/)** — *Tu mejor opción tecnológica.*<br>
Presenta a la empresa, sus 17 líneas de servicio y su catálogo de productos,<br>
con un asistente virtual que responde a los visitantes usando un modelo de IA local.

<sub>[Funciones](#funciones) · [Asistente con IA](#asistente) · [Arquitectura](#arquitectura) · [Tecnologías](#tecnologias) · [Instalación](#ejecutar-en-local) · [API](#api) · [Seguridad](#seguridad) · [Equipo](#equipo)</sub>

</div>

<br>

<a id="funciones"></a>

## ✨ Funciones

<table>
<tr>
<td width="50%" valign="top">

**🏢 Institucional**
- Inicio con carrusel de soluciones destacadas
- Quiénes somos, nuestra historia y organigrama
- Nuestro equipo, convenios y comunidad activa
- Auditorías y política de privacidad

</td>
<td width="50%" valign="top">

**🛠️ Servicios (17 páginas)**
- Desarrollo de software y de sitios web
- Soporte técnico, redes e infraestructura
- Seguridad informática y tecnología en seguridad
- Consultoría TI, empresarial y educativa
- Facturación electrónica, hosting y dominios
- SEO, social media, gráfica y merchandising
- Instalaciones eléctricas y refrigeración industrial

</td>
</tr>
<tr>
<td valign="top">

**🛒 Comercial**
- Catálogo de productos con búsqueda, orden y filtros
- Calculadora de préstamos
- Formulario de contacto por categoría y preguntas frecuentes
- Accesos directos a WhatsApp y redes sociales

</td>
<td valign="top">

**🎨 Experiencia**
- Diseño responsive (celular, tablet y PC)
- Animaciones con Framer Motion y GSAP
- Elementos 3D con Three.js / React Three Fiber
- Carruseles, galerías y testimonios

</td>
</tr>
</table>

<a id="asistente"></a>

## 🤖 Asistente virtual con IA

El sitio incluye un asistente que orienta al visitante hacia el servicio que necesita. Funciona con **Ollama**, así que el modelo corre en un servidor propio y las conversaciones no salen a servicios de terceros.

```mermaid
flowchart LR
    U([Visitante]) --> W[Asistente web]
    W --> A["POST /api/chat"]
    A --> R{¿Pregunta conocida?}
    R -- Sí --> Q[Respuesta rápida]
    R -- No --> O[Ollama · llama3.2:1b]
    O -- Sin respuesta a tiempo --> L[Respuesta local de respaldo]
    O --> S[Respuesta generada]
```

- Solo envía al modelo los últimos mensajes de la conversación, para mantener las respuestas rápidas.
- Si Ollama no responde dentro de `OLLAMA_TIMEOUT_MS`, el asistente contesta con respuestas locales y no deja al visitante sin atención.

<a id="arquitectura"></a>

## 🏗️ Arquitectura

```mermaid
flowchart TB
    U([Usuario]) --> F["Frontend<br/>React 19 + TypeScript + Vite"]
    F -->|/api/chat| V["Función serverless<br/>api/chat.js (Vercel)"]
    F -->|/productos| B["Backend<br/>Node.js + Express 5"]
    V --> O[("Ollama<br/>modelo local")]
    B --> O
    B --> D[("MySQL<br/>tabla products")]
```

| Carpeta | Contenido |
|---|---|
| `src/pages/` | Una página por sección institucional y por servicio |
| `src/components/` | Navbar, footer, carruseles, galería, productos, testimonios, asistente |
| `api/chat.js` | Función serverless del asistente (Vercel) |
| `backend/index.js` | API Express: asistente y catálogo de productos con MySQL |
| `vercel.json` | Reescrituras para `/api/*` y para las rutas de la SPA |

<a id="tecnologias"></a>

## 🧰 Tecnologías

| Capa | Herramientas |
|---|---|
| **Frontend** | React 19, TypeScript, Vite 7, React Router, Tailwind CSS, Bootstrap |
| **Animación y 3D** | Framer Motion, GSAP, Three.js, React Three Fiber, Swiper |
| **Backend** | Node.js, Express 5, MySQL2, Axios, dotenv, CORS |
| **IA** | Ollama (modelo `llama3.2:1b` por defecto) |
| **Despliegue** | Vercel (sitio + función serverless) |

<a id="ejecutar-en-local"></a>

## 🚀 Ejecutar en local

**Requisitos:** Node.js 20 o superior · MySQL (para el catálogo) · [Ollama](https://ollama.com) (para el asistente)

```bash
git clone https://github.com/jaredaalarcon-dev/PAGINA-WEB-SOLUCIONES-INTEGRALES.git
cd PAGINA-WEB-SOLUCIONES-INTEGRALES
npm install
npm run dev
```

El sitio abre en `http://localhost:5173`.

**Backend (opcional):**

```bash
cd backend
cp .env.example .env      # completa tus datos; el .env nunca se sube
npm install
npm start                 # http://localhost:3006
```

**Modelo de IA:**

```bash
ollama pull llama3.2:1b
```

### Variables de entorno (`backend/.env`)

| Variable | Para qué sirve | Valor por defecto |
|---|---|---|
| `PORT` | Puerto del backend | `3006` |
| `DB_HOST` · `DB_USER` · `DB_PASSWORD` · `DB_NAME` | Conexión a MySQL | — |
| `OLLAMA_BASE_URL` | Dirección de Ollama | `http://127.0.0.1:11434` |
| `OLLAMA_MODEL` | Modelo a usar | `llama3.2:1b` |
| `OLLAMA_TIMEOUT_MS` | Tiempo máximo de espera del modelo | `6000` |

### Scripts

| Comando | Acción |
|---|---|
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Compilación de producción en `dist/` |
| `npm run preview` | Vista previa de la compilación |
| `npm run lint` | Revisión con ESLint |

<a id="api"></a>

## 📡 API

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/` | Estado del backend |
| `POST` | `/api/chat` | Conversación con el asistente |
| `GET` | `/productos` | Lista de productos desde MySQL |

<details>
<summary>Ejemplo de <code>POST /api/chat</code></summary>

```json
{
  "messages": [
    { "from": "user", "text": "Necesito una página web para mi negocio" }
  ]
}
```

</details>

<a id="seguridad"></a>

## 🔐 Seguridad

- Las credenciales viven solo en `backend/.env`, que está en `.gitignore`. El repositorio incluye `backend/.env.example` como plantilla.
- El asistente usa un modelo local: las conversaciones no se envían a proveedores externos de IA.
- Si encuentras un problema de seguridad, escríbeme por [LinkedIn](https://www.linkedin.com/in/jared-alonso-arroyo-alarcon-b95993399/) en lugar de abrir un issue público.

## 🗺️ Próximas mejoras

- [ ] Optimizar imágenes y tiempos de carga
- [ ] Pruebas automatizadas
- [ ] Mejoras de accesibilidad
- [ ] Panel para administrar el catálogo de productos

<a id="equipo"></a>

## 👥 Equipo

Proyecto desarrollado en equipo durante las prácticas en **Soluciones Integrales JB S.A.C.**<br>
El repositorio original es [CARLOSYR18/soluciones-integrales-](https://github.com/CARLOSYR18/soluciones-integrales-); esta copia la mantiene Jared.

| Integrante | GitHub |
|---|---|
| Carlos Daniel Yamacacho | [@CARLOSYR18](https://github.com/CARLOSYR18) |
| Nicolás Meza Pastor | — |
| Jared Alonso Arroyo Alarcón | [@jaredaalarcon-dev](https://github.com/jaredaalarcon-dev) |
| runner349 | [@runner349](https://github.com/runner349) |
| RashkLeak | [@RashkLeak](https://github.com/RashkLeak) |
| Andrés Salinas | — |

<div align="center">

<br>

**Jared Alonso Arroyo Alarcón** · Software Engineer · Full Stack · IA

<a href="https://github.com/jaredaalarcon-dev"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-jaredaalarcon--dev-181717?style=flat-square&logo=github"></a>
<a href="https://www.linkedin.com/in/jared-alonso-arroyo-alarcon-b95993399/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Jared%20Arroyo-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>

<sub>[Volver arriba ↑](#inicio)</sub>

</div>
