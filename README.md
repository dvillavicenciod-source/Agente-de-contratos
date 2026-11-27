# 📄 Agente de Contratos con Inteligencia Artificial (React + Google Gemini)

Herramienta profesional desarrollada en **React** y **Node.js/Express**, impulsada por la **API de Google Gemini (Nivel Gratuito de Google AI Studio)**, diseñada para analizar, organizar y clasificar contratos en 3 grupos especializados:

1. ⚽ **Jugadores**: Contratos deportivos de futbolistas y atletas, cesión de derechos federativos, cláusulas de rescisión (buyout), primas por goles/rendimiento, derechos de imagen y acuerdos FIFA.
2. 👔 **Administrativos**: Contratos laborales y de personal de oficina, recursos humanos, cargos directivos (C-Level/Gerencias), acuerdos de confidencialidad (NDA interno), pactos de no competencia y finanzas.
3. 📦 **Proveedores**: Contratos mercantiles B2B de prestación de servicios externos, acuerdos de nivel de servicio (SLA), mantenimiento edilicio/tecnológico, software/SaaS, suministros, transporte y logística.

---

## 🚀 Características Principales

- **Clasificación Automática con IA**: Clasifica contratos con porcentaje de confianza y justificación jurídica detallada.
- **Soporte Multiformato**: Carga de contratos en **PDF** (incluyendo PDFs escaneados procesados con visión multimodal), **Word (.docx)**, **Texto plano (.txt / .md)** e **Imágenes**.
- **Extracción Inteligente de Cláusulas**:
  - Partes contractuales (empleador/club vs contratado/proveedor).
  - Cronología (fecha de inicio, vencimiento, duración y detección de renovación automática tácita).
  - Condiciones económicas (honorarios, montos, moneda, forma de pago y cláusulas de penalización o rescisión).
  - Banderas rojas y matriz de riesgos (Nivel Bajo, Medio, Alto) con recomendaciones de mitigación.
- **Chat Interactivo con el Contrato**: Permite hacer preguntas directas a Gemini sobre cualquier cláusula o caso hipotético de un contrato analizado.
- **Dashboard y Filtros**: Pestañas por categoría (`Todos`, `Jugadores`, `Administrativos`, `Proveedores`), buscador instantáneo y métricas estadísticas.
- **Exportación**: Descarga de reportes en formato **Excel / CSV** y **JSON**.
- **Contratos de Ejemplo Precargados**: Botón **"Cargar Ejemplos"** con 3 contratos listos para demostración inmediata.

---

## 🔑 Configuración de la API Key de Google Gemini (Nivel Gratuito)

