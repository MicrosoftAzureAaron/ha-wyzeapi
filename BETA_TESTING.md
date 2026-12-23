# Personal Wyze beta 0.1.45-beta.2

This is a limited-maintenance personal prerelease, not an upstream release or a
promise of continued support. Home Assistant is not changed by the local tests.
The seven-day real-world test is **pending**, not elapsed or passed.

## Scope and compatibility

- Base: personal beta `05e486c`, based on upstream v0.1.44 and its camera
  first-view credential-refresh fix (`761be05`); that fix is retained unchanged.
- HACS tag: `v0.1.45-beta.2`; manifest/project version: `0.1.45b2`.
- Runtime dependency remains `wyzeapy>=0.9.3,<0.10.0`. No dependency upgrade,
  config-entry migration, entity-ID change, or new device support is included.
- Password and 2FA transport failures (`aiohttp.ClientConnectionError` and
  `TimeoutError`) return `cannot_connect`, preserving the flow for retry.
  Existing invalid-authentication and rate-limit handling remains in place.
- Cover/light setup treats a missing `dongle_product_model` key as no recognized
  accessory. Existing supported accessories and integrated lights are retained.
- No claim is made to fix light-strip LAN connectivity, firewall rules, cloud
  service outages, or camera streaming beyond the already included first-view fix.

## Evidence and independent upstream candidates

Checked upstream `main` at `495097317a945ca1aa578fdc5312f76872b7076f` on
2026-12-23. Its authentication signature now targets wyzeapy 0.10; do **not**
install either upstream-target branch as this beta.

| Branch | Commit | Purpose |
| --- | --- | --- |
| `fix/auth-transport-errors` | `2993ba1` | Authentication transport handling only |
| `fix/optional-camera-accessory` | `69c1f2d` | Optional accessory lookup only |

Both branches are independently based on that upstream commit. No upstream
issue or PR has been opened. A bounded review of the most recent 30 upstream
issues/PRs and 30 open PRs found no exact duplicate; this is not an exhaustive
historical search. Nearby #1032 concerns rejected refresh tokens, #1037 concerns
Lamp Socket v2 support, and #1038 concerns local light control, not these fixes.

The missing-key case is supported by the actual library contract, not an invented
device attribute: wyzeapy 0.9.3 constructs `Camera` from a dictionary without
requiring this accessory key, and `CameraService.update` uses
`camera.device_params.get("dongle_product_model")`. The same lookup exists in
upstream library source `2aa26c522a6ffed6cfae790dcb473d56d88181c9` (0.10.0).
The regression tests construct real library `Camera` and `Bulb` objects, without
account/device data.

## Local automated validation

Windows; isolated `.venv-wyze-beta`; Python **3.14.11**, Home Assistant
**2026.11.0**, wyzeapy **0.9.3**, aiohttp **3.14.5**, pytest **9.2.0**,
pytest-asyncio **1.5.0**. No LG environment or live HA installation was modified.
Cloud authentication/device replies are synthetic; HA flow management and
entity classes are real. No real credentials or hardware are used.

Initial `uv run --offline --no-sync pytest -q` failed because pytest was missing.
Locked uv restoration then failed downloading from `files.pythonhosted.org`
(TLS handshake failure). Dependencies were installed into the isolated
environment using the configured package mirror and system pip's
`--use-deprecated=legacy-resolver`, avoiding unavailable metadata sidecars.
This local environment is not claimed to be an exact `uv.lock` reproduction.

Commands below run from the repository root, with pytest scratch files inside
the ignored `.test` directory:

```powershell
New-Item -ItemType Directory -Force .test | Out-Null
.venv-wyze-beta\Scripts\python.exe -m pytest -q --basetemp=.test\pytest-beta tests\test_config_flow.py tests\test_camera_accessory_setup.py --tb=short --disable-warnings -o asyncio_default_fixture_loop_scope=function
.venv-wyze-beta\Scripts\python.exe -m pytest -q --basetemp=.test\pytest-beta tests --tb=short --disable-warnings -o asyncio_default_fixture_loop_scope=function
python -m pip --python .venv-wyze-beta\Scripts\python.exe check
```

Results:

- Before production fixes: config-flow tests **13 failed, 35 passed**. Failures
  were the corrected existing offline fake plus all 12 new connection/timeout
  cases across user/import/reauth and password/2FA.
- Before production fixes: accessory tests **2 failed, 6 passed**, with
  `KeyError: 'dongle_product_model'` in cover and light setup.
