# Small Vue Project 🚀

A mini Vue 3 project with TypeScript, Vite, and Vue Router.

## Features ✨

- ⚡️ Vite - Lightning fast build tool
- 🎨 Vue 3 with Composition API
- 📘 TypeScript support
- 🛣️ Vue Router with 2 pages (Home & About)

## Setup 🛠️

```bash
# Install dependencies
npm install

# Run development server (Vite + ngrok) 🚀
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Project Structure 📁

```
src/
├── App.vue           # Main app component with navigation
├── main.ts           # App entry point
├── router/
│   └── index.ts      # Router configuration
└── views/
    ├── Home.vue      # Home page
    └── About.vue     # About page
```

## Pages 📄

- **Home** (`/`) - Welcome page with a counter example
- **About** (`/about`) - Information about the project features

## Ngrok 🌐

Ngrok está instalado como dependencia para exponer tu servidor local a internet. Útil para:

- Testing en dispositivos móviles
- Compartir tu desarrollo con otros
- Webhooks durante desarrollo

### Configuración inicial:

1. **Obtén tu authtoken** desde [ngrok dashboard](https://dashboard.ngrok.com/get-started/your-authtoken)

2. **Configura ngrok.yml** - Abre el archivo `ngrok.yml` y:
   - Reemplaza `YOUR_AUTHTOKEN_HERE` con tu authtoken
   - (Opcional) Si tienes un dominio personalizado, descomenta y configura la línea `domain`

```yaml
authtoken: tu_authtoken_real_aqui
tunnels:
  vite-app:
    proto: http
    addr: 5173
    # domain: tu-dominio.ngrok.app  # Solo con plan de pago
```

### Uso:

Simplemente ejecuta:

```bash
npm run dev
```

Este comando levanta automáticamente:

- ✅ Servidor Vite en `localhost:5173`
- ✅ Túnel ngrok con tu dominio personalizado `untraduced-pyruvic-freeda.ngrok-free.dev`

¡Todo en uno, sin complicaciones! 🚀

**Nota:** El archivo `ngrok.yml` está en `.gitignore` para proteger tu authtoken 🔒
