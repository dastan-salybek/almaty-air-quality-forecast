## Интерфейс

- [Навигация диаграммасы (PNG)](docs/ui/navigation.png)
- [Навигация диаграммасы (Draw.io)](docs/ui/navigation.drawio)
- [Интерфейсті бағалау](docs/ui/evaluation.md)

### Экран макеттері
- [01 — Кіру (Login)](docs/ui/screens/01-login.png)
- [02 — Басты бет (Home)](docs/ui/screens/02-home.png)
- [03 — Өлшемдер тізімі (List)](docs/ui/screens/03-list.png)
- [04 — Болжам сұрау формасы (Forecast Form)](docs/ui/screens/04-form.png)
- [05 — Қате хабарламалары және alt [деректер жоқ] (Form Error)](docs/ui/screens/05-form-error.png)
- [06 — Болжам және қауіп деңгейі (Forecast)](docs/ui/screens/06-forecast.png)
- [07 — Денсаулық профилі (Profile)](docs/ui/screens/07-profile.png)

### Түстер кестесі (`forecasts.risk_level`)

| Мән (`risk_level`) | Түс атауы | HEX коды | Мағынасы |
| :--- | :--- | :--- | :--- |
| `төмен` | Жасыл | `#28A745` | Ауа сапасы қауіпсіз, шектеу жоқ |
| `орташа` | Сары | `#FFC107` | Сезімтал топтарға сақтық шаралары қажет |
| `жоғары` | Қызыл | `#DC3545` | Денсаулыққа қауіпті, далада болуды шектеу керек |

### Сәйкестік кестесі

| Экран | Талап | Кесте (`schema.sql`) | Бағандар |
| :--- | :--- | :--- | :--- |
| 01 — Кіру | Жүйеге кіру | `users` | `email` |
| 02 — Басты бет | 1, 8 | `districts`, `measurements` | `name`, `aqi`, `pm25` |
| 03 — Өлшемдер тізімі | 5 | `measurements`, `districts` | `district_id`, `measured_at`, `pm25`, `aqi` |
| 04 — Болжам сұрау формасы | 3, 6 | `forecasts`, `districts`, `ml_models` | `district_id`, `forecast_time`, `model_id` |
| 05 — Қате хабарламалары (`alt [деректер жоқ]`) | 3, 6 | `measurements`, `forecasts` | `district_id` (деректер жоқ), `forecast_time` (бос өріс) |
| 06 — Болжам және қауіп | 2, 3 | `forecasts`, `districts` | `district_id`, `forecast_time`, `pm25_value`, `risk_level` |
| 07 — Денсаулық профилі | 4 | `users`, `health_conditions`, `user_health_conditions` | `user_id`, `condition_id`, `name` |

## Құжаттама
- [Activity: ауа сапасының болжамын көру](docs/analysis/activity-view-air-forecast.png)
- [Sequence: ауа сапасының болжамын көру](docs/analysis/sequence-view-air-forecast.png)
- [Context DFD](docs/analysis/dfd-context.png)
- [DFD 0-деңгей](docs/analysis/dfd-level0.png)
- [DFD 1-деңгей](docs/analysis/dfd-level1.png)
- [ERD](docs/database/erd.png)
- [SQL схема](docs/database/schema.sql)
- [Сұраныс нәтижесі](docs/database/query-results.png)