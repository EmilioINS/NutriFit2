# 🍎 NutriFit — Asistente Nutricional con IA

NutriFit es una aplicación web full-stack que te ayuda a alcanzar tus metas de salud. Usa **inteligencia artificial** (Groq LLaMA 4 Vision) para analizar fotos de tus comidas y calcular sus macronutrientes automáticamente.

---

## 🏗️ Arquitectura

```
NutriFitv2/
├── frontend/   → React 19 + Vite + TypeScript
└── backend/    → FastAPI + Python + Supabase
```

---

## ⚙️ Prerrequisitos

| Herramienta | Versión mínima | Verificar |
|---|---|---|
| Node.js | 18+ | `node -v` |
| npm | 9+ | `npm -v` |
| Python | 3.10+ | `python3 --version` |
| pip | cualquiera | `pip --version` |

---

## 🗄️ Base de Datos (Supabase)

1. Crea un proyecto en [supabase.com](https://supabase.com).
2. Abre el **SQL Editor** dentro del panel de tu proyecto.
3. Ejecuta el contenido de `backend/schema.sql` para crear las tablas.
4. *(Opcional)* Si añadiste los campos de nombre después, ejecuta también `backend/schema_update.sql`.
5. Copia tu **Project URL** y la **anon public key** del panel → Settings → API.

---

## 🔑 Variables de Entorno

Crea el archivo `backend/.env` con el siguiente contenido (sustituyendo los valores):

```env
SUPABASE_URL="https://TU_PROYECTO.supabase.co"
SUPABASE_KEY="TU_ANON_KEY"
JWT_SECRET="cambia-esto-en-produccion"
GROQ_API_KEY="gsk_TU_API_KEY_DE_GROQ"
```

> Obtén tu clave de Groq gratis en [console.groq.com](https://console.groq.com).

---

## 🚀 Instalación y Arranque

### 1. Backend (FastAPI)

```bash
# Entrar a la carpeta del backend
cd backend

# Crear entorno virtual
python3 -m venv venv

# Activar el entorno virtual
source venv/bin/activate          # Linux / macOS
# venv\Scripts\activate           # Windows

# Instalar dependencias
pip install fastapi uvicorn "bcrypt<4.0.0" passlib pydantic pydantic-settings \
            PyJWT supabase groq httpx python-dotenv

# Iniciar el servidor (modo desarrollo con recarga automática)
uvicorn app.main:app --reload --port 8000
```

✅ El backend estará disponible en: **http://127.0.0.1:8000**  
📄 Documentación Swagger: **http://127.0.0.1:8000/docs**

---

### 2. Frontend (React + Vite)

Abre **una nueva terminal** (mantén el backend corriendo):

```bash
# Entrar a la carpeta del frontend
cd frontend

# Instalar dependencias
npm install

# Iniciar el servidor de desarrollo
npm run dev
```

✅ La app estará disponible en: **http://localhost:5173**

---

## 🔄 Flujo de la Aplicación

```
/login  ──►  /register  ──►  /survey  ──►  /dashboard
              (opcional)      (10 pasos)    (escáner IA)
```

1. **Login / Registro** — Crea tu cuenta o inicia sesión.
2. **Encuesta** — Responde 10 preguntas sobre tus metas y hábitos. Estos datos se guardan en Supabase.
3. **Dashboard** — Ve tus macros objetivo y usa el **Escáner de Comida** para analizar tus platillos con la cámara.

---

## 📡 Endpoints de la API

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/auth/register` | Registrar nuevo usuario |
| `POST` | `/api/auth/login` | Iniciar sesión (devuelve JWT) |
| `POST` | `/api/survey/` | Guardar respuestas de la encuesta |
| `GET` | `/api/survey/` | Obtener respuestas del usuario actual |
| `POST` | `/api/scan-food/` | Analizar imagen de comida con Groq IA |

> Todos los endpoints excepto `/api/auth/*` requieren el header: `Authorization: Bearer <token>`

---

## 🤖 IA para Análisis de Alimentos

El endpoint `/api/scan-food/` recibe una imagen en formato **Base64** y la envía al modelo **`meta-llama/llama-4-scout-17b-16e-instruct`** de Groq, que devuelve un JSON con:

```json
{
  "food_name": "Tacos de pollo",
  "calories": 480,
  "protein": 32,
  "carbs": 45,
  "fat": 14,
  "portion_size": "~350 g",
  "confidence": "85%"
}
```

---

## 🛠️ Tecnologías

**Frontend**
- React 19 + TypeScript
- Vite (build tool)
- React Router DOM (navegación)
- Zustand (estado global)
- Axios (peticiones HTTP)

**Backend**
- FastAPI + Uvicorn
- PyJWT (autenticación)
- Passlib + bcrypt (hash de contraseñas)
- Supabase (base de datos PostgreSQL)
- Groq SDK (inteligencia artificial)

---

## 📝 Notas para Producción

- Cambia `JWT_SECRET` por una clave aleatoria y larga (mínimo 32 caracteres).
- Configura `allow_origins` en el CORS del backend con el dominio real de tu frontend en vez de `"*"`.
- Usa variables de entorno reales en el servidor, nunca subas el archivo `.env` a tu repositorio.
