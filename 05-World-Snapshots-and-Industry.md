# 世界状态快照与产业接口

[返回目录](Mod)

## 世界状态快照

| GDScript | 说明 |
| --- | --- |
| `world_snapshot_api_version()` | 封套版本，当前 `1` |
| `world_snapshot_domains()` | 识别的查询域 |
| `world_snapshot(domain, subject_id = "")` | 返回字典 |

返回固定包含 `schema`、`domain`、`subject_id`、`status`；`status` 为 `ok` 时还含 `source`、`month`、`data_schema`、`data`。其他状态：`not_ready`（生涯仍在初始化，稍后再查）、`unavailable`、`not_found`、`unknown_domain`。旧本体可先用 `bridge.has_method("world_snapshot")` 检查。

| 域 | `subject_id` | 内容 |
| --- | --- | --- |
| `world_tech` | 空或科技 ID | 空 ID 返回 `ids`；指定 ID 返回 `known`、`prerequisites`、`available`、`player_has_acquired`，有内置目录时附 `tech_domain`、`historical_source`、`loc_key`、`historical_year`、`historical_month`，有来源凭据时附 `origin` |
| `career_calendar` | 留空 | `start_year`、`year`、`kind`（`industry` 或 `legacy`） |
| `basic_insurance` | 空、`legal`、`cyber` | `policies`，生效时含 `expiry_month` |
| `opening` | 留空或大区 ID | 本局开局快照、开局资金与选定大区 |
| `climate` | 留空、大区 ID、`room/<编号>` | 营业日、月均温、室外温度、房间温度与人数，预报公开期内含 `weather_event` |
| `economy` | 留空或大区 ID | 首次发布前为 `not_ready`；`indicators_json` 为地区指标 JSON 字符串 |
| `insurance` | `product/<id>`、`policy/<id>` | 保责、费率、限额、免赔、保单起止与理赔 |
| `building_preset` | `catalog/<id>`、`blueprint/<uuid>` | 建筑预设与蓝图包 |
| `workstation` | `model/<id>`、`part/<id>` | 电脑机型与部件目录、前置与可用性 |

C# 扩展使用 `ModAPI.GetWorldSnapshot(domain, subjectId)`。

## 产业职业接口

| 方法 | 返回 |
| --- | --- |
| `industry_campus_summary()` | 园区快照：`book_nav`、`floor_count`、`preferred_build_freedom_tier`、`divisions`（席位、拥挤、设施、协作、福利、维护费、连通性），以及按 `NA`、`EU`、`EA`、`EM` 大区索引的区域数据 |
| `industry_economy_indicators(region)` | 最新已封账地区指标的 JSON 字符串，无效时为 `"{}"` |
| `industry_competitors()` | 已登记竞争公司数组：`company_id`、`name`、`tier`、`archetype`、`strategy_month_phase`，有租约时附 `office_leases` 等 |
| `industry_runtime_fee_preview(engine_slot)` | `can_apply`、`customer_count`、`active_installs`、`amount` |
| `industry_runtime_fee_receipt()` | 追征回执，追征前为空字典 |
| `industry_exploration_quotas()` | `board_kpi_locked`、`cap`、各部门的 `configured` 与 `effective` |

在职业初始化或读档完成后读取，可在 `OnLoad` 中用 `call_deferred` 延后首次调用。Mod 存档引用竞争公司请保存 `company_id`。

## 工作室扩展接口

| 方法 | 说明 |
| --- | --- |
| `studio_session_ready()` | 接口是否绑定到进行中的对局 |
| `studio_register_desktop_app(id, name_zh, name_en, open)`、`studio_register_localized_app(...)` | 注册工作室桌面应用 |
| `studio_register_panel(id, surface, render)` | 向 `more`、`project`、`sales`、`calendar` 插槽添加内容，回调接收 `(parent, project)` |
| `studio_open_panel(title)`、`studio_close_panel(content)`、`studio_page_tutorial(page, id, title, instructions)` | 创建或关闭游戏窗口；注册可重看的页面教程 |
| `studio_on_restore(id, restore)`、`studio_queue_notice(id, title, text, action, pending, resolve, important)` | 读档回调；带去重的消息，重要消息弹窗并暂停 |
| `studio_claim_profile_event(id)` | 按玩家档案领取一次性的全局事件 |
| `studio_spend(amount, category, detail, reason)`、`studio_last_operating_cost()` | 写入账本的支出；上月工资与租金 |
| `studio_games(released)`、`studio_rival_releases()`、`studio_rival_calendar()` | 项目与竞品快照 |
| `studio_set_launch_price(id, expected, price)` | 修改在研买断作品首发价，须等于当前定价 |
| `studio_quote_sales_advance(id)`、`studio_advance_sales(id, expected)`、`studio_sales_pending(id)` | 应收款九折提前结清 |
| `audio_set_studio_bgm(tracks, finished)`、`audio_set_menu_bgm(track)` | 替换配乐 |
| `dlc_api_version()`、`dlc_host_version()`、`dlc_interfaces()` | 宿主能力查询 |
