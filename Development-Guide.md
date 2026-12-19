# Development Guide

How Panda Branch Plus is built, the hub's protocol and the API the frontend uses.
Function-level documentation generated from the docstrings and JSDoc comments is on the
[Code Reference][code-reference] page.

## Setup

```bash
git clone https://github.com/Ajimaru/OctoPrint-PandaBranchPlus.git
cd OctoPrint-PandaBranchPlus
python -m venv .venv && source .venv/bin/activate
# OctoPrint is not a declared dependency; install it for imports and tests.
pip install octoprint pytest pre-commit
pip install -e .
pre-commit install

pytest tests/
pre-commit run --all-files
```

`pre-commit run --all-files` reports `don't commit to branch` as **Failed** while `main`,
`master`, `dev` or `testing` is checked out: the `no-commit-to-branch` hook blocks direct
commits to those branches on purpose. Work on a feature branch, or skip that hook for a
one-off check: `SKIP=no-commit-to-branch pre-commit run --all-files`.

Python lines are limited to 90 characters, comments, docstrings and strings included
(`ruff.toml`, `.flake8` and `.editorconfig` agree). The `ruff-check` hook and CI reject
longer lines, and `ruff format` does not wrap comments or strings, so break those by hand:
long strings by implicit concatenation, long dict values in parentheses. `# noqa: E501` is
only for what cannot be broken, such as URLs, long regexes or hex test data.

Every module, public class, function and method needs a docstring, and every named
JavaScript function, class and method a JSDoc block: they are what the
[Code Reference][code-reference] shows. The `check-code-docs` hook and CI reject code
without them; anonymous callbacks passed as object properties (`success:`, `read:`, ...)
are exempt. Check the whole plugin with `python .github/scripts/check_code_docs.py`.

The tests run without an OctoPrint installation (`tests/conftest.py` provides minimal
stubs). CI runs them on OctoPrint 1.x and 2.x with every supported Python version
(3.9–3.15) and loads the built wheel on both.

## Project layout

| Path                                       | Responsibility                                                              |
| ------------------------------------------ | --------------------------------------------------------------------------- |
| `octoprint_pandabranchplus/__init__.py`    | Plugin: mixins, settings, SimpleAPI, events, rule application loop.         |
| `octoprint_pandabranchplus/rules.py`       | Pure rule engine: state matrix, temperature rules, combine logic, state mapping. No OctoPrint imports. |
| `octoprint_pandabranchplus/panda_ws.py`    | `PandaWsClient`: WebSocket connection, reconnect, keepalive, state parsing. |
| `octoprint_pandabranchplus/hardware.py`    | Fixed channel layout and types.                                             |
| `octoprint_pandabranchplus/static/js/`     | One view model for tab, sidebar and settings dialog.                        |
| `tests/`                                   | Rule engine, hardware layout and the plugin's pure surface.                 |
| `translations/`                            | Babel catalogs (see `translations/README.txt`).                             |

## Architecture

```mermaid
flowchart TB
    events["OctoPrint events<br/>and temperature callback"] --> plugin
    subgraph plugin["__init__.py (plugin)"]
        apply["apply_channel_rules()<br/>compare, rate-limit, switch"]
        api["SimpleAPI<br/>GET state · POST commands"]
    end
    apply -- "pure calls" --> rules["rules.py<br/>resolve_target()<br/>evaluate_temp_rule()<br/>map_octoprint_state()"]
    apply -- "set_channel()" --> ws["panda_ws.py<br/>PandaWsClient"]
    ws -- "ws://panda/ws" --> hub["Panda Branch Plus"]
    hub -- "snapshot and pushes" --> ws
    ws -- "on_state / on_connection" --> plugin
    plugin -- "push: state, connection" --> vm["Browser view model"]
    vm -- "HTTP" --> api
```

Design decisions:

- **The state source is OctoPrint, not the printer.** `on_event` reacts to
  `PRINTER_STATE_CHANGED`, `CONNECTED`, `DISCONNECTED` and `PRINT_FAILED`, ignores the
  payload and re-derives the state from `self._printer.get_state_id()`.
- **The rule engine is pure.** `rules.py` maps (channel config, state, temperatures,
  hysteresis latch) to `"on"`, `"off"` or `None` and is unit-tested without OctoPrint.
- **Only switch when target and actual differ**, compared against the live state from the
  hub, so there is no command spam.
- **Rate limit:** a switch inside `min_switch_interval` is deferred; a coalesced timer
  re-runs the engine right after the window.
- **The plugin is a printer callback** (`octoprint.printer.PrinterCallback`) for temperature
  data; the base class supplies no-op defaults for every other callback.

### Rule resolution per channel

```mermaid
flowchart TB
    start(["channel"]) --> manual{"manual mode?"}
    manual -- "yes" --> remembered["remembered manual state"]
    manual -- "no" --> matrix["state matrix:<br/>on · off · ignore"]
    matrix --> temp{"temperature rule<br/>enabled?"}
    temp -- "no" --> result["target"]
    temp -- "yes" --> combine["combine logic<br/>temp_override · and · or"]
    combine --> result
```

### WebSocket client

- `PandaWsClient.start()` runs a daemon thread with a `websocket.WebSocketApp` and
  reconnects with a doubling backoff between `reconnect_min` and `reconnect_max`.
- The hub never answers WebSocket pings, so ping timeouts would kill healthy connections.
  Dead peers are detected with TCP keepalive (`SO_KEEPALIVE`, plus `TCP_KEEPIDLE=30`,
  `TCP_KEEPINTVL=10`, `TCP_KEEPCNT=3` where available).
