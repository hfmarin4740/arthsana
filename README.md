from zipfile import ZipFile

# Archivos del proyecto React + Vite + Vercel-ready para Arthsana
project_files = {
    "arthsana/index.html": """<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Arthsana</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
""",
    "arthsana/package.json": """{
  "name": "arthsana",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.23.0"
  },
  "devDependencies": {
    "vite": "^5.2.0",
    "@vitejs/plugin-react": "^4.2.0"
  }
}
""",
    "arthsana/vite.config.js": """import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 5173
  }
})
""",
    "arthsana/src/main.jsx": """import React from 'react'
import ReactDOM from 'react-dom/client'
import SitioCompletoArthsana from './SitioCompletoArthsana.jsx'

import './index.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <SitioCompletoArthsana />
  </React.StrictMode>
)
""",
    "arthsana/src/index.css": """body {
  font-family: sans-serif;
  background-color: #f9fafb;
  margin: 0;
  padding: 0;
}
""",
    "arthsana/src/SitioCompletoArthsana.jsx": """import React from "react";
import { BrowserRouter as Router, Routes, Route } from "react-router-dom";

export default function SitioCompletoArthsana() {
  return (
    <Router>
      <Routes>
        <Route
          path=\"/\"
          element={
            <div className='p-6 text-center text-green-800'>
              <h1 className='text-3xl font-bold mb-4'>Bienvenido a Arthsana 🌿</h1>
              <p className='text-lg'>Un espacio para sanar el cuerpo, el alma y el espíritu a través de los baños de inmersión y los aceites esenciales.</p>
            </div>
          }
        />
      </Routes>
    </Router>
  );
}
""",
    "arthsana/.gitignore": """node_modules
dist
.vite
.env
""",
    "arthsana/README.md": """# Arthsana 🌿

Sitio web de difusión sobre antroposofía y terapias con baños de inmersión y aceites esenciales. Construido con React + Vite.

## 🚀 Cómo ejecutar localmente
1. Instala dependencias:
   ```bash
   npm install
