# 🤖 Agente QENTI — IA Generativa para Atención al Cliente

[![Estado](https://img.shields.io/badge/Estado-Activo%20✅-brightgreen)](https://github.com)
[![n8n](https://img.shields.io/badge/Automatización-n8n-orange)](https://n8n.io)
[![Groq](https://img.shields.io/badge/IA-Groq%20Llama%203.3-purple)](https://groq.com)
[![Telegram](https://img.shields.io/badge/Canal-Telegram-blue)](https://telegram.org)
[![Sheets](https://img.shields.io/badge/Datos-Google%20Sheets-green)](https://sheets.google.com)

> Agente conversacional de ventas construido con IA generativa que atiende clientes por Telegram, interpreta consultas en lenguaje natural, aplica lógica de descuentos desde una base de datos dinámica y mantiene memoria de conversación entre sesiones.

---
## 🖼️ Workflow

![Agente QENTI Workflow](./workflow_qenti.png)

---

## 📌 ¿Qué hace el agente?

El Agente QENTI es un chatbot inteligente para una tienda de artesanías que:

- Responde consultas sobre el **catálogo de productos** con precios y descripciones reales
- Detecta **intención de descuento** y aplica reglas de negocio automáticamente
- Maneja **ambigüedad de productos** y pide aclaración al cliente
- Mantiene **memoria de conversación** por sesión (contexto multi-turno)
- Registra **leads** y **pedidos pendientes** en Google Sheets
- Alerta al **equipo interno** cuando se reciben solicitudes fuera de rango

---

## 🏗️ Arquitectura del sistema

```
[Cliente Telegram]
       ↓
[Webhook — ngrok + n8n]
       ↓
[Zona 1: Entrada y preprocesamiento]
  ├── Cargar palabras ignoradas (stopwords)
  └── Extraer intención del cliente
       ↓
[Zona 2: Memoria y contexto]
  ├── Cargar historial del cliente
  ├── Cargar palabras de descuento
  └── Cargar catálogo de productos
       ↓
[Zona 3: Lógica central del agente IA]
  ├── Clasificar tipo de consulta
  └── Enrutar por tipo de respuesta (7 ramas)
       ↓
[Zona 4: Ramas de respuesta]
  ├── Consulta normal         → Groq IA — respuesta catálogo
  ├── Descuento en rango      → Calcular descuento aprobado
  ├── Descuento fuera rango   → Escalar al equipo
  ├── Producto ambiguo        → Pedir aclaración al cliente
  ├── Producto no encontrado  → Informar y sugerir alternativas
  └── Sin cantidad indicada   → Solicitar cantidad al cliente
       ↓
[Zona 5: Salida y persistencia]
  ├── Guardar contexto de conversación
  ├── Registrar lead en Sheets
  └── Enviar respuesta al cliente
```

---

## 🛠️ Stack tecnológico

| Componente | Tecnología | Función |
|---|---|---|
| **Orquestación** | n8n (self-hosted) | Motor de automatización y flujo |
| **Modelo IA** | Llama 3.3 70B (via Groq API) | Generación de respuestas en lenguaje natural |
| **Canal** | Telegram Bot API | Interfaz con el cliente |
| **Base de datos** | Google Sheets | Catálogo, stopwords, conversaciones, leads |
| **Túnel local** | ngrok | Exposición del webhook en desarrollo |

---

## 📂 Estructura del proyecto

```
agentechatbot/
├── iniciar.bat              # Script de arranque de n8n
├── README.md                # Este archivo
└── workflows/
    └── agente_qenti.json    # Workflow exportado desde n8n
```

---

## 🗄️ Google Sheets — estructura de datos

Todas las fuentes de datos se leen desde Google Sheets. **Ningún dato de negocio está hardcodeado.**

| Pestaña | Contenido |
|---|---|
| `catalogo` | 10 productos: nombre, precio, min, max, pct descuento, descripción |
| `palabras_descuento` | 12 palabras clave que activan lógica de descuento |
| `stopwords` | Palabras a ignorar en la extracción de intención |
| `conversaciones` | Historial por chatId (incluye columna `opciones`) |
| `leads` | Datos de clientes captados durante el flujo |
| `pedidos_pendientes` | Pedidos con descuento fuera de rango (requieren aprobación) |

---

## 🔀 Lógica de enrutamiento — 7 ramas del Switch

| Rama | Condición | Acción |
|---|---|---|
| `normal` | Consulta genérica o producto identificado | Groq responde con descripción real |
| `descuento_en_rango` | Cantidad + descuento dentro del rango permitido | Calcula y confirma el descuento |
| `descuento_mayor_maximo` | Descuento solicitado supera el máximo | Escala al equipo y registra pedido |
| `descuento_menor_minimo` | Descuento mínimo no alcanzado con esa cantidad | Informa al cliente las condiciones |
| `descuento_sin_cantidad` | Cliente pide descuento sin especificar cantidad | Solicita cantidad y guarda contexto |
| `producto_no_encontrado` | No se identifica producto en el mensaje | Informa y ofrece ver el catálogo |
| `producto_ambiguo` | Más de un producto coincide con la búsqueda | Lista opciones y guarda contexto |

---

## 🧪 Casos de prueba validados

| # | Mensaje de prueba | Rama | Resultado |
|---|---|---|---|
| 1a | "¿Qué tienen disponible?" | normal | Lista 10 productos con precios |
| 1b | "Buenos días, ¿qué venden?" | normal | Catálogo completo correcto |
| 3 | "Quiero 15 collares con descuento" | descuento_en_rango | Descuento 8%, total S/.510.60 |
| 6 | "Quiero el collar, ¿me dan descuento?" | descuento_sin_cantidad | Solicita cantidad, guarda contexto |
| 7a | "¿Tienen el arete bonito?" | producto_ambiguo | Lista 2 opciones con descripción |
| 7b | "El del pajarito" | normal (resuelto) | Identifica: arete bonito pajarito S/.55 |

---

## 🚀 Arranque del sistema

### Paso 1 — Levantar n8n

```bash
cd "C:\Proyectos con IA\agente\agentechatbot"
.\iniciar.bat
# Verificar en: http://localhost:5678
```

### Paso 2 — Levantar ngrok

```bash
ngrok http 5678
# Copiar la URL https://xxxx-xxx.ngrok-free.app
# IMPORTANTE: cambia cada vez que se reinicia ngrok
```

### Paso 3 — Registrar webhook en Telegram

```bash
curl "https://api.telegram.org/bot[TOKEN]/setWebhook?url=https://[URL_NGROK]/webhook/telegram"
# Respuesta esperada: {"ok":true,"result":true,"description":"Webhook was set"}
```

### Paso 4 — Verificar Google Sheets

Abrir el spreadsheet del proyecto y confirmar que las pestañas `catalogo`, `stopwords` y `palabras_descuento` tengan datos cargados.

---

## ⚙️ Configuración de referencia

| Parámetro | Valor |
|---|---|
| Bot cliente | `@qenti_agente_bot` |
| Bot equipo | `@qenti_equipo_bot` |
| Modelo IA | `llama-3.3-70b-versatile` via Groq |
| Google Sheets ID | `1k-lEPlojiBkZtlpu6Mbe9SRWVTgZcHream54_tptDNU` |
| Correo del sistema | `qenti.artesania@gmail.com` |

---

## 📋 Próximas mejoras planificadas

- [ ] Completar los casos de prueba 2, 4, 5, 8 del catálogo de pruebas
- [ ] Registrar pedidos pendientes en rama `descuento_mayor_maximo`
- [ ] Alertar al equipo vía Telegram cuando se escala un descuento
- [ ] Recordatorio automático si el cliente no responde en 30 minutos
- [ ] Limpieza automática de conversaciones con más de 60 minutos de antigüedad

---

## 👥 Equipo

Proyecto desarrollado en el marco del **Diploma de Especialización en IA para los Negocios 2026-1** — Universidad ESAN.

| Integrante |
|---|
| Nieto Manga Dakar |
| Tejada Gutiérrez Eberth |
| Nina Jacobo Karen |
| Vilcatoma Ocaña Carlos |

---

## 📄 Licencia

Proyecto académico — Universidad ESAN 2026. Todos los derechos reservados al equipo QENTI.
