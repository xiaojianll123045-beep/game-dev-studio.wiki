# 玩法钩子 gameplay_hook

[返回目录](Mod)

## 注册与执行规则

```gdscript
func OnLoad(_game, bridge):
    var token = bridge.gameplay_hook("research.draw_price", "after", _half_price, 0)
    if token == 0:
        push_error("research.draw_price")

func _half_price(_point, _args, price):
    return int(price / 2.0)
```

`gameplay_points()` 列出全部拦截点（当前 51 个数值规则与 44 个月度阶段）。`gameplay_hook(point, phase, callback, priority)` 成功返回正整数令牌，失败返回 `0`；`gameplay_unhook(token)` 撤销。同一时机按优先级从小到大、再按注册顺序执行。回调接收 `(point, args, value)`，`args` 是本次参数的副本。

数值点：`before` 收到 `null`，第一个有限返回值替代原计算；`after` 收到当前值并逐次替换；结果限制在该点范围内。通知类点只读，返回值被忽略。月度阶段 `month.<阶段>`：`before` 返回 `false` 跳过该阶段原逻辑，`after` 收到是否放行。同一点在回调内重入时直接走原逻辑。

`rival.game_duration` 同步返回竞品研发时长（2 到 24 个月）。跳过 `month.CompetitorTick` 时，当月到期的竞品动作会过期。

## 数值规则点（51）

| 类别 | 拦截点 |
| --- | --- |
| 评价与销量 | `game.review`、`game.compatibility`、`game.sales_factor`、`game.store_share`、`game.fair_price`、`game.audience_fit`、`game.lifecycle_share`、`game.production_speed`、`game.monthly_demand`、`game.sales_payout_delay`、`game.refund_rate`、`game.release_hold`、`game.saturation`、`game.novelty` |
| 竞品与开发 | `rival.game_duration`、`rival.release_demand`、`dev.speed`、`dev.initial_gameplay`、`dev.followup_cost`、`dev.followup_months` |
| 软件与平台 | `software.audience`、`software.rating`、`software.paid_fit`、`software.ad_penalty`、`software.purchase_penalty`、`software.production_rate` |
| 研究、交易与办公 | `research.draw_price`、`research.token_cost`、`research.chance`、`exchange.fee`、`exchange.borrow_rate`、`exchange.borrow_pool`、`office.price`、`office.effect`、`office.research_bonus`、`office.recovery_bonus`、`hosting.title_demand` |
| 员工与招聘 | `staff.hire_cost`、`employee.trait_efficiency`、`employee.trait_fatigue`、`employee.trait_morale`、`employee.morale_efficiency`、`employee.efficiency`、`employee.training_cooldown` |
| 贷款、粉丝、冲刺 | `loan.limit`、`loan.interest`、`fans.guaranteed_sales`、`fans.loyalty`、`sprint.points` |

## 通知点（只读）

`game.marketing_applied`（参数含 `action`、`hype`、`month`）与 `game.sales_booked`（含月龄、净额、订单与退款份数）。

## 月度阶段（44）

`IPUniverseTick`、`BlackSwanTick`、`AchievementCardCheck`、`DebtCrashRecovery`、`PaySalaries`、`PayRent`、`StoryEventsTick`、`QuarterlyReport`、`IndustryNews`、`WindInsuranceDecay`、`TeamDevelopment`、`TeamChemistry`、`EmployeeExpSettle`、`MonthlySales`、`EmployeeFatigueTick`、`TechDebtTick`、`MarketTrendTick`、`NewSystemsTick`、`LoanProcessing`、`FanUpdate`、`PlayerTrustDecay`、`EmployeePoaching`、`CompetitorTick`、`AudienceTick`、`LiveOpsTick`、`FounderLegacyTick`、`ResourceMonthEnd`、`EngineMaintenance`、`ProfitLogging`、`AnnualAwards`、`EmployeeSatisfaction`、`OutsourceTick`、`PublishingMonthly`、`EngineMonthlyTick`、`ContractRefresh`、`GameOverCheck`、`FanPetition`、`ConsoleLifecycle`、`EraMilestone`、`AchievementCheck`、`ServerMonthlyTick`、`TutorialTick`、`VictoryCheck`、`AutoSave`。完整名称为 `month.<阶段>`，可在 F10 控制台输入 `modkit points` 查看。

## 替换整个游戏场景

`gameplay_scene(factory)` 只接受第一次有效注册。新游戏初始化完成后调用无参工厂，工厂须返回一个新建、未挂树的 `Node`，游戏切换到该节点。
