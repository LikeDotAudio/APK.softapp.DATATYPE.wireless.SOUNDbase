# Contracts: DATATYPE.wireless.SOUNDbase

Each line gives the code that keeps the contract. Paths are relative to this repository.

## MQTT topics

| Topic | Direction | Retained | Payload | Kept by |
|---|---|---|---|---|
| `APK.audio/System/Protocols/wireless_soundbase/outgoing/job` | subscribe | no | `{job_id, filename?, text? \| content_b64?}` | `SRC/src/lib.rs:6` |
| `APK.audio/System/Protocols/wireless_soundbase/incoming/result` | publish | no | `{schema:1, job_id, tool, ok, result, error, elapsed_ms}` | `SRC/src/lib.rs:7` |
| `APK.audio/System/Protocols/wireless_soundbase/incoming/api` | publish | yes | the worker's self description, written by `apk-plugin-runner` | `SRC/src/lib.rs:97` |
| `APK.audio/System/Protocols/wireless_soundbase/Device/{key}/{leaf}` | publish | no | one topic per leaf, restated every `restate_s` | `SRC/src/carriers.rs:7` |
| `APK.audio/Discovery/wireless_soundbase/{deviceId}` | publish | per runner | DiscoveryPresence, status `discovered` | `SRC/src/carriers.rs:8` |

The `text` field wins over `content_b64`. A job over `max_job_bytes`, or without a `job_id`, is answered with `ok: false`. The job reader is `read_file_job` in the wireless kernel (DATATYPE.wireless.CSV, `SRC/kernel/src/job.rs`). `tool` is `DATATYPE.wireless.SOUNDbase` (`SRC/src/lib.rs:34`).

## Result document

`result` is `{status, source_format: "Soundbase_CSV_Report", file_path, total_channels, skipped_rows, channels[]}`. Each entry is `{group, model, band, name, preset, spacing, frequency_mhz}`. The shape is pinned by the test `the_result_shape_is_pinned` (`SRC/src/lib.rs:204`).

## Carrier leaves and identity

Leaves: `name`, `device_class` (`Wireless Transmitter`), `frequency_mhz`, `channel`, `band`, `model`, `manufacturer`, `device`, `zone`, `group`, `source_file` (`SRC/src/carriers.rs:51`). A value the file does not carry is `-`. An empty `band` takes the ITU band of the frequency (`SRC/src/carriers.rs:141`).

`deviceId` is `wireless_soundbase:plan:{fnv1a64(unit)}` (`SRC/src/carriers.rs:23`). The unit for this format is: file, group, model, band, name (`SRC/src/lib.rs:60`). An address is never an identity.

## Configuration, `SRC/config.ini` section `[wireless_soundbase]`

| Key | Value shipped | Read by |
|---|---|---|
| `raise`, `enabled` | `compose`, `true` | `apk-plugin-runner` |
| `max_job_bytes` | 8388608 | `SRC/src/lib.rs:43` |
| `restate_s` | 30 | `SRC/src/carriers.rs:224` |
| `presence_protocols`, `presence_inactive_after_s` | `wireless_soundbase`, 90 | runner presence tracker |

The file is compiled into the binary (`SRC/src/lib.rs:37`).

## Environment variables

| Variable | Default | Meaning | Kept by |
|---|---|---|---|
| `MQTT_HOST`, `MQTT_PORT` | `broker`, `1883` (from `APK_WORKER_MQTT_HOST`/`PORT`) | broker address | `Docker/docker-compose.yml:46` |
| `APK_MQTT_USERNAME`, `APK_MQTT_PASSWORD` | empty | broker sign-in | `Docker/docker-compose.yml:48` |
| `APK_NODE`, `APK_IMAGE_REV`, `APK_POD` | empty, `unstamped`, `POD.workers` | reported in `incoming/api` | `Docker/docker-compose.yml:55` |
| `APK_TELEMETRY_PORT` | 8227 | telemetry port; 0 turns it off | `SRC/agent.toml:20` |

## HTTP and container

| Item | Value | Kept by |
|---|---|---|
| `GET /status`, `GET /telemetry` | 127.0.0.1:8227 inside the container; not published | `SRC/agent.toml:21` |
| Health check | `apk-plugin-health` | `Docker/docker-compose.yml:60` |
| Container | `Worker-WIRELESS_SOUNDBASE`, project `workers`, read-only root, all capabilities dropped | `Docker/docker-compose.yml:28` |

