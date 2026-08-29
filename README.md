# 🤖 Sistema Inteligente de Gestión de Correos y Documentos Electrónicos

Este repositorio contiene un flujo avanzado desarrollado en **n8n** estructurado para automatizar la bandeja de entrada de Gmail mediante Inteligencia Artificial Multimodal (Agentes de LangChain) junto a un motor de extracción y procesamiento de archivos XML de facturación electrónica.

## 🚀 Arquitectura del Flujo

El sistema opera bajo una arquitectura de doble ramificación basada en la presencia de archivos adjuntos:

### 1. Procesamiento de Documentos Electrónicos (Estructura RAG / Extracción)
* **Disparador:** Escucha correos entrantes cada minuto con descarga activa de archivos adjuntos.
* **Filtro de Compresión:** Identifica extensiones (`.pdf`, `.xml`, `.zip`). Descomprime contenedores e indexa archivos individuales mediante código JS personalizado.
* **Lógica Regex Integrada:** Extrae de forma limpia etiquetas nativas de Hacienda (`<Clave>`, `<FechaEmision>`, `<TotalComprobante>`, `<NumeroConsecutivo>`).
* **Sincronización:** Registra de forma automatizada comprobantes nuevos y realiza actualizaciones dinámicas de estados de aprobación mediante un bucle indexado conectado a Google Sheets.

### 2. Agente Autónomo de Atención al Cliente (LangChain)
* **Cerebro Inteligente:** Implementa un agente avanzado de LangChain orquestado por **Google Gemini** y **Ollama (Qwen3:8b)** de forma local.
* **Memoria de Contexto:** Utiliza una ventana de historial corto plazo (`memoryBufferWindow`) indexada por el ID único del hilo para mantener continuidad conversacional fluida.
* **Capacidad Ejecutiva:** El agente cuenta con herramientas nativas (`Gmail_Send_Tool`) para responder correos autónomamente, regido por estrictos principios comerciales, políticas de no alucinación y directrices de escalamiento humano en caso de requerir cotizaciones complejas o reclamos.

## 📋 Prerrequisitos

Para desplegar este flujo de trabajo requieres las siguientes integraciones activas en tu instancia de n8n:

* **OAuth2 de Google:** Credenciales configuradas para la API de Gmail (Lectura/Envío) y Google Sheets.
* **Google Gemini API Key:** Acceso al modelo fundacional de IA en la nube.
* **Ollama Local Instance:** Servidor local ejecutando el modelo `qwen3:8b`.

## 🔧 Instrucciones de Configuración e Importación

1. Descarga el archivo `workflow-gmail.json` provisto en este repositorio.
2. Abre tu panel de n8n, crea un nuevo flujo de trabajo, presiona el menú superior derecho y selecciona **Import from File**.
3. Configura tus cuentas correspondientes en los nodos de Gmail y Google Sheets.
4. En los nodos **Crear Documento** y **Actualizar Estado**, reemplaza el parámetro `documentId` con el ID de tu hoja de cálculo destino.