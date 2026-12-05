# Bot de facturas (vales de servicio) por Telegram

Recibe por Telegram la **foto** de un "Vale de servicio" de taxi (papel con datos escritos a mano), lee los datos con la IA de Google (Gemini), te los muestra para que los confirmes con botones y, al confirmar, agrega una fila en una hoja de Google Sheets.

**Flujo de uso** (lo que ve quien manda la foto):

1. Enviar la foto del vale al bot.
2. El bot responde "Leyendo el vale..." y luego muestra lo que leyó.
3. Elegir con un botón el **área** del servicio (define el jefe).
4. Elegir con un botón: **Solo IDA** o **IDA y VUELTA**.
5. Revisar el resumen y pulsar **Confirmar y guardar** (o **Cancelar**).
6. Se guarda la fila en Google Sheets. Nada se guarda sin confirmar.

También acepta texto manual como respaldo (ver [Formato de texto](#formato-de-texto-respaldo-sin-foto)).

Más contexto sobre el porqué de las decisiones en [CONTEXTO.md](CONTEXTO.md).

## Requisitos

- Python 3.10 o superior
- Una cuenta de Telegram
- Una cuenta de Google (para Google Sheets y la API de Gemini)

## 1. Descargar e instalar

```bash
git clone https://github.com/edube19/bot_factura_telegram.git
cd bot_factura_telegram
python -m venv venv
# Windows:  venv\Scripts\activate
# Linux/Mac: source venv/bin/activate
pip install -r requirements.txt
```

Si tienes instalado un paquete llamado `telebot` (distinto de `pyTelegramBotAPI`) puede dar errores raros. En ese caso: `pip uninstall -y telebot` y vuelve a instalar los requisitos.

## 2. Crear el bot de Telegram

1. En Telegram abre **@BotFather** y escribe `/newbot`.
2. Sigue los pasos y copia el **token** que te entrega.
3. Si lo quieres usar en un grupo, agrega el bot al grupo.

## 3. Preparar Google Sheets

1. Crea una hoja de cálculo de Google llamada exactamente **`bot-factura`**. El bot escribe en la **primera** pestaña.
2. Pon estos encabezados en la fila 1 (10 columnas, en este orden):

   `BOLETA | FECHA | ORIGEN | JEFE | INICIO | FINAL | DESTINO | TRAYECTO | PEAJE | TOTAL`

3. En <https://console.cloud.google.com> crea un proyecto y habilita **Google Sheets API** y **Google Drive API**.
4. En *IAM y administración > Cuentas de servicio* crea una cuenta de servicio, entra a ella > pestaña *Claves* > *Agregar clave* > **JSON**. Se descarga un archivo `.json`.
5. Guarda ese archivo en la carpeta del proyecto como `bot-factura.json` (está en `.gitignore`, no se sube a GitHub).
6. Abre la hoja `bot-factura` > *Compartir* > pega el correo de la cuenta de servicio (termina en `...iam.gserviceaccount.com`) con permiso de **Editor**.

## 4. API key de Gemini (gratis)

1. Entra a <https://aistudio.google.com/apikey> con tu cuenta de Google.
2. *Create API key* y copia la clave.

El nivel gratuito tiene límite diario de peticiones; para pocas fotos al día alcanza. En el plan gratuito Google puede usar las imágenes para mejorar sus modelos: no subas vales con datos que no quieras compartir.

## 5. Configurar el archivo `.env`

Copia `.env.example` como `.env` y completa los valores:

```bash
cp .env.example .env      # Windows: copy .env.example .env
```

| Variable | Valor |
|---|---|
| `TELEGRAM_BOT_TOKEN` | El token del paso 2 |
| `GOOGLE_CREDENTIALS_FILE` | `bot-factura.json` |
| `GEMINI_API_KEY` | La clave del paso 4 |
| `SIN_PROXY` | `1` (bórralo solo en una cuenta gratuita de PythonAnywhere, que exige el proxy `proxy.server:3128`) |

En Windows, cuidado: el Bloc de notas puede guardarlo como `.env.txt`; debe llamarse solo `.env`.

## 6. Ejecutar

```bash
python main.py
```

Debe mostrar `Bot activo y escuchando...`. Manda una foto al bot en Telegram. El bot funciona mientras el proceso siga abierto (modo *polling*); para tenerlo 24/7 hay que dejarlo corriendo en un servidor.

## Cómo se lee el vale (foto)

Foto recomendada: vale completo, bien iluminado, de frente, sin sombras ni reflejos. Si algún dato no se puede leer con seguridad, el bot lo deja vacío (aparece como `?`) en vez de inventarlo.

| Campo | De dónde sale en el vale | Formato guardado |
|---|---|---|
| BOLETA | Número impreso en rojo (N°) | Texto con ceros: `000686` |
| FECHA | Casilla "FECHA" | `DD/MM/AAAA` (`21/9/26` → `21/09/2026`) |
| ORIGEN | Primer "DE:" de la tabla RUTAS | Texto |
| DESTINO | Lugar de llegada ("A:") | Texto; si se parece a un nombre de la tabla de distancias, se usa ese nombre |
| INICIO | "HORA INICIO" | `HH:MM` en 24 horas |
| FINAL | "FINAL" | `HH:MM` en 24 horas |
| PEAJE | "PEAJE Y/O ESTAC." | Número (vacío si no hay) |
| TOTAL | "TOTAL TARIFA S/" | Número |

También se lee el campo EMPRESA, solo para ayudar a encontrar la distancia cuando el destino no coincide; no se guarda.

Datos que **no** salen de la foto:

- **JEFE**: se elige el área con un botón y el bot escribe el jefe de esa área según `JEFES` en `config.py`.
- **TRAYECTO**: distancia en km según el destino (`DISTANCIAS` en `config.py`). *Solo IDA* = km de la tabla; *IDA y VUELTA* = km × 2. Si el destino no está en la tabla, queda vacío. La búsqueda ignora mayúsculas y tildes y tolera pequeños errores de lectura.

Ejemplo (vale 000686, área Comercial, Solo IDA):

```
000686 | 21/09/2026 | Jesus Maria | JUAN | 11:00 | 12:30 | Textimax | 12 | (vacío) | 34
```

## Formato de texto (respaldo, sin foto)

Un mensaje con una línea por dato; debe contener las palabras "Boleta" y "Fecha":

```
Boleta 000686
Fecha 21/09/2026
Jesus Maria
Jefe JUAN
Inicio 11:00
Final 12:30
Textimax
Ida y vuelta
Peaje 0
Total 34
```

- Líneas que empiezan con: Boleta, Fecha, Jefe, Inicio, Final, Total, Peaje.
- Una línea que contenga "ida" o "vuelta" se guarda como TRAYECTO (ojo: "Avenida" también contiene "ida").
- La primera línea que no sea ninguna de las anteriores es el ORIGEN y la siguiente el DESTINO.
- En este modo se guarda lo escrito tal cual, sin calcular nada.

## Personalizar (`config.py`)

| Variable | Para qué |
|---|---|
| `JEFES` | Área → jefe. Cada clave es el texto de un botón de área. |
| `DISTANCIAS` | Destino → km (solo ida). Agrega aquí tus destinos. |
| `IDA_Y_VUELTA` | Multiplicador para viajes de ida y vuelta (por defecto 2). |
| `MODELO_GEMINI` | Modelo que lee la foto. Si da error 404 de modelo no disponible, cámbialo por uno vigente de <https://ai.google.dev/gemini-api/docs/models>. |

## Estructura

| Archivo | Contenido |
|---|---|
| `main.py` | El bot: recibe fotos y texto, maneja los botones y escribe en Google Sheets |
| `vision.py` | Llamada a Gemini que convierte la foto en JSON |
| `logica.py` | Armado de la fila, búsqueda de distancias y resumen |
| `config.py` | Datos editables (jefes, distancias, modelo) |
| `.env.example` | Plantilla de variables de entorno |

## Problemas frecuentes

- **`Invalid JWT Signature`**: la clave `bot-factura.json` fue revocada o es de otra cuenta. Genera una nueva (paso 3) y comparte la hoja con ese correo como editor.
- **`404 NOT_FOUND ... model no longer available`**: cambia `MODELO_GEMINI`.
- **`503 UNAVAILABLE`**: Gemini está saturado; reenvía la foto más tarde o prueba un modelo `flash-lite`.
- **`KeyError: 'TELEGRAM_BOT_TOKEN'`**: no se encontró el `.env` (revisa que no se llame `.env.txt`).
- **Los botones dicen "Este vale ya no está disponible"**: el bot se reinició entre la foto y la confirmación. Reenvía la foto.

## Seguridad

Nunca subas `.env` ni `bot-factura.json`: ya están en `.gitignore`. Si alguna vez se publicó un token o una clave, revócala (BotFather `/revoke`, y en Google Cloud elimina la clave de la cuenta de servicio) y genera una nueva.

## Licencia

[MIT](LICENSE)
