# MQTT contract

Everything the device publishes. This is the integration surface — treat changes here as
breaking.

**All publishes are retained.** The device reports only on events (a session ending, a
30-minute heartbeat), so without retain a consumer restarting between events would see nothing
at all until the next irrigation run. Retained values mean Home Assistant has current state
immediately on startup.

Nothing is subscribed. The device is publish-only.

## Status and identity

| Topic | Payload | When |
|---|---|---|
| `irrig_leak/status/LWT` | `Connected` / `Disconnected` | On connect; `Disconnected` is the broker's Last Will |
| `irrig_leak/version` | Version string | On connect |
| `irrig_leak/wifi_ssid` | SSID | On connect, then each heartbeat |
| `irrig_leak/wifi_dbm` | RSSI, integer dBm | On connect, then each heartbeat |

## Idle heartbeat

Published at boot and every `HEARTBEAT_SECS` (30 minutes) — **only while no session is
running**. These topics are a between-runs baseline, so a heartbeat that comes due during
irrigation is held until the session ends rather than publishing a zone's operating pressure
under an "idle" name. The held heartbeat fires immediately afterwards, which gives a genuine
post-irrigation reading.

A consequence worth knowing: during a long run there is no periodic liveness signal on these
topics. `irrig_leak/status/LWT` still reflects connection state.

| Topic | Payload | Notes |
|---|---|---|
| `irrig_leak/idle/time_stamp` | RFC3339 timestamp | Proves the device is alive |
| `irrig_leak/idle/water_pressure` | PSI, 2 dp | **Publishes `-99.00` if the sensor is unavailable** |
| `irrig_leak/idle/water_temperature` | °F, 2 dp | Same sentinel behaviour |

The sentinel is intentional here — it lets Home Assistant detect and alert on a failed sensor.

## Session report

Published when a session ends (`INACTIVITY_TIMEOUT_SECS` with no flow) **and the session
actually measured something** — see the suppression rule below.

| Topic | Payload | Notes |
|---|---|---|
| `irrig_leak/report/time_stamp` | RFC3339 timestamp | Marks the report |
| `irrig_leak/report/tot_gals_all_zones` | Integer gallons | **Includes zone-0 water** |
| `irrig_leak/report/median_gpm_zone_{1..4}` | GPM, 2 dp | Median over the whole zone run |
| `irrig_leak/report/median_gpm_zone_{1..4}/attributes` | JSON | See below |
| `irrig_leak/report/median_psi_zone_{1..4}` | PSI, 2 dp | Median over the whole zone run. **Skipped entirely if unavailable** |
| `irrig_leak/report/median_psi_zone_{1..4}/attributes` | JSON | Skipped with its state topic |
| `irrig_leak/report/run_dur_zone_{1..4}` | Minutes, 1 dp | |
| `irrig_leak/report/valve_leak` | Integer gallons | Valves-off flow — **always published**, see below |
| `irrig_leak/report/valve_leak/attributes` | JSON | Always published |
| `irrig_leak/report/valve_leak_total` | Integer gallons | Odometer — **always published**, see below |

Zones that did not run still publish, reporting 0 gallons and the pressure at report time. A
report is a synchronized snapshot of one session, never a mix of runs.

### Empty sessions are suppressed

**Every report topic is retained**, so an all-zero report does not merely add noise — it
overwrites the last real irrigation run in Home Assistant with zeros. A single stray flow pulse
is enough to cause that: it opens a session, nothing follows, and the inactivity timeout fires a
complete report 90 seconds later.

So when a session ends having recorded **no gallons in zones 1–4** *and* **zone-0 gallons at or
below `MIN_LEAK_GALS`**, the per-zone series, the totals, and the report timestamp are all
skipped. Consumers see no update at all; the previous session's values stay in place.

`valve_leak` and its attributes are published regardless. That channel exists precisely to carry
valves-off flow, and suppressing it would convert a spam problem into a blind spot:

> The device counts one pulse per gallon and ends a session after 90 s of silence, so **any seep
> slower than roughly 0.67 GPM can never accumulate within a single session.** Each gallon opens
> its own session, times out alone, and reports 1 gallon — permanently short of `MIN_LEAK_GALS`.
> From the firmware's point of view a slow leak is indistinguishable from a stray pulse; the only
> difference is that the leak keeps coming back.

Because the state stays gated at 0 while the `gallons` attribute does not, that repetition
remains visible in Home Assistant without any automation firing on it. **A `valve_leak` attribute
that reads 1 gallon over and over, with no per-zone report between, is the signature of a slow
seep** — see [troubleshooting](troubleshooting.md).

## The odometer

`irrig_leak/report/valve_leak_total` carries a count of valves-off gallons that **only ever
climbs**. It is not a session figure: it survives session resets, which is the point.

The per-session payload cannot be counted by a consumer, because it is byte-identical every time
a seep produces a lone gallon (`gallons: "1"`, session after session). Home Assistant's state
machine discards identical writes, so no template ever re-evaluates. An ever-increasing number
sidesteps that entirely — the consumer reads a value instead of counting events, which is also
immune to duplicate delivery and to retained-message replay on reconnect.

Published from three places:

| When | Why |
|---|---|
| Every session end, with `valve_leak` | Carries the new data |
| Boot | The count restarts at 0; without this the consumer's retained value shows the pre-reboot number until the next zone-0 gallon, possibly days later |
| Every heartbeat while idle | Makes the topic's last-updated time meaningful, so "no seep" and "device offline" are distinguishable |

