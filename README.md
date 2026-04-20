# 🌌 NebulaRAG: Multi-Assistant AI Platform

NebulaRAG es una aplicación Full-Stack que permite la creación de asistentes inteligentes personalizados utilizando **RAG (Retrieval-Augmented Generation)** con aislamiento total de datos por asistente.

## 🛠️ Stack Tecnológico
- **Backend:** FastAPI (Python) + SQLAlchemy (SQLite).
- **IA:** Azure OpenAI Service (Embeddings y Chat).
- **Vector DB:** ChromaDB (Local).
- **Frontend:** React + Tailwind CSS (Estética Nebula/Pink).

## 🏗️ Arquitectura e Implementación
La aplicación sigue una arquitectura cliente-servidor:
1. **Ingesta:** Los documentos se fragmentan (chunking), se vectorizan mediante Azure OpenAI y se almacenan en colecciones de ChromaDB.
2. **Retrieval:** Se realiza una búsqueda de similitud semántica antes de generar la respuesta.
3. **Generación:** Se inyecta el contexto recuperado en un prompt estricto.

## 🧠 Cumplimiento del Core

### 1. Aislamiento por Asistente
El aislamiento se garantiza a nivel de **colección en el motor vectorial**. Cada vez que se crea un asistente, se genera un `assistant_id` único. Durante el retrieval, el sistema solo consulta la colección nombrada `assistant_{id}`, asegurando que un asistente nunca acceda a documentos de otro.

### 2. Persistencia del Chat
Se implementa mediante una tabla `chat_messages` en SQLite. Cada mensaje está vinculado a un `assistant_id`, lo que permite recuperar el historial completo al recargar la aplicación o cambiar de asistente.

### 3. Citas y Comportamiento "No Inventar"
- **No inventar:** El System Prompt incluye una instrucción taxativa: *"Usa SOLO el contexto proporcionado. Si no está la información, di que no puedes responder"*.
- **Citas:** El backend devuelve los fragmentos de texto originales (`sources`) junto con la respuesta, y el frontend los renderiza en burbujas de "fuentes detectadas".

## 🚀 Ejecución Local

### Backend
```bash
cd backend
python -m venv venv
source venv/Scripts/activate
pip install -r requirements.txt
uvicorn app.main:app --reload