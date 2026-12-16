<p align="center">
  <img src="https://raw.githubusercontent.com/RaceFlowECI/.github/main/docs/architecture/img/logo-raceflow.png" alt="Logo de RaceFlow" width="220" />
</p>

# RaceFlow

> ⚠️ Estado: ***FINALIZADO*** Versión académica

**Salas de entrenamiento colaborativas en tiempo real para deportes de cronometraje**

Los atletas crean una sala o se unen con un código, comparten su posición GPS en vivo desde el navegador y siguen en un mapa y un ranking compartidos cómo va cada uno. Al terminar, la sesión queda en su historial.

[Despliegue](https://github.com/RaceFlowECI/.github/blob/main/docs/architecture/DESPLIEGUE.md) · [Arquitectura](https://github.com/RaceFlowECI/.github/blob/main/docs/architecture/EVOLUCION_ARQUITECTONICA.md) · Estado: estuvo desplegado en Azure; hoy el frontend no responde · Última verificación: 2026-12-15

## El problema

Quien entrena solo en ciclismo, atletismo o triatlón no tiene cómo ver en vivo dónde van los demás ni comparar tiempos con ellos durante la sesión: cada uno ve sus propios datos y la comparación llega después, si llega.

## La propuesta

Salas de entrenamiento a las que se entra con un código. Durante la sesión, cada atleta transmite su GPS desde el navegador, todos ven a todos en un mapa compartido, el ranking se recalcula al instante según el deporte y el grupo puede hablar por un chat de voz entre navegadores (WebRTC P2P). Al terminar, cada sesión queda guardada como historial.

## Arquitectura

```mermaid
flowchart LR
    U[Atleta] --> FE[raceflow-frontend]
    FE -->|REST| GW[raceflow-api-gateway]
    FE -->|WebSocket| RT[raceflow-realtime-service]
    GW -->|/api/auth| AU[raceflow-auth-service]
    GW -->|/api/rooms| RT
    RT -->|gRPC| AU
    RT --> RD[(Redis: caché del ranking)]
    RT -->|eventos de sala| MQ{{RabbitMQ}}
    MQ --> ME[raceflow-metrics-service]
    AU --> PGA[(PostgreSQL)]
    ME --> PGM[(PostgreSQL)]
    OB[raceflow-observability] -. métricas, logs y trazas .-> GW
```

Microservicios independientes, cada uno con su repositorio, su pipeline y, donde aplica, su propia base de datos. Las salas, las posiciones y el ranking viven en `raceflow-realtime-service`. Los diagramas C4 completos (contexto, contenedores y componentes del servicio de tiempo real) están en [`docs/architecture`](https://github.com/RaceFlowECI/.github/tree/main/docs/architecture).

### Decisiones clave

| Decisión | Por qué | Alternativa descartada |
|---|---|---|
| El WebSocket va directo a `raceflow-realtime-service`, sin pasar por el gateway | Proxiarlo añade una capa reactiva (buffering, timeouts, reconexión) que no aporta valor al alcance del proyecto | Enrutar también el WebSocket por Spring Cloud Gateway |
| `raceflow-realtime-service` consulta el perfil del usuario por gRPC a `raceflow-auth-service` | El servicio de tiempo real no confía en el nombre que manda el cliente: lo valida contra la fuente de verdad | Aceptar los datos del cliente, o RMI, que ata la comunicación interna a Java |
| El ranking se guarda en Redis como caché de mejor esfuerzo | Si Redis falla, se registra y el tiempo real sigue funcionando | Hacer de Redis la fuente de verdad de las salas |
| Escalado manual en App Service B3 | El autoescalado exige el plan Standard, que cuesta cerca del doble del crédito de estudiante | Plan Standard con reglas de autoescalado |

## Limitaciones conocidas

- El despliegue en Azure ya no está activo: el 2026-12-15 el frontend respondió 404.
- El escalado es manual: no hay reglas de autoescalado.
- Las salas viven en la memoria de cada instancia de `raceflow-realtime-service` (Redis solo guarda una copia del ranking): con varias réplicas, cada una vería solo sus propias salas.
- `raceflow-room-service` y `raceflow-session-service` son esqueletos: solo arrancan y exponen métricas. La gestión de salas está en `raceflow-realtime-service`; el historial de sesiones no tiene código todavía.
- Las instrucciones de demo local que había en este perfil usaban ramas *feature* ya integradas a `main`; cada repositorio explica hoy cómo ejecutarlo.

## Documentación

- Despliegue en Azure, pipelines y lecciones aprendidas: [DESPLIEGUE.md](https://github.com/RaceFlowECI/.github/blob/main/docs/architecture/DESPLIEGUE.md)
- Estilos de comunicación distribuida y decisiones de arquitectura: [EVOLUCION_ARQUITECTONICA.md](https://github.com/RaceFlowECI/.github/blob/main/docs/architecture/EVOLUCION_ARQUITECTONICA.md)
- Diagramas C4 y cómo editarlos: [docs/architecture](https://github.com/RaceFlowECI/.github/blob/main/docs/architecture/README.md)
- Guion de la demo: [DEMO_CHECKLIST.md](https://github.com/RaceFlowECI/.github/blob/main/docs/demo/DEMO_CHECKLIST.md) · Guía de defensa: [GUIA_DEFENSA.md](https://github.com/RaceFlowECI/.github/blob/main/docs/demo/GUIA_DEFENSA.md)
- Observabilidad (métricas, logs, trazas y alertas): [OBSERVABILIDAD.md](https://github.com/RaceFlowECI/raceflow-observability/blob/main/OBSERVABILIDAD.md)

## Autor

RODRIGO HUMBERTO GUALTERO MARTÍNEZ  
* [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC) → [juan.guayazan-c@mail.escuelaing.edu.co](mailto:juan.guayazan-c@mail.escuelaing.edu.co)

Arquitecturas de Software (ARSW - 101)  
Decanatura Ingeniería de Sistemas (ISIS)  
Ingeniería de Sistemas  
Escuela Colombiana de Ingeniería Julio Garavito  
2026-1  
