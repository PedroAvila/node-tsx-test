# node-tsx-test

Proyecto mínimo de **Node.js + TypeScript + Express 5** con recarga en caliente usando **tsx** y build de producción con **pkgroll**.

## Stack

- **Node.js** 24 · **TypeScript** 7 · **Express** 5
- **tsx** para ejecutar TypeScript en desarrollo con `watch`
- **pkgroll** para generar el bundle ESM de producción
- **ESM** en todo el proyecto (`"type": "module"`)

## Requisitos

- Node.js 18 o superior (probado con `v24.15.0`)
- npm 11 o superior

## Instalación

```powershell
npm install
```

## Scripts

| Comando | Descripción |
|---|---|
| `npm run dev` | Inicia el servidor en desarrollo con recarga automática (`tsx watch`). |
| `npm run build` | Compila el proyecto a `dist/index.mjs` con `pkgroll`. |
| `npm start` | Ejecuta el build de producción (`node dist/index.mjs`). |
| `npm test` | Placeholder; aún no hay tests configurados. |

## Uso

Desarrollo:

```powershell
npm run dev
```

Servidor disponible en `http://localhost:3000`. El puerto se puede cambiar con la variable de entorno `PORT`:

```powershell
$env:PORT=4000; npm run dev
```

Producción:

```powershell
npm run build
npm start
```

## Endpoints

| Método | Ruta | Respuesta |
|---|---|---|
| `GET` | `/` | `Hello World` |

## Estructura

```
node-tsx-test/
├── src/
│   ├── index.ts              # Punto de entrada del servidor
│   └── routes/
│       └── home.route.ts     # Router de Express
├── dist/                     # Salida del build (no versionada)
├── package.json
├── tsconfig.json
├── .gitignore
├── MANUAL.md                 # Manual detallado de la configuración
└── README.md
```

## Documentación

La explicación completa de la configuración —versiones, cada opción de `tsconfig.json`, decisiones técnicas, solución de problemas y guía de reproducción desde cero— está en [MANUAL.md](./MANUAL.md).

## Licencia

ISC
