# Manual de configuración — `node-tsx-test`

Proyecto mínimo de **Node.js + TypeScript + Express 5** con recarga en caliente mediante **tsx** y empaquetado de producción con **pkgroll**.

Este documento reconstruye la configuración a partir del proyecto actual y de los comandos ejecutados en la terminal. Sirve como guía reproducible y como referencia de cada decisión técnica.

---

## 1. Resumen del stack

| Componente | Versión instalada | Rol |
|---|---|---|
| Node.js | `v24.15.0` | Runtime |
| npm | `11.12.1` | Gestor de paquetes |
| TypeScript | `7.0.2` | Tipado y verificación estática |
| tsx | `4.23.15` | Ejecución de TS en desarrollo + watch |
| pkgroll | `2.29.1` | Build de producción (bundle ESM) |
| Express | `5.3.0` | Servidor HTTP |
| @types/node | `26.6.12` | Tipos de Node |
| @types/express | `5.0.6` | Tipos de Express |
| dotenv | — | Carga variables desde `.env` |
| tsconfig-paths | — | Resuelve alias de `paths` del `tsconfig` |
| prettier | — | Formato consistente del código |

> Las versiones marcadas con `—` dependen del momento de instalación; se añaden con los comandos de la sección 3.

**Filosofía de la configuración:**

- `tsx` ejecuta TypeScript directamente, sin compilar a disco en desarrollo.
- `tsc` **no** se usa para emitir JavaScript; solo para chequeo de tipos/editor.
- `pkgroll` genera el bundle final de producción usando el campo `exports` de `package.json`.
- Todo el proyecto es **ESM** (`"type": "module"`).

---

## 2. Estructura del proyecto

```
node-tsx-test/
├── src/
│   ├── index.ts              # Punto de entrada del servidor
│   └── routes/
│       └── home.route.ts     # Router de Express
├── dist/
│   └── index.mjs             # Salida del build (generada por pkgroll)
├── package.json
├── package-lock.json
├── tsconfig.json
├── .prettierrc               # Configuración de Prettier
├── .env                      # Variables de entorno (no versionado)
└── MANUAL.md
```

> `node_modules/` y `dist/` no se versionan en un repositorio real; conviene añadirlos a `.gitignore`.

---

## 3. Proceso de configuración paso a paso

Estos son los comandos relevantes que se ejecutaron en la terminal para llegar a esta configuración (limpiados de intentos fallidos y errores de tipeo):

```powershell
# 1. Crear el proyecto
mkdir node-tsx-test
cd node-tsx-test

# 2. Inicializar package.json
npm init -y

# 3. Instalar dependencias de desarrollo
npm install -D tsx typescript @types/node

# 4. Instalar Express y sus tipos
npm install express
npm install -D @types/express

# 5. Generar/ajustar tsconfig.json
npx tsc --init

# 6. Instalar el empaquetador de producción
npm install -D pkgroll

# 7. Instalar dotenv (variables de entorno)
npm install dotenv

# 8. Instalar tsconfig-paths (alias de imports)
npm install -D tsconfig-paths

# 9. Instalar Prettier (formato de código)
npm install -D prettier

# 10. Ejecutar en desarrollo
npm run dev

# 11. Compilar para producción
npm run build
```

### Notas sobre el historial real

Durante el proceso también se ejecutaron comandos que **no forman parte de la configuración final**, pero explican el aprendizaje:

| Comando | Resultado |
|---|---|
| `npm iniy -y` | Error de tipeo; se corrigió con `npm init -y`. |
| `node src/index.ts` / `node index.ts` | No ejecuta TypeScript con los imports tal cual; por eso se adoptó `tsx`. |
| `npx tsx src/index.ts` | Verificación de que `tsx` ejecuta el entrypoint correctamente. |
| `npx tsc --init` (repetido) | Se generó y luego se simplificó el `tsconfig.json` actual. |
| `npx tsx -v`, `npx tsc -v` | Verificación de versiones instaladas. |

---

## 4. `package.json` explicado

```json
{
  "name": "tsx-test",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "dev": "tsx watch src/index.ts",
    "start": "node dist/index.mjs",
    "build": "pkgroll"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "type": "module",
  "exports": "./dist/index.mjs",
  "devDependencies": {
    "@types/express": "^5.0.6",
    "@types/node": "^26.6.12",
    "pkgroll": "^2.29.1",
    "tsx": "^4.23.15",
    "typescript": "^7.0.2"
  },
  "dependencies": {
    "express": "^5.3.0"
  }
}
```

