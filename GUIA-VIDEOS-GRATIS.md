# Guía: hacer vídeos gratis con FreeLLMAPI

FreeLLMAPI junta los planes gratuitos de varios proveedores de IA detrás de una sola API.
Para vídeo tiene el endpoint `POST /v1/videos/generations`. Ese endpoint prueba los
proveedores de vídeo que tengas configurados y, si uno falla o se queda sin cupo, pasa
al siguiente. Al final te devuelve un archivo **MP4**.

> **Aviso:** son planes gratuitos con cupos pequeños (diarios o mensuales). Valen para
> probar y para unos cuantos vídeos, no para producir en cantidad. La calidad suele estar
> por debajo de servicios de pago como Higgsfield.

---

## 1. Los proveedores de vídeo que admite

Según el código (`server/src/services/media.ts`, `VIDEO_PLATFORMS`), son seis:

| Proveedor | ¿Necesita clave? | Qué te da gratis | Dónde sacar la clave |
|---|---|---|---|
| **Hugging Face Spaces** (`hfspaces`) | **No** (funciona sin clave; una clave opcional da más margen) | Tiempo de GPU diario compartido, en Spaces públicos | https://huggingface.co/settings/tokens |
| **NovAI** (`novai`) | Sí | Cupo **diario** gratis de chat y vídeo | https://aiapi-pro.com |
| **Apify** (`apify`) | Sí (token) | Crédito **mensual** del plan Free, compartido entre vídeo, imagen y embeddings | https://console.apify.com/settings/integrations |
| **Hugging Face Router** (`huggingface`) | Sí (token) | Unos **0,10 $ al mes** de crédito en el plan gratuito | https://huggingface.co/settings/tokens |
| **Pollinations** (`pollinations`) | Sí | Capacidad compartida que se recarga sola | https://enter.pollinations.ai |
| **Varosity** (`varosity`) | Sí | **1,50 $ de crédito inicial, una sola vez** (no se recarga) | https://varosity.ai/app/keys/api-keys |

**Por dónde empezar:**
1. **Hugging Face Spaces**: no hace falta registrarse. Al instalar, FreeLLMAPI activa solo los proveedores que no piden clave.
2. **NovAI** y **Apify**: se recargan cada día o cada mes, así que son los que más vídeos dan a la larga.
3. **Hugging Face Router** y **Pollinations**: como refuerzo.
4. **Varosity**: solo si quieres gastar el crédito de regalo.

**Consejos para las claves:**
- **Hugging Face:** crea un token *fine-grained* desde una cuenta personal gratuita, sin organizaciones y sin permisos de repositorio. Basta con el permiso para llamar a la inferencia. El propio programa rechaza tokens con más privilegios para Spaces.
- No compartas nunca tus claves con nadie, tampoco en un chat. Se meten solo en el panel de FreeLLMAPI, que las guarda cifradas.

---

## 2. Instalar FreeLLMAPI (en tu ordenador)

Elige **una** de estas opciones.

