# Gameplay hooks (gameplay_hook)

[Back to contents](Mod-en)

## Registration and execution rules

```gdscript
func OnLoad(_game, bridge):
    var token = bridge.gameplay_hook("research.draw_price", "after", _half_price, 0)
    if token == 0:
        push_error("research.draw_price")

func _half_price(_point, _args, price):
    return int(price / 2.0)
```

`gameplay_points()` lists every interception point (currently 51 numeric rules and 44 monthly phases). `gameplay_hook(point, phase, callback, priority)` returns a positive token on success and `0` on failure; `gameplay_unhook(token)` removes a hook. Hooks at one point run by ascending priority, then registration order. The callback receives `(point, args, value)` where `args` is a copy of the call arguments.

Numeric points: `before` receives `null` and the first finite return value replaces the original calculation; `after` receives the current value and may replace it in turn; results are clamped to the point's range. Notification points are read-only and their return values are ignored. Monthly phases `month.<phase>`: a `before` callback returning `false` skips the phase's original logic, and `after` receives whether it ran. Re-entering the same point inside its own callback runs the original logic directly.

`rival.game_duration` synchronously returns the rival development duration (2 to 24 months). Skipping `month.CompetitorTick` expires rival actions due that month.

## Numeric rule points (51)

| Category | Points |
| --- | --- |
| Review and sales | `game.review`、`game.compatibility`、`game.sales_factor`、`game.store_share`、`game.fair_price`、`game.audience_fit`、`game.lifecycle_share`、`game.production_speed`、`game.monthly_demand`、`game.sales_payout_delay`、`game.refund_rate`、`game.release_hold`、`game.saturation`、`game.novelty` |
| Rivals and development | `rival.game_duration`、`rival.release_demand`、`dev.speed`、`dev.initial_gameplay`、`dev.followup_cost`、`dev.followup_months` |
| Software and platforms | `software.audience`、`software.rating`、`software.paid_fit`、`software.ad_penalty`、`software.purchase_penalty`、`software.production_rate` |
| Research, exchange and office | `research.draw_price`、`research.token_cost`、`research.chance`、`exchange.fee`、`exchange.borrow_rate`、`exchange.borrow_pool`、`office.price`、`office.effect`、`office.research_bonus`、`office.recovery_bonus`、`hosting.title_demand` |
| Staff and hiring | `staff.hire_cost`、`employee.trait_efficiency`、`employee.trait_fatigue`、`employee.trait_morale`、`employee.morale_efficiency`、`employee.efficiency`、`employee.training_cooldown` |
| Loans, fans and sprint | `loan.limit`、`loan.interest`、`fans.guaranteed_sales`、`fans.loyalty`、`sprint.points` |

## Notification points (read-only)

`game.marketing_applied` (arguments include `action`, `hype`, `month`) and `game.sales_booked` (market age, net amount, orders and refunds).

## Monthly phases (44)

`IPUniverseTick`, `BlackSwanTick`, `AchievementCardCheck`, `DebtCrashRecovery`, `PaySalaries`, `PayRent`, `StoryEventsTick`, `QuarterlyReport`, `IndustryNews`, `WindInsuranceDecay`, `TeamDevelopment`, `TeamChemistry`, `EmployeeExpSettle`, `MonthlySales`, `EmployeeFatigueTick`, `TechDebtTick`, `MarketTrendTick`, `NewSystemsTick`, `LoanProcessing`, `FanUpdate`, `PlayerTrustDecay`, `EmployeePoaching`, `CompetitorTick`, `AudienceTick`, `LiveOpsTick`, `FounderLegacyTick`, `ResourceMonthEnd`, `EngineMaintenance`, `ProfitLogging`, `AnnualAwards`, `EmployeeSatisfaction`, `OutsourceTick`, `PublishingMonthly`, `EngineMonthlyTick`, `ContractRefresh`, `GameOverCheck`, `FanPetition`, `ConsoleLifecycle`, `EraMilestone`, `AchievementCheck`, `ServerMonthlyTick`, `TutorialTick`, `VictoryCheck`, `AutoSave`. Use them as `month.<phase>`. Enter `modkit points` in the F10 console to list them.

## Replacing the whole game scene

`gameplay_scene(factory)` accepts only the first valid registration. After a new game finishes initializing it calls the factory, which must return a new, unparented `Node`; the game then switches to that node.
