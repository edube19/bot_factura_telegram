# Contexto del proyecto: bot de facturas por Telegram

Documento para entender el porqué del proyecto y de sus decisiones. Para instalarlo y ejecutarlo, ver [README.md](README.md).

## Objetivo

Un conductor de taxi de empresa llena a mano "vales de servicio" (papel amarillo con campos impresos y datos manuscritos) y luego los registra en una hoja de cálculo para cobrar. Antes los enviaba por Telegram como texto y el bot los guardaba en un Google Sheet. La meta es que **solo tome una foto del vale** y el bot extraiga los datos y llene la hoja, sin escribir nada.

## Cómo funciona hoy

```
Foto en Telegram
   └─> main.py descarga la imagen
         └─> vision.py la envía a Gemini y recibe JSON (boleta, fecha, origen, destino, horas, peaje, total)
               └─> el bot muestra lo leído y pide con botones:
                     1. Área del servicio  -> define JEFE (config.JEFES)
                     2. Solo IDA / IDA y VUELTA -> define TRAYECTO (config.DISTANCIAS x 1 o x 2)
                     3. Confirmar y guardar
                           └─> logica.armar_fila() -> sheet.append_row() en Google Sheets
```

El flujo por texto (mensaje con líneas "Boleta", "Fecha", etc.) se mantiene como respaldo y guarda lo escrito tal cual.

### Archivos

| Archivo | Responsabilidad |
|---|---|
| `main.py` | Bot (`pyTelegramBotAPI`, polling), handlers de foto, texto y botones, escritura con `gspread` |
| `vision.py` | Prompt y esquema (`pydantic`) para que Gemini devuelva JSON estricto |
| `logica.py` | Normalización de texto, búsqueda difusa de distancias, armado de fila y resumen |
| `config.py` | Datos que cambian con el negocio: jefes por área, distancias por destino, modelo |

### Columnas de la hoja (en este orden)

`boleta, fecha, origen, jefe, inicio, final, destino, trayecto, peaje, total`

## Mapeo vale → columnas

| Columna | Origen del dato |
|---|---|
| boleta | N° impreso del vale |
| fecha | Casilla FECHA (se normaliza a DD/MM/AAAA) |
| origen | Primer "DE:" de RUTAS |
| destino | "A:" de RUTAS |
| inicio / final | Hora inicio / Final (24 h) |
| peaje | Peaje y/o estacionamiento |
| total | Total tarifa S/ |
| jefe | **No viene de la foto**: se elige el área con un botón y se busca en `JEFES` |
| trayecto | **No viene de la foto**: km del destino en `DISTANCIAS` (×2 si es ida y vuelta) |

Empresa y pasajero del vale no se guardan (empresa solo se usa como segunda opción para encontrar la distancia).

## Decisiones tomadas

- **Modelo de visión**: Gemini (`gemini-2.5-flash`, plan gratuito) vía `google-genai`, con `response_schema` para forzar JSON y `temperature=0`. Elegido por costo cero y buena lectura de manuscritos frente a un modelo local.
- **Confirmación obligatoria**: la letra es difícil (cursiva, abreviaturas), así que la lectura no es 100 % fiable; nada se guarda sin que la persona confirme.
- **Si no se lee con seguridad, `null`**: el prompt pide no inventar valores; en el resumen aparecen como `?`.
- **Jefe por área en un diccionario** (`JEFES`): el jefe es fijo por área y cambia con el personal, así que se edita en un solo lugar.
- **Distancias desde la fórmula IFS del Excel original** (`DISTANCIAS`); la búsqueda tolera tildes, mayúsculas y errores pequeños de lectura (`difflib`).
- **Secretos en `.env`** (`TELEGRAM_BOT_TOKEN`, `GOOGLE_CREDENTIALS_FILE`, `GEMINI_API_KEY`) y el JSON de la cuenta de servicio fuera del repositorio.
- **Proxy**: por defecto se usa `proxy.server:3128` (cuentas gratuitas de PythonAnywhere); `SIN_PROXY=1` lo desactiva para correr en cualquier otro lado.
- **Estado en memoria**: los vales pendientes de confirmar viven en un diccionario; si el bot se reinicia, hay que reenviar la foto.

## Pendientes / preguntas abiertas

- Confirmar que IDA y VUELTA duplica la distancia, y si la clave de la tabla de distancias es el destino o la empresa (hoy se prueba primero el destino y luego la empresa).
- Completar el jefe de Lavandería (`POR_DEFINIR`) y las demás áreas en `config.py`.
- Despliegue 24/7: en PythonAnywhere gratis no hay procesos siempre activos; habría que pasar a webhook (Flask) o usar otro servidor.
- `main.py` sigue arrancando aunque falle la conexión con Google Sheets; el error solo aparece al confirmar un vale.