### Opción A — App de escritorio (la más fácil)
- **Windows:** desde la [Microsoft Store](https://apps.microsoft.com/detail/9PBN6G8K2B7F).
- **macOS / Windows (instalador):** desde [Releases](https://github.com/tashfeenahmed/freellmapi/releases/latest).
- También hay app para **Android** ([Google Play](https://play.google.com/store/apps/details?id=co.freellmapi.app)) e **iPhone** ([App Store](https://apps.apple.com/app/id6804648934)).

### Opción B — Docker (macOS / Linux / WSL)
Necesitas tener **Docker** instalado.

```bash
git clone https://github.com/cris2977/freellmapi.git
cd freellmapi
ENCRYPTION_KEY="$(openssl rand -hex 32)"
printf "ENCRYPTION_KEY=%s\nPORT=3001\n" "$ENCRYPTION_KEY" > .env
docker compose up -d
```

En **Windows con PowerShell**:

```powershell
git clone https://github.com/cris2977/freellmapi.git
cd freellmapi
$Bytes = New-Object Byte[] 32
[Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($Bytes)
$ENCRYPTION_KEY = -join ($Bytes | ForEach-Object { "{0:x2}" -f $_ })
"ENCRYPTION_KEY=$ENCRYPTION_KEY`nPORT=3001" | Out-File -Encoding utf8 .env
docker compose up -d
```

> Guarda el archivo `.env`: la `ENCRYPTION_KEY` es la que cifra tus claves. Si la pierdes,
> tendrás que volver a meterlas todas.

---

## 3. Configurarlo

1. Abre **http://localhost:3001** en el navegador.
2. **Crea tu cuenta.** Es la primera vez y en tu propio ordenador, así que no pide código.
3. Ve a la página **Keys**:
   - Activa **Hugging Face Spaces**, que no lleva clave. Si sale un aviso de "proveedores sin clave disponibles", pulsa **Enable**.
   - Añade las claves de **NovAI**, **Apify**, etc. (tabla de arriba).
4. Ve a **Models → Video** y comprueba que hay modelos de vídeo activados.
5. Copia tu **clave unificada**. Aparece arriba en la página **Keys** y empieza por `freellmapi-...`.

---

## 4. Generar un vídeo

Desde una terminal (cambia la clave por la tuya):

```bash
curl http://localhost:3001/v1/videos/generations \
  -H "Authorization: Bearer freellmapi-TU-CLAVE" \
  -H "Content-Type: application/json" \
  -d '{"model":"auto","prompt":"un amanecer sobre un lago tranquilo, estilo cinematográfico","duration":6}' \
  --output video.mp4
```

El vídeo se guarda como `video.mp4` en la carpeta donde estés.

**Opciones que puedes añadir en el JSON** (dependen del proveedor y del modelo):

| Campo | Para qué sirve |
|---|---|
| `prompt` | Descripción del vídeo (obligatorio). Suele salir mejor en inglés. |
| `model` | `auto` (por defecto) o un modelo concreto de **Models → Video**. |
| `duration` | Duración en segundos. |
| `aspect_ratio` | `"16:9"` horizontal, `"9:16"` vertical (TikTok, Reels). |
| `image` | Imagen de partida para animarla. |
| `seed` | Número para repetir el mismo resultado. |
| `audio` | Pedir audio, si el modelo lo admite. |

En las cabeceras de la respuesta, `X-Provider` y `X-Model` dicen qué proveedor y qué modelo hicieron el vídeo.

---

## 5. Problemas habituales

| Error | Qué significa | Qué hacer |
|---|---|---|
| **504** | El vídeo tardó más de **5 minutos** (es el límite) | Prueba con menos duración o vuelve a intentarlo más tarde. |
| **429** | Se acabó el cupo gratis de un proveedor | Espera a que se recargue (diario o mensual) o añade otro proveedor. |
| **503** | Ningún proveedor de vídeo tiene una clave que funcione | Revisa las claves en **Keys** y los modelos en **Models → Video**. |
| **401** | La clave unificada está mal | Copia otra vez la clave `freellmapi-...` de la página **Keys**. |
| La página no carga | El servidor no está arrancado | `docker compose ps` y `docker compose logs freellmapi`. |

- **No cierres la terminal mientras genera.** Si cortas la petición, el servidor cancela el trabajo.
- Las versiones gratuitas reciben los modelos nuevos con 30 días de retraso respecto a la versión Premium (19 $/año). **No hace falta pagar** para usar lo que ya está en el catálogo.

---

## 6. Condiciones de uso

El propio proyecto avisa de que es para **uso personal y experimentar**, no para producción.
Cada proveedor tiene sus condiciones, que aceptas al crear tu cuenta, y se siguen
aplicando aunque las peticiones pasen por FreeLLMAPI.
