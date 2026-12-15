# Graph Report - warframe-tools  (2026-12-15)

## Corpus Check
- 219 files · ~568,719 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 2 file(s) not represented in the graph (top: .ico 1, (none) 1)

## Summary
- 6979 nodes · 17396 edges · 241 communities (220 shown, 21 thin omitted)
- Extraction: 95% EXTRACTED · 5% INFERRED · 0% AMBIGUOUS · INFERRED: 833 edges (avg confidence: 0.83)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `6d1d3408`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- level_render.rs
- vertical_recovery.rs
- Warframe — смещения игровых сущностей (локальный read-only разбор)
- dev_proto.rs
- wayland.rs
- MarketRuntime
- ability_probe.py
- Root-Cause Analysis: `route_refreshes`, `Escape Trigger`, `wall_hits` & `wall_clips` in Indoor 3D Navigation (`ukko` Replays)
- reader.rs
- market.rs
- geometry_audit.rs
- KeySequencer
- ReplayWriter
- portau_reader.rs
- nav_v2_pipeline_tests.rs
- Названия классов сущностей Warframe
- layout_infer.py
- wf_mem/src/lib.rs
- ocr_worker.rs
- landscape/mod.rs
- api.ts
- types.ts
- tas_combat.rs
- sys_proc_linux.rs
- sys_x11_linux.rs
- UnifiedTasConfig
- ReachabilityTable
- HazardDetector
- SensedEntity
- triangulate.rs
- App.tsx
- corridor_dp.rs
- ability_reader.rs
- DynamicObstacle
- indoor_navmesh_router_tests.rs
- IndoorNavMesh
- WorkerId
- devDependencies
- ffi.rs
- ReplayStore
- capability_reader.rs
- tas_abilities_tests.rs
- launcher_worker.rs
- compilerOptions
- replay.rs
- 1. Аудит текущих слоёв чтения (`wf_mem`, PhysX, `InteractiveBarrier`, `WFS3`)
- goal_router.rs
- SceneDump
- wf_proto/src/abilities.rs
- nav_v2_adapters_tests.rs
- executor.rs
- modal_worker.rs
- AgentState
- arrival.rs
- arrival.rs
- minigames_tests.rs
- FakeMem
- wf_autopilot/src/portau.rs
- ballistics.rs
- runtime/mod.rs
- ControlPanel.tsx
- eelog.rs
- abilities_store.rs
- hud_waypoint.rs
- ui_vision.rs
- default.json
- Geometry
- workers.rs
- build_full_fixture
- ability_controller_tests.rs
- hud_waypoint_probe.py
- sig_scanner.py
- nav_v2_executor_tests.rs
- execute_run
- async_writer.rs
- Handoff: human-like aiming mode (`aim_human`) with detailed UI configuration
- ReplaySession
- contracts.rs
- aim_human.rs
- navmesh_overlay.rs
- physx.rs
- Iso
- replay_inspector.rs
- InputLeaseOwner
- aim_human_tests.rs
- wf-bot/src/main.rs
- EspConfigDto
- wf_recast_shim.cpp
- WfSolidBox
- director_tests.rs
- GeometrySnap
- TasAction
- tauri.conf.json
- dev_api.rs
- spy_reader.rs
- UinputInputBackend
- mining_worker.rs
- Исследование: выбор вариантов узла в UI Vision и контракт `wf-overlay`
- InteractiveMarker
- uinput_linux.rs
- ocr_worker.py
- plan_parkour_chain
- capture.rs
- Kind
- PhysicsModel
- draw_3d_viewport
- physx_bvh_sdf_tests.rs
- Rust overlay
- world_shims.rs
- MovementProfile
- engine.rs
- Навигация и маршрут на миникарте
- entity_dump.py
- nav_v2_adapters_tests.rs
- IncarnonController
- vitals.rs
- input_lease.rs
- triage-labels.md
- mining_reader.rs
- TasTelemetry
- test_ability_probe.py
- wf_autopilot/src/portau.rs
- SigScannerTests
- IndoorNavMeshDriver
- HudWaypointKind
- nav_v2_world_tests.rs
- RcGuard
- adapters.rs
- nav_v2_vertical_recovery_tests.rs
- WfQueryFilter
- minigames.rs
- Issue tracker: GitHub
- wf_recast_shim.h
- DynamicObstacleKind
- sys_input_linux.rs
- pipeline.rs
- ReplaySender
- SkillDirective
- reachability.rs
- nav_v2/mod.rs
- Domain Docs
- Object
- PresetFile
- AimHuman.test.tsx
- Handoff: кросс-платформенная поддержка Linux + Wayland + KDE
- root_cause.rs
- PolicyAdapter
- EspCanvas.tsx
- ArcSlot<T>
- Decision
- with
- live.rs
- Local3DPath
- build
- d3
- .read_dynamic_near
- GlRenderer
- reads_active_mining_node_with_gem_spot_from_fake_lua_registry
- Mesh
- ARCHITECTURE.md
- TraceReport
- portau_worker.rs
- tag
- wf-dev/src/main.rs
- cetus-bounties
- ExportTests
- prioritizes_tiles_within_64m_of_player_and_goal_then_drains_rest_into_arc_slot
- steps
- run
- V
- FrameKind
- TileCoord
- MissionDirector
- finiteNumber
- .sync_catalog_and_recent
- AimHumanConfig
- ADR-0032: Солвер мини-игры Portau на экранном CV и раздел «Интерфейс» в WF Overlay
- market_worker.rs
- CarryItemKind
- .login
- Архитектура Warframe Tools (`ARCHITECTURE.md`)
- AimHumanParams
- wf_spatial/src/physics.rs
- director/mod.rs
- release.yml
- TaskAtomKind
- WfTilePolyMesh
- Warframe Tools
- 3. Design
- InputRequest
- reads_portau_snapshot_from_fake_lua_registry
- ADR-0028: Чистая 4-слойная архитектура навигации (`Nav v2`) и удаление legacy-стека
- .run_ws_loop
- register_toggle_shortcut
- LocomotionTab
- env
- CollisionDisplay
- instant
- .query
- publish
- build_tune_set_patch
- DynamicShape
- WfBakeConfig
- allowBuilds
- format_hud_waypoint
- audit_route_3d
- Rarity
- PxPerRadCalibrator
- InputBackend
- FloorBand
- WfOffMeshLink
- ADR-0033: Выбираемый закон движения камеры по владельцу ввода (Human-Like Camera для `CombatAim`)
- 3. Как проверять
- overlay.rs
- InteractiveMarkerKind
- HackFaction
- 0. Scope, decisions, status
- ordering
- ADR-0022: Гибридная архитектура воркеров, Guard Orchestrator и единый Input Lease
- ADR-0023: Kinodynamic Reachability Table, временная маршрутизация паркур-срезов и Adaptive Tapered Beam
- ADR-0025: Уверенные решения паркура (Ballistic Carry Horizon, Pre-Align Gate и Maneuver Commitment)
- ADR-0026: Персистентный PaddleOCR PP-OCRv5 GPU-воркер и визуальная диагностика UI Vision
- ADR-0029: Nav v2 Speed & Stability Suite (45–60s Target)
- compare.rs
- VehicleKind
- Card
- wfs3_navmesh_bench.rs
- viewer.rs
- MarketStore
- .add_manual_trade
- FakeProcess
- replay_3d.rs
- test_bounties.py
- portau_vision.rs
- ProcessDiscoveryTests
- WfCorridorPortal

## God Nodes (most connected - your core abstractions)
1. `Geometry` - 199 edges
2. `DynamicObstacle` - 66 edges
3. `V` - 59 edges
4. `Local3DPath` - 59 edges
5. `TasAction` - 53 edges
6. `MarketRuntime` - 51 edges
7. `App()` - 50 edges
8. `plan_parkour_chain()` - 49 edges
9. `ReachabilityTable` - 48 edges
10. `route_request()` - 47 edges

## Surprising Connections (you probably didn't know these)
- `Decision` --references--> `LocomotionPolicy`  [INFERRED]
  docs/adr/0028-clean-slate-4-layer-navigation.md → apps/wf-bot/ui/src/types.ts
- `4. Тактическое движение, физика и ввод (`Nav v2`, слои 3–4)` --references--> `LocomotionPolicy`  [INFERRED]
  GLOSSARY.md → apps/wf-bot/ui/src/types.ts
- `План внедрения` --references--> `Process`  [INFERRED]
  docs/adr/0030-cross-platform-linux-wayland-kde.md → tools/dumper/wfmem.py
- `0.3 Decisions already made (do not re-ask)` --references--> `CombatTab()`  [INFERRED]
  docs/handoff-human-like-aim.md → apps/wf-bot/ui/src/components/TabViews.tsx
- `4.2. Протяжка через протокол и конфиг (минимальный дифф)` --references--> `StateResponse`  [INFERRED]
  docs/research/node-variant-vision-overlay.md → apps/wf-bot/ui/src/types.ts

## Import Cycles
- 1-file cycle: `crates/wf_autopilot/src/nav_v2/adapters.rs -> crates/wf_autopilot/src/nav_v2/adapters.rs`
- 1-file cycle: `crates/wf_autopilot/src/goal_router.rs -> crates/wf_autopilot/src/goal_router.rs`
- 1-file cycle: `apps/wf-bot/src/main.rs -> apps/wf-bot/src/main.rs`
- 2-file cycle: `crates/wf_replay/src/geometry_audit.rs -> crates/wf_replay/src/lib.rs -> crates/wf_replay/src/geometry_audit.rs`
- 2-file cycle: `crates/wf_proto/src/contracts.rs -> crates/wf_proto/src/lib.rs -> crates/wf_proto/src/contracts.rs`
- 2-file cycle: `crates/wf_mem/src/ability_reader.rs -> crates/wf_mem/src/lib.rs -> crates/wf_mem/src/ability_reader.rs`
- 2-file cycle: `apps/wf-dev/src/replay_cmd.rs -> apps/wf-dev/src/replay_geo.rs -> apps/wf-dev/src/replay_cmd.rs`
- 2-file cycle: `crates/wf_mem/src/lib.rs -> crates/wf_mem/src/sys_input_linux.rs -> crates/wf_mem/src/lib.rs`
- 2-file cycle: `crates/wf_mem/src/lib.rs -> crates/wf_mem/src/sys_proc_linux.rs -> crates/wf_mem/src/lib.rs`
- 2-file cycle: `crates/wf_mem/src/lib.rs -> crates/wf_mem/src/sys_x11_linux.rs -> crates/wf_mem/src/lib.rs`
- 2-file cycle: `crates/wf_mem/src/hud_waypoint.rs -> crates/wf_mem/src/lib.rs -> crates/wf_mem/src/hud_waypoint.rs`
- 2-file cycle: `crates/wf_autopilot/src/abilities.rs -> crates/wf_autopilot/src/physics.rs -> crates/wf_autopilot/src/abilities.rs`
- 2-file cycle: `crates/wf_autopilot/src/director/barriers.rs -> crates/wf_autopilot/src/director/mod.rs -> crates/wf_autopilot/src/director/barriers.rs`
- 2-file cycle: `crates/wf_autopilot/src/director/entity_predicates.rs -> crates/wf_autopilot/src/director/mod.rs -> crates/wf_autopilot/src/director/entity_predicates.rs`
- 2-file cycle: `apps/wf-bot/src/runtime/input_lease.rs -> apps/wf-bot/src/runtime/uinput_linux.rs -> apps/wf-bot/src/runtime/input_lease.rs`
- 2-file cycle: `crates/wf_spatial/src/navmesh/corridor.rs -> crates/wf_spatial/src/navmesh/mod.rs -> crates/wf_spatial/src/navmesh/corridor.rs`
- 2-file cycle: `crates/wf_autopilot/src/guards/mod.rs -> crates/wf_autopilot/src/guards/safety.rs -> crates/wf_autopilot/src/guards/mod.rs`
- 2-file cycle: `crates/wf_replay/src/lib.rs -> crates/wf_replay/src/root_cause.rs -> crates/wf_replay/src/lib.rs`
- 2-file cycle: `apps/wf-dev/src/live.rs -> apps/wf-dev/src/main.rs -> apps/wf-dev/src/live.rs`
- 2-file cycle: `crates/wf_proto/src/lib.rs -> crates/wf_proto/src/portau.rs -> crates/wf_proto/src/lib.rs`