> Al instalar los extras de la sección 3, `dotenv` se añade a `dependencies` (se usa en runtime) y `tsconfig-paths` + `prettier` a `devDependencies` (solo desarrollo).

### Campos clave

- **`"type": "module"`**: todo el proyecto se interpreta como ESM (`import`/`export`). Es obligatorio para que el bundle `.mjs` y los imports modernos funcionen de forma coherente.
- **`"exports": "./dist/index.mjs"`**: punto de entrada publicado del paquete. **pkgroll lo usa como fuente de verdad** para decidir el nombre y formato de salida (`dist/index.mjs`).
- **`"main": "index.js"`**: campo heredado de `npm init -y`; queda irrelevante porque `exports` tiene prioridad en Node moderno. Se puede eliminar o apuntar a `./dist/index.mjs`.
- **`dependencies` vs `devDependencies`**:
  - `express` va en `dependencies` porque se necesita en producción.
  - `tsx`, `typescript`, `pkgroll` y los `@types/*` van en `devDependencies` porque solo se usan en desarrollo/build.

### Scripts

| Script | Comando | Uso |
|---|---|---|
| `npm run dev` | `tsx watch src/index.ts` | Desarrollo con recarga automática al guardar. |
| `npm run build` | `pkgroll` | Genera `dist/index.mjs` optimizado. |
| `npm start` | `node dist/index.mjs` | Ejecuta el build de producción. |
| `npm test` | placeholder | Sin tests configurados todavía. |

---

## 5. `tsconfig.json` explicado

```json
{
  // Visit https://aka.ms/tsconfig to read more about this file
  "compilerOptions": {
    // File Layout
    // "rootDir": "./src",
    // "outDir": "./dist",

    // Environment Settings
    "strict": true,
    "moduleDetection": "force",
    "module": "esnext",
    "target": "esnext",
    "allowJs": true,
    "esModuleInterop": true,
    "isolatedModules": true,
    "baseUrl": "./",

    // Other Outputs
    "sourceMap": true,
    "declaration": true,
    "declarationMap": true,

    // Stricter Typechecking Options
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,

    // Recommended Options
    "skipLibCheck": true,
    "paths": {
      "@/*": ["src/*"]
    }
  },
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### Opciones más relevantes

| Opción | Valor | Por qué |
|---|---|---|
| `strict` | `true` | Activa todo el conjunto de comprobaciones estrictas de TypeScript. |
| `moduleDetection` | `"force"` | Trata todos los archivos como módulos, evitando contaminación de scope global. |
| `module` | `"esnext"` | Emite/interpreta módulos ESM modernos. |
| `target` | `"esnext"` | Usa las características más recientes del runtime (Node 24). |
| `allowJs` | `true` | Permite convivir con archivos `.js` si hiciera falta. |
| `esModuleInterop` | `true` | Importaciones por defecto compatibles con paquetes CommonJS (p. ej. `import express from "express"`). |
| `isolatedModules` | `true` | Cada archivo debe poder transpilarse por separado; compatible con tsx/esbuild. |
| `sourceMap` | `true` | Mapas de código para depuración. |
| `declaration` / `declarationMap` | `true` | Genera `.d.ts` y mapas de declaraciones si se publica como librería. |
| `noUncheckedIndexedAccess` | `true` | Un acceso por índice devuelve `T \| undefined`, más seguro. |
| `exactOptionalPropertyTypes` | `true` | Distingue entre propiedad ausente y propiedad con valor `undefined`. |
| `skipLibCheck` | `true` | No revisa los `.d.ts` de dependencias; acelera el chequeo. |

### `rootDir` / `outDir` comentados

Están intencionadamente comentados porque **`tsc` no emite archivos en este proyecto**. La compilación la realiza **pkgroll**, que toma el entrypoint desde `exports` en `package.json` y escribe en `dist/`. Así se evita duplicar configuración de salida.

### `include` / `exclude`

- Incluye solo `src/**/*`.
- Excluye `node_modules` y `dist` para no tipar código generado ni dependencias.

---

## 6. Extras: entorno, alias y formato

Estos tres extras complementan la base del proyecto: `dotenv` para configuración por entorno, `tsconfig-paths` para imports con alias y `prettier` para un formato uniforme.

### `dotenv` — variables de entorno

```powershell
npm install dotenv
```

Carga las variables definidas en un archivo `.env` dentro de `process.env`. Se importa **al inicio** del entrypoint para que estén disponibles antes que cualquier otro módulo:

```ts
// src/index.ts
import "dotenv/config";
import express from "express";
// ...
```

Ejemplo de `.env`:

```dotenv
PORT=3000
NODE_ENV=development
```

- `.env` ya está incluido en `.gitignore` (junto con `.env.*`), por lo que **no se versiona**.
- Conviene mantener un `.env.example` versionado con las claves (sin valores sensibles) como documentación.
- `dotenv` va en `dependencies` porque el proceso lo necesita en runtime.

### `tsconfig-paths` — alias de imports

```powershell
npm install -D tsconfig-paths
```

Permite resolver las rutas declaradas en `paths` del `tsconfig.json`, evitando imports relativos largos (`../../routes/...`). Primero se declaran en `tsconfig.json`:

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  }
}
```

