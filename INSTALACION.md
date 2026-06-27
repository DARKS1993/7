# 🏥 MECIC Platform — Guía de Instalación Completa

## Índice
1. [Requisitos del sistema](#1-requisitos-del-sistema)
2. [Instalación de PostgreSQL](#2-instalación-de-postgresql)
3. [Instalación de Ollama y modelo IA](#3-instalación-de-ollama-y-modelo-ia)
4. [Configurar el proyecto en VS Code](#4-configurar-el-proyecto-en-vs-code-pasos-detallados)
5. [Configurar variables de entorno](#5-configurar-variables-de-entorno)
6. [Instalar dependencias Python](#6-instalar-dependencias-python)
7. [Crear el modelo MECIC en Ollama](#7-crear-el-modelo-mecic-en-ollama)
8. [Iniciar el servidor FastAPI](#8-iniciar-el-servidor-fastapi)
9. [Verificar que todo funciona](#9-verificar-que-todo-funciona)
10. [Endpoints de la API](#10-endpoints-de-la-api-referencia-rápida)
11. [Opción Docker (alternativa)](#11-opción-docker-todo-en-uno)
12. [Solución de problemas](#12-solución-de-problemas)

---

## 1. Requisitos del sistema

| Componente | Mínimo | Recomendado |
|---|---|---|
| **OS** | Windows 10 / Ubuntu 20 / macOS 12 | Ubuntu 22.04 LTS |
| **RAM** | 8 GB | 16 GB |
| **Disco** | 15 GB libres | 30 GB SSD |
| **Python** | 3.10 | 3.11 |
| **PostgreSQL** | 14 | 15 |
| **Ollama** | cualquier versión | última |
| **VS Code** | 1.85+ | última |

> ⚡ **Sin internet durante uso**: Una vez instalado, el sistema funciona 100% offline.
> No se requiere ninguna API key externa.

---

## 2. Instalación de PostgreSQL

### En Windows

1. Descarga el instalador desde: https://www.postgresql.org/download/windows/
2. Ejecuta el instalador `.exe` como administrador
3. Durante la instalación:
   - Puerto: `5432` (dejar por defecto)
   - Password del superusuario `postgres`: anota esta contraseña
4. Deja marcado **pgAdmin 4** (interfaz gráfica opcional)
5. Al finalizar, abre **SQL Shell (psql)** desde el menú inicio

### En Ubuntu/Debian

```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib
sudo systemctl enable postgresql
sudo systemctl start postgresql
```

### En macOS

```bash
brew install postgresql@15
brew services start postgresql@15
```

### Crear la base de datos MECIC

Abre una terminal y ejecuta:

**Windows** — Abre `SQL Shell (psql)` desde el menú inicio:
```sql
-- Cuando te pida contraseña ingresa la de postgres
CREATE USER admin_mecic WITH PASSWORD 'mecic_seguro_2024';
CREATE DATABASE mecic_db OWNER admin_mecic;
GRANT ALL PRIVILEGES ON DATABASE mecic_db TO admin_mecic;
\q
```

**Linux/macOS** — En terminal:
```bash
sudo -u postgres psql
```
Luego dentro de psql:
```sql
CREATE USER admin_mecic WITH PASSWORD 'mecic_seguro_2024';
CREATE DATABASE mecic_db OWNER admin_mecic;
GRANT ALL PRIVILEGES ON DATABASE mecic_db TO admin_mecic;
\q
```

✅ **Verificar conexión:**
```bash
psql -U admin_mecic -d mecic_db -h localhost
# Debe mostrar: mecic_db=>
# Sal con: \q
```

---

## 3. Instalación de Ollama y modelo IA

Ollama corre los modelos de IA **completamente local**, sin internet.

### Instalar Ollama

**Windows:**
- Descarga desde: https://ollama.com/download/windows
- Ejecuta el instalador `.exe`
- Ollama se ejecuta automáticamente en segundo plano

**Linux:**
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

**macOS:**
```bash
brew install ollama
```
O descarga la app desde https://ollama.com/download/mac

### Descargar modelo base Llama 3

```bash
# Abre una terminal nueva y ejecuta:
ollama pull llama3
```

> ⏳ Esto descarga ~4.7 GB. Solo se hace una vez.

✅ **Verificar Ollama:**
```bash
ollama list
# Debe mostrar: llama3   ...
```

---

## 4. Configurar el proyecto en VS Code (Pasos detallados)

### 4.1 Instalar VS Code

Descarga desde: https://code.visualstudio.com/

### 4.2 Instalar extensiones recomendadas

Abre VS Code → presiona `Ctrl+Shift+X` (extensiones) → busca e instala:

| Extensión | Para qué sirve |
|---|---|
| **Python** (Microsoft) | Soporte Python, IntelliSense |
| **Pylance** (Microsoft) | Autocompletado avanzado Python |
| **Python Debugger** (Microsoft) | Depurador |
| **REST Client** (Huachao Mao) | Probar la API desde VS Code |
| **Thunder Client** (opcional) | Alternativa a Postman integrada |
| **PostgreSQL** (Chris Kolkman) | Ver la BD desde VS Code |
| **Docker** (Microsoft) | Ver contenedores si usas Docker |
| **GitLens** (opcional) | Control de versiones mejorado |

### 4.3 Abrir la carpeta del proyecto

1. En VS Code: `Archivo → Abrir Carpeta...` (o `Ctrl+K Ctrl+O`)
2. Navega hasta donde colocaste `mecic-backend/`
3. Haz clic en **Seleccionar carpeta**

La estructura que debes ver en el explorador izquierdo:
```
mecic-backend/
├── app/
│   ├── models/
│   ├── routes/
│   ├── schemas/
│   ├── security/
│   ├── services/
│   ├── main.py
│   └── database.py
├── storage/
├── logs/
├── config/
├── .env.example
├── docker-compose.yml
├── Dockerfile
├── Modelfile
└── requirements.txt
```

### 4.4 Crear entorno virtual Python en VS Code

1. Abre la terminal integrada de VS Code: `` Ctrl+` `` (acento grave)
2. Verifica tu versión de Python:
   ```bash
   python --version
   # O en Linux/macOS:
   python3 --version
   ```
   Debe ser **3.10 o superior**.

3. Crea el entorno virtual:
   ```bash
   # Windows:
   python -m venv venv

   # Linux/macOS:
   python3 -m venv venv
   ```

4. VS Code detecta el nuevo entorno y pregunta si deseas usarlo.
   Haz clic en **"Sí"** o **"Yes"**.
   
   Si no aparece el aviso, selecciona intérprete manualmente:
   - Presiona `Ctrl+Shift+P`
   - Escribe: `Python: Select Interpreter`
   - Elige: `./venv/Scripts/python.exe` (Windows) o `./venv/bin/python` (Linux/macOS)

5. Activa el entorno en la terminal integrada:
   ```bash
   # Windows (PowerShell):
   .\venv\Scripts\Activate.ps1
   
   # Windows (CMD):
   venv\Scripts\activate.bat
   
   # Linux/macOS:
   source venv/bin/activate
   ```
   
   ✅ Verás `(venv)` al inicio de la línea del terminal — eso indica que está activo.

> ⚠️ **Windows — Error de ejecución de scripts**: Si PowerShell da error de política, ejecuta esto una sola vez:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```
> Luego vuelve a activar el entorno.

### 4.5 Configurar depurador en VS Code

Crea el archivo `.vscode/launch.json`:

1. Presiona `Ctrl+Shift+P` → escribe `Debug: Open launch.json`
2. Selecciona **Python** como entorno
3. Reemplaza el contenido con:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "MECIC — Iniciar servidor",
            "type": "python",
            "request": "launch",
            "module": "uvicorn",
            "args": [
                "app.main:app",
                "--host", "0.0.0.0",
                "--port", "8000",
                "--reload"
            ],
            "env": {
                "PYTHONPATH": "${workspaceFolder}"
            },
            "console": "integratedTerminal",
            "justMyCode": false
        }
    ]
}
```

Ahora puedes iniciar el servidor con **F5** y poner breakpoints en el código.

### 4.6 Configurar extensión REST Client para pruebas

Crea el archivo `mecic.http` en la raíz del proyecto:

```http
### Variables
@baseUrl = http://localhost:8000
@token = TU_TOKEN_AQUI

### Health check
GET {{baseUrl}}/health

### Registrar médico
POST {{baseUrl}}/auth/registrar
Content-Type: application/json

{
    "nombre_completo": "Pedro Ortiz Moreno",
    "cedula_profesional": "12078778",
    "especialidad": "Médico General",
    "email": "pedro.ortiz@catemaco.gob.mx",
    "password": "mi_password_seguro",
    "clues": "VERCSSA000000",
    "unidad_medica": "Hospital de la Comunidad de Catemaco"
}

### Login
POST {{baseUrl}}/auth/login
Content-Type: application/json

{
    "email": "pedro.ortiz@catemaco.gob.mx",
    "password": "mi_password_seguro"
}

### Estado de IA (no requiere token)
GET {{baseUrl}}/ia/estado

### Analizar nota clínica (requiere token)
POST {{baseUrl}}/consultas/analizar-texto
Content-Type: application/json
Authorization: Bearer {{token}}

{
    "texto_clinico": "Paciente femenino 56 años con cefalea pulsátil 7 días, refractaria a paracetamol. Antecedente DM2. TA 120/60, FC 75, Temp 36, SpO2 99%. Glasgow 15/15. EVA 8/10."
}
```

Cada bloque `###` es una petición independiente. Haz clic en **"Send Request"** que aparece sobre cada una.

---

## 5. Configurar variables de entorno

En la terminal integrada de VS Code (con el entorno virtual activo):

```bash
# Copia el archivo de ejemplo
cp .env.example .env
```

Abre el archivo `.env` que se creó (haz doble clic en el explorador de VS Code) y ajusta:

```env
# Deja igual si usaste los mismos datos al crear la BD:
DATABASE_URL=postgresql://admin_mecic:mecic_seguro_2024@localhost:5432/mecic_db

# Genera una clave segura — ejecuta esto en terminal y copia el resultado:
# python -c "import secrets; print(secrets.token_urlsafe(64))"
SECRET_KEY=pega_aqui_tu_clave_generada

# Ollama corre en localhost por defecto:
OLLAMA_URL=http://localhost:11434
OLLAMA_MODEL=mecic-medico
```

> 🔒 **Importante**: el archivo `.env` nunca debe subirse a Git.
> Verifica que `.gitignore` lo incluya (ya está configurado).

---

## 6. Instalar dependencias Python

En la terminal integrada de VS Code (con `(venv)` activo):

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

> ⏳ Tarda 2-5 minutos la primera vez.

✅ Verificar instalación:
```bash
python -c "import fastapi, sqlalchemy, jose, passlib, cryptography; print('✅ Todas las dependencias OK')"
```

---

## 7. Crear el modelo MECIC en Ollama

El `Modelfile` ya está en la raíz del proyecto. Solo ejecuta:

```bash
# En la terminal de VS Code (fuera del venv, en terminal normal):
ollama create mecic-medico -f Modelfile
```

> ⏳ Tarda 1-2 minutos.

✅ Verificar el modelo:
```bash
ollama list
# Debe mostrar: mecic-medico   ...  (junto con llama3)
```

Prueba rápida del modelo:
```bash
ollama run mecic-medico "Paciente 65 años dolor torácico opresivo 2 horas. TA 180/100. Responde solo JSON con diagnostico probable."
```

---

## 8. Iniciar el servidor FastAPI

### Opción A — Desde VS Code con F5

Presiona **F5** con la configuración `MECIC — Iniciar servidor` que creamos en el paso 4.5.

### Opción B — Desde terminal de VS Code

```bash
# Asegúrate de que (venv) esté activo
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Verás algo como:
```
INFO:     Started server process [12345]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000
```

✅ El `--reload` hace que el servidor se reinicie automáticamente cada vez que
cambias un archivo `.py` — perfecto para desarrollo.

---

## 9. Verificar que todo funciona

### 9.1 Health check

Abre tu navegador en: **http://localhost:8000**

Debes ver:
```json
{
  "sistema": "MECIC Platform",
  "version": "1.0.0",
  "estado": "operativo",
  "normas": ["NOM-004-SSA3-2012", "NOM-024-SSA3-2012"],
  "ia": "Ollama (local, sin API keys externas)"
}
```

### 9.2 Documentación interactiva

Abre: **http://localhost:8000/docs**

Verás la interfaz Swagger UI con todos los endpoints. Puedes probar cada uno
haciendo clic en "Try it out".

### 9.3 Verificar Ollama desde la API

```
GET http://localhost:8000/ia/estado
```

Respuesta esperada:
```json
{
  "ollama_activo": true,
  "modelo_requerido": "mecic-medico",
  "modelo_disponible": true,
  "modelos_instalados": ["mecic-medico:latest", "llama3:latest"]
}
```

### 9.4 Primer usuario médico

En Swagger UI (`/docs`) o con REST Client, ejecuta `POST /auth/registrar`:

```json
{
    "nombre_completo": "Pedro Ortiz Moreno",
    "cedula_profesional": "12078778",
    "especialidad": "Médico General",
    "email": "pedro.ortiz@catemaco.gob.mx",
    "password": "mi_password_seguro_123",
    "clues": "VERCSSA000000",
    "unidad_medica": "Hospital de la Comunidad de Catemaco"
}
```

### 9.5 Login y análisis clínico

1. `POST /auth/login` → copia el `access_token` de la respuesta
2. En Swagger: haz clic en el botón 🔒 **Authorize** → pega el token
3. `POST /consultas/analizar-texto`:

```json
{
    "texto_clinico": "Paciente femenino 56 años con cefalea pulsátil 7 días refractaria a paracetamol. DM2 en tratamiento. TA 120/60, FC 75, FR 18, Temp 36, SpO2 99%. Glasgow 15/15. EVA 8/10. Mucosa deshidratada. Abdomen distendido timpánico."
}
```

La respuesta incluirá diagnósticos diferenciales con CIE-10, SOAP generado,
alertas, plan sugerido y score NOM-004.

---

## 10. Endpoints de la API — Referencia Rápida

```
BASE: http://localhost:8000
DOCS: http://localhost:8000/docs

═══════ SISTEMA ═══════════════════════════════════════════════
GET  /                     → Info del sistema
GET  /health               → Health check

═══════ AUTENTICACIÓN ═════════════════════════════════════════
POST /auth/registrar        → Registrar nuevo médico
POST /auth/login            → Login → devuelve JWT
GET  /auth/yo               → Perfil del médico autenticado  🔒
POST /auth/logout           → Cerrar sesión                  🔒

═══════ PACIENTES ═════════════════════════════════════════════
POST /pacientes/            → Crear paciente                 🔒
GET  /pacientes/            → Listar (con búsqueda ?q=...)   🔒
GET  /pacientes/{id}        → Obtener paciente               🔒
PUT  /pacientes/{id}        → Actualizar paciente            🔒
GET  /pacientes/{id}/consultas → Historial clínico           🔒

═══════ CONSULTAS ═════════════════════════════════════════════
POST /consultas/                    → Crear + análisis IA    🔒
POST /consultas/analizar-texto      → Análisis rápido sin BD 🔒
POST /consultas/razonamiento-avanzado → Multi-nivel 5 pasos 🔒
GET  /consultas/{id}                → Obtener consulta       🔒
PUT  /consultas/{id}/soap           → Editar SOAP            🔒
POST /consultas/{id}/firmar         → Firma digital          🔒

═══════ RECETAS ═══════════════════════════════════════════════
POST /recetas/              → Crear receta + PDF + QR        🔒
GET  /recetas/pdf/{uuid}    → Descargar PDF                  🔒
GET  /recetas/{id}          → Obtener receta                 🔒

═══════ IA ════════════════════════════════════════════════════
GET  /ia/estado             → Verificar Ollama y modelo
POST /ia/interacciones      → Verificar interacciones med.   🔒
POST /ia/quick-analyze      → Análisis rápido                🔒

═══════ REPORTES ══════════════════════════════════════════════
GET  /reportes/dashboard    → Stats del día de guardia       🔒
GET  /reportes/auditoria    → Log de auditoría NOM-024       🔒

🔒 = Requiere token JWT en header: Authorization: Bearer <token>
```

---

## 11. Opción Docker (todo en uno)

Si prefieres no instalar PostgreSQL ni Ollama manualmente:

```bash
# Asegúrate de tener Docker Desktop instalado
# Windows/macOS: https://www.docker.com/products/docker-desktop/
# Linux: sudo apt install docker.io docker-compose

# En la terminal, dentro de mecic-backend/:
docker-compose up -d

# Ver logs
docker-compose logs -f api

# Descargar modelo IA dentro del contenedor
docker exec -it mecic_ollama ollama pull llama3
docker exec -it mecic_ollama ollama create mecic-medico -f /app/Modelfile

# Detener todo
docker-compose down
```

---

## 12. Solución de problemas

### ❌ `ModuleNotFoundError: No module named 'app'`

Asegúrate de estar en la carpeta raíz `mecic-backend/` al ejecutar uvicorn,
no dentro de `app/`:
```bash
cd mecic-backend   # ← aquí
uvicorn app.main:app --reload
```

También puedes agregar la ruta al PYTHONPATH:
```bash
# Linux/macOS:
export PYTHONPATH=$PYTHONPATH:.

# Windows PowerShell:
$env:PYTHONPATH = "."
```

### ❌ `psycopg2.OperationalError: could not connect to server`

1. Verifica que PostgreSQL esté corriendo:
   - Windows: busca "Servicios" → `postgresql-x64-15` → Estado: En ejecución
   - Linux: `sudo systemctl status postgresql`
2. Verifica los datos en `.env` (usuario, contraseña, nombre de BD)
3. Prueba la conexión: `psql -U admin_mecic -d mecic_db -h localhost`

### ❌ `ollama: command not found` / Ollama no responde

- Verifica que Ollama esté corriendo:
  - Windows: busca el ícono de Ollama en la bandeja del sistema
  - Linux: `systemctl status ollama`
- Prueba en el navegador: http://localhost:11434 (debe responder)
- Reinicia Ollama: `ollama serve` (en una terminal aparte)

### ❌ La IA responde lento o no responde

- Verifica RAM disponible (llama3 necesita ~6 GB libres)
- Si tienes GPU NVIDIA, Ollama la usa automáticamente
- Aumenta `OLLAMA_TIMEOUT=180` en `.env`
- Usa un modelo más ligero: cambia `OLLAMA_MODEL=llama3:7b` en `.env`

### ❌ `jose.exceptions.JWTError: Signature verification failed`

El `SECRET_KEY` cambió entre reinicios. Genera uno fijo y ponlo en `.env`:
```bash
python -c "import secrets; print(secrets.token_urlsafe(64))"
```

### ❌ Error al generar PDF

Instala dependencia de imágenes:
```bash
pip install Pillow==10.3.0
```

### ❌ VS Code no reconoce el entorno virtual

- Presiona `Ctrl+Shift+P` → `Python: Select Interpreter`
- Elige la opción que muestra `./venv/Scripts/python.exe`
- Abre una terminal nueva en VS Code (`` Ctrl+` ``)
- El `(venv)` debe aparecer automáticamente

---

## Flujo de trabajo en guardia

```
1. Iniciar servidor: F5 en VS Code (o uvicorn en terminal)
2. Abrir: http://localhost:8000/docs
3. Login con tus credenciales → copiar token
4. Crear/buscar paciente
5. POST /consultas/ con nota de texto libre
   → IA genera SOAP, diagnósticos CIE-10, plan
6. Revisar y editar SOAP si es necesario
7. POST /consultas/{id}/firmar → firma digital
8. POST /recetas/ → genera PDF + QR
9. (Opcional) Enviar receta por WhatsApp
```

---

## Soporte

- Documentación API: http://localhost:8000/docs
- Logs del sistema: `logs/mecic.log`
- Auditoría: `GET /reportes/auditoria`

---

> **MECIC Platform** — Sistema Médico Asistido por IA  
> Hospital de la Comunidad de Catemaco · Veracruz, México  
> NOM-004-SSA3-2012 / NOM-024-SSA3-2012  
> Motor IA: Ollama local — sin dependencias externas
