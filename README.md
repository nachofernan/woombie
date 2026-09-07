# Woombi — Prode Mundial 2026

Backend de un sistema de pronósticos deportivos (prode) para el Mundial de Fútbol 2026, construido como API REST pura pensada para ser consumida por un frontend externo, más un panel de administración para gestionar el torneo en producción.

Este repositorio contiene **solo el backend**: la API que consume la app cliente (desarrollada por otro integrante del equipo) y el panel de administración interno. No expone vistas públicas propias más allá de la documentación.

## Qué resuelve

Un prode tradicional escala mal cuando el torneo tiene fases eliminatorias: los cruces se arman en base a resultados que todavía no existen, los puntos deberían valer distinto según lo avanzado del torneo, y hay que sostener el pronóstico de campeón durante meses sin que pierda sentido. Este proyecto está armado alrededor de esos tres problemas:

- **Fixture con cruces dinámicos**: los partidos de eliminatorias no tienen equipos cargados de antemano — se resuelven solos cuando termina el partido del que dependen (`home_source_match_id` / `away_source_match_id` + si corresponde el ganador o el perdedor).
- **Puntaje que escala por fase**: acertar un resultado en la fase de grupos no vale lo mismo que acertarlo en una semifinal. Los valores están centralizados en [`config/prode.php`](config/prode.php) en vez de estar hardcodeados.
- **Pronóstico de campeón con bonus decreciente**: para que siga siendo una decisión relevante durante todo el campeonato y no solo el primer día.

## Stack

- **Laravel 12** / PHP 8.2
- **Laravel Sanctum** — autenticación por token para la API
- **Filament 3** — panel de administración
- **Resend** — envío de mails transaccionales
- **Bot de Telegram** (integración propia vía `TelegramService`) — notificación de puntos al usuario cuando se cierra un partido
- **Pest** — testing
- SQLite por defecto en desarrollo (configurable a MySQL/Postgres)

## Arquitectura

```
app/
├── Http/Controllers/Api/   # Controladores de la API (stateless, todo vía Sanctum)
├── Models/                 # Team, Matche, TournamentGroup, Prediction, User, Group
├── Observers/               # MatcheObserver: resuelve cruces y calcula puntos al cerrar un partido
│                             # UserObserver: crea las predicciones vacías del fixture al registrarse
├── Services/                # TelegramService
├── Filament/Resources/      # Paneles admin: partidos, grupos, usuarios
└── Console/Commands/        # Comandos de operación del torneo (ver abajo)
```

El corazón del sistema es `App\Observers\MatcheObserver`: cuando un partido pasa a `finalizado` desde el panel de administración, dispara en cascada la resolución de los próximos cruces de eliminatorias y el recálculo de puntos de todas las predicciones asociadas a ese partido — sin necesidad de un job ni un comando manual.

## Features principales

- **API REST completa** para equipos, partidos (por grupo o por fase), predicciones, grupos de amigos (torneos privados con código de invitación) y leaderboard, documentada endpoint por endpoint en [`docs/ApiDocumentation.md`](docs/ApiDocumentation.md).
- **Grupos de amigos**: torneos privados dentro del prode general, con tabla de posiciones propia, invitación por código o por mail, y administración de miembros.
- **Sistema de puntos automático**, acumulativo por componente (score local, score visitante, resultado, bonus de "quién pasa" en eliminatorias) y con valores que escalan por fase — detalle completo y justificación de cada decisión en [`docs/PuntajeDocumentacion.md`](docs/PuntajeDocumentacion.md).
- **Pronóstico de campeón** con bonus escalonado (50 / 30 / 10 puntos) según cuándo fue el último cambio, bloqueado a partir de semifinales.
- **Panel de administración en Filament** para cargar resultados de partidos, gestionar grupos y equipos, y administrar usuarios sin tocar la base de datos directamente.
- **Notificaciones por Telegram**: cada usuario puede vincular su cuenta a un bot propio y recibe un mensaje con los puntos obtenidos apenas se cierra un partido.
- **Comandos artisan de operación del torneo**:
  - `prode:simular` — simula resultados aleatorios para partidos pendientes (con `--reset` para volver el torneo al estado inicial), útil para probar el flujo completo sin esperar partidos reales.
  - `prode:cargar-prediccion` — carga o corrige a mano la predicción de un usuario puntual, saltando el bloqueo por `match_date`.
  - `prode:reordenar-cruces` — reordena las referencias de cruces eliminatorios si cambia la estructura del fixture (con `--dry-run`).

## Sistema de puntos (resumen)

| Fase | Score exacto (c/u) | Resultado correcto | Bonus "quién pasa" | Máximo por partido |
|---|---|---|---|---|
| Grupos (1–72) | +1 | +3 | — | 5 |
| 16avos / Octavos / Cuartos (73–100) | +2 | +4 | +2 | 10 |
| Semis / 3er puesto / Final (101–104) | +3 | +5 | +2 | 13 |

Más el bonus de campeón (50 / 30 / 10 puntos según cuándo se fijó el pronóstico). El detalle de cálculo, los cortes de fase y el razonamiento detrás de cada valor están en [`docs/PuntajeDocumentacion.md`](docs/PuntajeDocumentacion.md).

## Documentación

- [`docs/ApiDocumentation.md`](docs/ApiDocumentation.md) — referencia completa de la API (auth, endpoints, modelos de datos, códigos de error), pensada para que el equipo de frontend la consuma directamente. También descargable en runtime desde `/docs/ApiDocumentation.md`.
- [`docs/PuntajeDocumentacion.md`](docs/PuntajeDocumentacion.md) — sistema de puntos en detalle, con el porqué de cada decisión de diseño.
- [`docs/LogDocumentation.md`](docs/LogDocumentation.md) — bitácora de refactors y decisiones tomadas durante el desarrollo.

## Instalación

```bash
composer install
cp .env.example .env
php artisan key:generate

# Base de datos (SQLite por defecto)
touch database/database.sqlite
php artisan migrate --seed

npm install
npm run build

php artisan serve
```

El panel de administración queda disponible en `/admin` (requiere un usuario con acceso — crealo con `php artisan make:filament-user`). La raíz del sitio (`/`) redirige directamente ahí, ya que el frontend público se sirve por fuera de este proyecto.

Para tener datos de prueba realistas, `php artisan prode:simular` permite avanzar el torneo simulando resultados sin esperar partidos reales.

## Testing

```bash
php artisan test
```

Cobertura sobre autenticación, partidos, predicciones, grupos, usuarios y — especialmente — el `MatcheObserver`: exactitud de score, aciertos parciales, empates con definición por penales y el bonus de campeón.

## Créditos

Backend, modelado de datos, lógica de puntaje, API y panel de administración desarrollados por [Nacho Fernández](mailto:nachofernan@gmail.com). El frontend consumidor de esta API fue desarrollado de forma independiente por otro integrante del equipo.
