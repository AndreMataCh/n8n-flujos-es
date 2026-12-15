# 3 flujos n8n con IA para pymes (gratis)

Automatizaciones en español, listas para importar en n8n. Sin dependencias propietarias.

| Flujo | Qué hace | Nodos clave |
|---|---|---|
| `01-whatsapp-ia-responde.json` | Recibe un mensaje, lo contesta con IA y lo clasifica (consulta / turno / precio / urgente) | webhook, httpRequest (LLM), code, respondToWebhook |
| `02-urgencias-telegram.json` | Detecta urgencias y avisa por Telegram; lo demás no interrumpe | webhook, httpRequest, if, telegram |
| `03-resumen-diario-ia.json` | Cada mañana resume las 5 noticias del rubro y manda una acción concreta | scheduleTrigger, rssFeedRead, httpRequest, telegram |

## Importar

1. n8n → **Workflows → Import from File**.
2. Cargá credenciales de OpenAI (o cualquier endpoint compatible) y de Telegram.
3. Para 02 y 03: definí `TELEGRAM_CHAT_ID` en las variables de entorno.
4. Activá y probá con un POST al webhook.

## Requisitos

- n8n 1.x
- Una API key de OpenAI (o endpoint compatible: OpenRouter, Groq, Ollama)
- Bot de Telegram para los flujos 02 y 03

## Licencia

MIT. Usalos, cambialos y vendé lo que construyas arriba.

Pack completo (12 flujos + 12 prompts + guías): https://charbone.gumroad.com/l/djcyxk
