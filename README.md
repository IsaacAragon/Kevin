# Kevin

Reduce el tiempo de revisión de solicitudes de soporte y dirige la atención del equipo a los casos más importantes y críticos desde el primer momento, sin depender de internet ni pagar por APIs en la nube.

Kevin lee cada solicitud, le pone prioridad, categoría y motivo, y la asigna a la persona de esa especialidad con menos casos abiertos. Todo corre en local con Docker: el modelo, el flujo y la base de datos.

![Tablero de Kevin](docs/dashboard.png)

## Origen

Kevin nació en el Hackday BorTex 2026 de Boreal Labs (Reto 01, Triage Ops), hecho por el equipo «Lo hice con IA». [Presentación](docs/kevin-triage-ops.pdf).

El reto planteaba el caso de una consultora que recibe más de 100 solicitudes diarias: revisarlas a mano hace perder clientes críticos, y depender de IA en la nube resulta caro y se detiene cuando cae la red. La meta era armar un sistema local y automatizado para analizar, clasificar y priorizar los casos críticos al instante sin conexión a internet.

<p align="left">
  <img src="docs/boreal-labs.jpg" alt="Boreal Labs" height="64" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/hackday-bortex-2026.png" alt="Hackday BorTex 2026" height="64" />
</p>

## Autores

- [Isaac Aragon](https://github.com/IsaacAragon)
- [Enrique Solis](https://github.com/esolisdev)
- [Joshua Vilchez](https://github.com/jvilchezDev)

## Cómo funciona

1. La solicitud entra por el formulario de n8n o por `POST /webhook/triage`.
2. n8n la guarda en PostgreSQL y le pasa el texto a `kevin-qwen` (Qwen3.5 2B Q4) en Ollama.
3. El modelo devuelve prioridad, categoría y motivo.
4. Se asigna el caso y se crea la notificación. Todo se ve en el tablero.

Si el modelo no responde, el caso entra igual y queda en «Para revisar a mano». Cuando alguien corrige un caso, las últimas correcciones entran al prompt como ejemplos.

![Flujo de n8n](docs/n8n-workflow.png)

## Levantarlo

Hace falta Docker con unos 5 GB de RAM disponibles.

```bash
docker compose up -d --build
```

Con GPU NVIDIA:

```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up -d --build
```

La primera vez descarga unos 2 GB del modelo. Al arrancar, la primera solicitud carga el modelo y puede tardar más de un minuto; después, con GPU, responde en 1 a 2 s. Solo con CPU, cada solicitud puede tardar más de 60 s; como el endpoint espera 12 s, responde `degraded: true`.

| Servicio | URL |
|---|---|
| Tablero | http://localhost:8000 |
| Formulario | http://localhost:5678/form/kevin |
| API | http://localhost:8080/webhook/triage |
| n8n | http://localhost:5678 |

```bash
curl -X POST http://localhost:8080/webhook/triage -H "Content-Type: application/json" -d '{"id":"T-1","message":"Me cobraron doble el recibo"}'
```

La contraseña de Postgres es `kevin` por defecto. Para cambiarla, copia `.env.example` a `.env` antes del primer arranque. El tablero y la API no tienen autenticación: son para uso local.

## Resultados

| Métrica | Resultado |
|---|---|
| Prioridad correcta | 63 de 67 (94 %) |
| Críticos detectados | 9 de 9, sin falsos críticos |
| Solicitudes clasificadas | 67 de 67 |

Es una muestra de 1 de cada 3 tickets del dataset de estrés del hackday, enviada por el formulario. El detalle por ticket está en [docs/bench-67.md](docs/bench-67.md).

## Estructura

| Carpeta | Contenido |
|---|---|
| `triage/` | API: reenvía a n8n, junta duplicados y responde aunque el modelo falle |
| `workflows/` | Workflows de n8n |
| `ollama/` | Modelfile de `kevin-qwen` |
| `db/` | Esquema y datos de prueba |
| `web/` | Tablero (FastAPI) |
| `docs/` | Capturas, logos, presentación y pruebas |