## Communities (241 total, 21 thin omitted)

### Community 0 - "level_render.rs"
Cohesion: 0.12
Nodes (39): analyze_path_clearance(), analyze_path_clearance_classifies_clip_tight_and_clear(), box_tris(), canon_edge_key(), cross(), dot(), FeatureEdge, filtered_picking_skips_hidden_layers_and_ceiling_cut_and_returns_exact_hit_point() (+31 more)

### Community 1 - "vertical_recovery.rs"
Cohesion: 0.06
Nodes (57): norm_xz_or(), detect_curb_step(), ActiveClimb, ActiveDrop, ActiveStaticRecovery, CLIMB_APPROACH_TIMEOUT_S, CLIMB_ENGAGE_DIST_M, CLIMB_LAUNCH_PAD_TOL_M (+49 more)

### Community 2 - "Warframe — смещения игровых сущностей (локальный read-only разбор)"
Cohesion: 0.12
Nodes (16): 1. Как найдена сущность (без pointer-scan по значению), 2. Подтверждённые смещения (объект TennoAvatar), 3. Щит и энергия — найдены и проверены, 4. Инвентарь, 5. Проверка «жив ли объект», 6. Адреса (image base 0x140000000), 7. Инструменты (`wf_tools/`), Warframe — смещения игровых сущностей (локальный read-only разбор) (+8 more)

### Community 3 - "dev_proto.rs"
Cohesion: 0.05
Nodes (43): BallisticProfileDto, CameraArbiterDto, cleaned_3d_dtos_omit_obsolete_tile_navmesh_and_avoid_fields(), CtrlRequest, default_esp_max_dist_m(), DEFAULT_PORT, DumpRequest, DumpResponse (+35 more)

### Community 4 - "wayland.rs"
Cohesion: 0.11
Nodes (19): EDGE_MARGIN, gtk_layer_init_for_window(), gtk_layer_is_supported(), gtk_layer_set_anchor(), gtk_layer_set_keyboard_mode(), gtk_layer_set_layer(), gtk_layer_set_margin(), gtk_window() (+11 more)

### Community 5 - "MarketRuntime"
Cohesion: 0.12
Nodes (3): compute_matching_reprice(), MarketRuntime, MarketUpdateOrderRequest

### Community 6 - "ability_probe.py"
Cohesion: 0.08
Nodes (29): _analyze_slot_diff(), BufferMem, capture_live_suit_mem(), decode_enc_f32(), _deref_handle(), diff_ability_snapshots(), is_necramech_hierarchy(), _is_sane_timer() (+21 more)

### Community 7 - "Root-Cause Analysis: `route_refreshes`, `Escape Trigger`, `wall_hits` & `wall_clips` in Indoor 3D Navigation (`ukko` Replays)"
Cohesion: 0.10
Nodes (19): 1.1 Exact Counts Across Post-ADR-0021 Replays (4 runs, `N = 270` rebuilds), 1.2 Root Causes of `target_shifted` (45.9% of all rebuilds), 1.3 Root Causes of `off_path` (31.9% of all rebuilds), 1.4 Secondary Rebuild Reasons (22.2% combined), 1. Breakdown of `CorridorRebuildReason` (`route_refreshes`: 63–109/run), 2.1 Quantified Breakdown Across All 5 Replays (`N = 39` triggers), 2.2 Why Chained Escapes Happen (`41.0%` of all triggers), 2. Breakdown of `Escape Trigger` (`backtracks`: 2–17/run) (+11 more)

### Community 8 - "reader.rs"
Cohesion: 0.04
Nodes (131): publish_live_abilities(), Name, project(), rarity(), SkeletonBoneIndices, SkeletonOffsets, ACTIVE_FLAG, all_types() (+123 more)

### Community 9 - "market.rs"
Cohesion: 0.10
Nodes (20): TradeHistoryDisk, ManualTradeRequest, MarketAnalyticsResponse, MarketBulkRepriceStateDto, MarketBulkVisibilityRequest, MarketCloseOrderRequest, MarketCreateOrderRequest, MarketDeleteOrderRequest (+12 more)

### Community 10 - "geometry_audit.rs"
Cohesion: 0.11
Nodes (32): audit_detects_wall_clip_clear_route_dynamic_obstacle_and_hotspot_context(), audit_replay_dir(), audit_replay_geometry(), audit_skips_jump_segments_and_checks_walking_seg_zero(), audit_skips_popup_barrier_but_flags_tall_pillar(), box_tris(), CEILING_RAY_FLOOR_EPS_M, CEILING_RAY_TOP_M (+24 more)

### Community 11 - "KeySequencer"
Cohesion: 0.15
Nodes (6): KeyPhase, KeySequencer, .MAX_FRAME_DT_MS, .MAX_PHASE_MS, .MIN_FRAME_DT_MS, .MIN_PHASE_MS

### Community 12 - "ReplayWriter"
Cohesion: 0.10
Nodes (20): append_only_writer_recovers_after_crash_truncation(), decision_frame_worker_guard_telemetry_legacy_and_wfr1_roundtrip(), dir_size_bytes(), dual_pool_rotation_preserves_anomalies(), dummy_scene(), dynamic_targets_delta_roundtrip_and_clear(), load_rejects_legacy_single_wfscene_file_and_supports_seek_and_events_in_wfs3_run(), now_unix_ms() (+12 more)

### Community 13 - "portau_reader.rs"
Cohesion: 0.15
Nodes (30): CACHE, CachedLua, card_and_board_decoding_matches_taupoker_ids(), decode_board_slot(), decode_card_id(), discover_lua_registry(), extract_core_from_env(), is_heap_ptr() (+22 more)

### Community 14 - "nav_v2_pipeline_tests.rs"
Cohesion: 0.10
Nodes (16): PredictiveArbiterInput<'static>, NavV2TickInput, AgentState, matrix_from_yaw_pitch(), build_corner_into_straight_corridor(), combat_owns_camera_never_poisons_impulse_calibrator_with_ghost_samples(), end_to_end_combat_standoff_and_sanitized_telemetry_metrics(), end_to_end_corridor_bake_corner_slide_roll_parkour_chain_precision_arrival_and_arbiter() (+8 more)

### Community 15 - "Названия классов сущностей Warframe"
Cohesion: 0.50
Nodes (3): Источники, Названия классов сущностей Warframe, Формат и обновление

### Community 16 - "layout_infer.py"
Cohesion: 0.08
Nodes (17): analyse(), common_type(), _contradicts(), _f(), field_name(), infer(), infer_class(), layout() (+9 more)

### Community 17 - "wf_mem/src/lib.rs"
Cohesion: 0.09
Nodes (33): active_window(), classify_hitproxy_weakpoint_multiplier(), classify_skeleton_bones(), estimate_head_height(), find_game_window(), hitproxy_classifier_filters_generic_map_props_and_ranks_boss_weakspots(), is_low_profile_enemy(), is_non_hostile_npc() (+25 more)

### Community 18 - "ocr_worker.rs"
Cohesion: 0.09
Nodes (18): CREATE_NO_WINDOW, materialize_worker_script(), materialize_worker_script_keeps_cli_args_short_for_windows_create_process(), OCR_ENGINE_NAME, OCR_PYTHON, OCR_WORKER_SCRIPT, OcrWorkerRequest, OcrWorkerResponse (+10 more)

### Community 19 - "landscape/mod.rs"
Cohesion: 0.06
Nodes (34): sweep_corridor_forward(), predicts_air_wall_hit(), AStarNode, build_synthetic_4km_landscape(), cave_transition_detector_flags_entrance_dismount_and_switches_to_subterranean_without_thrashing(), CELL_DEEP_WATER, CELL_HAS_GROUND, CELL_HOLE (+26 more)

### Community 20 - "api.ts"
Cohesion: 0.05
Nodes (73): fetchMarketAccount(), fetchMarketAnalytics(), fetchMarketItemDetail(), fetchMarketLiveFeed(), fetchMarketMyOrders(), fetchMarketStatus(), normalizeBulkReprice(), normalizeMarketAccount() (+65 more)

### Community 21 - "types.ts"
Cohesion: 0.04
Nodes (87): AIM_NUMERIC_KEYS, HOLD_MAX_MS, HOLD_MIN_MS, MarketItemsQueryParams, normalizeAbilityProfile(), normalizeStateResponse(), PERIODIC_MIN_INTERVAL_S, VALID_MARKET_PLATFORMS (+79 more)

### Community 22 - "tas_combat.rs"
Cohesion: 0.07
Nodes (39): CombatAction, Melee, None, Shoot, CombatCandidate, CombatDirective, CombatEvalInput, DEFAULT_GRATE_RANGE_M (+31 more)

### Community 23 - "sys_proc_linux.rs"
Cohesion: 0.13
Nodes (16): ee_log_candidates(), ee_log_derives_from_wine_prefix_and_env_override_wins(), ee_log_path(), ee_log_picks_newest_existing_profile_log(), ee_users_dir(), game_ee_log_path(), GAME_EXE, MapEntry (+8 more)

### Community 24 - "sys_x11_linux.rs"
Cohesion: 0.19
Nodes (18): active_window_id(), active_window_pid(), alive(), Candidate, client_rect(), dead(), desktop_size(), desktop_size_does_not_panic() (+10 more)

### Community 25 - "UnifiedTasConfig"
Cohesion: 0.09
Nodes (22): clamping_bounds_are_identical_between_toml_and_json(), ConfigVal, ConfigVal<'a>, Json, Toml, invalid_and_unknown_inputs_are_rejected_without_corrupting_state(), json_map(), LOCOMOTION_KEYS (+14 more)

