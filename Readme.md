# Backend Node.js + Express + MongoDB + JWT + Google OAuth

API REST completa con CRUD de usuarios, autenticación JWT y login con Google (opcional).

## Instalación

1. Clona o descarga el proyecto
2. Abre la terminal en la carpeta del proyecto y ejecuta:
```bash
npm install

Crea el archivo .env en la raíz con este contenido (ajusta según necesites):

env# MongoDB (elige una)
MONGO_URI=mongodb://localhost:27017/miapp
# MONGO_URI=mongodb+srv://usuario:password@cluster0.xxxxx.mongodb.net/miapp

JWT_SECRET=tu_secreto_muy_largo_123456789
SESSION_SECRET=otro_secreto_mas_largo_987654321

# Google OAuth (opcional - si no usas, deja "dummy")
GOOGLE_CLIENT_ID=dummy
GOOGLE_CLIENT_SECRET=dummy

FRONTEND_URL=http://localhost:5173
PORT=5000

(Solo si quieres Google OAuth)
Descomenta todo el archivo src/config/passport.js
Reemplaza GOOGLE_CLIENT_ID y GOOGLE_CLIENT_SECRET con tus credenciales reales


Ejecución
Bashnpm run dev
Salida esperada:
textServidor en puerto 5000
MongoDB conectado