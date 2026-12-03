<div align="center">

# 🔔 LockReminder

**API REST para registrar y consultar las lecturas de un sensor ESP32.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express%205-000000?style=flat-square&logo=express&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Firestore](https://img.shields.io/badge/Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)

</div>

LockReminder recibe la distancia medida por un **ESP32**, la guarda en **Firebase Firestore** y la publica mediante una API REST. El panel web [LockReminder_Dashboard](https://github.com/elias12vr/LockReminder_Dashboard) consume estos datos para mostrar estadísticas, filtros y gráficos.

## ✨ Características

- Registro de lecturas de distancia y del estado de conexión del sensor.
- Consulta de los últimos registros ordenados por fecha.
- Respuesta reducida (`distancia` + `fecha`) para dibujar gráficos rápido.
- Caché en memoria de **5 minutos** y cabecera `Cache-Control` para reducir lecturas de Firestore.
- Límite configurable en las consultas (máximo 1000 registros).
- CORS, compresión y soporte para JSON y formularios.
- Caché invalidada automáticamente al insertar datos nuevos.
- Endpoint base para notificaciones push (simulado).

## 🧱 Stack

- **Node.js** + **Express 5**
- **Firebase Firestore** como base de datos
- **node-cache** para la caché en memoria
- `cors`, `compression` y `body-parser`

## 📡 Endpoints

| Método | Ruta | Descripción |
| :-- | :-- | :-- |
| `GET` | `/` | Documentación rápida en HTML. |
| `GET` | `/ver` | Últimos **50** valores, sin filtros. Usa caché. |
| `GET` | `/valor?limit=N` | Últimos `N` valores (por defecto 100, máximo 1000). Usa caché. |
| `GET` | `/valor/min?limit=N` | Últimos `N` valores en formato compacto `{ d, f }`. |
| `GET` | `/estado?limit=N` | Últimos `N` estados de conexión (máximo 1000). Usa caché. |
| `POST` | `/insertar` | Guarda una lectura en la colección `Valores`. |
| `POST` | `/estado` | Guarda un estado de conexión en la colección `Estado`. |
| `POST` | `/notificar` | Simula el envío de una notificación push. |

### Ejemplos

Insertar una lectura:

```bash
curl -X POST http://localhost:5000/insertar \
  -H "Content-Type: application/json" \
  -d '{"distancia":"Cerca","nombre":"ESP32-01","fecha":"2026-12-02T20:00:00Z"}'
```

La fecha debe tener el formato `YYYY-MM-DDTHH:MM:SSZ` (sin milisegundos). Si falta o no es válida, el servidor usa la fecha actual.

Registrar el estado del sensor:

```bash
curl -X POST http://localhost:5000/estado \
  -H "Content-Type: application/json" \
  -d '{"conectado":true,"nombre":"ESP32-01"}'
```

Consultar los últimos valores:

```bash
curl http://localhost:5000/ver
curl "http://localhost:5000/valor?limit=20"
curl "http://localhost:5000/valor/min?limit=20"
```

## 🗄️ Modelo de datos

**Colección `Valores`**

| Campo | Tipo | Descripción |
| :-- | :-- | :-- |
| `distancia` | string | Categoría de distancia (`Cerca`, `Intermedio`, `Lejos`). |
| `nombre` | string | Identificador del dispositivo. |
| `fecha` | string | Fecha ISO 8601 en UTC. |

**Colección `Estado`**

| Campo | Tipo | Descripción |
| :-- | :-- | :-- |
| `conectado` | boolean | Si el sensor está conectado. |
| `nombre` | string | Identificador del dispositivo. |
| `fecha` | string | Fecha ISO 8601 en UTC. |

## ⚙️ Configuración

1. Crea un proyecto en [Firebase](https://console.firebase.google.com/) y activa **Firestore**.
2. Registra una aplicación web y copia sus credenciales.
3. Rellena el objeto `firebaseConfig` de [`fire.js`](fire.js).
4. El puerto se toma de `PORT`; si no existe, usa el `5000`.

```js
const firebaseConfig = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "..."
};
```

## 🚀 Instalación

```bash
git clone https://github.com/elias12vr/LockReminder.git
cd LockReminder
npm install
node index.js
```

La API queda disponible en `http://localhost:5000`.

## ☁️ Despliegue

Funciona en cualquier servicio que ejecute Node.js (Render, Railway, Fly.io, etc.). Configura `PORT` si la plataforma no lo hace automáticamente y mantén las credenciales de Firebase fuera del repositorio en un entorno real.

El dashboard apunta por defecto a `https://lockreminder.onrender.com`; si despliegas la API en otra URL, cámbiala en el frontend.

## 📁 Estructura

```text
.
├── fire.js        # Inicialización de Firebase y Firestore
├── index.js       # Servidor Express y endpoints
└── package.json
```

## 📝 Notas

- `/notificar` solo registra el intento en consola; falta integrar Firebase Cloud Messaging.
- La API no tiene autenticación. Si va a estar expuesta, añade una clave, un proxy inverso o limita el acceso por IP.
- Las lecturas no se validan más allá de que `distancia` y `nombre` existan.

---

<div align="center">
  <sub>Hecho por <a href="https://github.com/elias12vr">elias12vr</a></sub>
</div>