### Community 26 - "ReachabilityTable"
Cohesion: 0.05
Nodes (56): pricer_without_wall_hop(), find_upcoming_parkour_segment(), aerial_caps(), AIRBORNE_LINK_CAP, BorderSample, ceiling_y(), classify_and_verify(), combo_risk_margin_s() (+48 more)

### Community 27 - "HazardDetector"
Cohesion: 0.04
Nodes (47): DOOR_APPROACH_RANGE_M, DOOR_MATCH_RADIUS_M, DOOR_OPEN_MOVE_M, DOOR_STUCK_TIMEOUT_S, DOOR_TRACK_STALE_S, DoorApproachTrack, FAILURE_CLUSTER_RADIUS_M, FAILURE_DETOUR_COST_MULT (+39 more)

### Community 28 - "SensedEntity"
Cohesion: 0.13
Nodes (27): is_blocking_pressure_plate(), is_boss_target(), is_bounty_explore_marker(), is_bounty_npc(), is_capture_downed(), is_capture_live(), is_demolisher(), is_destructible_grate() (+19 more)

### Community 29 - "triangulate.rs"
Cohesion: 0.26
Nodes (31): append_box(), append_capsule(), append_convex(), append_height(), append_mesh(), append_shape(), append_sphere(), box_obb_from_shape() (+23 more)

### Community 30 - "App.tsx"
Cohesion: 0.05
Nodes (73): buildDaemonBaseUrl(), deleteAbilityProfile(), deleteMarketTrade(), fetchEspConfig(), fetchMiningState(), fetchObjects(), fetchPortauState(), fetchPresets() (+65 more)

### Community 31 - "corridor_dp.rs"
Cohesion: 0.06
Nodes (50): air_dist(), air_roll_ceiling_clear(), AIR_ROLL_MAX_TURN_RAD, air_speed(), air_time_for_dist(), angle_between_xz(), bj_ceiling_clear(), BJ_MAX_TURN_RAD (+42 more)

### Community 32 - "ability_reader.rs"
Cohesion: 0.07
Nodes (55): AbilityBarSnapshot, AbilityOffsetResolution, AbilityOffsets, AbilityOffsetSource, InvalidatedUnresolved, PeStringAnchorResolved, StaticVerifiedSha256, accepts_powersuit_ability_subclasses_via_typeinfo_inheritance() (+47 more)

### Community 33 - "DynamicObstacle"
Cohesion: 0.07
Nodes (31): plan_navmesh_with_boxes(), detect_approach_curb(), horizontal_wall_blocked(), ray_blocked(), FailureCluster, d3(), IndoorCorridorQuery, build_segment_metadata() (+23 more)

### Community 34 - "indoor_navmesh_router_tests.rs"
Cohesion: 0.10
Nodes (35): guided_climb_penalizes_link_after_two_misses_and_reroutes_onto_real_navmesh_stairs(), guided_climb_wall_hop_shaft_14m_climbs_real_navmesh_shaft_and_mantles_top(), audit_corridor_clips(), plan_indoor_corridor(), DISALLOWED_LINK_COST, mark_respawn_pits(), plan_indoor_navmesh(), plan_indoor_navmesh_with_pricer() (+27 more)

### Community 35 - "IndoorNavMesh"
Cohesion: 0.09
Nodes (13): FUNNEL_MAX_INWARD_PULL_M, FUNNEL_PORTAL_PULL_RATIO, filter_parkour_borders(), IndoorNavMesh, IndoorNavMeshInner, LinkMap, PenaltyMap, U32FastHasher (+5 more)

### Community 37 - "WorkerId"
Cohesion: 0.05
Nodes (29): CipherSolverWorker, ConsoleHackingWorker, ConsoleSolverWorker, CorpusSolverWorker, GrineerSolverWorker, NarmerSolverWorker, WorkerId, Archwing (+21 more)

### Community 38 - "devDependencies"
Cohesion: 0.07
Nodes (32): dependencies, solid-js@^1.9.5, @tauri-apps/api@^2.5.0, devDependencies, jsdom@^26.1.0, @solidjs/testing-library@^0.8.10, tailwindcss@^4.1.4, @tailwindcss/vite@^4.1.4 (+24 more)

### Community 39 - "ffi.rs"
Cohesion: 0.08
Nodes (39): bake_tile(), bake_tile_polymesh(), bake_tile_polymesh_with_solids(), DetourNavMesh, flatten_soup(), link_cost_trampoline(), RawTileData, TilePolyMesh (+31 more)

### Community 40 - "ReplayStore"
Cohesion: 0.11
Nodes (27): replay_commands_work_in_pure_3d_and_reject_map_subcommands(), args(), dyn_obs_near(), fmt_keys(), fmt_opt_m(), handle_replay_cmd(), handle_replay_cmd_with_store(), replay_events_merges_incidents_and_filters_by_kind() (+19 more)

### Community 41 - "capability_reader.rs"
Cohesion: 0.07
Nodes (19): ARCHWING_MOUNT_RADIUS_M, avatar_form_from_vehicle(), CARRYABLE_ATTACH_RADIUS_M, classifies_all_six_warframes_and_generic_fallback(), detects_carryable_attachment_and_nullifier_bubble_proximity(), first_normalized_suit_name(), FRAME_SARYN, GENERIC_SUIT_BASES (+11 more)

### Community 42 - "tas_abilities_tests.rs"
Cohesion: 0.05
Nodes (11): box_tris(), corridor_geom(), floor_quad(), titania_razorwing_capsule_and_desync_observer(), wukong_cloud_walker_ghost_flight_and_combat_filtering(), box_tris(), combat_does_not_shoot_through_balcony_fence_in_coll_geom(), combat_los_origin_from_camera_sees_over_low_cover() (+3 more)

### Community 43 - "launcher_worker.rs"
Cohesion: 0.10
Nodes (26): classify_post_node_click_retries_rollover_and_picks_mission_variant(), box_at(), classify_post_node_click(), classify_post_node_click_handles_confirm_retry_and_launched(), classify_post_node_click_picks_normal_row_over_fissure_nightmare_kuva_alert_sortie(), CONFIRM_LABELS, COUNTDOWN_LABELS, DEFAULT_MAX_STEPS (+18 more)

### Community 44 - "compilerOptions"
Cohesion: 0.12
Nodes (15): compilerOptions, allowSyntheticDefaultImports, esModuleInterop, isolatedModules, jsx, jsxImportSource, module, moduleResolution (+7 more)

### Community 45 - "replay.rs"
Cohesion: 0.05
Nodes (51): aggregate_batch(), analyze_frames(), analyze_frames_detects_stall_hotspot_excluding_kneel(), analyze_frames_with_geometry(), analyze_frames_with_geometry_classifies_wall_clip_and_legacy_tile_id_deserializes(), analyze_replay_dir(), analyze_replay_dir_with_geometry(), BatchReport (+43 more)

### Community 46 - "1. Аудит текущих слоёв чтения (`wf_mem`, PhysX, `InteractiveBarrier`, `WFS3`)"
Cohesion: 0.18
Nodes (10): 1.1. Реестр сущностей `wf_mem` (`crates/wf_mem/src/reader.rs`, `capability_reader.rs`, `names.rs`), 1.2. PhysX 4.1 (`crates/wf_spatial/src/physx.rs`, `crates/wf_mem/src/reader.rs`, `world_shims.rs`), 1.3. `InteractiveBarrier` и запись в `WFR1`/`WFS3`, 1. Аудит текущих слоёв чтения (`wf_mem`, PhysX, `InteractiveBarrier`, `WFS3`), 2.1. Последний прогон `tas_1796259327854` (27.3 с, 545 кадров, `focus_lost`, rev `609cf0ef`), 2.2. Прогоны Ukko с `door_or_barrier` у закрытых `DoorLeaf`, 2. Аудит сохранённых реплеев `WFR1`/`WFS3` (Ukko, Бездна Орокин), 3. Что отсутствует и почему нужен `task`-тикет на живой дамп (+2 more)

### Community 47 - "goal_router.rs"
Cohesion: 0.07
Nodes (29): CorridorRebuildEvent, GoalChanged, HazardIntersected, Initial, OffCorridor, direct_fallback_path(), exp_binary_search_furthest(), exp_binary_search_furthest_matches_linear_in_o_log_jump_probes() (+21 more)

### Community 48 - "SceneDump"
Cohesion: 0.16
Nodes (14): binary_wfs3_scene_dump_roundtrips_3d_geometry_and_dynamic_primitives(), SCENE_MAGIC, SceneDump, SceneMeta, SceneMetaOwned, wfs3_loader_rejects_legacy_wfs2_json_and_garbage(), ArcProbe, InteractiveBarrier (+6 more)

### Community 49 - "wf_proto/src/abilities.rs"
Cohesion: 0.06
Nodes (41): AbilityProfile, AbilityRuleMode, KeepActive, Off, Periodic, Upkeep, AbilitySlotRule, AbilitySlotStateDto (+33 more)

### Community 50 - "nav_v2_adapters_tests.rs"
Cohesion: 0.04
Nodes (53): CursorModeStepOutput, DEFAULT_MAX_ACCEL_RAD_S2, DEFAULT_PRE_ALIGN_CONE_RAD, HARD_MAX_ACCEL_RAD_S2, SCurveCameraArbiter, SCurveConfig, SCurveStepOutput, CALIB_SETTLE_MS (+45 more)

### Community 51 - "executor.rs"
Cohesion: 0.07
Nodes (35): AheadWindow, AIR_BRAKE_HORIZON_S, AIR_DJ_LATERAL_ERR_M, AIR_DJ_TURN_RAD, AIR_ROLL_MIN_STRAIGHT_M, AIR_ROLL_MIN_T_AIR_S, BJ_DOORWAY_EXIT_STRAIGHT_M, BJ_MIN_STRAIGHT_M (+27 more)

### Community 52 - "modal_worker.rs"
Cohesion: 0.07
Nodes (36): DEFAULT_POLL_HZ, EndlessVoteResolution, evaluate_modal_frame(), FALLBACK_CONTINUE_VH, FALLBACK_EXTRACT_VH, MAX_POLL_HZ, MIN_POLL_HZ, modal_worker_clamps_poll_hz_to_60_120_and_performs_zero_captures_when_idle() (+28 more)

### Community 53 - "AgentState"
Cohesion: 0.09
Nodes (12): AbilityBuildParams, clear_los_range_m(), step_archwing_6dof(), step_kdrive_turn(), wrap_pi(), norm2(), norm3(), RespawnPit (+4 more)

### Community 54 - "arrival.rs"
Cohesion: 0.05
Nodes (43): AIR_HARD_LANDING_VY_M_S, AIR_HOT_SPEED_M_S, ARRIVAL_ENGAGE_DIST_XZ_M, ARRIVAL_MAX_DY_M, ArrivalInput, ArrivalTargetKind, Console, ExtractionPad (+35 more)