La aplicación utiliza la API de Google Gemini en su nivel gratuito (sin requerir tarjeta de crédito):
Documentación oficial: [Google AI Studio Get Started](https://aistudio.google.com/docs/get-started)

1. Ingresa a [Google AI Studio](https://aistudio.google.com/).
2. Haz clic en **"Get API key"** y crea una clave para tu proyecto.
3. Tienes dos formas de usarla:
   - **En el archivo `.env` o en Railway**: Asigna la variable `GEMINI_API_KEY=tu_clave_aqui`.
   - **Directamente en la interfaz de usuario**: Haz clic en el botón **"Configurar API Key"** en la barra superior de la aplicación y pégala allí (se guarda en tu navegador de forma segura).

---

## 💻 Ejecución Local

### Prerrequisitos
- Node.js v18 o superior instalado.

### Pasos
1. Abre una terminal en la carpeta del proyecto:
   ```bash
   cd "c:\Users\Usuario\Documents\Agente de contratos"
   ```
2. Instala las dependencias (si aún no lo has hecho):
   ```bash
   npm install
   ```
3. Crea un archivo `.env` basado en `.env.example`:
   ```bash
   copy .env.example .env
   ```
   (Coloca tu `GEMINI_API_KEY` en el archivo `.env`).

4. Ejecuta la aplicación:
   - **Modo Producción** (Frontend compilado + Servidor Express unificado):
     ```bash
     npm run build
     npm start
     ```
     Abre tu navegador en `http://localhost:3001`.

   - **Modo Desarrollo** (Hot-reload con Vite + Backend):
     ```bash
     npm run dev
     ```
     Abre tu navegador en `http://localhost:5173`.

---

## 🚂 Despliegue en RAILWAY paso a paso

La aplicación está 100% preparada para Railway con:
- `railway.json`: Define el build de Nixpacks y el comando de arranque.
- `Procfile`: Compatible con despliegue Heroku/Railway.
- `Dockerfile`: Multi-stage build optimizado para producción.
- Servidor Express que atiende la API `/api/*` y sirve los archivos compilados de React desde `dist/`.

### Opción A: Despliegue desde GitHub (Recomendado)
1. Inicializa un repositorio Git y sube el código a tu cuenta de GitHub:
   ```bash
   git init
   git add .
   git commit -m "feat: Agente de contratos en React con Google Gemini"
   git remote add origin https://github.com/TU_USUARIO/agente-contratos.git
   git branch -M main
   git push -u origin main
   ```
2. Ve a [Railway.app](https://railway.app/) e inicia sesión.
3. Haz clic en **"New Project"** → **"Deploy from GitHub repo"**.
4. Selecciona tu repositorio recién creado.
5. Ve a la pestaña **"Variables"** de tu servicio en Railway y añade:
   - `GEMINI_API_KEY`: Tu clave de Google Gemini obtenida en AI Studio.
   - `GEMINI_MODEL`: `gemini-2.5-flash` (opcional, por defecto ya usa este).
6. Ve a la pestaña **"Settings"** → **"Networking"** y haz clic en **"Generate Domain"** para obtener tu enlace web público con certificado SSL (HTTPS).
7. ¡Listo! Tu aplicación estará en línea y disponible para cualquier usuario.

### Opción B: Despliegue mediante Railway CLI
Si prefieres desplegar directamente desde tu terminal local:
```bash
npm i -g @railway/cli
railway login
railway init
railway variables set GEMINI_API_KEY=tu_clave_aqui
railway up
```

---

## 📁 Estructura del Proyecto

```
Agente de contratos/
├── server/
│   ├── index.js              # Servidor Express, API REST y servidor estático de React
│   ├── gemini.js             # Integración con Google Gemini (SDK @google/generative-ai)
│   ├── parsers.js            # Extractor multiformato (PDF, Word DOCX, TXT e imágenes)
│   └── sampleContracts.js    # Contratos de muestra (Jugador, Administrativo, Proveedor)
├── src/
│   ├── App.jsx               # Componente principal, filtros, gestión de estado y persistencia
│   ├── main.jsx              # Punto de entrada de React 18
│   ├── index.css             # Estilos globales y Tailwind CSS
│   ├── components/
│   │   ├── Navbar.jsx        # Barra de navegación, estado de API Key y accesos directos
│   │   ├── ContractUpload.jsx# Zona de carga (drag & drop o pegar texto)
│   │   ├── CategoryFilter.jsx# Pestañas de categorías, buscador y ordenamiento
│   │   ├── ContractCard.jsx  # Tarjeta de contrato con badges, riesgos y acciones
│   │   ├── ContractDetailModal.jsx # Visualizador profundo de cláusulas, finanzas y partes
│   │   ├── ContractChatModal.jsx   # Chat interactivo con la IA sobre el contrato
│   │   ├── AnalyticsSummary.jsx    # Métricas y distribución visual por categorías
│   │   ├── SettingsModal.jsx       # Configuración de clave Gemini y modelos
│   │   └── RailwayDeployModal.jsx  # Guía interactiva de despliegue en Railway
│   └── utils/
│       ├── formatters.js     # Configuración de etiquetas, colores y formato de fechas
│       └── export.js         # Exportadores a formato CSV (Excel) y JSON
├── dist/                     # Build de producción optimizado generado con Vite
├── Dockerfile                # Imagen Docker multi-stage para Railway
├── railway.json              # Configuración de construcción e inicio en Railway
├── Procfile                  # Comando de proceso web
├── package.json              # Dependencias y scripts de ejecución
└── .env.example              # Plantilla de variables de entorno
```
