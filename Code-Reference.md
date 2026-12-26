# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`8fd9143`](https://github.com/Ajimaru/OctoPrint-PandaBranchPlus/commit/8fd91437fc6edb8349d1df035a0df1070fe4619c)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_pandabranchplus`](#octoprint_pandabranchplus) · [`octoprint_pandabranchplus.hardware`](#octoprint_pandabranchplushardware) · [`octoprint_pandabranchplus.panda_ws`](#octoprint_pandabranchpluspanda_ws) · [`octoprint_pandabranchplus.rules`](#octoprint_pandabranchplusrules)

**JavaScript:** [`octoprint_pandabranchplus/static/js/pandabranchplus.js`](#octoprint_pandabranchplusstaticjspandabranchplusjs) · [`octoprint_pandabranchplus/static/js/settings_help.js`](#octoprint_pandabranchplusstaticjssettings_helpjs)

## Python

### `octoprint_pandabranchplus`

OctoPrint-PandaBranchPlus: control the Panda Branch Plus power channels.

Connects to the device over WebSocket, shows and switches its channels and
switches them automatically by printer state and temperature rules.

#### class `PandaBranchPlusPlugin`

Bases: `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.TemplatePlugin`, `octoprint.plugin.StartupPlugin`, `octoprint.plugin.EventHandlerPlugin`, `octoprint.plugin.SimpleApiPlugin`, `octoprint.printer.PrinterCallback`

OctoPrint plugin for the Panda Branch Plus power distribution box.

<details>
<summary>Methods (16)</summary>

**`get_settings_defaults()`**

Return the default plugin settings.

**`get_template_configs()`**

Register the tab, settings and sidebar templates.

**`is_template_autoescaped()`**

Enable autoescaping for the plugin's templates.

**`get_template_vars()`**

Expose the channel layout and printer states to the templates.

**`get_assets()`**

Return the plugin's JavaScript, CSS and LESS assets.

**`on_settings_save(data)`**

Save the settings and reconnect when the connection settings changed.

**`on_after_startup()`**

Apply the log level, register the temperature callback and connect.

**`on_shutdown()`**

Apply the shutdown failsafe and close the WebSocket connection.

**`on_event(event, payload)`**

Re-apply the channel rules on printer state and connection events.

**`on_printer_add_temperature(data)`**

Store the latest temperatures and apply rules if a temperature rule is active.

**Parameters**

- `data`: Temperature sample with ``bed``, ``tool0`` and ``chamber`` entries.

**`get_api_commands()`**

Return the simple API commands and their required parameters.

**`is_api_protected()`**

Keep power switching behind OctoPrint's authentication.

**`on_api_get(request)`**

Return connection status, last known channel states and the channel layout.

**`on_api_command(command, data)`**

Handle a simple API command; requires the control permission.

``test_connection`` tests the given (or stored) host; the other commands
switch, configure or rename a channel.

**`apply_channel_rules(reason='')`**

Resolve every channel's target on/off and switch where needed.

Manual channels follow manual_on; auto channels follow the state
matrix combined with their temp rule (see rules.py). Only channels
whose target differs from the live state - or from the last command,
until the Panda has had time to confirm it - get a WS command, rate
limited per channel by min_switch_interval.

**`get_update_information()`**

Provide the softwareupdate check configuration for this plugin.

</details>

### `octoprint_pandabranchplus.hardware`

Fixed hardware layout of the Panda Branch Plus.

The Panda has 10 switchable outputs the firmware exposes under two WebSocket
roots: ``usb`` (5x Type-C) and ``mx24v`` (5x MX3.0 24V). The channel *type* is
fixed by the hardware and is shown as a badge in the UI; only the label is
user-editable. Verified layout: see ``.ideas/panda-branch-plus-recon.md``.

#### Functions

<details>
<summary>Functions (1)</summary>

**`channel_type(kind, channel_id)`**

Return the fixed type string for a channel, or ``None`` if unknown.

</details>

### `octoprint_pandabranchplus.panda_ws`

WebSocket client to the Panda Branch Plus.

The Panda serves a JSON control WebSocket at ``ws://&lt;host&gt;/ws``. Channels are
switched with ``{"usb"|"mx24v": {"id": N, "on": 0|1}}``; on connect it pushes a
full state snapshot including ``control.usb`` / ``control.mx24v`` (the live
on/off state of every channel), and it broadcasts every channel change to all
connected clients (verified — the Panda's /ws accepts multiple concurrent
clients; only its MQTT side is single-client).

Structure mirrors the proven ``BambuMqttMonitor`` pattern from
OctoPrint-BambuCam (one long-lived socket, reconnect with backoff, on_change
callback). Full protocol in ``.ideas/panda-branch-plus-recon.md``.

#### class `PandaWsError`

Bases: `Exception`

A Panda WebSocket operation failed, carrying a classified ``reason``.

``reason`` is one of ``unreachable`` / ``timeout`` / ``send_failed`` so the
UI can translate it without parsing raw socket errors.

#### class `PandaWsClient`

Long-lived WebSocket client for the Panda's channel control.

Parameters
----------
logger:
    A logger instance.
host, port, path:
    Panda address and WebSocket endpoint (default port 80, path ``/ws``).
on_state:
    Callback ``on_state(channels: dict)`` invoked with the parsed channel
    state of every push (``{"usb": {id: 0|1}, "mx24v": {id: 0|1}}``).
on_connection:
    Callback ``on_connection(connected: bool)`` invoked on every
    connect/disconnect of the socket.
reconnect_min, reconnect_max:
    Backoff window (seconds) between reconnect attempts; the delay doubles
    from min up to max after each failed attempt and resets on success.
frame_log:
    When true, log every raw frame at DEBUG level (diagnostics).

<details>
<summary>Methods (6)</summary>

_property_ **`url()`**

WebSocket URL of the device.

_property_ **`connected()`**

Whether the WebSocket connection is currently established.

**`current_state()`**

Return the last known channel state snapshot.

**`start()`**

Open the connection and start the background receive/reconnect loop.

**`stop()`**

Close the connection and stop the loop. Idempotent.

**`set_channel(kind, channel_id, on)`**

Switch a channel on/off.

Sends ``{"&lt;kind&gt;": {"id": id, "on": 0|1}}``. ``kind`` is ``"usb"`` or
``"mx24v"``. Raises :class:`PandaWsError` on send failure. The Panda
confirms by broadcasting the new state, which arrives via ``on_state``.

</details>

#### Functions

<details>
<summary>Functions (1)</summary>

**`test_connection(host, port=80, path='/ws', timeout=5)`**

One-shot connect: open the socket, read the snapshot, close.

Returns ``{"channels": {...}, "raw_keys": [...]}`` on success. Raises
:class:`PandaWsError` with a classified reason on failure. Used by the
settings dialog's "Test connection" button — runs against the entered
values, independent of the long-lived client.

</details>

### `octoprint_pandabranchplus.rules`

Pure rule engine for the channel automation.

Kept free of OctoPrint imports so the decision logic is unit-testable in
isolation. The plugin resolves the current printer state and temperatures,
then asks :func:`resolve_target` what each channel should do.

Semantics (see .ideas/channel-automation-plan.md):

- ``mode: "manual"`` always wins: the channel follows ``manual_on``,
  automation never touches it.
- ``mode: "auto"``: the state matrix ``rules[state]`` decides — ``"on"``,
  ``"off"`` or ``"ignore"`` (= leave the channel exactly as it is).
- An enabled ``temp_rule`` fires when the sensor crosses ``threshold`` (with
  hysteresis on the falling edge) and contributes ``above`` ("on"/"off")
  while active; while inactive it has no opinion.
- ``combine_logic`` merges the two verdicts:
  - ``temp_override``: an active temp rule replaces the state verdict.
  - ``and``: on only if both say on, otherwise off.
  - ``or``: on if either says on, otherwise off.

#### Functions

<details>
<summary>Functions (3)</summary>

**`evaluate_temp_rule(rule, temps, was_active, hysteresis)`**

Evaluate a channel's temperature rule.

Parameters
----------
rule:
    The channel's ``temp_rule`` dict (``enabled``, ``sensor``,
    ``threshold``, ``above``).