**It resets to 0 on reboot** — it lives in RAM, not flash. Consumers must declare it
`total_increasing` (or equivalent) so a drop reads as a meter reset rather than a negative
reading. Writing it to flash to survive reboots would spend NVS write endurance on every gallon
to solve a problem the consumer handles for free.

Re-publishing an unchanged value costs nothing downstream: Home Assistant drops identical writes,
so an idle heartbeat produces no state-change event and no history rows.

Turning this into a rate is the consumer's job. In Home Assistant a `utility_meter` with
`cycle: daily` yields gallons-per-day, which is the number a slow seep actually shows up in —
see [home assistant](home-assistant.md).

### Attribute payloads

```jsonc
// median_gpm_zone_N/attributes
{"valveNum": "2", "measuredZoneGallons": "37", "maxGPM": "9.60"}

// median_psi_zone_N/attributes  — waterTemperature omitted if unavailable
{"valveNum": "2", "maxPSI": "78.25", "minPSI": "71.10", "waterTemperature": "68.40"}

// valve_leak/attributes
{"gallons": "5", "medianGPM": "3.25", "maxGPM": "4.10"}
```

Values are quoted strings, not JSON numbers. Consumers must cast — the Home Assistant templates
use `| int(0)` and `| float(0)`.

## The zone-0 rule

**There is no zone 0 in the per-zone series.** `median_gpm_zone_0` and `median_psi_zone_0` do
not exist and never will.

Zone 0 means "flow with every valve off," which is a fault condition, not a zone. It is
reported solely through `irrig_leak/report/valve_leak`. Publishing it as a fifth zone invites
consumers to sum or average it alongside real zones, which is meaningless.

### State is gated; the `gallons` attribute is not

| | Below `MIN_LEAK_GALS` | Above |
|---|---|---|
| **State** | `0` | actual gallons |
| **`gallons` attribute** | actual gallons | actual gallons |

The state is gated so ordinary valve-transition noise never raises an alarm. The attribute is
ungated so that noise stays *visible*, which is what lets you tune `MIN_LEAK_GALS` against real
observations rather than guesswork.

### It can arrive mid-session

Unlike every other report topic, `valve_leak` may be published while a session is still
running — once per session, the moment volume crosses the threshold. A stuck-open valve flows
continuously, so the session-ending timeout never fires and an end-of-session-only report would
never be sent. Consumers must not assume `valve_leak` implies the session has ended.

## Tunable parameters

Defined at the top of [src/main.cpp](../src/main.cpp).

| Constant | Default | Effect |
|---|---|---|
| `MIN_LEAK_GALS` | 2 | Zone-0 volume above which flow counts as a leak. Raise if valve-transition noise causes false alarms; the ungated `gallons` attribute shows the real figures to tune against. |
| `INACTIVITY_TIMEOUT_SECS` | 90 | Quiet time that ends a session. Must exceed the longest gap between pulses at your *lowest* flow rate, or one run splits into several reports. |
| `HEARTBEAT_SECS` | 1800 | Idle publish interval. |
| `FLOW_GALS_PER_PULSE` | 1 | Meter calibration. |
| `VALVE_POLL_INTERVAL_MS` | 1000 | How often idle valve changes are logged. Kept off the hot loop because `getActiveValve()` costs a full sample window when no valve is energised. |
| `VALVE_AC_SAMPLE_MS` | 25 | Valve sense window. **Must exceed one mains cycle** — 16.7 ms at 60 Hz, 20 ms at 50 Hz. |
| `GPM_HIST_BIN_WIDTH` | 0.25 | Median resolution. |
| `GPM_HIST_BINS` | 600 | Together with bin width, sets the 0–150 GPM range. **Must exceed any achievable reading** or samples clamp and skew the median. |
| `MQTT_SOCKET_TIMEOUT_SECS` | 3 | Caps a single broker connect attempt. PubSubClient defaults to 15; lowered because this call blocks the main loop, which also polls the flow sensor. |
| `LINK_RETRY_IDLE_MS` | 5000 | Minimum gap between runtime reconnect attempts when idle. |
| `LINK_RETRY_SESSION_MS` | 60000 | Same, but while a session is running. Longer because a blocking broker attempt can cost a counted gallon, and reports are not urgent. |
| `MAX_MQTT_CONNECT_ATTTEMPTS` | 10 | **Boot path only.** How many times `setup()` retries before giving up and entering the main loop anyway. |
| `MAX_PRESSURE` | 100 | Sensor full-scale, PSI. Match your part. |
| `PRESSURE_SENSOR_INSTALLED` | 1 | Set 0 to omit the sensor entirely. |
| `PREFER_FAHRENHEIT` | 1 | Set 0 for Celsius. |
| `PRESSURE_SENSOR_INVALID` | -99.0 | Unavailable sentinel. |
| `LED_BLINK_FAST_MS` | 100 | Yellow while connecting; also the blue report burst rate. |
| `LED_BLINK_SLOW_MS` | 500 | Yellow while MQTT is down. |
| `FLOW_PULSE_LED_MS` | 500 | Blue blip per gallon. |
| `REPORT_BLINK_MS` | 5000 | Blue burst when a report publishes. |
| `WIFI_DIAGNOSTICS` | 0 | Set 1 for a boot-time AP scan and decoded WiFi events. |
