# Hermes: integración con Telegram y OpenAI

Última verificación: 7 de agosto de 2026 (UTC).

## Resumen

SWIP tiene un agente Hermes conectado a Telegram. Telegram funciona como canal de entrada y salida, mientras que Hermes usa la API de OpenAI para generar las respuestas.

Flujo operativo:

```text
Usuario en Telegram
        ↓
Bot @Pandocyberbot
        ↓
Contenedor Docker hermes-agent
        ↓
API de OpenAI (modelo configurado)
        ↓
Respuesta enviada a Telegram
```

## Infraestructura actual

- Contenedor: `hermes-agent`
- Imagen: `nousresearch/hermes-agent:latest`
- Bot de Telegram: `@Pandocyberbot`
- Proveedor del modelo: `openai-api`
- Endpoint: `https://api.openai.com/v1`
- Modelo verificado: `gpt-5.6-sol`
- Directorio de datos dentro del contenedor: `/opt/data`
- Volumen persistente Docker: `hermes-agent-data`
- Configuración principal: `/opt/data/config.yaml`
- Variables privadas: `/opt/data/.env`
- Logs de Hermes: `/opt/data/logs/`
- Sesiones y volcados de diagnóstico: `/opt/data/sessions/`

El volumen persistente evita que la configuración y las sesiones desaparezcan al recrear el contenedor.

## Variables necesarias

La integración depende al menos de estas variables en `/opt/data/.env`:

```dotenv
OPENAI_API_KEY=...
TELEGRAM_BOT_TOKEN=...
TELEGRAM_ALLOWED_USERS=...
TELEGRAM_HOME_CHANNEL=...
```

También existe `SERPER_API_KEY` para las funciones de búsqueda del agente, pero no es necesaria para que Telegram reciba mensajes o para que OpenAI genere una respuesta.

Nunca se deben copiar valores reales de estas variables a Git, documentación, tickets o mensajes. Solo deben permanecer en el almacenamiento privado del servidor.

## Diagnóstico del 7 de agosto de 2026

El bot dejó de responder porque la cuenta u organización asociada a `OPENAI_API_KEY` no tenía créditos disponibles. Hermes recibió la solicitud e intentó llamar tres veces a OpenAI, pero la API respondió:

```text
You have no credits remaining. Add credits to continue using the API.
```

La integración de Telegram no era la causa principal:

- El contenedor estaba activo y sin reinicios.
- El token del bot era válido.
- La API de Telegram respondía correctamente a `getMe`.
- Telegram identificaba el bot como `@Pandocyberbot`.
- No había actualizaciones pendientes.
- No había webhook configurado; Hermes utiliza conexión directa/long polling.

También apareció un `httpx.ReadError` temporal al conectar con Telegram, seguido por el mecanismo automático de reconexión. La conexión posterior se verificó correctamente.

Durante el arranque apareció una advertencia sobre una configuración antigua, pero el archivo activo terminó con `_config_version: 33`; por tanto, esa advertencia no fue el bloqueo de la respuesta.

## Comprobaciones rápidas

Estado del contenedor:

```bash
docker ps --filter name=hermes-agent
docker inspect hermes-agent --format '{{.State.Status}} restarts={{.RestartCount}}'
```

Últimos logs:

```bash
docker logs --tail 300 hermes-agent
```

Buscar errores importantes sin imprimir credenciales:

```bash
docker logs --tail 500 hermes-agent 2>&1 \
  | grep -Ei 'credits|billing|API call failed|Telegram network|ReadError'
```

Comprobar que las variables existen sin revelar sus valores:

```bash
docker exec hermes-agent sh -lc \
  "grep -E '^(OPENAI_API_KEY|TELEGRAM_BOT_TOKEN|TELEGRAM_ALLOWED_USERS|TELEGRAM_HOME_CHANNEL)=' /opt/data/.env | sed 's/=.*$/=<configurada>/'"
```

## Recuperación cuando el bot no responde

1. Confirmar que `hermes-agent` está activo.
2. Revisar los logs y distinguir si el error viene de Telegram o del proveedor del modelo.
3. Si aparece `You have no credits remaining`, agregar crédito a la organización de OpenAI correspondiente o sustituir `OPENAI_API_KEY` por una clave con facturación activa.
4. Confirmar que el proyecto y la organización de esa clave tienen acceso al modelo configurado.
5. Reiniciar el contenedor después de cambiar credenciales o configuración:

   ```bash
   docker restart hermes-agent
   ```

6. Enviar un mensaje corto al bot y observar los logs:

   ```bash
   docker logs --since 5m -f hermes-agent
   ```

## Interpretación de fallos comunes

| Mensaje en logs | Causa probable | Acción |
|---|---|---|
| `You have no credits remaining` | La organización de OpenAI no tiene saldo | Agregar crédito o cambiar la clave |
| `401` o `invalid_api_key` de OpenAI | Clave incorrecta, revocada o mal cargada | Sustituir `OPENAI_API_KEY` |
| `model_not_found` o acceso denegado | La clave no tiene acceso al modelo | Cambiar modelo o habilitar acceso |
| `Unauthorized` de Telegram | Token inválido o revocado | Regenerar `TELEGRAM_BOT_TOKEN` con BotFather |
| `httpx.ReadError` de Telegram | Corte de red temporal | Esperar la reconexión y verificar conectividad |
| El bot ignora a una persona | Usuario fuera de la lista permitida | Revisar `TELEGRAM_ALLOWED_USERS` |

## Criterio de funcionamiento correcto

La integración se considera sana cuando:

- Telegram reconoce el bot y acepta su token.
- Hermes recibe el mensaje del usuario autorizado.
- OpenAI devuelve una respuesta sin errores de autenticación, acceso o facturación.
- Hermes publica esa respuesta en el mismo chat de Telegram.