temps:
    Last known temperatures, e.g. ``{"bed": 62.1, "tool": 210.4}``.
    Missing sensors simply keep the previous verdict (no flapping on
    gaps in the data).
was_active:
    Whether the rule was active after the previous evaluation (needed
    for the hysteresis dead band).
hysteresis:
    Dead band in degrees applied on the falling edge.

Returns ``(active, target)`` where ``target`` is ``rule["above"]`` while
active and ``None`` (no opinion) while inactive.

**`resolve_target(channel, state, temps, was_active, combine_logic='temp_override', hysteresis=2)`**

Resolve what a channel should do right now.

Parameters
----------
channel:
    The channel's stored config (``mode``, ``manual_on``, ``rules``,
    ``temp_rule``).
state:
    Canonical printer state: ``idle``/``prepare``/``printing``/
    ``paused``/``error``.
temps / was_active / hysteresis:
    See :func:`evaluate_temp_rule`.
combine_logic:
    ``temp_override`` | ``and`` | ``or``.

Returns ``(target, temp_active)`` where ``target`` is ``"on"``, ``"off"``
or ``None`` (= leave the channel untouched).

**`map_octoprint_state(state_id)`**

Map an OctoPrint state id to the plugin's five canonical states.

The ids are ``ConnectedPrinterState`` member names. ``STARTING`` is
what BambuConnector reports for Bambu's PREPARE phase, and
``TRANSFERRING_FILE`` covers sending the job to the printer, which is
still preparation. ``CANCELLING`` stays ``printing``: the printer is
busy parking and cooling down, so power must not be cut yet.
Anything unknown (offline, detecting, ...) counts as ``idle`` — no
printer means no print is running (see the plan's state resolution).

</details>

## JavaScript

### `octoprint_pandabranchplus/static/js/pandabranchplus.js`

View model for OctoPrint-PandaBranchPlus: channel tab, sidebar chips and settings dialog.

Author: Ajimaru
License: AGPL-3.0-or-later

#### `PandaBranchPlusViewModel(parameters)`

View model behind the channel tab, the sidebar panel and the settings dialog.

**Parameters**

- `parameters` (Array): Injected loginStateViewModel and settingsViewModel.

<details>
<summary>Members (13)</summary>

**`_pluginSettings()`**

Return the plugin's settings observables.

**Returns (Object):** `settings.plugins.pandabranchplus`.

**`_buildChannel(c)`**

Build one channel card model from its stored settings entry.

Label, mode and automation changes are saved through the plugin API right away.

**Parameters**

- `c` (Object): Stored channel entry from the settings.

**Returns (Object):** Channel model with observables for the card and the sidebar chip.

**`sendConfig()`**

Save the channel's state matrix, temperature rule and fail-safe.

**`onBeforeBinding()`**

OctoPrint callback: build the channel models from the stored settings.

**`onStartupComplete()`**

OctoPrint callback: load connection state, channel states and hardware layout once,
so a freshly opened browser does not wait for the next push.

**`_applyChannels(channels)`**

Copy live channel states into the channel models.

**Parameters**

- `channels` (Object): States by kind and id, e.g. `{usb: {1: 1}}`.

**`_updateSidebarVisibility()`**

Show or hide the sidebar panel according to the settings checkbox.

**`onAfterBinding()`**

OctoPrint callback: follow the sidebar setting without a page reload.

**`setMode(channel, mode)`**

Switch a channel between auto and manual mode.

Manual mode enforces the remembered manual state; auto applies the rules again.

**Parameters**

- `channel` (Object): Channel model.
- `mode` (string): `auto` or `manual`.

**`toggleChannel(channel)`**

Switch a channel by hand; 24V channels ask for confirmation when enabled.

**Parameters**

- `channel` (Object): Channel model.

**`doSwitch()`**

Send the switch command and show an error if it fails.

**`testConnection()`**

Test the connection with the values currently in the dialog, saved or not,
and show the result next to the button.

**`onDataUpdaterPluginMessage(plugin, data)`**

OctoPrint callback: apply pushed channel states and connection changes.

**Parameters**

- `plugin` (string): Sending plugin's identifier.
- `data` (Object): Push message of type `state` or `connection`.

</details>

### `octoprint_pandabranchplus/static/js/settings_help.js`

"?" help icons in the settings. This file and css/settings_help.css are the same in
all of Ajimaru's plugins except for the prefix, which keeps plugins with different
versions of it from getting in each other's way. The icons come from the help()
macro at the top of the settings template.

<details>
<summary>Members (4)</summary>

**`getBubble()`**

Return the bubble that shows the help text, creating it on first use. It sits in
the body, so neither the dialog's scroll area nor a dimmed section affects it.

**Returns (HTMLElement):** The bubble.

**`placeBubble(icon)`**

Place the bubble above an icon, or below it without enough room above, and keep it
inside the window.

**Parameters**

- `icon` (HTMLElement): The icon whose help is shown.

**`hideHelp()`**

Hide the bubble.

**`showHelp(icon)`**

Show the help text of an icon.

**Parameters**

- `icon` (HTMLElement): The hovered, focused or tapped icon.

</details>