### Community 55 - "arrival.rs"
Cohesion: 0.14
Nodes (17): SCAN_A, SCAN_S, SCAN_SHIFT, airborne_arrival_at_22_m_s_uses_aim_glide_and_counter_wasd_brake_then_settles(), combat_standoff_keeps_5_to_8_m_ring_from_point_blank_and_far_starts_wasd_only(), combat_standoff_wall_probe_flips_strafe_and_holds_when_boxed_in(), eval_single(), extraction_pad_sweeps_after_3s_motionless_hold() (+9 more)

### Community 56 - "minigames_tests.rs"
Cohesion: 0.07
Nodes (19): extract_corpus_hex_masks_and_solve_across_16x9_and_21x9(), corpus_oob_mask(), default_corpus_hex_centers(), is_corpus_single_component(), is_corpus_solved(), rotate_hex_mask_cw(), scancode_for_key_name(), solve_corpus_board() (+11 more)

### Community 58 - "wf_autopilot/src/portau.rs"
Cohesion: 0.17
Nodes (30): alphabeta(), compressed_draw_buckets(), draw_specific(), encode_canon_move(), eval_move_in_tree(), eval_root_move(), eval_swap_all_sampled(), evaluate_leaf() (+22 more)

### Community 59 - "ballistics.rs"
Cohesion: 0.07
Nodes (31): AIR_ROLL_BOOST_MAX, AIR_ROLL_BOOST_MIN, bisect_zero(), BJ_MIN_VY, BJ_PITCH_VV_MAX, BJ_PITCH_VV_MIN, BJ_VH_MAX, BJ_VH_MIN (+23 more)

### Community 60 - "runtime/mod.rs"
Cohesion: 0.08
Nodes (24): EeLogEvent, BountyStageChanged, EndlessRotationPrompt, MissionControlReady, MissionOutcome, WaveOrRoundCompleted, EeLogParser, EeLogState (+16 more)

### Community 61 - "ControlPanel.tsx"
Cohesion: 0.05
Nodes (72): ControlPanel(), renderActiveTab(), renderPrimaryActions(), ControlPanelProps, FLAT_TABS, NAV_GROUPS, NavGroupDef, NavTabDef (+64 more)

### Community 62 - "eelog.rs"
Cohesion: 0.09
Nodes (22): arm(), ARMED_WINDOW, cinematic_skip_routes_through_input_lease_and_respects_priority(), CINEMATIC_SKIP_TTL, dispatch_cinematic_skip_key(), eelog_override_wins_and_fallback_used_only_without_it(), eelog_path(), eelog_reopen_detects_file_replacement_even_when_new_file_is_larger() (+14 more)

### Community 63 - "abilities_store.rs"
Cohesion: 0.11
Nodes (35): config_lock(), config_path(), CONFIG_PATH_OVERRIDE, CONFIG_STORE, current_config(), DEFAULT_ABILITIES_CONFIG_PATH, default_state(), delete_profile() (+27 more)

### Community 64 - "hud_waypoint.rs"
Cohesion: 0.14
Nodes (30): ACTIVE_FLAG, classify_waypoint_kind(), contains_ci(), dist_sq(), dormant_tactical_hack_marker_never_hijacks_capture_or_extraction(), extract_hud_waypoint_from_objects(), extract_hud_waypoint_with_mem(), extraction_unlocked_beats_objective_and_locked_exit_ignored() (+22 more)

### Community 65 - "ui_vision.rs"
Cohesion: 0.10
Nodes (30): classify_incarnon_reticle(), CorpusHexExtraction, detect_endless_vote_buttons_across_16x9_and_21x9_and_reject_uniform_frames(), detect_incarnon_full_charge(), detect_incarnon_full_charge_distinguishes_full_active_partial_red_glow_and_flash(), edit_distance(), extract_corpus_hex_masks(), find_ui_label() (+22 more)

### Community 66 - "default.json"
Cohesion: 0.33
Nodes (5): description, identifier, permissions, $schema, windows

### Community 67 - "Geometry"
Cohesion: 0.13
Nodes (37): BandNode, build_segment_metadata_cached(), CLEAR_TARGET_M, CLIP_GUARD_THRESHOLD_M, collect_blocking_dynamics(), crouch_corridor_sweep(), detour_blocking_dynamics(), DOORWAY_WIDTH_THRESHOLD_M (+29 more)

### Community 68 - "workers.rs"
Cohesion: 0.05
Nodes (27): GuardContext, GuardOrchestrator, .TIER_ORDER, GuardWorker, AttachGuard, CinematicGuard, DesyncGuard, DownedGuard (+19 more)

### Community 69 - "build_full_fixture"
Cohesion: 0.17
Nodes (15): build_full_fixture(), delegation_flags_and_wrong_typeinfo_skip_fields_safely(), FakeMem, PlayerVitals, read_active_form_energy(), read_active_form_energy_follows_delegation_handle_when_delegated(), read_active_form_energy_supports_delegated_suits_and_validates_shadow(), read_active_incarnon_decodes_ready_switching_active_and_holstered() (+7 more)

### Community 70 - "ability_controller_tests.rs"
Cohesion: 0.07
Nodes (43): AbilityCastCommand, AbilityController, .INTER_SLOT_GAP_MS, .SLOT_LOCKOUT_MS, AbilityTickInput, AbilityTickOutput, has_enough_energy(), HOLD_MAX_MS (+35 more)

### Community 71 - "hud_waypoint_probe.py"
Cohesion: 0.11
Nodes (15): _read_live_exe_bytes(), _resolve_live_rvas(), classify_waypoint_kind(), _dist3(), extract_hud_waypoints(), is_valid_world_pos(), main(), read_linked_effect_pos() (+7 more)

### Community 72 - "sig_scanner.py"
Cohesion: 0.15
Nodes (14): _collect_rip_lea_xrefs(), _find_exact_cstr_rvas(), _find_unique_cstr_rva(), _longest_anchor(), parse_pattern(), parse_pe_sections(), resolve_ability_offsets_for_build(), resolve_ability_offsets_from_pe() (+6 more)

### Community 73 - "nav_v2_executor_tests.rs"
Cohesion: 0.21
Nodes (21): ahead_window_capsule_sweep_blocks_tall_pillar_and_popup_barrier_but_allows_door_leaf(), ahead_window_compute_with_hint_prevents_multifloor_loop_jump_and_falls_back_off_corridor(), ahead_window_detects_l_corner_post_corner_chord_and_signed_lateral_err(), ahead_window_stops_straight_clear_at_low_vent_narrow_width_parkour_edge_and_stop_goal(), air_chain_brakes_high_speed_wall_slam_even_with_air_jump_remaining(), air_chain_brakes_with_aim_glide_counter_wasd_on_wall_hit_or_fast_stop_goal(), build_parkour_chain_corridor(), build_wide_l_corridor() (+13 more)

### Community 74 - "execute_run"
Cohesion: 0.14
Nodes (9): active(), apply_ctrl(), build_trace_report(), execute_run(), clear_trace(), current_or_last_replay_id(), is_active(), parse_profile() (+1 more)

### Community 75 - "async_writer.rs"
Cohesion: 0.09
Nodes (11): async_writer_roundtrip_streams_world_route_frames_and_flushes_meta(), AsyncReplayWriter, DEFAULT_CTRL_CAPACITY, DEFAULT_FRAME_CAPACITY, drop_without_explicit_shutdown_flushes_and_finalizes_active_run(), minimal_scene(), seam2_wfs3_async_roundtrip_hotspot_sectors_and_route_version_continuity(), SharedCounters (+3 more)

### Community 76 - "Handoff: human-like aiming mode (`aim_human`) with detailed UI configuration"
Cohesion: 0.11
Nodes (18): 10. Non-goals and upgrade paths, 1.1 The seven layers and where they land, 1.2 Why phases instead of one curve (for reviewers), 1.3 Corrections to the research pseudo-code, 1. Research basis → what the generator must reproduce, 4. Parameters (26 keys; units are what the UI shows), 5. Work plan, 6.1 Generator (`crates/wf_autopilot/tests/aim_human_tests.rs`) (+10 more)

### Community 78 - "contracts.rs"
Cohesion: 0.11
Nodes (18): FastPose, FrameAbilityToggles, FrameSourceMode, AbilitiesOff, Auto, Manual, HackMode, AutoCipherWithFallback (+10 more)

### Community 79 - "aim_human.rs"
Cohesion: 0.12
Nodes (13): clock_seed(), HumanAimState, KEYS, MAX_CORRECTIONS, MIN_REACTION_S, Phase, Pulse, React (+5 more)

### Community 80 - "navmesh_overlay.rs"
Cohesion: 0.11
Nodes (21): AB_ROUTE_Y_OFFSET, above_cut(), append_ab_route_geometry(), append_parabolic_link(), append_wall_hop_shaft_link(), BakedPayload, BakerHandle, BORDER_Y_OFFSET (+13 more)

### Community 81 - "physx.rs"
Cohesion: 0.08
Nodes (22): classify_dynamic_box(), ClosestSurface, DYN_MIN_EXTENT, DYN_MOVEMENT_BITS, dynamic_obstacle_filter_keeps_void_barriers_and_doors_while_excluding_npcs_and_view_meshes(), FLAG_TRIGGER, geometry_from_shapes_handles_extreme_and_non_finite_bounds(), ID (+14 more)

### Community 82 - "Iso"
Cohesion: 0.26
Nodes (16): triangulate_region(), assert_soup_valid(), capsule_sphere_and_height_triangulate_with_outward_normals_and_holes(), cross(), dot(), level_bounds_empty_returns_none_and_nonempty_returns_union(), mesh_filters_nan_and_degenerate_tris_and_applies_world_transform(), quat_y() (+8 more)

### Community 83 - "replay_inspector.rs"
Cohesion: 0.11
Nodes (19): action_color(), card_frame(), clearance_badge(), clearance_badge_applies_clip_tight_clear_thresholds(), draw_inspected_shape_card(), draw_inspector(), draw_key_pills(), draw_pill() (+11 more)

### Community 85 - "InputLeaseOwner"
Cohesion: 0.13
Nodes (10): focus_guard_immediately_aborts_highest_other_owner(), InputLeaseManager<B>, InputLeaseOwner, CinematicSkip, DevApiOrLauncher, FocusGuard, Gameplay, None (+2 more)

### Community 86 - "aim_human_tests.rs"
Cohesion: 0.19
Nodes (25): A_CAP, arbiter_human_path_waits_out_the_reaction_inside_the_mouse_gate(), drive(), DT, first_pulse(), first_pulse_yaw(), in_pulse(), PX_PER_RAD (+17 more)

### Community 87 - "wf-bot/src/main.rs"
Cohesion: 0.07
Nodes (35): cli_arg_value(), cli_has_flag(), CloseHandle(), console_ctrl_handler(), CreateMutexW(), D3DKMTSetProcessSchedulingPriorityClass(), ERROR_ALREADY_EXISTS, GetAsyncKeyState() (+27 more)

