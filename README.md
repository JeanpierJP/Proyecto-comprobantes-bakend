# ⚙️ Proyecto Facturas - Backend

API REST robusta encargada de procesar archivos de facturas y recibos (PDF/Imágenes), extraer la información clave automáticamente mediante Inteligencia Artificial y almacenar los registros de manera segura.

## 🚀 Características Principales

- **Procesamiento de Documentos**: Endpoint optimizado para la recepción de PDFs e imágenes.
- **Extracción Inteligente (IA)**: Integración con **Google Gemini (Generative AI)** para extraer campos clave (RUC, Fechas, Importes, Razón Social) de documentos no estructurados.
- **Gestión de Base de Datos**: Conexión directa a **Supabase (PostgreSQL)** para almacenamiento persistente y consulta de registros.
- **Sincronización de Correos**: Servicio para descargar adjuntos automáticamente y procesarlos.
- **Storage en la Nube**: Subida de los archivos originales al bucket de Supabase para tener siempre el respaldo visual.

## 🛠️ Tecnologías Utilizadas

- **FastAPI**: Framework web moderno y de alto rendimiento para construir APIs con Python.
- **Uvicorn**: Servidor ASGI ultrarrápido.
- **Google Generative AI (Gemini)**: Motor de inteligencia artificial para la lectura y análisis del texto extraído.
- **Supabase**: Base de datos PostgreSQL en la nube y Object Storage.
- **Pydantic**: Validación estricta de datos y creación de esquemas.
- **Python-dotenv**: Carga y gestión segura de variables de entorno.

## 📦 Estructura del Proyecto

```text
backend/
├── main.py              # Aplicación FastAPI, rutas (Endpoints) y lógica de subida.
├── extractor.py         # Módulo encargado de la comunicación con Gemini IA.
├── database.py          # Configuración e inicialización del cliente de Supabase.
├── email_service.py     # Lógica para sincronización e ingesta desde correos.
├── check-models.py      # Utilidad para validar la disponibilidad del modelo de IA.
├── requirements.txt     # Dependencias del proyecto.
└── .env                 # Variables de entorno secretas (no incluido en el repo).
```

## ⚙️ Instalación y Uso

1. **Crear y activar un entorno virtual** (Opcional pero recomendado):
```bash
python -m venv .venv
# En Windows:
.venv\Scripts\activate
# En Mac/Linux:
source .venv/bin/activate
```

2. **Instalar dependencias**:
```bash
pip install -r requirements.txt
```

3. **Configurar variables de entorno**:
Crea un archivo `.env` en la raíz de `backend/` con las credenciales necesarias:
```env
GEMINI_API_KEY=tu_api_key_de_google
SUPABASE_URL=tu_url_de_supabase
SUPABASE_KEY=tu_service_role_key_de_supabase
SUPABASE_BUCKET=invoices_bucket
EMAIL_USER=tu_correo@gmail.com
EMAIL_PASS=tu_contraseña_de_aplicacion
EMAIL_IMAP=imap.gmail.com
```

4. **Ejecutar el servidor localmente**:
```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```
La API estará disponible en `http://localhost:8000`. Puedes acceder a la documentación interactiva en `http://localhost:8000/docs`.
