# DCC Buddy for AutoCAD

<picture>
  <source media="(max-width: 540px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dcc-mcp/artwork/93d5f7b55ddb6877c1e3857d3e64252e6b17d667/studio/adapters/autocad/icon-dark.svg" width="32" height="32">
  <source media="(max-width: 540px)" srcset="https://raw.githubusercontent.com/dcc-mcp/artwork/93d5f7b55ddb6877c1e3857d3e64252e6b17d667/studio/adapters/autocad/icon-light.svg" width="32" height="32">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dcc-mcp/artwork/93d5f7b55ddb6877c1e3857d3e64252e6b17d667/studio/adapters/autocad/lockup-dark.svg">
  <img src="https://raw.githubusercontent.com/dcc-mcp/artwork/93d5f7b55ddb6877c1e3857d3e64252e6b17d667/studio/adapters/autocad/lockup-light.svg" alt="DCC Buddy for AutoCAD" width="600">
</picture>

AutoCAD adapter for the [DCC Model Context Protocol](https://github.com/dcc-mcp/dcc-mcp-core)
ecosystem — typed DWG automation for agents, portable-first.

<!-- dcc-mcp-coverage-pointer:start -->
<!-- Generated from dcc-mcp-catalog.yml by scripts/generate_adapter_pointer.py in dcc-mcp/dcc-mcp-core. Do not edit by hand. -->
## Part of the DCC Buddy host matrix

**dcc-mcp-autocad** — AutoCAD adapter for DCC Buddy — inspect and edit DWG drawings and
layers through interactive COM or headless accoreconsole.

It is one of **49 host adapters** in the DCC Buddy catalog. Every adapter speaks the
same MCP protocol and builds on the same core runtime contract; each one exposes the
tools its own host needs on top of that.

- [All host adapters and install metadata](https://dcc-mcp.github.io/ecosystem)
- [Host matrix on the core README](https://github.com/dcc-mcp/dcc-mcp-core#readme)
- [Showcase](https://dcc-mcp.github.io/showcase)

This block is generated from the catalog entry in
[`dcc-mcp-catalog.yml`](https://github.com/dcc-mcp/dcc-mcp-core/blob/main/dcc-mcp-catalog.yml).
Re-run the generator after changing the catalog.
<!-- dcc-mcp-coverage-pointer:end -->

## Why this adapter is different

`dcc-mcp-autocad` is the ecosystem's first **portable-first** adapter. Locating
the host never depends on a registered COM ProgID, so green/portable installs
work, and the headless `accoreconsole.exe` path keeps batch automation usable
even where COM is unavailable.

Two interchangeable transports implement one contract:

| Transport | Host | Capabilities |
|---|---|---|
| `com` | interactive AutoCAD | live document, window handle, interactive selection, batch edit, plot |
| `accoreconsole` | `accoreconsole.exe` (headless) | batch edit, plot |

The bridge negotiates the richest available transport at runtime and reports the
resulting capability set. These are transport capability labels, not a list of
typed tools: the bundled `autocad-drawings` Skill currently has no plot tool.

## Capability degradation

When only the headless transport is usable, these capabilities are unavailable
and are **declared** by `get_status` rather than failing silently:

- **no live document session** — drawings open and save per operation
- **no window handle** — UI targeting is unavailable
- **no interactive selection** — pass typed entity arguments instead

## Install and enable

The DCC-MCP CLI is the standard installation and activation path. Install the
official `dccmcp` executable from the
[DCC-MCP CLI distribution](https://github.com/dcc-mcp/dcc-mcp-cli). Older
installations may provide `dcc-mcp-cli` as a compatibility alias; use the same
arguments with whichever name is available. Review the installer before
running it, then confirm the executable:

```sh
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
sh ./install-cli.sh
dccmcp --version
```

```powershell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
& .\install-cli.ps1
dccmcp --version
```

If the shell installer places `dccmcp` outside `PATH`, add its install
directory to `PATH` (or open a new terminal on Windows after the PowerShell
installer) before running the version checks above.

Windows users can also use `winget install --id DccMcp.DccMcpCli --exact`;
macOS users can use `brew tap dcc-mcp/tap && brew install dccmcp`. See the CLI
repository for release assets and platform details.

Install the adapter from the catalog, then start the standalone adapter
process. Installation alone does not create a live instance — the process must
stay running so its sidecar self-registers:

```sh
dccmcp install --dcc-type autocad --execute
dcc-mcp-autocad &
```

On Windows PowerShell, start the process with
`Start-Process dcc-mcp-autocad` instead of the trailing `&`. Wait until the
instance is ready, then load the bundled `autocad-drawings` skill:

```sh
dccmcp wait-ready --dcc-type autocad
dccmcp load-skill autocad-drawings --dcc-type autocad
```

Check that discovery exposes the typed AutoCAD tools:

```sh
dccmcp list
dccmcp search --query "autocad drawing" --dcc-type autocad
dccmcp describe <tool_slug>
```

`dccmcp list` enumerates live instances; the AutoCAD tools appear once the
adapter process above is registered.

### Host-side supplement

For a Python-only environment that does not use the shared CLI, the wheel and
the doctor remain supplements. They install and verify the adapter runtime but
do not register it in the CLI catalog. On Windows, add the optional `windows`
extra for the interactive COM transport:

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dcc-mcp/artwork/93d5f7b55ddb6877c1e3857d3e64252e6b17d667/studio/adapters/autocad/icon-dark.svg">
    <img src="https://raw.githubusercontent.com/dcc-mcp/artwork/93d5f7b55ddb6877c1e3857d3e64252e6b17d667/studio/adapters/autocad/icon-light.svg" width="32" height="32" alt="" align="middle">
  </picture>
  The <a href="install.md">installation guide</a> covers the service and its read-only doctor. No AutoCAD plug-in is installed.
</p>

```bash
pip install dcc-mcp-autocad
# on Windows, for the interactive COM transport:
pip install "dcc-mcp-autocad[windows]"
```

Verify the host directly:

```bash
dcc-mcp-autocad-doctor doctor --json
dcc-mcp-autocad-doctor verify --json --transport accoreconsole
```

See [install.md](install.md) for transport selection, host discovery, and the
deny-by-default drawing workspace rules.

**Working with drawings you already have:** the adapter is deny-by-default — a
path is accepted only when it normalizes to a path inside the configured
workspace (by default the system temp directory) **or** inside one of the
roots listed in `DCC_MCP_AUTOCAD_ALLOWED_ROOTS`, which may lie outside the
workspace. Point it at your DWG archive before editing existing drawings — see
[Drawing workspace](install.md#drawing-workspace-deny-by-default):

```cmd
set DCC_MCP_AUTOCAD_WORKSPACE=C:\drawing-work
set DCC_MCP_AUTOCAD_ALLOWED_ROOTS=C:\Users\you\Documents
```

## Host discovery

Resolution order — no step requires COM registration:

1. `AUTOCAD_EXE` environment variable
2. Registry install location
3. Known installation directories (`C:\Program Files\Autodesk\AutoCAD <year>`)

`accoreconsole.exe` is resolved as a sibling of `acad.exe`. COM ProgIDs are an
optional accelerator with a version-tolerant fallback chain
(`AutoCAD.Application.25.1` → `25` → `24.3` → unversioned), never a prerequisite.

## Tools

The bundled `autocad-drawings` skill exposes:

- `get_status` — discovery, transport, and active capabilities
- `inspect_drawing` — bounded entity, layer, and layout metadata
- `create_drawing` — new DWG from a template
- `manage_layers` — ensure layers exist
- `add_entities` — append typed lines, circles, points, or text

Entity arguments are JSON data only; callers cannot supply source code.

## Runtime shape

An **external bridge host**: the adapter's Python runs *outside* AutoCAD and
drives it over the negotiated transport. AutoCAD ships no embedded Python at
all, so the AutoCAD process imposes no constraint on the interpreter.

That is a statement about the **host**, not about this package. This package's
own floor is `requires-python = ">=3.9"`, and it is set under the ecosystem's
standing host-side exception — the same one behind `openusd >=3.9`,
`photoshop >=3.8`, and `zbrush >=3.10`. It is **not** a signal that the Python
3.7 floor held by `dcc-mcp-core` and the shared libraries has moved; it has
not.

## Host contract: the two sides

The adapter installs nothing into AutoCAD — no plug-in, no Autoloader bundle,
no `NETLOAD`. Everything below describes the two sides of one boundary.

**Host side (inside AutoCAD).** AutoCAD ships no embedded Python and none is
added. Nothing in this package executes inside the AutoCAD process; the adapter
only drives it through AutoCAD's own automation surfaces (vanilla COM and
AutoLISP over the core console). There is consequently no host-side Python to
version-manage.

**Bridge side (outside AutoCAD).** The adapter's Python runs in its own
interpreter and talks to AutoCAD over one of two transports:

| | COM | `accoreconsole.exe` |
|---|---|---|
| Package | `pip install "dcc-mcp-autocad[windows]"` (pywin32) | nothing extra |
| Session | attaches to a live, interactive AutoCAD | launches headless per operation |
| Script delivery | method calls | CRLF script piped through **stdin** |
| Result | return values | JSON file written by AutoLISP, read back by the transport |
| Needs a visible seat | yes | no |

Constraints that are real and load-bearing:

- **`accoreconsole.exe /s <script>` does not work** on AutoCAD 2026 — it hangs
  without running the script. The transport always pipes through stdin with CRLF
  line endings instead.
- **COM is STA.** The adapter initialises COM per thread and serialises host
  calls, which is why throughput is ~500 ops/s rather than per-call latency.
- **Late binding only** (`win32com.client.dynamic.Dispatch`). The makepy
  `gen_py` cache has been observed to be incomplete — `IAcadLine` was missing
  `Color`.
- **Busy hosts are retried, bounded.** Only `RPC_E_CALL_REJECTED` and
  `RPC_E_SERVERCALL_RETRYLATER` are retried, at most 30 times × 0.5 s. Any other
  HRESULT propagates on the first call.
- **Vanilla COM surface only.** No vertical (Architecture/Mechanical/Electrical)
  or OEM-specific API is referenced; a test fails the build if one appears.

## Compatibility

Support is decided by a machine-readable matrix (`compat_matrix.json`) that
ships inside the wheel, not by a flat "2021+" claim. The doctor reads the host's
real `ACADVER` and reports the verdict for it.

| AutoCAD | ACADVER | Status |
|---|---|---|
| 2021 | 24.0 | declared, unverified |
| 2022 | 24.1 | declared, unverified |
| 2023 | 24.2 | declared, unverified |
| 2024 | 24.3 | declared, unverified |
| 2025 | 25.0 | declared, unverified |
| **2026** | **25.1** | **verified** |
| 2027 | 25.2 | projected, unverified |

Only AutoCAD 2026 has machine evidence behind it: out-of-process COM round-trips,
LISP dispatch read back through `USERR1`, a 200-entity batch, a `SaveAs` → reopen
cycle, and a headless `accoreconsole.exe` DWG cross-checked through COM. Every
other row is declared so the doctor can name it, not because it passed anything.

**An unverified build is refused by default.** That is the point: a seat
registering `AutoCAD.Application.25` proves the ProgID binds, not that the
contract passes. The doctor exits `11` with an `error_code` naming the verdict.
To accept the risk on a specific machine:

```bash
set DCC_MCP_AUTOCAD_ALLOW_UNVERIFIED_HOST=1
```

The report then carries `host.override_active: true`, so the override is visible
in the payload rather than hidden in the behaviour. An `ACADVER` that cannot be
parsed at all is never overridable — there is no range to opt into.

## Write verification

A mutating tool returns only after it has re-opened the DWG and read the change
back from disk. `create_drawing`, `add_entities`, and `manage_layers` all do
this on both transports; the in-memory document is not evidence, because it
looks identical whether or not the save reached the file.

When a read-back disagrees the call raises an error that names the tool, the
check, the expected value, the value actually read, and the host `ACADVER` —
never a bare failure. Success carries `verified: true`.

## Verification scope — read before quoting CI

**No GitHub-hosted runner has AutoCAD installed or licensed, so CI never
launches the host.** A green CI run is contract-level evidence: import safety,
transport contracts, capability logic, and the write-back contract above. It is
not host-level evidence, and this project does not present it as such.

Host-level evidence comes from `dcc-mcp-autocad-doctor verify --json` on a
machine with a licensed AutoCAD, or from the `autocad-live` CI job, which is
written for a self-hosted runner and disabled by default. The doctor report
states this bound itself, under `verification`.

## License

MIT