### Community 88 - "EspConfigDto"
Cohesion: 0.20
Nodes (20): set_config_path_override(), active_preset(), apply_esp_config_patch(), current_esp_config(), delete_preset_in(), esp_config(), http_state_tune_and_reset_update_locomotion_policy_and_persist_toml(), list_presets_in() (+12 more)

### Community 89 - "wf_recast_shim.cpp"
Cohesion: 0.11
Nodes (16): WfNavMesh, WfNavMeshQuery, wf_navmesh_add_tile(), wf_navmesh_create(), wf_navmesh_destroy(), wf_navmesh_export_tile_borders(), wf_navmesh_export_tile_polys(), wf_navmesh_find_straight_path() (+8 more)

### Community 90 - "WfSolidBox"
Cohesion: 0.14
Nodes (18): bake_tile_polymesh_internal(), build_tile_data_internal(), wf_bake_tile(), wf_bake_tile_polymesh(), wf_polymesh_build_tile_data(), WfSolidBox, aabb_hi, aabb_lo (+10 more)

### Community 91 - "director_tests.rs"
Cohesion: 0.12
Nodes (14): blocking_orokin_pressure_plate_routes_walk_over_and_cools_down_while_ignoring_side_traps(), capture_lifecycle_chase_kill_to_downed_interact_to_extract(), endless_vote_modal_clicks_battle_until_target_rotations_then_extract(), ent(), mid_mission_lotus_capture_to_exterminate_and_lockdown_reset_stop_gates_preserving_session_pits(), mobile_defense_and_carryables_pick_up_datamass_before_console_and_defend(), nearby_elevator_door_control_console_triggers_interact_with_cooldown(), open_world_hub_npc_bounty_board_gate_5_stages_and_field_or_hub_requeue() (+6 more)

### Community 92 - "GeometrySnap"
Cohesion: 0.13
Nodes (11): capsule_sweep_catches_narrow_doorframe_corner_and_low_lintel_missed_by_center_ray(), GeometrySnap, GeomSnap, Box, Capsule, Convex, Height, Mesh (+3 more)

### Community 93 - "TasAction"
Cohesion: 0.09
Nodes (18): TasAction, AbilityCast, AimGlide, AirRoll, BrakeDoubleJump, BulletJump, DoubleJump, FlightThrust3D (+10 more)

### Community 94 - "tauri.conf.json"
Cohesion: 0.12
Nodes (15): app, security, windows, withGlobalTauri, build, devUrl, frontendDist, bundle (+7 more)

### Community 95 - "dev_api.rs"
Cohesion: 0.04
Nodes (63): global_input_lease(), AbilitiesPatchRequest, ACTIVE_PRESET, append_ocr_log(), build_esp_frame(), build_objects(), build_route(), build_state() (+55 more)

### Community 96 - "spy_reader.rs"
Cohesion: 0.09
Nodes (35): CLIENT_REGION_ENTRY_BYTES, CLIENT_REGION_MAX_ENTRIES, decode_vault_code(), decodes_valid_fornax_vault_codes_and_rejects_invalid(), dist_sq(), ENTITY_TAG_SYM_OFF, extract_spy_consoles_with_mem(), extracts_ordered_consoles_handles_repeated_digits_and_advances_progress() (+27 more)

### Community 97 - "UinputInputBackend"
Cohesion: 0.19
Nodes (10): char_events(), cursor_events(), Ev, event_sequences_end_with_one_syn_report(), key_events(), mouse_btn_events(), mouse_move_events(), SYN (+2 more)

### Community 98 - "mining_worker.rs"
Cohesion: 0.09
Nodes (20): always_targets_gem_spot_center_even_when_passing_sweet_spot(), evaluate_node(), IDLE_POLL_INTERVAL, lead_compensation_triggers_for_scalar_gem_spot_center(), MiningDecision, MiningInner, MiningRuntime, MiningTargetKind (+12 more)

### Community 99 - "Исследование: выбор вариантов узла в UI Vision и контракт `wf-overlay`"
Cohesion: 0.20
Nodes (9): 1. Почему `execute_launch_vision` / `classify_post_node_click` не запустил `ukko`, 2. Текущая классификация вариантов в `dev_api.rs` / `ui_vision.rs` и крайние случаи Warframe, 3. Как сейчас передаются и сохраняются настройки (`wf_proto`, `warframe-tas`, `wf-dev`, `wf-overlay`), Дефект 1 (главная причина): промах детектора `has_special_variant`, Дефект 2 (каскадное ложное срабатывание / зацикливание): fallback в `classify_post_node_click`, Дефект 3 (скрытый баг выбора строки): `find_ui_label` кликнет **в Разрыв вместо обычной миссии**, даже если добавить `"разрыв"`, Исследование: выбор вариантов узла в UI Vision и контракт `wf-overlay`, Ключевые крайние случаи (EN + RU) (+1 more)

### Community 100 - "InteractiveMarker"
Cohesion: 0.24
Nodes (12): cap_cell(), classifies_interactive_markers_and_publishes_global_snapshot(), default_capability_snapshot(), InteractiveMarker, latest_capabilities(), LATEST_CAPABILITIES, latest_interactive_markers(), LATEST_MARKERS (+4 more)

### Community 101 - "uinput_linux.rs"
Cohesion: 0.06
Nodes (38): ABS_X, ABS_Y, BTN_BACK, BTN_LEFT, BTN_RIGHT, char_key(), DEVICE_NAME, EV_ABS (+30 more)

### Community 102 - "ocr_worker.py"
Cohesion: 0.12
Nodes (28): _box_color(), _emit(), _handle_portau_request(), _handle_request(), _init_en_engine(), _init_engine(), _load_font(), main() (+20 more)

### Community 103 - "plan_parkour_chain"
Cohesion: 0.33
Nodes (15): CorridorDpConfig, plan_parkour_chain(), calibrated_35ms_model_90deg_tight_corner_at_12m_schedules_pre_corner_ground_roll(), calibrated_35ms_model_90deg_wide_corner_at_12m_redirects_with_double_jump_not_wall_slam(), degenerate_and_empty_paths_return_none(), full_45m_solve_is_deterministic_and_under_budget(), low_doorway_lintel_at_4m_selects_ground_roll_then_bullet_jump_air_roll(), low_doorway_segment_metadata_selects_ground_roll_then_bullet_jump_air_roll() (+7 more)

### Community 105 - "capture.rs"
Cohesion: 0.04
Nodes (61): bgra_to_rgba(), BI_RGB, BitBlt(), bitblt_rgba(), BitmapGuard, BitmapInfoHeader, capture_area(), capture_area_wire_format_matches_kwin_signature() (+53 more)

### Community 106 - "Kind"
Cohesion: 0.18
Nodes (11): info(), Kind, Box, Capsule, Convex, HeightField, Mesh, Plane (+3 more)

### Community 107 - "PhysicsModel"
Cohesion: 0.14
Nodes (8): ImpulseCalibrator, corner_speed_cap(), ground_step_time(), ParabolicArcChecker, AlwaysClearChecker, LCornerWallChecker, LintelArcChecker, PhysicsModel

### Community 108 - "draw_3d_viewport"
Cohesion: 0.11
Nodes (36): add3(), append_dynamic_obstacles(), append_player_geometry(), append_ribbon_segment(), append_world_dynamic_obstacles(), camera_collision_blocks_follow_and_freefly_from_entering_walls_and_fov_is_wider(), CameraMode, FirstPerson (+28 more)

### Community 109 - "physx_bvh_sdf_tests.rs"
Cohesion: 0.24
Nodes (10): FLAG_SCENE_QUERY, Iso, assert_vec3_near(), build_floor_into(), clearance_gradient_xz_points_strictly_away_from_nearest_wall_in_narrow_corridor(), closest_point_and_normal_exact_for_box_sphere_and_capsule(), closest_point_and_normal_exact_for_convex_mesh_and_height(), ID_Q (+2 more)

### Community 111 - "world_shims.rs"
Cohesion: 0.13
Nodes (14): blocks_view(), COLLISION, DYNAMIC_OBSTACLES, foreground_pid(), game_focused(), GEOM, GetAsyncKeyState(), GetForegroundWindow() (+6 more)

### Community 112 - "MovementProfile"
Cohesion: 0.04
Nodes (36): ALL_PROFILES, profile_label(), TELEMETRY, DesyncCorrection, ExitFlightForInteract, None, ResetToParkourAir, DesyncObserver (+28 more)

### Community 113 - "engine.rs"
Cohesion: 0.03
Nodes (90): http_removed_map_and_tiles_return_404_and_pure_3d_endpoints_succeed(), ABILITY_TAP_HOLD_MS, AbilityDispatch, ARBITER_TEL, build_nav_v2_replay_records(), build_no_locomotion_directive(), build_no_locomotion_directive_with(), build_scene_dump() (+82 more)

### Community 115 - "entity_dump.py"
Cohesion: 0.23
Nodes (15): _active_rvas(), capture(), export_catalog(), find_warframe_pid(), header(), main(), names(), ProcessEntry32W (+7 more)

### Community 116 - "nav_v2_adapters_tests.rs"
Cohesion: 0.08
Nodes (26): FlightFollowCorridor, FlightFollowDecision, FlightKind, Archwing, Sharkwing, Titania, Wukong, SCAN_1 (+18 more)

### Community 117 - "IncarnonController"
Cohesion: 0.12
Nodes (14): incarnon_controller_triggers_instantly_and_pauses_all_actions_until_transform_finishes(), IncarnonController, .BAILOUT_COOLDOWN_MS, .MMB_HOLD_MS, .PRE_QUIET_MS, .RETRY_BUDGET_MS, .RETRY_COOLDOWN_MS, .RETRY_GAP_MS (+6 more)

### Community 118 - "vitals.rs"
Cohesion: 0.05
Nodes (88): resolve_ability_offsets_from_pe_bytes(), resolve_entity_type_from_pe(), resolve_rvas_from_pe_bytes(), resolve_skeleton_offsets_from_pe_bytes(), collect_rip_lea_xrefs(), find_exact_cstr_rvas(), find_pe_section(), find_pe_section_slice() (+80 more)

### Community 119 - "input_lease.rs"
Cohesion: 0.11
Nodes (16): GetSystemMetrics(), InputLeaseManager<PlatformInputBackend>, KeyIn, MouseIn, PlatformInputBackend, prime_platform_device(), priority_preemption_releases_all_keys_on_owner_switch(), RawIn (+8 more)

### Community 121 - "mining_reader.rs"
Cohesion: 0.16
Nodes (30): CACHE, CachedMiningLua, closure_source_is_mining_reticle(), collect_nodes_from_table(), is_heap_ptr(), LUA_TBOOL, LUA_TFUNC, LUA_TNUMBER (+22 more)

### Community 122 - "TasTelemetry"
Cohesion: 0.09
Nodes (13): AbilityStepParams, evaluate_live_mission(), infer_carry_kind(), LiveMissionEval, NoLocomotionTickInput, resolve_nav_v2_worker_and_family(), TasTelemetry, TransitionPhase (+5 more)