Después se habilita el resolvedor al ejecutar:

```powershell
npx tsx -r tsconfig-paths/register src/index.ts
```

O directamente en el script de desarrollo:

```json
{
  "scripts": {
    "dev": "tsx watch -r tsconfig-paths/register src/index.ts"
  }
}
```

Con eso, un import como `import homeRoute from "@/routes/home.route";` funciona igual que `./routes/home.route`.

> `tsx` moderno ya resuelve `paths` en muchos casos; `tsconfig-paths` resulta útil para ejecuciones con Node/`ts-node` y para dejar la resolución explícita.

### `prettier` — formato de código

```powershell
npm install -D prettier
```

Configuración del proyecto en `.prettierrc`:

```json
{
  "semi": true,
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false,
  "bracketSpacing": true,
  "bracketSameLine": false,
  "arrowParens": "always",
  "endOfLine": "lf"
}
```

| Opción | Valor | Efecto |
|---|---|---|
| `semi` | `true` | Añade punto y coma al final de las sentencias. |
| `singleQuote` | `true` | Usa comillas simples en JS/TS. |
| `printWidth` | `80` | Ancho de línea objetivo antes de partir el código. |
| `tabWidth` | `2` | Un nivel de indentación equivale a 2 espacios. |
| `useTabs` | `false` | Indenta con espacios, no con tabulaciones. |
| `bracketSpacing` | `true` | Espacios dentro de llaves: `{ foo }`. |
| `bracketSameLine` | `false` | El `>` de cierre en HTML/JSX queda en su propia línea. |
| `arrowParens` | `"always"` | Paréntesis siempre en funciones flecha: `(x) => x`. |
| `endOfLine` | `"lf"` | Saltos de línea `LF`, consistentes entre sistemas. |

Scripts opcionales para formatear y verificar:

```json
{
  "scripts": {
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

Y un `.prettierignore` para no formatear artefactos:

```gitignore
node_modules/
dist/
package-lock.json
```

---

## 7. Código fuente

### `src/index.ts`

```ts
import express from "express";
import homeRoute from "./routes/home.route";

const app = express();

app.use("/", homeRoute);

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`);
});
```

- Crea la app de Express.
- Monta el router en la raíz.
- Usa `process.env.PORT` con fallback a `3000`.

### `src/routes/home.route.ts`

```ts
import { Router } from "express";

const router = Router();

router.get("/", (_, res) => {
  res.send("Hello World");
});

export default router;
```

- Router independiente y exportado por defecto.
- `GET /` responde `Hello World`.

### Salida del build: `dist/index.mjs`

pkgroll combina ambos archivos en un único bundle ESM:

```js
import express, { Router } from 'express';

const router = Router();
router.get("/", (_, res) => {
  res.send("Hello World");
});

const app = express();
app.use("/", router);
const PORT = process.env.PORT || 3e3;
app.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`);
});
```

Observaciones:

- `3000` se minifica como `3e3`.
- `express` queda como dependencia externa (se resuelve desde `node_modules` al ejecutar).
- El archivo se genera como `.mjs`, coherente con ESM.

---

## 8. Flujo de trabajo

### Desarrollo

```powershell
npm run dev
```

- `tsx watch` ejecuta `src/index.ts`.
- Al guardar cualquier archivo importado, reinicia el proceso automáticamente.
- No genera archivos en `dist/`.
- Servidor disponible en `http://localhost:3000`.

### Build de producción

```powershell
npm run build
```

- Ejecuta `pkgroll`.
- Genera `dist/index.mjs`.
- No incluye `express` dentro del bundle porque es dependencia de runtime.

