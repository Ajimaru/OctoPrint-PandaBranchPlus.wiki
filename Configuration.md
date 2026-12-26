<!-- markdownlint-disable MD033 -->

# Configuration

Panda Branch Plus has two places for settings: the **settings dialog** holds the global
options (connection, automation, safety), and the **plugin tab** holds everything per
channel (name, mode, state matrix, temperature rule, fail-safe), right next to the live
state. Only the Panda's address is required; everything else has defaults.

## Settings dialog

Open **OctoPrint Settings → Panda Branch Plus**, enter the host or IP of the Panda hub
itself (not the printer; there is no auto-detect) and click **Test connection**. The test
uses the values currently in the dialog, including unsaved ones, and reports the number of
channels it found.

The options are on the **Settings** tab of the dialog, the **Info** tab links to this wiki.

<img src="https://raw.githubusercontent.com/Ajimaru/OctoPrint-PandaBranchPlus/8fd91437fc6edb8349d1df035a0df1070fe4619c/assets/img/settings.png" width="640" alt="Panda Branch Plus settings dialog">

> [!WARNING]
> The Panda's own WebSocket interface has **no authentication**: anyone who can reach the
> hub on your network can switch its channels, with or without this plugin. Keep the Panda
> on a trusted network segment.

### Connection

| Setting                | Key             | Default | Description                                          |
| ---------------------- | --------------- | ------- | ---------------------------------------------------- |
| Panda host / IP        | `host`          | empty   | LAN address of the hub. Empty = no connection.       |
| WebSocket port         | `ws_port`       | `80`    | Only change if your firmware differs.                |
| WebSocket path         | `ws_path`       | `/ws`   | Only change if your firmware differs.                |
| Reconnect min / max    | `reconnect_min`, `reconnect_max` | `1` / `30` s | Backoff window for automatic reconnects. |

### Automation

| Setting               | Key                   | Default         | Description                                                                 |
| --------------------- | --------------------- | --------------- | --------------------------------------------------------------------------- |
| Automation enabled    | `automation_enabled`  | on              | Master switch for all rules. Manual control keeps working when off.         |
| Combine logic         | `combine_logic`       | `temp_override` | How temperature rules combine with the state matrix: `temp_override`, `and`, `or`. |
| Temperature hysteresis | `temp_hysteresis`    | `2` °C          | Dead band below a threshold before a temperature rule releases.             |
| Min switch interval   | `min_switch_interval` | `3` s           | Rate limit per channel; a switch inside the window is delayed, not dropped. |

### Safety, interface and diagnostics

| Setting                       | Key                  | Default | Description                                                              |
| ----------------------------- | -------------------- | ------- | ------------------------------------------------------------------------ |
| Confirm high-power switching  | `confirm_high_power` | on      | Ask before manually switching on an MX3.0 24V channel.                  |
| Startup behaviour             | `startup_behaviour`  | `leave` | First connect after OctoPrint starts: `leave`, `all_off` or `restore` (re-assert manual channels). |
| Show channel status in sidebar | `sidebar_enabled`   | on      | The sidebar panel with one chip per channel; hides without a restart.   |
| Debug logging                 | `debug_logging`      | off     | Plugin log at DEBUG: rule evaluations, reconnects.                       |
| Frame log                     | `frame_log`          | off     | Log every raw WebSocket frame. Noisy, for protocol diagnostics only.     |

The **?** icon next to a field shows its help: hover over it, tap it or focus it with the
keyboard.

## Per-channel settings (plugin tab)

Each channel card in the tab is saved as soon as you change it; there is no save button.

| Field             | Values                                     | Description                                                       |
| ----------------- | ------------------------------------------ | ----------------------------------------------------------------- |
| Label             | text, up to 64 characters                  | Your name for the channel, e.g. "LED strip".                       |
| Mode              | Auto, Manual                               | Manual: only the switch button changes the channel.               |
| State matrix      | On, Off, Ignore per printer state          | What to do while idle, preparing, printing, paused or in error.   |
| Fail-safe         | Off, On, Hold                              | State set when OctoPrint shuts down (default Off).                |
| Temperature rule  | sensor (bed, tool, chamber), threshold, action | Switch when the sensor reaches the threshold.                 |

The hardware type of a channel (the red badge) is fixed and not stored:

| Channel     | Type             | Rating              |
| ----------- | ---------------- | ------------------- |
| `usb` 1     | Type-C           | 5 V / 5 A           |
| `usb` 2–5   | Type-C           | 5 V / 1.5 A         |
| `mx24v` 1–5 | MX3.0 24V        | 24 V / 2 A          |

Ratings per the [manufacturer wiki](https://global.bttwiki.com/Panda_Branch_Plus.html).

## config.yaml

All settings live under `plugins.pandabranchplus`. A channel entry looks like this:

```yaml
channels:
  - kind: usb          # fixed: usb | mx24v
    id: 1              # fixed: 1-5 per kind
    label: "Panda Hub" # up to 64 characters
    mode: auto         # auto | manual
    manual_on: false   # remembered manual state
    rules:             # per printer state: on | off | ignore
      idle: off
      prepare: off
      printing: off
      paused: off
      error: off
    temp_rule:
      enabled: false
      sensor: bed      # bed | tool | chamber
      threshold: 40
      above: on        # action while active: on | off
    failsafe: off      # on shutdown: off | on | hold
```

Next: the [User Guide](User-Guide) explains the tab, the automation and the sidebar.