### Community 123 - "test_ability_probe.py"
Cohesion: 0.09
Nodes (12): classes_from_snapshot(), code(), export(), rust_offsets_code(), AbilityDiffProbeTests, _encode_enc_f32(), EntityDumpNecramechCatalogTests, _make_suit_pair_fixture() (+4 more)

### Community 124 - "wf_autopilot/src/portau.rs"
Cohesion: 0.14
Nodes (31): benchmark_1000_games_crushes_greedy_and_beats_tactical_1ply(), benchmark_known_deck_dominates_expectiminimax(), BOARD_SLOTS, Rank, COPIES_PER_BUCKET, deal_random_game(), DECK_BUCKETS, draw_random_card() (+23 more)

### Community 125 - "SigScannerTests"
Cohesion: 0.17
Nodes (6): _build_synthetic_pe(), _pack_rip_disp32(), SigScannerTests, emit_lea(), place(), emit_lea()

### Community 127 - "HudWaypointKind"
Cohesion: 0.18
Nodes (13): HudDoorwayWaypoint, latest_hud_waypoint(), latest_hud_waypoint_telemetry(), LIVE_HUD_WAYPOINT, publish_live_hud_waypoint(), publishes_and_clears_live_hud_waypoint(), HudWaypointKind, Doorway (+5 more)

### Community 128 - "nav_v2_world_tests.rs"
Cohesion: 0.06
Nodes (18): TelemetrySanitizer, .MAX_CAM_DT_S, .MAX_LIVE_CLEARANCE_M, .MIN_CAM_DT_S, build_dual_doorway_room(), goal_router_rebuilds_strictly_on_three_events_and_detours_stamped_updraft(), goal_router_uses_hud_waypoint_as_doorway_branch_bias_and_ignores_180m_ping_pong(), locked_door_triggers_hazard_intersected_detour_and_180m_initial_hud_glitch_is_rejected() (+10 more)

### Community 129 - "RcGuard"
Cohesion: 0.14
Nodes (7): compute_clearance_opening_mask(), RcGuard, chf, cset, dmesh, pmesh, solid

### Community 130 - "adapters.rs"
Cohesion: 0.05
Nodes (44): binary_search_furthest_clear(), binary_search_furthest_clear_matches_linear_in_log_n_probes(), ChordProbe, Blocked, Clear, TooClose, FLIGHT_BOOST_MIN_CHORD_M, flight_capsule_clear() (+36 more)

### Community 131 - "nav_v2_vertical_recovery_tests.rs"
Cohesion: 0.19
Nodes (22): guided_climb_balcony_5_5m_chains_bj_apex_dj_and_air_roll_onto_landing_pad(), guided_climb_closed_loop_prediction_brakes_on_overshoot_and_fires_dj_or_air_roll_when_short(), guided_climb_gap_leap_crosses_chasm_without_premature_completion(), guided_climb_refuses_to_latch_when_far_off_launch_floor(), guided_climb_vaults_popup_barrier_with_low_bj_and_uses_dj_under_low_ceiling(), guided_drop_avoids_respawn_pit_hops_railing_and_cancels_heavy_landing(), hazard_recovery_escalates_locked_door_without_wall_banging_and_releases_on_alternate_route(), hazard_recovery_exits_updraft_column_with_single_lateral_air_roll_and_zero_vertical_oscillation() (+14 more)

### Community 132 - "WfQueryFilter"
Cohesion: 0.12
Nodes (12): extract_portal_points(), find_nearest_poly_with_fallback(), seg_hits_aabb_3d(), wf_navmesh_find_portal_corridor(), WfQueryFilter, m_cb, m_dyn_box_count, m_dyn_boxes (+4 more)

### Community 133 - "minigames.rs"
Cohesion: 0.08
Nodes (35): extract_grineer_across_1080p_1440p_16x9_and_3440x1440_21x9(), extract_grineer_observation(), angular_diff_rad(), CIPHER_FALLBACK_TIMEOUT_S, CONSOLE_SOLVER_TIMEOUT_S, CORPUS_HEX_PITCH_H, CORPUS_INTERNAL_EDGES, CorpusClick (+27 more)

### Community 134 - "Issue tracker: GitHub"
Cohesion: 0.33
Nodes (5): Conventions, Delete after completion, Fetch, Issue tracker: GitHub, Publishing via `gh`

### Community 135 - "wf_recast_shim.h"
Cohesion: 0.08
Nodes (22): WfNavMesh, WfNavMeshQuery, WfTilePolyMesh, WfBorderEdge, a, b, outward_xz, poly_ref (+14 more)

### Community 136 - "DynamicObstacleKind"
Cohesion: 0.07
Nodes (21): ParabolicTubeOutcome, sweep_parabolic_tube(), BallisticTubeArcChecker, eval_bj_height_at(), solve_ballistic_pitch_threads_doorway_lintel_and_rejects_impossible_arcs(), sweep_parabolic_tube_catches_overhead_cornice_clears_ramp_and_respects_dynamics(), point_in_aabb(), seg_hits_aabb() (+13 more)

### Community 137 - "sys_input_linux.rs"
Cohesion: 0.11
Nodes (32): BITMAP_LEN, daemon_hotkeys_and_ioctl_number_match_kernel_headers(), device_bitmap(), device_bitmap_rejects_a_file_that_is_not_an_evdev_node(), Devices, DEVICES, evdev_to_vk(), event_paths() (+24 more)

### Community 138 - "pipeline.rs"
Cohesion: 0.07
Nodes (15): SCAN_ARCHWING_LAUNCHER, SCAN_KDRIVE_LAUNCHER, ImpulseKind, AirRoll, BulletJump, DoubleJump, ImpulseObservation, CompositeNavV2Extension<'a, 'b> (+7 more)

### Community 139 - "ReplaySender"
Cohesion: 0.09
Nodes (11): IncidentRecord, ReplayEvent, DecisionTick, FinishRun, FlushAndClose, Incident, RouteUpdate, StartRun (+3 more)

### Community 140 - "SkillDirective"
Cohesion: 0.16
Nodes (8): ArrivalDecision, PrecisionArrivalController, sanitize_dt(), SkillContext, SkillDirective, SkillExtension, CompositeNavV2Extension, VerticalRecoveryExtension

### Community 141 - "reachability.rs"
Cohesion: 0.10
Nodes (24): DXZ_COLS, DXZ_MAX, DY_MIN, DY_ROWS, fill_interior_gaps(), GRID_STEP, MAX_PITCH_RAD, MAX_STEPS (+16 more)

### Community 142 - "nav_v2/mod.rs"
Cohesion: 0.07
Nodes (25): CorridorEvent, Clear, Corner, Doorway, LowVent, ParkourEdge, StopGoal, DOORWAY_LINTEL_DEFAULT_H_M (+17 more)

### Community 143 - "Domain Docs"
Cohesion: 0.40
Nodes (4): Before exploring, read these, Domain Docs, Layout, Vocabulary and ADR alignment

### Community 144 - "Object"
Cohesion: 0.29
Nodes (18): classify_frame_kind(), classify_hack_faction(), classify_interactive_marker(), contains_ci(), dist3(), extract_active_suit_class(), hierarchy_matches_any(), is_archwing_entity() (+10 more)

### Community 145 - "PresetFile"
Cohesion: 0.20
Nodes (7): AbilitiesDeleteResponse, AbilitiesMutationResponse, AbilitiesResponse, apply_tune_patch(), build_tune_map(), PresetFile, SavedCtrlConfig

### Community 146 - "AimHuman.test.tsx"
Cohesion: 0.10
Nodes (23): f32Shortest(), normalizeTuneResponse(), parseHackMode(), postTune(), applyLocalTune(), handleTune(), Call, DAEMON_TUNE (+15 more)

### Community 147 - "Handoff: кросс-платформенная поддержка Linux + Wayland + KDE"
Cohesion: 0.15
Nodes (11): 1. Состояние одной страницей, 2.1. Фаза 5 — калибровка и живые прогоны (нужно явное согласие владельца: автопилот сам играет на его аккаунте), 2.2. Фаза 6 — `wf-overlay` под Wayland, 2.3. Открытые вопросы, 2.4. Осознанно не сделано, 2. Что осталось сделать, 4. Правила, которые нельзя нарушать, 5. Ошибки, которые поймал только живой запуск (+3 more)

### Community 148 - "root_cause.rs"
Cohesion: 0.11
Nodes (19): normalize_action_name(), ReplayHotspot, sector_id_for_pos(), aabb_dist(), classifies_all_ten_root_cause_classes_in_priority_order(), classify_hotspot(), RootCauseEvidence, RootCauseKind (+11 more)

### Community 149 - "PolicyAdapter"
Cohesion: 0.17
Nodes (10): should_cancel_gauss_rush(), AbilityTrigger, any_frame_ability_allowed(), norm3_or(), PolicyAdapter, PolicyAdapterInput, PolicyAdapterInput<'a>, PolicySkillExtension (+2 more)

### Community 150 - "EspCanvas.tsx"
Cohesion: 0.13
Nodes (22): DEFAULT_DAEMON_PORT, fetchEspFrame(), handleCollapse(), handleExpand(), drawEspFrame(), drawPortauHint(), drawSpyConsoles(), EspCanvas() (+14 more)

### Community 152 - "Decision"
Cohesion: 0.14
Nodes (14): ADR-0030: Кросс-платформенная поддержка Linux + Wayland + KDE (игра под Proton), Consequences, Considered Options, Context, Decision, Критерии проверки каждой фазы, План внедрения, Правила для кода (действуют с Фазы 1) (+6 more)

### Community 153 - "with"
Cohesion: 0.18
Nodes (11): with, cache, cache-dependency-path, if-no-files-found, merge-multiple, name, node-version, path (+3 more)

### Community 154 - "live.rs"
Cohesion: 0.29
Nodes (20): abort_to_orbiter(), exec_mission_step(), handle_live_cmd(), is_already_in_mission(), is_mission_loaded_state(), is_orbiter_state(), launch_mission_vision(), launch_steps() (+12 more)

### Community 155 - "Local3DPath"
Cohesion: 0.21
Nodes (19): angle_between_xz(), compute_post_corner_dir(), compute_straight_chord_dir(), DOORWAY_WIDTH_M, first_nonzero_dir_xz(), geom_turn_angle(), initial_corridor_dir_xz(), NEAR_ENVELOPE_M (+11 more)

### Community 156 - "build"
Cohesion: 0.20
Nodes (10): name, runs-on, strategy, archive_ext, os_label, runner, build, include (+2 more)

### Community 157 - "d3"
Cohesion: 0.13
Nodes (4): BarrierEvaluation, ElevatorRide, WorldBarrierWorker, MissionDirector

### Community 158 - ".read_dynamic_near"
Cohesion: 0.29
Nodes (10): actor_array(), actors(), Sphere, Memory, MeshCache, np_physics(), Rd, Rd<'_, M> (+2 more)

