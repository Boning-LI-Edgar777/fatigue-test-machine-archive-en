# Control and acquisition interfaces

The definitions below apply to `Tester/control_test/try_test/fatigue_p7/fatigue_p7.ino` v5.56. Read the board with `VERSION`, send `GET` and preserve the complete `#CONFIG` reply separately from the saved PC settings. [File index](../file-index.csv) · [Design history](../design.md)

## Motion and signals

| Direction | Connection | Checks |
|---|---|---|
| Uno to YF-31 | D9 forward, D8 reverse, D2 stop | P-3 single reciprocation. Confirm panel mode, polarity and direction. Verify energy isolation independently of D2. |
| Home and far end to Uno | D5 and D6, internal pull-ups, active low | During motion, `updateLimitTotal` recognizes activation edges more than 200 ms after the last valid trigger. Home increments the count. The far edge records a trigger only. Before any valid limit event, `updateMotion3` can assign integer `p3FireCount / 2`. A count alone does not establish physical travel. |
| Fixed load cell through transmitter to Uno | GJ-4057A, selected output 0–5 V, A0 | Confirm supply and output range separately. Check the actual model, wiring and unloaded output. |
| PC to Uno | 115200 baud, 8N1, optionally two HC-12 modules | D0/D1 share the programming port. See [radio wiring and programming precautions](../design.md#6-radio-link). |
| Auxiliary lighting | A2 light sensor, D4/D7/D12 RGB, D13 status | Later addition. Confirm installation with photographs or a wiring list. |

## Force conversion

`readRawCounts` averages four A0 readings. `sampleForce` uses a minimum update interval of 1 ms and an exponential smoothing coefficient of 0.45. After offset removal the nominal force in N is

`max(0, (emaCounts − zeroCounts) × (200 / 1023) × (5 / vfs) × sign)`.

Negative values are clipped. A reversed signal or offset can produce a zero display. Save raw counts where accessible alongside the reference force. The scheduler interval does not specify the CSV sampling rate. The Uno uses limit inputs to issue directional pulses to the driver. Force is recorded and used for protection. No continuous force setpoint control is documented.

## Export formats

| Record | Fields | Interpretation |
|---|---|---|
| Device sample | device time in ms, force N, cycle peak N, count, state | `maybePrint` order. Record configured and observed rates, interruptions and reconnects. |
| PC sample | `t_ms,time_s,force_N,cycle_peak_N,cycle,state` | S24 format. Preserve the time origin and disclose filtering or cropping. |
| Cycle export | `cycle,peak_N,mean_N,dur_s,t_start_s,t_end_s,samples` | Check labels against time intervals. Retain initial and incomplete groups. |
| `meta.json` | firmware, rate, counts, start, end and filenames | S24 has `cycles=6` and `cycle_count=5`. Label zero is included. |

Portable UI 5.50 lists `<specimen>.csv`, `<specimen>_cycles.csv`, `meta.json` and a screenshot. The November 2 `fatigue_control` logs also include `results_*.csv` and different column names. Preserve stop events separately if no result table exists.

## Protection settings

| Function | Firmware initialization | Saved portable setting | Readback |
|---|---|---|---|
| Link timeout | `HB_TMO_MS_DEFAULT=0` | `hbtmo_ms=0` | `hbtmo`, ms |
| No-cycle timeout | `P.noCycleMs=20000` | `nocycle_ms=0` | `nocycle`, ms |
| Independent peak-window monitor | `P.breakOn=1` | `breakon=0` | `breakon`, 0 off, 1 on |

[S11 and S15](../evidence.md) cover `defaults`, `loadParams`, `printConfig` and `lite_settings.json`. The board may load saved values and the PC may transmit new ones. Use the contemporaneous readback.

In the running state, after a heartbeat has been received and with a positive timeout, expiration triggers a local stop and `#EVENT linklost stop`. The PC may miss this message. Log device output and motion independently. The saved portable settings disable the three functions above. `updateCycle` handles the mean-force criterion separately. [Test each stop and protection path](verification.md).
