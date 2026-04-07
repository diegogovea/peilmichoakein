# Apuntes — POS paletería (Expo, entorno y Git)

Notas consolidadas del desarrollo del proyecto **paleteria-pos**: decisiones, problemas resueltos, comandos y flujo de Git.

---

## 1. Contexto del negocio y de la app

- Negocio pequeño/familiar (paletería).
- Uso principal: **un celular Android**.
- Debe funcionar **offline** (sin internet).
- Venta con **botones preconfigurados** (nombre + precio fijo).
- **Carrito** y **total** al seleccionar productos.
- **Ticket** (futuro: impresora térmica por **Bluetooth**).
- **Corte de caja** al cerrar el día:
  - Total vendido
  - Número de ventas
  - Cantidad vendida por producto
- **Sin backend** por ahora: todo local + persistencia (AsyncStorage o similar).

### Tecnologías acordadas

| Tema | Elección |
|------|----------|
| Framework | React Native vía **Expo** |
| Lenguaje **TypeScript** | Plantilla `blank-typescript` |
| Estado | **Zustand** o Context API (simple) |
| Persistencia | **AsyncStorage** |

---

## 2. ¿Por qué Expo y no React Native CLI?

| Factor | Expo | React Native CLI |
|--------|------|------------------|
| Arranque | Rápido, pocos pasos | Más setup (Xcode, Android Studio) |
| Aprendizaje | Más amigable | Curva más alta |
| Bluetooth / nativo avanzado | Más adelante: **`npx expo prebuild`** o *development build* | Nativo desde el inicio |

**Conclusión:** Empezar con Expo. Cuando haga falta la impresora Bluetooth, se avanza con prebuild sin reescribir toda la app.

---

## 3. Crear el proyecto (comandos iniciales)

```bash
npx create-expo-app@latest paleteria-pos --template blank-typescript
cd paleteria-pos
```

### Comandos útiles del proyecto generado

- `npm run android` — dispositivo/emulador Android  
- `npm run ios` — simulador iOS (en Mac)  
- `npm run web` — versión web (requiere dependencias extra; ver sección 6)

---

## 4. Node.js: error `Unexpected token '.'`

**Síntoma:** Al ejecutar `npx create-expo-app@latest ...` aparece `Unexpected token '.'`.

**Causa:** Versión de **Node muy antigua** (por ejemplo **v12**). `create-expo-app` usa sintaxis moderna (p. ej. optional chaining `?.`) que Node viejo no interpreta.

**Solución:** Usar **nvm** e instalar **Node 20 LTS** (Expo suele pedir Node 18+; 20 LTS es una buena base).

```bash
# Si nvm ya está instalado
nvm install 20
nvm use 20
node --version   # Debe mostrar v20.x.x

# Luego crear el proyecto de nuevo (o seguir en la carpeta ya creada)
```

Si nvm no carga en una terminal nueva, puede hacer falta en `~/.zshrc`:

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

---

## 5. Puertos: Metro, Docker y puertos “raros”

- Metro/Expo suele intentar **8081**. **Docker** en Mac a veces **ocupa 8081** → Expo pregunta si usar otro puerto.
- Para fijar un puerto explícito (recomendado):

```bash
npx expo start --port 55187
```

Para **web** en el mismo criterio:

```bash
npx expo start --web --port 55187
```

**Puertos poco habituales** (menos choque con 3000, 5173, 8080, 8081, etc.): rango **49152–65535**; ejemplos: **55187**, **58941**, **62209**.

**Nota:** `EXPO_DEV_SERVER_PORT` existe, pero **`--port` en la línea de comandos** suele ser más claro y predecible.

---

## 6. Expo en el celular vs en el navegador

### Celular — Expo Go

- La URL **`exp://IP:puerto`** **no** se “abre” en Chrome/Safari como una página normal.
- Instalar **Expo Go** en el Android/iPhone.
- Arrancar el servidor y **escanear el QR**, o en Expo Go usar **“Enter URL manually”** y pegar el `exp://...`.

**Si no conecta por Wi‑Fi:**

- Misma red Wi‑Fi para PC y celular (evitar datos móviles solo en el teléfono si la PC está en otra red).
- Revisar firewall en la Mac para el puerto elegido.
- Comprobar IP: `ipconfig getifaddr en0` (Wi‑Fi en Mac).
- Probar túnel: `npx expo start --tunnel` (más lento, a veces más fiable).