### Community 160 - "reads_active_mining_node_with_gem_spot_from_fake_lua_registry"
Cohesion: 0.42
Nodes (5): FakeMem, node_entry(), reads_active_mining_node_with_gem_spot_from_fake_lua_registry(), tv(), tv_f32()

### Community 161 - "Mesh"
Cohesion: 0.16
Nodes (11): Geom, Box, Capsule, Convex, Height, Mesh, Sphere, Mesh (+3 more)

### Community 162 - "ARCHITECTURE.md"
Cohesion: 0.18
Nodes (7): ADR-0027: Corridor Maneuver Plan и Action Safety Tube, Consequences, Considered Options, ADR-0031: Автономная подсистема способностей на чтении памяти (`Ability System`), Consequences, Considered Options, Context

### Community 163 - "TraceReport"
Cohesion: 0.22
Nodes (8): Hotspot, PhaseSummary, RunResponse, SectorSpeed, TimeLossBreakdown, TraceEvent, TraceReport, WalkCounters

### Community 164 - "portau_worker.rs"
Cohesion: 0.06
Nodes (37): AUTOPLAY_COOLDOWN, build_esp_hint(), capture_live_frame(), DRAG_STEPS, dto_to_slot(), format_forecast_step_dto(), format_move_dto(), POLL_INTERVAL (+29 more)

### Community 165 - "tag"
Cohesion: 0.22
Nodes (9): tag, on, push, workflow_dispatch, tags, default, description, required (+1 more)

### Community 166 - "wf-dev/src/main.rs"
Cohesion: 0.21
Nodes (14): cli_rejects_removed_tiles_map_and_legacy_flags(), DEFAULT_TAS_PORT, director_cli_flags_build_tune_set_patch_and_validate_bounds(), main(), pure_3d_http_commands_route_audit_world_trace_and_bench_work(), run_cmd(), trace_start_sends_keep_query_only_when_flag_is_set(), tune_and_mission_commands_forward_director_keys_over_http_tune_endpoint() (+6 more)

### Community 167 - "cetus-bounties"
Cohesion: 0.22
Nodes (8): context, dockerfile, build, command, env_file, restart, services, cetus-bounties

### Community 169 - "prioritizes_tiles_within_64m_of_player_and_goal_then_drains_rest_into_arc_slot"
Cohesion: 0.36
Nodes (8): drop_shuts_down_cleanly_while_idle_and_while_baking(), empty_geom(), indoor_navmesh_worker_parallel_bake_and_concurrent_queries_have_zero_deadlocks(), NavMeshWorker<D>, parallel_batch_driver_publishes_immediate_player_priority_first_then_full_mission_and_links(), prioritizes_tiles_within_64m_of_player_and_goal_then_drains_rest_into_arc_slot(), wait_until(), world_pointer_change_resets_driver_and_rebuilds_without_stale_leak()

### Community 170 - "steps"
Cohesion: 0.36
Nodes (8): steps, steps, if, name, run, shell, uses, working-directory

### Community 171 - "run"
Cohesion: 0.29
Nodes (8): apply_overlay_mode(), exclude_window_from_capture(), register_toggle_shortcut(), run(), set_window_size(), target_panel_size(), toggle_overlay(), shutdown_requested()

### Community 172 - "V"
Cohesion: 0.24
Nodes (20): xform_shape_point(), add(), conj(), convex_closest(), cross(), dot(), height_closest(), mul() (+12 more)

### Community 173 - "FrameKind"
Cohesion: 0.18
Nodes (9): FrameKind, Gauss, Generic, Nova, Saryn, Titania, Volt, Wukong (+1 more)

### Community 174 - "TileCoord"
Cohesion: 0.11
Nodes (17): BatchMockDriver, BatchSnapshot, Focus, IMMEDIATE_PRIORITY_RADIUS_M, MockDriver, MockSnapshot, NavMeshWorker, pick_next_tile() (+9 more)

### Community 175 - "MissionDirector"
Cohesion: 0.26
Nodes (7): chase_atom(), DirectorConfig, DirectorObservation, hold_atom(), interact_atom(), nearest(), RawAtom

### Community 176 - "finiteNumber"
Cohesion: 0.33
Nodes (10): fetchMarketItems(), finiteNumber(), normalizeAbilityRuleMode(), normalizeAbilitySlotRule(), normalizeAbilitySlotState(), normalizeAbilitySlotTelemetry(), normalizeCastGesture(), normalizeMarketItem() (+2 more)

### Community 177 - ".sync_catalog_and_recent"
Cohesion: 0.31
Nodes (3): MarketItemsResponse, MarketScanStateDto, MarketWsStateDto

### Community 178 - "AimHumanConfig"
Cohesion: 0.23
Nodes (5): AimHumanConfig, AimVal, Bool, F32, U32

### Community 179 - "ADR-0032: Солвер мини-игры Portau на экранном CV и раздел «Интерфейс» в WF Overlay"
Cohesion: 0.33
Nodes (5): ADR-0032: Солвер мини-игры Portau на экранном CV и раздел «Интерфейс» в WF Overlay, Consequences, Considered Options, Context, Decision

### Community 180 - "market_worker.rs"
Cohesion: 0.05
Nodes (32): CACHE_FLUSH_EVERY_N, CATALOG_TTL_SECS, filter_and_sort_items(), HTTP_TIMEOUT, infer_trade_category(), is_platinum_label(), MarketQuery, MAX_LIVE_FEED_EVENTS (+24 more)

### Community 181 - "CarryItemKind"
Cohesion: 0.29
Nodes (6): CarryItemKind, Amphora, CoolantCanister, DataMass, PowerCell, VoidKey

### Community 182 - ".login"
Cohesion: 0.20
Nodes (8): cache_file_path(), data_dir(), disk_cache_roundtrip_is_atomic(), normalize_platform(), session_file_path(), trades_file_path(), write_json_atomic(), MarketAccountDto

### Community 183 - "Архитектура Warframe Tools (`ARCHITECTURE.md`)"
Cohesion: 0.40
Nodes (5): 2. Масштабирование и целевые уровни охвата (Target = Tier 2), 3. Структура репозитория и маппинг модулей, 4. Выбор стека и архитектурные решения (ADR Index), Архитектура Warframe Tools (`ARCHITECTURE.md`), Правила границ зависимостей (Compile-Time Import Guard)

### Community 186 - "wf_spatial/src/physics.rs"
Cohesion: 0.10
Nodes (24): AIR, Body, bullet_jump_without_drag_follows_analytic_parabola(), ctrl_shift_air_roll_uses_its_own_boost(), DT, FLAT, Floor, grounded_body() (+16 more)

### Community 187 - "director/mod.rs"
Cohesion: 0.07
Nodes (28): BarrierAction, BOUNTY_CONFIRM_NORM, bounty_tier_slot_norm(), CAPTURE_TO_EXTERMINATE_FALLBACK_S, DirectorDecision, HACK_CENTER_NORM, HACK_CIPHER_BTN_NORM, LIFE_SUPPORT_CRITICAL_PCT (+20 more)

### Community 188 - "release.yml"
Cohesion: 0.29
Nodes (6): env, CARGO_TERM_COLOR, jobs, name, permissions, contents

### Community 189 - "TaskAtomKind"
Cohesion: 0.22
Nodes (9): TaskAtomKind, CarryToSocket, ChaseKill, EmergencyUnblock, ExploreBountyStage, Extract, HoldOrClearZone, InteractObjective (+1 more)

### Community 190 - "WfTilePolyMesh"
Cohesion: 0.17
Nodes (11): WfTilePolyMesh, wf_free_tile_polymesh(), agent_height_m, agent_max_climb_m, agent_radius_m, ch, cs, dmesh (+3 more)

### Community 191 - "Warframe Tools"
Cohesion: 0.22
Nodes (8): 1. Модель мира и геометрия, 2. Навигация и поиск пути (`Nav v2`, слои 1–2), 3. Архитектура воркеров, безопасности и оркестрации, 4. Тактическое движение, физика и ввод (`Nav v2`, слои 3–4), 5. Бой, директор миссий и интерфейсы, 6. Реплеи и диагностика, 7. Платформа, Warframe Tools

### Community 193 - "3. Design"
Cohesion: 0.20
Nodes (10): 3.10 Profiles (starting values, not calibrated), 3.1 Integration: third path in the combat branch, 3.2 Phase machine and math (`aim_human.rs`), 3.3 RNG, 3.4 Units, 3.5 Resets, 3.6 Config surface (Rust API contract — lanes A and B code against this), 3.7 Engine delivery (`apps/wf-bot/src/tas/engine.rs`) (+2 more)

### Community 194 - "InputRequest"
Cohesion: 0.33
Nodes (6): InputRequest, Click, Key, Move, MoveRel, Type

### Community 195 - "reads_portau_snapshot_from_fake_lua_registry"
Cohesion: 0.42
Nodes (6): FakeMem, locates_registry_from_global_state_adjacent_to_l_gt_when_gc_slot_is_null(), node(), reads_portau_snapshot_from_fake_lua_registry(), tv(), tv_f32()

### Community 196 - "ADR-0028: Чистая 4-слойная архитектура навигации (`Nav v2`) и удаление legacy-стека"
Cohesion: 0.40
Nodes (5): ADR-0028: Чистая 4-слойная архитектура навигации (`Nav v2`) и удаление legacy-стека, Consequences, Considered Options, Context, Decision

### Community 197 - ".run_ws_loop"
Cohesion: 0.20
Nodes (6): build_ws_request(), WsCmd, AuthChanged, Reconnect, Resubscribe, SetStatus

### Community 199 - "LocomotionTab"
Cohesion: 0.32
Nodes (8): LocomotionTab(), selectFrameSourceMode(), selectManualFrame(), toggleFrameAbility(), frameToToggleField(), frameToTuneKey(), isSupportedFrame(), resolveFrameSource()

### Community 200 - "env"
Cohesion: 0.40
Nodes (5): EVENT_NAME, GH_TOKEN, INPUT_TAG, REF_NAME, env

### Community 201 - "CollisionDisplay"
Cohesion: 0.50
Nodes (4): CollisionDisplay, Off, Shaded, Wireframe

### Community 202 - "instant"
Cohesion: 0.12
Nodes (4): DY_MAX, best_pitch_for_high_balconies_reaches_steep_pitch_and_rejects_unreachable(), calibrated_parkour_model(), parkour_envelope_covers_bj_air_roll_and_double_jump_accurately()

### Community 203 - ".query"
Cohesion: 0.36
Nodes (3): inv_dir(), seg_box_inv(), segment_queries_hit_each_shape_kind_and_respect_pose_and_scale()

### Community 204 - "publish"
Cohesion: 0.50
Nodes (4): publish, name, needs, runs-on

### Community 205 - "build_tune_set_patch"
Cohesion: 0.27
Nodes (9): build_tune_set_patch(), DirectorCliFlags, extract_director_flags(), load_tune_presets_dyn(), parse_bounty_tier_arg(), parse_hack_mode_arg(), parse_rotations_arg(), save_tune_presets_dyn() (+1 more)