### Producción

```powershell
npm start
```

- Ejecuta `node dist/index.mjs`.
- Requiere haber ejecutado `npm run build` antes.
- Se puede cambiar el puerto:

```powershell
$env:PORT=4000; npm start
```

### Verificación de tipos

Aunque no se use para emitir, se puede comprobar el tipado con:

```powershell
npx tsc --noEmit
```

---

## 9. Decisiones técnicas

### ¿Por qué `tsx` y no `ts-node`?

- `tsx` está basado en esbuild: arranque mucho más rápido.
- Soporta ESM de forma nativa y sin configuración extra.
- Incluye `watch` integrado (`tsx watch`), evitando herramientas adicionales como `ts-node-dev` o `nodemon`.
- En el historial se ve la migración desde `ts-node-dev`/`ts-node` hacia `tsx`.

### ¿Por qué `pkgroll` y no `tsc` para el build?

- `pkgroll` genera bundles ESM listos para producción con configuración casi nula.
- Usa `exports` de `package.json` como configuración, sin necesidad de un archivo aparte.
- `tsc` queda para chequeo de tipos, no para empaquetado.

### ¿Por qué ESM (`"type": "module"`)?

- Es el estándar actual de Node.
- Coherente con `module: "esnext"` y la salida `.mjs`.
- `tsx`, `pkgroll` y Express 5 funcionan sin fricción en ESM.

---

## 10. Solución de problemas

| Problema | Causa probable | Solución |
|---|---|---|
| `node src/index.ts` falla o no reconoce TS | Node no ejecuta todos los archivos TS/imports con esta configuración | Usar `npx tsx src/index.ts` o `npm run dev`. |
| `npm start` falla con `Cannot find module dist/index.mjs` | No se ha compilado | Ejecutar `npm run build` primero. |
| El servidor no recarga | No se está usando `tsx watch` | Usar `npm run dev`, no `node` directamente. |
| `EADDRINUSE` en el puerto 3000 | Otro proceso usa el puerto | Cambiar `PORT` o cerrar el proceso anterior. |
| Errores de tipos en imports de Express | Faltan tipos | `npm install -D @types/express`. |
| `Cannot find module '@/...'` | Alias de `tsconfig-paths` no resuelto | Declarar `paths` y usar `-r tsconfig-paths/register`. |
| Las variables de `.env` no llegan a `process.env` | Falta la carga de `dotenv` | Añadir `import "dotenv/config";` al inicio del entrypoint. |
| `tsc` intenta emitir a `dist` y choca con pkgroll | `outDir`/`rootDir` activos | Mantenerlos comentados o usar `--noEmit`. |

---

## 11. Referencia rápida de comandos

```powershell
# Instalación desde cero
npm install

# Desarrollo con recarga
npm run dev

# Chequeo de tipos sin emitir
npx tsc --noEmit

# Formatear el código
npx prettier --write .

# Verificar formato sin escribir
npx prettier --check .

# Build de producción
npm run build

# Ejecutar producción
npm start

# Ver versiones
node -v
npm -v
npx tsx -v
npx tsc -v
npx pkgroll --version
```

---

## 12. Reproducción desde cero

```powershell
mkdir node-tsx-test
cd node-tsx-test

npm init -y

npm install -D tsx typescript @types/node pkgroll
npm install express
npm install -D @types/express

npm install dotenv
npm install -D tsconfig-paths prettier

npx tsc --init
```

Después:

1. Reemplazar `tsconfig.json` por el contenido de la sección 5.
2. Crear `src/index.ts` y `src/routes/home.route.ts` con el código de la sección 7.
3. Añadir `"type": "module"`, `"exports": "./dist/index.mjs"` y los scripts `dev`, `build`, `start` al `package.json`.
4. Crear `.prettierrc` con la configuración de la sección 6.
5. Ejecutar `npm run dev` y verificar `http://localhost:3000`.

---

## 13. Conclusión

Esta configuración es "perfecta" para un proyecto pequeño/mediano porque:

- **Desarrollo instantáneo**: `tsx watch` sin pasos de compilación.
- **Tipado estricto**: `strict` + opciones adicionales de seguridad.
- **Producción limpia**: un único bundle ESM generado por `pkgroll`.
- **Cero configuración redundante**: `package.json` actúa como configuración de build mediante `exports`.
- **Stack moderno**: Node 24, TypeScript 7, Express 5 y ESM en todo el proyecto.
