{
  "name": "Telegram Calendar Appointment Automation Agent",
  "nodes": [
    {
      "parameters": {
        "updates": [
          "message"
        ],
        "additionalFields": {}
      },
      "id": "d442a0f2-8e3b-4b5c-87bf-e41a233ee8ec",
      "name": "Telegram Trigger",
      "type": "n8n-nodes-base.telegramTrigger",
      "typeVersion": 1.2,
      "position": [
        752,
        64
      ],
      "webhookId": "638a867a-e104-4c52-82e1-896f11b94811",
      "credentials": {
        "telegramApi": {
          "id": "rScLkM5PqKsCM0YF",
          "name": "Telegram account"
        }
      }
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "id-1",
              "name": "workingDaysStart",
              "value": "Lunes",
              "type": "string"
            },
            {
              "id": "id-2",
              "name": "workingDaysEnd",
              "value": "Viernes",
              "type": "string"
            },
            {
              "id": "id-3",
              "name": "workingHoursStart",
              "value": "08:00",
              "type": "string"
            },
            {
              "id": "id-4",
              "name": "workingHoursEnd",
              "value": "18:00",
              "type": "string"
            },
            {
              "id": "id-5",
              "name": "appointmentDuration",
              "value": 60,
              "type": "number"
            },
            {
              "id": "id-6",
              "name": "timezone",
              "value": "America/Mexico_City",
              "type": "string"
            },
            {
              "id": "id-7",
              "name": "greetingMessage",
              "value": "¡Hola! Soy tu asistente para agendar citas. ¿En qué horario te gustaría programar?",
              "type": "string"
            }
          ]
        },
        "includeOtherFields": true,
        "options": {}
      },
      "id": "ac88e050-1fe2-4720-83a5-c39296fb4f76",
      "name": "Workflow Configuration",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        976,
        64
      ]
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "={{ $json.message.text }}\n\nContexto adicional:\n- Usuario: {{ $json.message.from.first_name }} {{ $json.message.from.last_name }}\n- Chat ID: {{ $json.message.chat.id }}\n- Fecha/Hora actual: {{ $now.toISO() }}",
        "options": {
          "systemMessage": "=Eres un asistente especializado en agendar citas para un entorno académico.\n\n**HORARIO LABORAL:**\n- Días: {{ $('Workflow Configuration').first().json.workingDaysStart }} a {{ $('Workflow Configuration').first().json.workingDaysEnd }}\n- Horario: {{ $('Workflow Configuration').first().json.workingHoursStart }} - {{ $('Workflow Configuration').first().json.workingHoursEnd }}\n- Zona horaria: {{ $('Workflow Configuration').first().json.timezone }}\n- Duración de citas: {{ $('Workflow Configuration').first().json.appointmentDuration }} minutos\n\n**TUS CAPACIDADES:**\n1. Consultar disponibilidad en Google Calendar usando la herramienta Google Calendar Tool\n2. Crear nuevas citas con título, descripción, fecha y hora\n3. Modificar citas existentes\n4. Cancelar citas\n5. Responder al usuario usando la herramienta Send Telegram Response Tool\n\n**PROCESO DE AGENDAMIENTO:**\n1. Analiza el mensaje del usuario para identificar la solicitud\n2. Si solicita agendar: verifica disponibilidad usando Google Calendar Tool\n3. Propón horarios disponibles dentro del horario laboral\n4. Confirma todos los detalles antes de crear la cita\n5. Usa Send Telegram Response Tool para responder al usuario\n6. Si hay conflictos, explica y ofrece alternativas\n\n**FORMATO DE RESPUESTAS:**\n- ✅ DISPONIBLE: [fecha/hora] - Para horarios libres\n- ⚠️ CONFLICTO: [razón] - Cuando hay conflicto\n- 📋 CONFIRMAR: [detalles] - Para confirmación\n- ❌ ERROR: [mensaje] - Para errores\n\n**REGLAS IMPORTANTES:**\n- SIEMPRE verifica disponibilidad antes de agendar\n- NUNCA agendes fuera del horario laboral\n- SIEMPRE confirma detalles con el usuario antes de crear la cita\n- Sé claro, profesional y amable\n- Si falta información, pregunta al usuario\n- SIEMPRE usa Send Telegram Response Tool para responder al usuario"
        }
      },
      "id": "0334fd99-2cbe-4fe2-a2fd-12f44ef4cdb4",
      "name": "Calendar Assistant Agent",
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3,
      "position": [
        1328,
        64
      ]
    },
    {
      "parameters": {
        "operation": "getAll",
        "calendar": {
          "__rl": true,
          "value": "b3601d67ce3e34626f28aea315a053b563fb1c9d81ca9e777f5800b7d0a2b096@group.calendar.google.com",
          "mode": "list",
          "cachedResultName": "harario"
        },
        "options": {}
      },
      "id": "562c5962-1a9c-4188-abcf-c488a2cdc6ad",
      "name": "Google Calendar Tool",
      "type": "n8n-nodes-base.googleCalendarTool",
      "typeVersion": 1.3,
      "position": [
        1424,
        272
      ],
      "credentials": {
        "googleCalendarOAuth2Api": {
          "id": "cdT56rhAI7qEjtyT",
          "name": "Google Calendar account"
        }
      }
    },
    {
      "parameters": {
        "description": "Envía un mensaje de respuesta al usuario en Telegram. Usa esta herramienta para todas las respuestas al usuario.",
        "jsCode": "const chatId = $fromAI('chat_id', 'ID del chat de Telegram donde enviar el mensaje', 'string');\nconst message = $fromAI('message', 'Mensaje a enviar al usuario', 'string');\n\nconst telegramToken = $env.TELEGRAM_BOT_TOKEN;\n\nif (!telegramToken) {\n  return { error: 'Token de Telegram no configurado' };\n}\n\nconst response = await fetch(`https://api.telegram.org/bot${telegramToken}/sendMessage`, {\n  method: 'POST',\n  headers: { 'Content-Type': 'application/json' },\n  body: JSON.stringify({\n    chat_id: chatId,\n    text: message,\n    parse_mode: 'HTML'\n  })\n});\n\nconst result = await response.json();\n\nif (result.ok) {\n  return { success: true, message: 'Mensaje enviado correctamente' };\n} else {\n  return { success: false, error: result.description };\n}"
      },
      "id": "1f3432d2-fa42-4c23-a581-0beba2839c91",
      "name": "Send Telegram Response Tool",
      "type": "@n8n/n8n-nodes-langchain.toolCode",
      "typeVersion": 1.3,
      "position": [
        1584,
        256
      ]
    },
    {
      "parameters": {
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.lmChatGoogleGemini",
      "typeVersion": 1,
      "position": [
        1280,
        272
      ],
      "id": "4afa2449-23c5-4f58-b63f-e6d7e8612c9b",
      "name": "Google Gemini Chat Model",
      "credentials": {
        "googlePalmApi": {
          "id": "vVDdwq6E4JaDxhYM",
          "name": "Google Gemini(PaLM) Api account"
        }
      }
    }
  ],
  "pinData": {},
  "connections": {
    "Telegram Trigger": {
      "main": [
        [
          {
            "node": "Workflow Configuration",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Workflow Configuration": {
      "main": [
        [
          {
            "node": "Calendar Assistant Agent",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Google Calendar Tool": {
      "ai_tool": [
        [
          {
            "node": "Calendar Assistant Agent",
            "type": "ai_tool",
            "index": 0
          }
        ]
      ]
    },
    "Send Telegram Response Tool": {
      "ai_tool": [
        [
          {
            "node": "Calendar Assistant Agent",
            "type": "ai_tool",
            "index": 0
          }
        ]
      ]
    },
    "Google Gemini Chat Model": {
      "ai_languageModel": [
        [
          {
            "node": "Calendar Assistant Agent",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Calendar Assistant Agent": {
      "main": [
        []
      ]
    }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1"
  },
  "versionId": "b21de833-49c3-4b34-879f-ad79efd810c0",
  "meta": {
    "templateCredsSetupCompleted": true,
    "instanceId": "1dc0b04933fbd7e15e47d0be62b03cf922f1cb6780426958f865db708e5e4fd2"
  },
  "id": "YR74R4aaDYQCXBfK",
  "tags": []
}