### Community 206 - "DynamicShape"
Cohesion: 0.33
Nodes (6): DynamicShape, Aabb, Box, Capsule, Convex, Sphere

### Community 207 - "WfBakeConfig"
Cohesion: 0.25
Nodes (8): WfBakeConfig, agent_height_m, agent_max_climb_m, agent_max_slope_deg, agent_radius_m, cell_height_m, cell_size_m, tile_size_m

### Community 209 - "format_hud_waypoint"
Cohesion: 0.16
Nodes (9): format_objects(), format_report(), format_state(), format_trace_samples(), format_world(), print_report(), format_hud_waypoint(), formats_hud_waypoint_telemetry_line() (+1 more)

### Community 211 - "Rarity"
Cohesion: 0.16
Nodes (10): key_to_scancode(), scan_to_evdev(), scan_to_evdev_covers_every_known_key_with_a_distinct_code(), scan_to_evdev_exact_values(), is_selected(), Rarity, Common, Rare (+2 more)

### Community 212 - "PxPerRadCalibrator"
Cohesion: 0.25
Nodes (6): PxPerRadCalibrator, .MAX_OBS_RAD, .MAX_PX_PER_RAD, .MIN_OBS_RAD, .MIN_PX_PER_RAD, .MIN_SENT_PX

### Community 213 - "InputBackend"
Cohesion: 0.12
Nodes (8): InputBackend, MockBackend, MockEvent, CursorPos, Key, MouseBtn, MouseRel, Unicode

### Community 214 - "FloorBand"
Cohesion: 0.50
Nodes (4): FloorBand, Current, Lower, Upper

### Community 216 - "WfOffMeshLink"
Cohesion: 0.29
Nodes (7): WfOffMeshLink, area, bidirectional, end, radius, start, user_id

### Community 217 - "ADR-0033: Выбираемый закон движения камеры по владельцу ввода (Human-Like Camera для `CombatAim`)"
Cohesion: 0.29
Nodes (5): ADR-0033: Выбираемый закон движения камеры по владельцу ввода (Human-Like Camera для `CombatAim`), Consequences, Considered Options, Context, Decision

### Community 219 - "3. Как проверять"
Cohesion: 0.33
Nodes (6): 3.1. Тулчейн, 3.2. Перед каждым коммитом, 3.3. Живые тесты (`--ignored`), 3.4. Демон на Linux, 3.5. `wf-overlay`, 3. Как проверять

### Community 220 - "overlay.rs"
Cohesion: 0.09
Nodes (15): clamp_panel_size(), daemon_port_defaults_and_validates(), DEFAULT_DAEMON_PORT, ESP_WINDOW_LABEL, get_daemon_port(), MAIN_WINDOW_LABEL, MODE_CHANGED_EVENT, ModeChangedPayload (+7 more)

### Community 221 - "InteractiveMarkerKind"
Cohesion: 0.40
Nodes (5): InteractiveMarkerKind, BountyNpcConversation, CarryablePickup, CipherConsole, ElevatorCallOrSwitch

### Community 222 - "HackFaction"
Cohesion: 0.40
Nodes (5): HackFaction, Corpus, Grineer, Narmer, Unknown

### Community 223 - "0. Scope, decisions, status"
Cohesion: 0.40
Nodes (5): 0.1 Goal, 0.2 Non-negotiable properties, 0.3 Decisions already made (do not re-ask), 0.4 Status, 0. Scope, decisions, status

### Community 226 - "ADR-0022: Гибридная архитектура воркеров, Guard Orchestrator и единый Input Lease"
Cohesion: 0.50
Nodes (3): ADR-0022: Гибридная архитектура воркеров, Guard Orchestrator и единый Input Lease, Consequences, Considered Options

### Community 227 - "ADR-0023: Kinodynamic Reachability Table, временная маршрутизация паркур-срезов и Adaptive Tapered Beam"
Cohesion: 0.50
Nodes (3): ADR-0023: Kinodynamic Reachability Table, временная маршрутизация паркур-срезов и Adaptive Tapered Beam, Consequences, Considered Options

### Community 228 - "ADR-0025: Уверенные решения паркура (Ballistic Carry Horizon, Pre-Align Gate и Maneuver Commitment)"
Cohesion: 0.50
Nodes (3): ADR-0025: Уверенные решения паркура (Ballistic Carry Horizon, Pre-Align Gate и Maneuver Commitment), Consequences, Considered Options

### Community 229 - "ADR-0026: Персистентный PaddleOCR PP-OCRv5 GPU-воркер и визуальная диагностика UI Vision"
Cohesion: 0.50
Nodes (3): ADR-0026: Персистентный PaddleOCR PP-OCRv5 GPU-воркер и визуальная диагностика UI Vision, Consequences, Considered Options

### Community 230 - "ADR-0029: Nav v2 Speed & Stability Suite (45–60s Target)"
Cohesion: 0.50
Nodes (4): ADR-0029: Nav v2 Speed & Stability Suite (45–60s Target), Контекст, Последствия, Решение

### Community 232 - "compare.rs"
Cohesion: 0.26
Nodes (8): append_run_log(), best_logged_duration(), build_compare_report(), handle_compare_cmd(), handle_compare_with_path(), run_elapsed(), runs_log_file(), compare_and_compare_best_handle_mixed_legacy_and_3d_runs()

### Community 236 - "VehicleKind"
Cohesion: 0.33
Nodes (6): VehicleKind, Archwing, KDrive, Necramech, None, Operator

### Community 238 - "Card"
Cohesion: 0.14
Nodes (10): hash_portau_scan(), Card, Empty, Joker, PortauDeckTracker, sample_hand_from_deck(), SlotState, Empty (+2 more)

### Community 397 - "wfs3_navmesh_bench.rs"
Cohesion: 0.23
Nodes (13): bench_indoor_navmesh_candidate(), discover_wfs3_ids(), evaluate_candidate_paths(), extract_mission_milestones(), extract_route_pairs(), load_wfs3(), print_stats_row(), RouterBenchStats (+5 more)

### Community 398 - "viewer.rs"
Cohesion: 0.15
Nodes (7): apply_theme(), inspected_key(), InspectedKey, ReplayApp, run_viewer(), sync_layer_visibility(), sync_layer_visibility_syncs_dynamic_obstacles_and_3d()

### Community 399 - "MarketStore"
Cohesion: 0.17
Nodes (19): apply_full_item_orders_json(), apply_recent_orders_json(), apply_top_orders_json(), apply_ws_frame(), finalize_item_orders(), handles_wfm_v2_websocket_frames_live_orders_and_presence(), MarketDiskCache, MarketStore (+11 more)

### Community 401 - ".add_manual_trade"
Cohesion: 0.27
Nodes (4): classify_trade(), compute_analytics(), is_trade_success_line(), now_unix()

### Community 412 - "replay_3d.rs"
Cohesion: 0.06
Nodes (45): append_aabb(), append_arc_probes(), append_capsule_wireframe(), append_cross(), append_deviation_geometry(), append_dynamic_targets(), append_dynamic_targets_emits_geometry_for_npcs_and_combat_target(), append_inspected_highlight() (+37 more)

### Community 414 - "test_bounties.py"
Cohesion: 0.08
Nodes (24): BountyJob, CetusBounties, fetch_cetus_bounties(), _get_json(), _job_from_type(), parse_cetus_bounties(), _parse_job(), parse_tent_bounties() (+16 more)

### Community 419 - "portau_vision.rs"
Cohesion: 0.13
Nodes (22): rgba_frame_to_rgb_image_preserves_channels(), RgbaFrame, OcrWorkerBox, annotate_debug_rois(), count_red_glow(), detect_portau_visual(), draw_box(), frame_fingerprint() (+14 more)

### Community 422 - "WfCorridorPortal"
Cohesion: 0.29
Nodes (7): WfCorridorPortal, area, is_offmesh_link, left, link_user_id, poly_ref, right

## Knowledge Gaps
- **491 isolated node(s):** `Auto`, `Semi`, `Burst`, `Charge`, `Primary` (+486 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 2105 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **21 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Geometry` connect `landscape/mod.rs` to `nav_v2_world_tests.rs`, `vertical_recovery.rs`, `adapters.rs`, `level_render.rs`, `DynamicObstacleKind`, `pipeline.rs`, `wfs3_navmesh_bench.rs`, `nav_v2_pipeline_tests.rs`, `tas_combat.rs`, `ReachabilityTable`, `Local3DPath`, `replay_3d.rs`, `triangulate.rs`, `.read_dynamic_near`, `DynamicObstacle`, `indoor_navmesh_router_tests.rs`, `IndoorNavMesh`, `Mesh`, `prioritizes_tiles_within_64m_of_player_and_goal_then_drains_rest_into_arc_slot`, `tas_abilities_tests.rs`, `V`, `TileCoord`, `goal_router.rs`, `executor.rs`, `AgentState`, `arrival.rs`, `arrival.rs`, `ballistics.rs`, `Geometry`, `nav_v2_executor_tests.rs`, `.query`, `navmesh_overlay.rs`, `physx.rs`, `Iso`, `GeometrySnap`, `Kind`, `draw_3d_viewport`, `physx_bvh_sdf_tests.rs`, `nav_v2_adapters_tests.rs`?**
  _High betweenness centrality (0.058) - this node is a cross-community bridge._
- **What connects `Auto`, `Semi`, `Burst` to the rest of the system?**
  _491 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `level_render.rs` be split into smaller, more focused modules?**
  _Cohesion score 0.12336719883889695 - nodes in this community are weakly interconnected._
- **Why does `Архитектура Warframe Tools (`ARCHITECTURE.md`)` connect `Архитектура Warframe Tools (`ARCHITECTURE.md`)` to `ARCHITECTURE.md`, `types.ts`?**
  _High betweenness centrality (0.015) - this node is a cross-community bridge._
- **Should `vertical_recovery.rs` be split into smaller, more focused modules?**
  _Cohesion score 0.05582603050957481 - nodes in this community are weakly interconnected._
- **Why does `TasAction` connect `TasAction` to `vertical_recovery.rs`, `adapters.rs`, `nav_v2_vertical_recovery_tests.rs`, `plan_parkour_chain`, `nav_v2_executor_tests.rs`, `pipeline.rs`, `SkillDirective`, `MovementProfile`, `engine.rs`, `nav_v2_adapters_tests.rs`, `executor.rs`, `nav_v2_adapters_tests.rs`, `AgentState`, `PolicyAdapter`, `arrival.rs`, `arrival.rs`, `corridor_dp.rs`?**
  _High betweenness centrality (0.014) - this node is a cross-community bridge._
- **Should `Warframe — смещения игровых сущностей (локальный read-only разбор)` be split into smaller, more focused modules?**
  _Cohesion score 0.11764705882352941 - nodes in this community are weakly interconnected._