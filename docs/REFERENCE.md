# Reference

The mod API is described by a set of generated files. This page says what each one is and when to read it. The game's build generates all of them, and none is edited by hand. They are in `ModSDK/schemas/`.

## Ledgers

A ledger records every field of one part of the mod API, with a type and whether it is required. Each line has a name, a type, `required` or `optional`, and `@` with the minor the field first appeared in. A minor that broke a part of the API adds a `breaking` line for it. The first lines of each file say which way the data flows and which generation and minor it describes.

| File | What it is | Who writes, who reads |
|---|---|---|
| `manifest.v1alpha1.fields` | Every `manifest.json` field, with its type, its accepted size and the words an enumerated field takes. | A mod writes, the host reads. |
| `commands.v1alpha1.fields` | Every command a mod may issue, with every field, and the `ModToast` a step may return. | A mod writes, the host reads. |
| `events.v1alpha1.fields` | The event batch envelope and the category that carries each engine event. | The host writes, a mod reads. |
| `snapshot.v1alpha1.fields` | Every field of every snapshot section. | The host writes, a mod reads. |
| `content.v1alpha1.fields` | The host, switch, customer, event and service rows, the panel file (its points, including `hud`, and the `key` of a panel or button) and the config schema file, with the range each number accepts. | A pack writes, the host reads. |
| `scenario.v1alpha1.fields` | Every field a scenario pack's RON file may set. | A pack writes, the host reads. |

The direction decides what counts as a break. When the host reads, removing a field or adding a required one breaks every mod that was valid, and a new optional field does not. When a mod reads, a new field does not break a mod that ignores unknown fields.

A command field that names a workload or a part takes an id from the snapshot. The migrate commands' `unit_id` comes from the `workloads` section, and the part commands' `component_id` from the `parts` section. A mod reads either only when its manifest's `reads` names it. See [Script mods](SCRIPTS.md).

## Schemas

| File | What it is |
|---|---|
| `snapshot.v1alpha1.schema.json` | A JSON Schema for the whole mod snapshot. The Lua type stubs and the Rust snapshot types are generated from it. |
| `content.v1alpha1.schema.json` | A JSON Schema for a pack's JSON files: the host, switch, customer, event and service rows, the panel file and the config schema file. Point your editor at it to get completion and the bounds on every number. |

## Leaves

The ledgers do not cover a pack model's `.pips.json` sidecar. Its fields, limits and rule codes are in [Equipment models](MODELS.md#the-pipsjson-sidecar). `uptime-mod validate` and `uptime-mod model` check it with the game's own code.

`scenario.v1alpha1.leaves` lists every value a scenario RON file may set, traced from the scenario types. The scenario ledger is built from it. Read it when you need the exact name and type of a nested scenario field.

## How versions work

Every part of the mod API shares one generation, `v1alpha1`, and one minor. The header of each ledger says `generation v1alpha1, minor <!-- mod:minor -->12<!-- /mod:minor -->`. Minors <!-- mod:shipped -->0 to 12<!-- /mod:shipped --> have shipped: their frozen copies are <!-- mod:frozen -->`<surface>.v1alpha1.0.fields` to `<surface>.v1alpha1.12.fields`<!-- /mod:frozen -->.

When a minor ships, each ledger gets a frozen copy and a digest. After that, any change to any file moves the minor. The game then checks each mod's `api_minor`:

- The game refuses by name a mod newer than the game.
- The game refuses by name a mod older than the latest break on data it uses. A break in one snapshot section reaches only the script mods whose `reads` name that section. A break on one scenario field reaches only the packs whose scenario files set it, and a removed scenario enum variant reaches only the packs whose scenario files name it. Any other break reaches every mod written against that part of the API.
- A mod built against an older minor, with no break on data it uses, still loads.

The breaks that shipped, minor by minor:

<!-- mod:history -->
- Minor 1 breaks two things. In `active_incidents`, `articles` became `article_ids`. In scenario files, `pricing.load_balancer.per_million_requests_microcents` and `tuning.eviction_refund_cap_months` are gone. A mod built against minor 0 that reads `active_incidents`, or sets either field, must be rebuilt against minor 1. Every other minor-0 mod still loads.
- Minor 2 breaks nothing.
- Minor 3 breaks port numbers, which are now 16-bit. Every `port` and `index` on the snapshot's port lists and cables changed, as did every `CableEndpoint` port in commands. The seven per-kind `revenue_breakdown` fields (`vms_dollars`, `managed_db_dollars`, `k8s_dollars`, `cdn_dollars`, `object_store_dollars`, `load_balancer_dollars`, `functions_dollars`) are removed; read `revenue_breakdown.services`, one `class_tag` and `dollars` entry per service. `DiagnoseCause` gains the required `entity_kind` and `sub_id`. `BuyHostNicModule` is removed; a host network card is bought with `BuyModule`, whose `install` names the cage to seat it in. Because commands changed, the game refuses every script mod built against minor 2 or earlier, whatever it reads. Rebuild a Rust mod with uptime-mod 0.4; a Lua mod sets `api_minor` to 3 in its manifest and replaces any `BuyHostNicModule` call. Minor 3 also removes the lose conditions `DataLossEvent` and `AuditFailure` from `rules.loses`, because nothing in the game could trigger them. A scenario pack built against minor 2 or earlier that names either one is refused by name and must be rebuilt against minor 3 without it. Other scenario packs are not affected.
- Minors 4, 5, 6 and 7 break no declared field. They add fields and the `device_naming` section. In minor 4, a customer's `p99_latency_ms`, `p99_recent_ms` and `p50_latency_ms` are `None` while the figure is stale.
- Minor 8 breaks two things in scenario files and the naming fields of the snapshot. In scenario files, the scripted events' `at_secs` and `ScheduleCableKnockLoose.delay_secs` are renamed `at_real_secs` and `delay_real_secs`, and count real seconds at 1x instead of game seconds. A pack built against minor 7 or earlier that sets the old names is refused by name. In the snapshot, hosts, switches, gateways, appliances and edds lose `display_name` and `display_name_plain` (hosts also lose `label`), and `stranded_vms[].host_display_name` becomes `host_name`. `device_naming` loses `suffixed`, `kind_words`, `rack_rows`, `racks[].n` and the `admits` word, host ids and numbers. Read `name` and `name_plain` on every named row, and `stored_name` for a rename prefill. A script mod built against minor 7 or earlier that reads one of these sections is refused by name.
- Minor 9 breaks no declared field. `deliveries[].location` can now read `Pushable`; a mod that matches the location must accept it. It adds the crash cart events (`PushableKitFitted`, `PushableSold`, `UpsBridgeCarrying`, `UpsBridgeEmpty`), the `Pushable` created-ref in a command receipt, the `CrashCartRacksReach` quest trigger, and `ruled_out` and `ruled_out_by` on the causes of `active_incidents`.
- Minor 10 breaks no declared field. It adds the pack hardware row fields: host rows gain `name`, `description`, `art`, `rack_units`, `depth_mm`, `psu_count`, `ports`, `module_slots`, `arch`, `category` and `accelerator`, and switch rows gain `name`, `description`, `art`, `rack_units`, `depth_mm`, `psu_count`, `port_groups`, `class`, `mlag` and `role`. It also adds the `ApplianceConfigChanged` event and `appliances[].siem`, which is `None` for a box that is not a SIEM. `appliances[].indicator` and `gateways[].indicator` change meaning under the same signature: an appliance reads Green while it works whatever its inspection setting says, Red inside an outage window and Amber on saturation or a SIEM that is not live or is dropping events, and a gateway reads Red inside an outage window.
- Minor 11 breaks two snapshot sections and two scenario fields. In `customers`, `services[].reason_key` and `services[].reason_args` are renamed `reason_msg_key` and `reason_msg_args`. In `segments`, the nine `dedicated_*` fields (`dedicated_host_count` and the free and total vcpu, memory, disk and vGPU figures) are removed; read a prospect's `segment_fits` instead. In scenario files, `tuning.block_contention_latency_ms` and `tuning.days_per_month` are removed, and the month length is now `tuning.hours_per_month` alone. A script mod built against minor 10 or earlier whose `reads` name `customers` or `segments` is refused by name, and so is a pack whose scenario files set either removed field. Rebuild a Rust mod with uptime-mod 0.12; a Lua mod renames the fields in its script and sets `api_minor` to 11 in `manifest.json`. Every other mod still loads. Minor 11 also adds `customers[].services[].placement.msg_key` and `msg_args`, `capacity.hours_per_month`, `components[].replacement_lead_secs`, `cost_rates.scrub_monthly_dollars`, `customers[].detail.over_latency_budget`, `relocation.windows[].leaver_ids`, `pending_growth_requests[].additional_units_measure` and `wan_side` on every port. It adds `_args` lists (`key`, `text`, `number` and `is_number` per entry) for the keyed text of `prospects[].fit_recommendation`, `prospects[].segment_fits[].fit_recommendation`, `pending_growth_requests[].fit_recommendation` and `relocation.gates[].label`.
- Minor 12 breaks no declared field. It adds `hosts[].maintenance` and `topbar.power_draw_w` to the snapshot. In the events it adds `load_mbps` and `capacity_mbps` on `TrunkLaneSaturated`, `if_open` on `SpreadGrainSet`, `zone_closed` on `ObjectStoreUnderReplicated`, and a `ClosedZone` binding with `closed_hosts` on `WorkloadMoveStuck`. It also adds three `fit_recommendation` keys: `label-fit-reserved-arch` and `label-fit-reserved-accelerator`, for a segment whose every server is reserved for specialist or accelerator work, and `label-fit-too-few-domains-closed-zone`, for a spread that only a zone closed to customers could meet. Several figures change meaning under the same signature. `topbar.appliance_fabric_drop_p` is the worst single in-path box, a display figure and not a charge. `topbar.wan_drop_p_worst_az` and `topbar.backbone_drop_p` count only flows clipped at the line or lane. `TrunkLaneSaturated.load_gbps` and `capacity_gbps`, and a link's `link_capacity_gbps`, round to whole Gbps, so a lane under 0.5 Gbps reads 0 (it read 1); `TrunkLaneSaturated` carries the exact figure in its Mbps fields. `cost_rates.power_bill_dollars` prices the facility's whole draw, and the `monthly_opex_dollars` of a wall-shelf switch, gateway or appliance includes its power.
<!-- /mod:history -->

The current minor is not in this list until it ships. A break it declares appears in the ledgers as a `breaking` line.

Slots count from 0 in every command field (`install.slot`, `InstallModule.slot`) and in the snapshot. The `slot` argument in a card command's reply or refusal text counts from 1, because it is the number the console shows the player; read the slot from the snapshot, not from reply text.

This SDK reads minor <!-- mod:minor -->12<!-- /mod:minor -->. Set `api_minor` in your manifest to the minor of the SDK you built against. In the Rust SDK that is `uptime_mod::snapshot::API_MINOR`. See [Content packs](CONTENT_PACKS.md) for the load rule.

While the generation is `v1alpha1`, a minor may contain a break. The loader then applies the rules in the list above.

## Other pages

- [Content packs](CONTENT_PACKS.md) for manifests, hardware, scenarios and archive rules.
- [Equipment models](MODELS.md) for pack 3D models and the `.pips.json` sidecar.
- [Script mods](SCRIPTS.md) for what Lua and Rust mods share.
- [Panels](PANELS.md) for panel files, the HUD point and keys, and [Toasts](TOASTS.md) for the notices a step may raise.
- [Lua mods](LUA.md) and [Rust mods](RUST.md) for each language.