## Input format

| Rule | Kept by |
|---|---|
| Header row read by name; no frequency column is an error | `SRC/importer/src/lib.rs:69` |
| Frequency must be usable: 100-3000 MHz | `SRC/importer/src/lib.rs:50` |
| A row that yields no channel is counted in `skipped_rows` | `SRC/importer/src/lib.rs:86` |

## Library contracts

| Item | What it is | Where |
|---|---|---|
| `SoundbaseChannel`, `SoundbaseParseResult` | the parser types, also returned by the PDF worker | `SRC/importer/src/lib.rs:15` |
| `apkaudio-wireless-kernel` | frequency rule, status word, job envelope; taken by git revision from DATATYPE.wireless.CSV | `SRC/Cargo.toml:9` |

## Outside standards and shared contracts

- MQTT, through the shared runner `apk-plugin-runner` and `apkaudio-contracts`, tag `sdk-v2.5` (`SRC/Cargo.toml:36`).
- MHz frequencies; ITU band names VHF and UHF for the carrier `band` leaf.

## Addition: softapp declaration

`display.json` declares `name`, `category` `DATATYPE`, `entry`, `tech` and `requires` (plugin `wireless_soundbase`, service `broker`).

## Self-test, build and dependency contracts

| Item | Contract | Kept by |
|---|---|---|
| `APK.audio/System/Protocols/wireless_soundbase/outgoing/selftest_run` | the runner answers it with the report of `self_test(depth)`. Checks, all of depth `Own`: `landing_spots_build`, `config_section_still_names_this_module`, `a_job_round_trips_through_the_parser` (a Soundbase CSV; expects 2 channels and 1 skipped row) | `SRC/src/self_test.rs` |
| Job packet limit | MQTT maximum packet = `max_job_bytes / 3 * 4 + 64 KiB` | `SRC/src/lib.rs`, `run_job_agent` |
| Health check timing | every 60 s (start 5 s, start period 20 s), timeout 5 s, 3 retries | `Docker/docker-compose.yml` |
| Networks | `default` = `workers`; `bus` = external `apk-audio_default` | `Docker/docker-compose.yml` |
| Image | `worker-wireless-soundbase:local`; user `worker`, uid 10001 | `Docker/Dockerfile` |
| `APK_DEPS_TOKEN` | BuildKit secret `apk_deps_token`, used to fetch the pinned sibling repositories; never a build argument. Not used at run time | `Docker/docker-compose.yml:81`, `Docker/Dockerfile` |
| Pinned git sources | `apkaudio-wireless-kernel` at rev `235ab6df` of DATATYPE.wireless.CSV | `SRC/Cargo.toml`, `SRC/importer/Cargo.toml` |

## Names in the source that are not contracts

The source holds these names. Each one is not a contract, for the reason given.

| Name | File and line | Why |
|---|---|---|
| `APK.audio/System/Protocols/wireless_test/Device/wireless_test_plan_` | `SRC/src/carriers.rs:257` | test value in unit test code: instance of pattern `APK.audio/System/Protocols/<token>/Device/{key}/{leaf}` |
| `APK.audio/System/Protocols/wireless_soundbase/Device/wireless_soundbase_plan_` | `SRC/src/lib.rs:233` | test value in unit test code: instance of pattern `APK.audio/System/Protocols/<token>/Device/{key}/{leaf}` |

## Audit coverage

Audit of 2026-12-24.

Read: `SRC/src/lib.rs` (code), `SRC/src/carriers.rs` (read once; the file is byte-identical in the five wireless repositories), `SRC/src/bin/apk-plugin-health.rs` (identical), `SRC/src/bin/apk-worker-*.rs`, `SRC/agent.toml`, `SRC/config.ini`, `SRC/check.sh`, `display.json`, `Docker/docker-compose.yml`, `Docker/Dockerfile`, `SRC/Cargo.toml`, `SRC/importer/src/lib.rs`, `SRC/src/self_test.rs` (the first 45 lines), `SRC/importer/tests/fixtures.rs`.

Not read line by line: the unit-test module of `SRC/src/lib.rs`, the rest of `SRC/src/self_test.rs`, `SRC/importer/Cargo.toml` (dependency lines only), `README.md`. Not read: `SRC/Cargo.lock`, the two fixtures in `test_data/` (one is binary).