- After fixes: focused tests **56 passed**; entire beta suite **131 passed**.
  Five dependency deprecation warnings remain.
- `pip check`: **No broken requirements found**.
- Ruff 0.17.7 formatting check: **all five changed Python files formatted**.
  Lint baseline comparison against `05e486c`: **9 pre-existing diagnostics,
  9 current, no new diagnostics**. No unrelated lint cleanup was made.
- Pylance syntax checks: config flow and new accessory test file passed.
- `scripts\compatibility_smoke.py`: **all integration modules imported and all
  13 platform setup paths passed**, including camera creation, WebRTC
  configuration and HA state writes. `PYTHONPATH=.` and `TEMP`/`TMP` pointing
  at `.test\scratch` were used. Windows lacks the optional native libturbojpeg;
  HA logged its snapshot-performance fallback warning, without failing setup.
- Release metadata checks passed: project/manifest/lock versions agree, the
  dependency lock changed only the editable project's version, and
  `camera.py` is unchanged from beta.1.
- Independent upstream candidates: authentication **49 passed**, accessory
  **8 passed**, using the real wyzeapy 0.10.0 source at the commit above via
  a process-local `PYTHONPATH`. The configured package mirror did not offer
  0.10.0; installed beta dependencies were not upgraded.

## Fork-only Linux CI validation

The code/release-metadata snapshot `03d2480cfa77c36cf3624ac82fbbdd22c1c2d11b`
also passed the fork's existing workflows:

- [Pytest, run 51455012927](https://github.com/MicrosoftAzureAaron/ha-wyzeapi/actions/runs/51455012927):
  locked `uv sync --locked`, Python 3.14.11, **131 passed**.
- [Compatibility, run 51455012735](https://github.com/MicrosoftAzureAaron/ha-wyzeapi/actions/runs/51455012735):
  isolated minimum Home Assistant 2026.11.0 / Python 3.14.2,
  **131 passed**, dependency check passed and **13 platform smoke paths passed**.
- [Ruff Format, run 51455012863](https://github.com/MicrosoftAzureAaron/ha-wyzeapi/actions/runs/51455012863):
  passed.

The fork has no release-packaging workflow; as with beta.1, the prerelease uses
GitHub's source archive, which HACS can install. Automated validation did not
perform a deployment or upstream release.

## Initial operator deployment record

- Installed `v0.1.45-beta.2` / `0.1.45b2` through supported Marketplace
  prerelease selection. Runtime dependency remains `wyzeapy 0.9.3`.
- HA 2026.12.3 restarted at **2026-12-23 23:08:39 UTC**.
- Conservative observation start: **2026-12-23 23:09:32 UTC**, after all
  beta entries were verified loaded.
- Existing config-entry/entity/device identities, user settings and stored
  options matched the private pre-beta snapshot; no integration was re-added.
- Enabled dashboard camera streams connected and decoded video after restart.
  This does not exercise authentication transport failures or missing-accessory
  setup errors. No deliberate outages or light-control commands were introduced.
- Passive Logbook/recorder observations were confirmed. Startup unavailable
  counts settled back to the pre-restart Wyze baseline.
- Earliest possible full 168-hour endpoint: **2026-12-30 23:09:32 UTC**,
  provided the same runtime build is observed without interruption.
- Actual end, elapsed reliability result and human review remain **PENDING**.
  No upstream PR has been submitted.

## Seven-day real-world test — pending

1. Back up HA and the current component. In HACS select this personal repository,
   enable prereleases and choose `v0.1.45-beta.2`. Keep the existing integration
   entry, credentials, devices and entities; do not delete/re-add the integration.
   Record the actual installation time as day zero.
2. Verify unchanged device/entity counts and IDs, automations, the first camera
   view after idle, and normal bulb/strip/accessory operations.
3. If a normal authentication/reauthentication attempt encounters a connection
   failure, confirm a retryable form rather than an unhandled exception. Avoid
   forced authentication loops or deliberately disrupting the production network.
4. Review logs daily for seven actual days for setup failures, rate limits,
   missing entities and regressions. Record versions and redacted exception
   types only; never publish credentials, tokens or private device inventories.
5. After seven days, summarize pass/fail evidence separately for each fix before
   considering upstream PRs. Hardware/cloud behavior remains unverified until
   then. Roll back to `v0.1.45-beta.1` with the backup if a regression occurs.
