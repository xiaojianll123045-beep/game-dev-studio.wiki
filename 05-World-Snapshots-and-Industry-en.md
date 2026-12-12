# World snapshots and industry interfaces

[Back to contents](Mod-en)

## World snapshots

| GDScript | Description |
| --- | --- |
| `world_snapshot_api_version()` | Envelope version, currently `1` |
| `world_snapshot_domains()` | Recognized query domains |
| `world_snapshot(domain, subject_id = "")` | Returns a dictionary |

The reply always contains `schema`, `domain`, `subject_id` and `status`. When `status` is `ok` it also contains `source`, `month`, `data_schema` and `data`. Other statuses: `not_ready` (the career is still initializing; query again later), `unavailable`, `not_found`, `unknown_domain`. On older builds check `bridge.has_method("world_snapshot")` first.

| Domain | `subject_id` | Contents |
| --- | --- | --- |
| `world_tech` | empty or a tech ID | With an empty ID returns `ids`. With a tech ID returns `known`, `prerequisites`, `available`, `player_has_acquired`; adds `tech_domain`, `historical_source`, `loc_key`, `historical_year`, `historical_month` when a built-in catalog entry exists, and `origin` when evidence exists |
| `career_calendar` | empty | `start_year`, `year`, `kind` (`industry` or `legacy`) |
| `basic_insurance` | empty, `legal`, `cyber` | `policies`; `expiry_month` while active |
| `opening` | empty or a region ID | Opening snapshot, starting funds and the selected region |
| `climate` | empty, a region ID, `room/<number>` | Business day, monthly normals, outdoor and room temperature and occupancy; `weather_event` during the public forecast window |
| `economy` | empty or a region ID | `not_ready` before the first release; `indicators_json` is a JSON string of regional indicators |
| `insurance` | `product/<id>`, `policy/<id>` | Perils, rates, limits, deductibles, policy period and claims |
| `building_preset` | `catalog/<id>`, `blueprint/<uuid>` | Building presets and blueprint packages |
| `workstation` | `model/<id>`, `part/<id>` | Computer model and part catalog, prerequisites and availability |

C# extensions use `ModAPI.GetWorldSnapshot(domain, subjectId)`.

## Industry career interfaces

| Method | Returns |
| --- | --- |
| `industry_campus_summary()` | Campus snapshot: `book_nav`, `floor_count`, `preferred_build_freedom_tier`, `divisions` (seats, crowding, facilities, collaboration, amenities, upkeep, connectivity), plus regional data indexed by `NA`, `EU`, `EA` and `EM` |
| `industry_economy_indicators(region)` | JSON string of the latest closed regional indicators, or `"{}"` when invalid |
| `industry_competitors()` | Array of registered rival companies: `company_id`, `name`, `tier`, `archetype`, `strategy_month_phase`; adds `office_leases` and related fields once leases exist |
| `industry_runtime_fee_preview(engine_slot)` | `can_apply`, `customer_count`, `active_installs`, `amount` |
| `industry_runtime_fee_receipt()` | The retroactive-fee receipt, or an empty dictionary before one exists |
| `industry_exploration_quotas()` | `board_kpi_locked`, `cap`, and each division's `configured` and `effective` share |

Read these after the career initializes or a save finishes loading; use `call_deferred` in `OnLoad` for the first call. When a mod save refers to a rival company, store its `company_id`.

## Studio extension interfaces

| Method | Description |
| --- | --- |
| `studio_session_ready()` | Whether the bridge is bound to a live session |
| `studio_register_desktop_app(id, name_zh, name_en, open)`, `studio_register_localized_app(...)` | Register a studio desktop app |
| `studio_register_panel(id, surface, render)` | Add content to the `more`, `project`, `sales` or `calendar` surfaces; the renderer receives `(parent, project)` |
| `studio_open_panel(title)`, `studio_close_panel(content)`, `studio_page_tutorial(page, id, title, instructions)` | Create or close game windows; register a replayable page tutorial |
| `studio_on_restore(id, restore)`, `studio_queue_notice(id, title, text, action, pending, resolve, important)` | Post-load callbacks; de-duplicated notices where important ones open a pausing modal |
| `studio_claim_profile_event(id)` | Claim a once-per-profile global event |
| `studio_spend(amount, category, detail, reason)`, `studio_last_operating_cost()` | Book a cashbook expense; last month's payroll and rent |
| `studio_games(released)`, `studio_rival_releases()`, `studio_rival_calendar()` | Project and rival release snapshots |
| `studio_set_launch_price(id, expected, price)` | Change the launch price of an unreleased premium title; `expected` must equal the current price |
| `studio_quote_sales_advance(id)`, `studio_advance_sales(id, expected)`, `studio_sales_pending(id)` | Settle receivables early at a 10% discount |
| `audio_set_studio_bgm(tracks, finished)`, `audio_set_menu_bgm(track)` | Replace the soundtrack |
| `dlc_api_version()`, `dlc_host_version()`, `dlc_interfaces()` | Host capability queries |
