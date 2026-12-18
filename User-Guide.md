<!-- markdownlint-disable MD033 -->

# User Guide

Panda Branch Plus controls the 10 power outputs of the BIQU **Panda Branch Plus** hub (an
ESP32-S3 power distributor: 5 Type-C and 5 MX3.0 24V channels) from OctoPrint. Each channel
can follow the printer state, a temperature, or your manual switch. Settings are described
on the [Configuration](Configuration) page.

The interface follows OctoPrint's language setting; English and German are included.

## How it works

```mermaid
flowchart LR
    subgraph OctoPrint
        state["Printer state<br/>idle · preparing · printing · paused · error"]
        temps["Temperatures<br/>bed · tool · chamber"]
        engine["Rule engine<br/>per channel"]
    end
    panda["Panda Branch Plus<br/>ws://panda/ws"]
    ui["Tab and sidebar<br/>(live state)"]
    state --> engine
    temps --> engine
    engine -- "switch only if target ≠ actual" --> panda
    panda -- "state snapshot and pushes" --> engine
    panda -- "live state" --> ui
    ui -- "manual switch" --> panda
```

- The plugin keeps one WebSocket connection to the hub and reconnects automatically with a
  growing delay. The hub sends a full state snapshot on connect and a push for every change,
  also for changes made in its own web interface or with its buttons.
- The printer state comes from OctoPrint itself, never from the printer directly. For Bambu
  Lab printers it is provided by
  [OctoPrint-BambuConnector](https://github.com/OctoPrint/OctoPrint-BambuConnector); any
  other connector that feeds OctoPrint works the same way.
- Rules are evaluated on every state change, on temperature updates (only if a temperature
  rule is enabled), after saving settings and after a reconnect. A command is only sent
  when the target differs from the channel's live state.

## The channel tab

<img src="https://raw.githubusercontent.com/Ajimaru/OctoPrint-PandaBranchPlus/927b732d1824e925312612bdc214ee13230bb5bd/assets/img/channels.png" width="588" alt="Channel cards with type badge, live state and state matrix">

Each channel has a card with its number, the fixed **type badge**, an editable **label**,
the live **ON/OFF** state, the **Auto/Manual** switch and a switch button. In auto mode the
card also shows the state matrix, the fail-safe and the temperature rule.

### State matrix

For each printer state choose **On**, **Off** or **Ignore** (leave the channel as it is):

| Printer state (OctoPrint)                 | Column    |
| ----------------------------------------- | --------- |
| Starting                                  | Preparing |
| Printing, resuming, finishing             | Printing  |
| Paused, pausing                           | Paused    |
| Error, closed with error                  | Error     |
| Everything else, including no printer     | Idle      |

Typical setups:

- **LED strip** on a Type-C channel: on while preparing and printing, off when idle.
- **Exhaust fan** on a 24V channel: on while printing and paused, off when idle.
- **Drying box**: only a temperature rule, independent of the print.

### Temperature rule

<img src="https://raw.githubusercontent.com/Ajimaru/OctoPrint-PandaBranchPlus/927b732d1824e925312612bdc214ee13230bb5bd/assets/img/temperature-rule.png" width="588" alt="Channel card with a bed temperature rule">

A temperature rule switches a channel when the bed, tool or chamber reaches a threshold. It
releases only once the value drops below the threshold minus the hysteresis, so it does not
flap. The **combine logic** decides how it works together with the state matrix: with
`temp_override` the temperature rule wins while it is active; `and` and `or` combine both.
A sensor without a value keeps the previous decision.

The chamber temperature is only available when the connector reports it (the Bambu
Connector does; a plain serial printer usually does not).

### Manual mode

In manual mode the switch button turns the channel on or off immediately and automation
leaves it alone until you switch back to auto. Switching on a **24V channel** asks for
confirmation first (configurable), because that is where heaters and pumps live.

## Sidebar

<img src="https://raw.githubusercontent.com/Ajimaru/OctoPrint-PandaBranchPlus/927b732d1824e925312612bdc214ee13230bb5bd/assets/img/sidebar.png" width="300" alt="Sidebar panel with one chip per channel">

One chip per channel: **red border = on**, **green = off**, **yellow = unknown** (hub not
connected or no state yet). The panel can be hidden in the settings.

## Connection loss and fail-safe

- If the connection to the hub drops, a **Panda disconnected** banner appears. The channels
  physically keep their last state, because an unreachable hub cannot be switched.
- After reconnecting, the plugin syncs the state and applies the rules again.
- When OctoPrint **shuts down**, each channel goes to its fail-safe state: off, on or hold
  (default off).
- On the first connect after OctoPrint starts, the **startup behaviour** decides: leave
  everything, switch everything off, or restore the remembered manual channels.

## Compatibility

| Feature                                           | OctoPrint 1.x | OctoPrint 2.0 + Bambu Connector |
| ------------------------------------------------- | :-----------: | :-----------------------------: |
| Channel tab, names, type badges                   |       ✅      |                ✅               |
| Manual control, fail-safe on shutdown             |       ✅      |                ✅               |
| Connection test                                   |       ✅      |                ✅               |
| State automation (classic serial printers)        |       ✅      |                ✅               |
| State automation (Bambu Lab printers)             |       ❌      |                ✅               |
| Temperature rules (bed, tool)                     |       ✅      |                ✅               |
| Temperature rules (chamber)                       |       ❌      |                ✅               |

Without a state source the automation treats the printer as idle; manual control keeps
working. Verified with an A1 mini behind the Panda.

## Security

The plugin stores no credentials; the hub's interface has none. Switching through the
plugin needs OctoPrint's **Control** permission, reading the state needs **Status**. Give
untrusted users accounts without Control: they can see the channel states but not switch
them. Do not port-forward the hub's web interface.

## Troubleshooting

### Test connection fails

Check that you entered the hub's address, not the printer's, and that OctoPrint can reach
it. The result tells you whether the host was unreachable or the connection timed out.

### A channel switches back on its own

It is in auto mode and its rules say otherwise. Put the channel on **Ignore** for that
state or switch it to manual mode.

### More information

Enable **debug logging** in the settings and look for `octoprint.plugins.pandabranchplus`
in **Settings → Logging**. Attach the OctoPrint systeminfo bundle when you open an
[issue](https://github.com/Ajimaru/OctoPrint-PandaBranchPlus/issues).
