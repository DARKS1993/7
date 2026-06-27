# 🏥 MECIC Platform — Backend API

Sistema Médico Asistido por IA para el Hospital de la Comunidad de Catemaco, Veracruz.

**Tecnología:** FastAPI + PostgreSQL + Ollama (IA 100% local, sin API keys externas)  
**Normativa:** NOM-004-SSA3-2012 / NOM-024-SSA3-2012

---

## Inicio rápido (5 pasos)

```bash
# 1. Clonar / descomprimir el proyecto y entrar a la carpeta
cd mecic-backend

# 2. Crear entorno virtual e instalar dependencias
python -m venv venv
source venv/bin/activate          # Linux/macOS
# venv\Scripts\Activate.ps1      # Windows PowerShell
pip install -r requirements.txt

# 3. Configurar variables de entorno
cp .env.example .env
# Edita .env con tus datos de PostgreSQL

# 4. Crear modelo IA en Ollama (solo la primera vez)
ollama create mecic-medico -f Modelfile

# 5. Iniciar el servidor
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

**API disponible en:** http://localhost:8000  
**Documentación Swagger:** http://localhost:8000/docs

---

## Estructura del proyecto

```
mecic-backend/
├── app/
│   ├── main.py              ← Punto de entrada FastAPI
│   ├── database.py          ← Conexión PostgreSQL
│   ├── models/              ← SQLAlchemy (tablas BD)
│   │   ├── medico.py
│   │   ├── paciente.py
│   │   ├── consulta.py
│   │   ├── receta.py
│   │   ├── auditoria.py
│   │   └── sesion.py
│   ├── schemas/             ← Pydantic (validación)
│   │   ├── auth.py
│   │   ├── paciente.py
│   │   ├── consulta.py
│   │   └── receta.py
│   ├── routes/              ← Endpoints de la API
│   │   ├── auth.py          ← POST /auth/login, /registrar
│   │   ├── pacientes.py     ← CRUD /pacientes
│   │   ├── consultas.py     ← SOAP + IA /consultas
│   │   ├── recetas.py       ← PDF + QR /recetas
│   │   ├── ia.py            ← Motor IA /ia
│   │   ├── audio.py         ← Transcripción /audio
│   │   └── reportes.py      ← Dashboard /reportes
│   ├── services/            ← Lógica de negocio
│   │   ├── ia_service.py    ← Ollama + razonamiento clínico
│   │   ├── pdf_service.py   ← reportlab + QR
│   │   └── audio_service.py ← Whisper local
│   ├── security/
│   │   └── auth.py          ← JWT + AES-256 + bcrypt
│   └── utils/
│       └── clinico.py       ← NOM-004 scorer, CIE-10, banderas rojas
├── tests/
│   └── test_api.py          ← Suite completa de tests
├── scripts/
│   └── init.sql             ← Inicialización PostgreSQL (Docker)
├── storage/
│   └── recetas/             ← PDFs generados
├── logs/
│   └── mecic.log            ← Log del sistema
├── config/
│   └── .master.key          ← Clave AES-256 (NO subir a Git)
├── .vscode/
│   ├── launch.json          ← F5 para iniciar/depurar
│   └── extensions.json      ← Extensiones recomendadas
├── Modelfile                ← Configuración modelo mecic-medico
├── docker-compose.yml       ← PostgreSQL + Ollama + API
├── Dockerfile
├── requirements.txt
├── pytest.ini
├── conftest.py
├── mecic.http               ← Pruebas REST Client (VS Code)
├── .env.example             ← Plantilla de variables de entorno
├── .gitignore
└── INSTALACION.md           ← Guía paso a paso detallada
```

---

## Endpoints principales

| Método | Ruta | Descripción |
|--------|------|-------------|
| `POST` | `/auth/registrar` | Registrar médico |
| `POST` | `/auth/login` | Login → JWT |
| `POST` | `/consultas/` | Crear nota + análisis IA |
| `POST` | `/consultas/analizar-texto` | Análisis rápido sin BD |
| `POST` | `/consultas/razonamiento-avanzado` | Multi-nivel 5 etapas |
| `POST` | `/consultas/{id}/firmar` | Firma digital SHA-256 |
| `POST` | `/recetas/` | Crear receta PDF+QR |
| `GET`  | `/recetas/pdf/{uuid}` | Descargar PDF |
| `POST` | `/audio/transcribir` | Dictado → texto (Whisper) |
| `GET`  | `/ia/estado` | Estado Ollama |
| `POST` | `/ia/interacciones` | Interacciones medicamentosas |
| `GET`  | `/reportes/dashboard` | Stats de guardia |
| `GET`  | `/reportes/auditoria` | Log NOM-024 |

---

## Tests

```bash
# Ejecutar todos los tests
pytest tests/ -v

# Con reporte de cobertura
pip install pytest-cov
pytest tests/ --cov=app --cov-report=html
```

---

## Docker (alternativa rápida)

```bash
docker-compose up -d

# Instalar modelo IA dentro del contenedor
docker exec -it mecic_ollama ollama pull llama3
docker exec -it mecic_ollama ollama create mecic-medico -f /app/Modelfile

# Ver logs
docker-compose logs -f api
```

---

## Características de seguridad

- ✅ JWT con expiración de 8h (duración de guardia)
- ✅ bcrypt para passwords (passlib)
- ✅ AES-256 para datos sensibles (Fernet)
- ✅ Auditoría completa NOM-024
- ✅ Hash SHA-256 en notas firmadas
- ✅ Bloqueo tras 5 intentos fallidos
- ✅ CORS configurado para frontend local

---

> **MECIC Platform v1.0.0** — Motor IA: Ollama local — Sin API keys externas
