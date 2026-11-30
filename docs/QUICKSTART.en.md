# dsh-event-fix — five-minute quick start

Goal: install the plugin and reach a real dashboard of invalid steps, wasted tokens, wasted wall-clock time, and post-failure recovery statistics.

## 1. Confirm versions

```powershell
node --version
dsh --version
```

Current plugin requirements:

- Node.js `^22.19.0 || >=24.0.0`
- DSH `>=0.2.0-rc.2 <0.2.1`

If DSH is a portable build, first confirm `dsh` is on PATH; if not, configure it using the shim approach in the main README.

## 2. Install

```powershell
dsh plugin --profile web add dsh-event-fix@0.3.2
```

Restart DSH web after installation. The following line in the log means the host side has loaded the plugin:

```text
[event-fix] active; projection=step-errors; stats=/dsh-event-fix/stats
```

## 3. Open the settings page

Go to:

```text
DSH → Settings → "Invalid action analytics" in the left navigation
```

The page reads local session logs on its own. On the first open it may take a few seconds to scan historical sessions; use "Rescan" in the top-right to replay again.

## 4. Which four numbers to read

| Metric | Meaning | First question to ask |
|---|---|---|
| Invalid-step share | Share of steps with a clear waste signal | Which error type contributes most? |
| Wasted tokens | Sum of `usage` attached to invalid steps | Is it concentrated in a few tools? |
| Wasted wall-clock time | Wall-clock duration of invalid steps | Is the delay mostly tool waits or model retries? |
| Next step after failure | Whether the call after a failure catches up | Which tools often lead the whole turn into a dead end? |

You can open `docs/dashboard-demo.html` directly to see the dashboard structure without installing first.

## 5. Look at a single session

In the DSH composer, enter:

```text
/steps
```

A pill also appears below the input, for example:

```text
Invalid 2/9 · 12.3k tok
```

Click the pill to see the current session's breakdown panel.

## 6. Run only the CLI (no plugin install)

```powershell
npx --yes dsh-event-fix@0.3.2 scan --since 7d
```

Generate an offline HTML report:

```powershell
npx --yes dsh-event-fix@0.3.2 scan --since 7d --html .\reports\report.html
```

## FAQ

### Settings page shows 404

Host-side code is not hot-loaded. Restart DSH web and reopen the settings page.

### Settings page says "current response is from an older host module"

The browser client has been updated but the host is still running the old module. Restart DSH web.

### No data

Confirm `DSH_HOME` points to the DSH config directory actually in use, and that `$DSH_HOME/sessions` contains session files. You can also use `scan --root <dir>` first to check whether the CLI can read them.

### Dashboard numbers differ from `/steps`

First confirm they are looking at the same session and the same time window. The cross-session settings page and the single-session pill do not share the same denominator.