### Navegador — Web

Primera vez en plantilla mínima, instalar:

```bash
npx expo install react-dom react-native-web
```

Luego:

```bash
npx expo start --web --port 55187
```

Abrir **`http://localhost:<puerto>`** que indique la terminal.

**Importante:** La versión web no reemplaza al dispositivo real para Bluetooth ni para todo el comportamiento nativo; para el POS “de producción” conviene probar en **Android** con Expo Go o un *development build*.

---

## 7. Estructura de carpetas recomendada (`src/`)

Idea: código bajo **`src/`**, responsabilidades separadas, fácil de crecer.

```text
paleteria-pos/
├── src/
│   ├── types/           # Producto, Venta, ItemCarrito, etc.
│   ├── data/            # Catálogo inicial (hardcodeado)
│   ├── store/           # Zustand: carrito, ventas del día
│   ├── storage/         # AsyncStorage: leer/escribir ventas
│   ├── screens/         # Ventas, Corte de caja
│   ├── components/      # Botón producto, resumen carrito, ticket (futuro BT)
│   ├── hooks/
│   ├── utils/           # p. ej. formatCurrency
│   └── navigation/      # Tabs o stack
├── assets/
├── App.tsx
├── app.json
└── package.json
```

Crear carpetas de una vez:

```bash
mkdir -p src/types src/data src/store src/storage src/screens \
  src/components src/hooks src/utils src/navigation
```

### Integración futura (sin complicar ahora)

- **Bluetooth:** capa aparte (servicio de impresión); prebuild cuando haga falta el módulo nativo.
- **Base de datos local:** más adelante SQLite/WatermelonDB/etc.; por ahora el “borde” puede ser `storage/` para no acoplar pantallas al detalle de persistencia.

---

## 8. Git — flujo para subir el proyecto

Trabajar desde la carpeta que quieras versionar (`paleteria-pos` o el repo padre `peilmichoakein`).

### Si aún no hay repositorio

```bash
cd /ruta/al/proyecto-o-monorepo
git init
git branch -M main
```

### Antes de commitear

- No subir **`node_modules`** — debe estar en **`.gitignore`** (plantilla Expo ya lo suele incluir).

```bash
git status
```

### Primer commit y siguientes

```bash
git add .
git commit -m "feat: proyecto inicial Expo POS paletería"
```

### Conectar con GitHub (u otro remoto)

1. Crear repo **vacío** en la web (sin README si ya hay commits locales, para evitar conflicto en el primer push).
2. En local:

```bash
git remote add origin https://github.com/TU_USUARIO/NOMBRE_REPO.git
git remote -v
git push -u origin main
```

### Día a día

```bash
git status
git add .
git commit -m "mensaje que describe el cambio"
git push
```

### Si el repo Git está en la carpeta padre

```bash
cd /Users/dgovea/Documents/peilmichoakein
git add paleteria-pos/
git commit -m "feat: agregar proyecto paleteria-pos (Expo)"
git push
```

### Tabla rápida

| Comando | Rol breve |
|---------|-----------|
| `git init` | Nuevo repo en la carpeta actual |
| `git status` | Ver cambios |
| `git add` | Preparar archivos para el commit |
| `git commit` | Guardar snapshot con mensaje |
| `git remote add` | Enlazar con el repo en la nube |
| `git push` | Subir commits al remoto |

---

## 9. Checklist “ambiente listo”

- [ ] Node **20** (o 18+) activo con `node --version`.
- [ ] Proyecto `paleteria-pos` creado con plantilla TypeScript.
- [ ] Para web: `react-dom` y `react-native-web` instalados con `npx expo install ...`.
- [ ] Puerto elegido (p. ej. **55187**) si **8081** está ocupado por Docker.
- [ ] Prueba en **Expo Go** con QR o URL manual.
- [ ] **Git** configurado y **`.gitignore`** revisado antes del primer `push`.

---

## 10. Referencia rápida de comandos

```bash
# Desarrollo — celular (Metro)
npx expo start --port 55187

# Desarrollo — web
npx expo start --web --port 55187

# Dependencias web (si falta)
npx expo install react-dom react-native-web

# Node con nvm
nvm use 20
```

---

*Documento generado para estudio y consulta rápida del proyecto POS paletería con Expo.*