- Failures surface as `PandaWsError` with a `reason` (`unreachable`, `timeout`,
  `send_failed`) that the frontend translates.

## Panda WebSocket protocol

Reverse-engineered against the device and verified on real hardware.

- Endpoint `ws://<panda-ip>/ws`, port 80, **no authentication**, multiple clients allowed;
  every change is broadcast to all of them.
- On connect the hub sends a snapshot with the channel lists under `control`:

  ```json
  {"control": {"usb": [{"id": 1, "on": 1}, {"id": 2, "on": 0}], "mx24v": [{"id": 1, "on": 0}]}}
  ```

- Later pushes come nested or with `usb`/`mx24v` at the top level; the parser accepts both.
- Switch a channel by sending `{"usb": {"id": 3, "on": 1}}`. There is no reply; the
  broadcast of the new state is the acknowledgement.
- The hub reports only channel states, no temperatures or power readings.

## HTTP API

SimpleAPI under `/api/plugin/pandabranchplus`. Reads need the `STATUS` permission,
commands need `CONTROL`.

`GET` returns the current picture:

```json
{
  "connected": true,
  "channels": {"usb": {"1": 1, "2": 0}, "mx24v": {"1": 0}},
  "layout": [{"kind": "usb", "id": 1, "type": "Type-C 5A"}]
}
```

`POST` with `{"command": ..., ...}`:

| Command              | Fields                                              | Result                                                      |
| -------------------- | --------------------------------------------------- | ----------------------------------------------------------- |
| `set_channel`        | `kind`, `id`, `on`                                  | `{"ok": true}` or `{"ok": false, "reason", "detail"}`; `not_connected` while the hub is offline. |
| `set_mode`           | `kind`, `id`, `mode` (`auto`/`manual`)              | Persists the mode and re-applies the rules.                 |
| `set_label`          | `kind`, `id`, `label`                               | Strips and caps at 64 characters; returns the stored label. |
| `set_channel_config` | `kind`, `id`, any of `rules`, `temp_rule`, `failsafe` | Validated server-side, then rules re-applied.            |
| `test_connection`    | `host`, `port`, `path` (fall back to settings)      | `{"ok": true, "channels": 10}` or `{"ok": false, "reason": "no_host"\|"timeout"\|"unreachable"}`. |

Invalid channels, values or empty payloads return HTTP 400.

Push messages to `onDataUpdaterPluginMessage` (plugin id `pandabranchplus`):

```json
{"type": "connection", "connected": false}
{"type": "state", "channels": {"usb": {"5": 1}}}
```

## Translations

English and German are included; the interface follows OctoPrint's language setting.

- Templates mark text with `{{ _("…") }}`, the JavaScript with `gettext()`. Sentences with
  values use placeholders, `_.sprintf(gettext("… %(name)s …"), {name: …})`, never concatenated
  pieces. In templates a literal `%` is written `%%`.
- `gettext` only exists once OctoPrint has started: call it inside functions or getters, never
  while a script loads.
- Strings OctoPrint itself translates (Save, Cancel, …) take OctoPrint's German wording. All
  catalogs are merged at runtime, so a different translation would also change OctoPrint's own
  interface.
- The catalogs are `translations/messages.pot` and
  `translations/<locale>/LC_MESSAGES/messages.po` with its compiled `.mo`. Both files are copied
  to `octoprint_pandabranchplus/translations/`: templates read the `.mo`, the JavaScript strings
  come from the `.po`. `translations/README.txt` has the pybabel commands.
- The Translations job of the CI workflow fails when `messages.pot` or a catalog no longer
  matches the sources.

## Testing against real hardware

The WebSocket lifecycle and event handlers are checked against a real hub:

1. Configure the hub's IP; **Test connection** reports 10 channels.
2. The tab shows the live state; a manual toggle switches the physical output.
3. Rule `printing → on, idle → off` on a spare channel follows a print, including the
   deferred retry when the rate limit swallows the first attempt.
4. A bed temperature rule switches on when heating and off below threshold minus hysteresis.
5. Disconnect the hub: banner, no crash loop; after reconnect the rules are applied again.
6. Restart OctoPrint: labels, modes and rules survive.
7. The sidebar shows one chip per channel and hides without a restart.

Put every channel you care about on **Ignore** or manual mode before testing rules.

## Releases

The version lives only in `pyproject.toml`. Pushing a tag `vX.Y.Z` that matches it runs
`release.yaml`, which builds wheel, sdist and the plugin zip and creates a draft release;
publish it by hand. Tags with `a`, `b`, `rc` or `dev` become pre-releases.

## Documentation and wiki sync

`docs/` is the source of this wiki: every `docs/*.md` file is a wiki page and the filename is
the page name. The `wiki-sync` workflow copies them to the wiki on every push to the release
or the development branch that touches the docs, the screenshots or the code, and regenerates
the [Code Reference][code-reference] from the docstrings and JSDoc comments,
leaving out the `test/` and `tests/` folders. Edits made directly in the wiki are
overwritten by the next sync; change the file under `docs/` instead, and link another page as
`Page.md`: the sync turns that into a wiki link. `Home`, `_Sidebar` and `_Footer` live only
in the wiki. Preview the generated pages locally with:

```bash
python .github/scripts/build_wiki.py /tmp/wiki-preview
```

[code-reference]: https://github.com/Ajimaru/OctoPrint-PandaBranchPlus/wiki/Code-Reference
