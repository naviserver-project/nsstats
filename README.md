# Nsstats: NaviServer Monitoring and Administration

**Release:** 1.16

Nsstats provides a web administration interface for inspecting a NaviServer
process and its virtual servers. Its pages cover utilization, connection pools
and drivers, memory and caches, database pools, locks, background work and logs.
Navigation groups related tasks and identifies whether information is global,
per server or specific to a log source.

Modules can add their own admin pages. For example, nsmcp supplies MCP tool
inspection and question answering, while nssmtpd can provide quarantine data for
inspection and manual release. These integrations are optional.

## Changes since version 1.0

### Navigation and administration

- Grouped menus, a searchable page directory and clickable breadcrumbs make
  process, server and diagnostic pages easier to reach on desktop and mobile.
- Scope labels distinguish process-wide information from server-specific data.
- Configuration parameters include descriptions from the core and installed
  module dictionaries; the configuration file can also be inspected directly.
- Direct JSON responses, downloads and redirects finish correctly under the
  OpenACS request processor. Global formatting helpers support namespaced
  OpenACS templates.

### Utilization, sampling and history

- A dedicated utilization page shows driver/socket state, connection-pool
  activity, queued requests, pool-overrun rejections, rates and
  queue/filter/run/trace timing. The legacy `ns_server stats dropped` counter
  records rejections for which the driver attempts a 503 response; it does not
  measure connections closed without a response.
- Shared core samples provide interval measurements independent of page
  refreshes. Display windows compare current counters with retained samples
  without changing the sampling cadence.
- Request-rate and CPU charts include recent memory or persistent history,
  with explicit gaps, restarts, resets, evictions and write-failure coverage.
- Persistence status, retained bounds, database usage and cleanup settings help
  assess storage budgets. Existing collectors remain available as a fallback.

### Process, memory and data inspection

- Per-server sections show pools, handlers, URL mappings, bindings and loaded
  module metadata, including versions and recognized Git build-tag links.
- Database pool diagnostics include client/database versions and local SQLite
  datasource file sizes, without reusing request-owned database handles.
- Cache statistics include access timings and reuse charts. Shared-variable
  size and lock information distinguishes scopes when supported by the core.
- Lock diagnostics include maximum/total wait and hold times; Linux thread
  diagnostics include CPU times, processor assignment and state. Values use
  human-readable units.

### Logs and background work

- System, HTTP client and SMTP log views support analysis and request-ID
  correlation; log severities can be inspected and changed.
- Scheduled procedures, running jobs, connection-channel work and nsproxy
  workers have dedicated views and links from process information.
- The SMTP sent-log page also offers quarantine inspection, message downloads
  and confirmed manual release when the installed mail module supports it.

### Module extensions

- A server-scoped registry lets modules publish reusable ADP pages, with menu
  placement, scope labels and the normal nsstats access checks.
- The MCP admin page now belongs to nsmcp, keeping tool descriptions, runtime
  switches, result inspection and question answering in sync with that package.
- Optional question interfaces support backend selection, sanitized Markdown,
  lazy evidence inspection and background-job progress with retained handles.

## Installation

1. **Enable the Module:**
   Set the `enabled` parameter to `1` in the configuration file to activate nsstats.

2. **Install the Pages:**
   Copy `nsstats.tcl` and the supplied ADP templates to the same
   administrative page directory (typically beneath
   `/usr/local/ns/pages`), or use `make install`.   

3. **Access the Module:**
   Open your web browser and navigate to the module’s URL.

**Security Notice:**

This module provides access to potentially sensitive information. Do
not deploy it on public-facing websites unless you implement
appropriate access controls. For OpenACS installations, it is
recommended to place the module file (e.g., `nsstats.tcl`) in a secure
directory such as `acs-subsite/www/admin/`, ensuring that only
authorized users can access it.

**Access Control Criteria:**

Access to the module is granted if it is enabled and at least one of
the following conditions is met:

- The module is installed within an OpenACS environment under an
  `/acs-admin/` or `/admin/` directory.
- The `nsperm` module is installed, a valid user is configured, and
  authentication is successful.
- A non-empty username is configured and is successfully authenticated
  using the password specified in the configuration file.
- The access request originates from a non-public direct peer IP address.

## Configuration

The nsstats module is configured via the NaviServer configuration
file. Below is an example configuration block:

```tcl
ns_section "ns/module/nsstats" {
   ns_param enabled  1
   ns_param user     "nsadmin"
   ns_param password ""
   ns_param bglocks  {oacs:sched_procs}
}
```

### Configuration Variables

- **enabled** (boolean, default: `1`)
  Enables or disables the nsstats module.

- **user** (string, default: `"nsadmin"`) and **password** (string, default: `""`)
  Specify the credentials required to access the nsstats module. When
  non-empty values are provided, the module will prompt for authentication.

- **bglocks** (list, default: `""`)
  Specifies the mutex locks used by background processes. For example,
  the `oacs:sched_procs` lock in OpenACS is generally excluded from
  page request-related statistics due to its specialized role.

If these settings are not supplied in the NaviServer configuration
file, you can alternatively adjust the values at the top of the
nsstats script.

Access control for the default user can be managed using the `nsperm`
module or, for OpenACS installations, via URL path permissions.

## Core diagnostics integration

Linux interval diagnostics require the matching NaviServer core update. The core
adds optional `linuxNetwork` observations to the existing snapshot/sampler and
stores the matching `previousLinuxNetwork` endpoint in derived samples, including
retained and compressed persistent records. No second scheduler or history
database migration is needed.

Install the updated NaviServer `tcl/ns_stats.tcl` and this nsstats version, then
restart NaviServer so scheduled and request interpreters share the updated
definitions. Page visits do not enable sampling, change cadence, or configure
persistence.

Run the nsstats regression files in `tests/` with a Tcl interpreter providing NX
(for example `/usr/local/ns/bin/tclsh8.6`). The companion core regression check is
`tests/developer/ns-stats-linux.tcl` in the NaviServer repository; it exercises
snapshot collection, periodic publication, display-window baselines, retention,
restart handling and the persistence codec without starting a server or writing
a database.

When `ns_stats` is available and sampling is running with a ready
interval, nsstats reads the shared sample. Request/driver rates,
timing averages and CPU percentages use the measured sampling interval
and remain stable across page refreshes. The utilization page
distinguishes sample freshness from the measured period and warns
about stale samples. Beside Raw, select shared sampling or a live
snapshot. The Display window field (for example `60s`) compares a
fresh snapshot with the retained endpoint nearest that age; it does
not change the sampling cadence. The actual measured period is shown
in the table. The display window uses bounded in-memory history without SQLite.
The default limits are 15 minutes and 180 samples. Oversized requests are clamped
to the currently usable maximum and the form shows the effective value. The
notice reports configured limits and available continuous history, and explains
that timestamps label observations rather than measurement durations.

To allow a one-hour display window with a 10-second sampling cadence, configure:

```tcl
ns_section ns/stats {
    ns_param samplingRetention 1h
    ns_param samplingMaxSamples 361
}
```

Restart NaviServer and allow an hour of continuous sampling. The sample limit
must be at least `ceil(windowSeconds / samplingIntervalSeconds) + 1`; increasing
these limits uses more memory. `samplingRetention` accepts 1 second to 24 hours;
`samplingMaxSamples` accepts 2 to 10,000. Both bounds apply, and gaps/restarts can
leave less usable history. SQLite `historyRetention` is independent and does not
extend the display-window buffer. Insufficient history or a gap/restart leaves
interval measurements unknown while current gauges remain
visible. Ordinary measurements have no extra status line; warnings
remain visible. When sampling is stopped or live snapshot is selected,
rates use page-observation intervals.

The utilization page also shows recent request-rate and measured CPU charts,
the latest 20 intervals (including queue/filter/run/trace averages), and coverage.
Without persistence it uses the core's bounded memory buffer (by default 180
samples and at most 15 minutes at publication). With configured SQLite history it follows
all pages up to 10,000 samples and includes retained records from earlier
process instances. Choose 15 minutes, one hour, six hours or 24 hours.
Chart lines break across gaps/restarts; absent/reset measurements remain unknown.
Coverage includes retained bounds, baseline/reset records, gaps, restarts,
eviction/failure overlap, paging limits and persistence write failures.
Persistent history is queried from its configured owner virtual server.

Viewing nsstats does not start sampling, change its baseline, enable persistence
or write SQLite history. Configure those through `ns_stats`. Optional
core capabilities and compatibility fallbacks are listed under
[Requirements and compatibility](#requirements-and-compatibility).

Linux network counters, socket queues and disk observations use the same core
sample endpoints and measurement period as the selected display window. Queue
occupancy is a gauge at the ending endpoint; counter changes and disk latencies
use both endpoints. With an older core that does not collect Linux observations,
shared-mode Linux metrics are explicitly unavailable rather than borrowing a
page-to-page interval. In live/legacy mode, page-observation intervals remain in use.

The **TCP loss history** view, linked from Utilization, reads the existing
retained history for the last 24 hours only when opened. Ordinary utilization
refreshes do not scan the full day of history. The episode query projects only
Linux counters rather than calculating unrelated request/CPU history. Its
**Historical TCP loss episodes — last 24 hours** table preserves the evidence. Adjacent affected sampling intervals are grouped with their
start/end timestamps and listen-overflow, listen-drop, backlog-drop and
receive-queue-drop counts. Historical episodes do not change the selected
window's status. Network counters cover the network namespace, including other
services; socket queue gauges cover sockets owned by NaviServer. Missing probes,
counter resets, older samples without Linux observations and sampling gaps are
unknown and split episodes. Counts belong to the whole recorded intervals,
including an interval crossing the query boundary. Up to the latest 50 episodes
are shown; the episode count covers all examined records. The existing 10,000
sample query limit and history coverage warnings still apply. Full-day evidence
requires sufficient configured memory or persistent retention; the memory buffer
covers at most 15 minutes by default. Older evidence cannot be dated retrospectively from lifetime totals.

On installations without `ns_stats`, the existing collectors remain in use,
including Linux `/proc` CPU fallback.
Changing collector backend resets the page baseline. An unavailable core CPU
measurement stays unavailable; collector errors are not silently replaced by
legacy results.

The **Allocator memory** page includes a compact inline SVG when retained
`ns_stats` samples contain allocator metrics. It plots allocated, heap and physical
bytes in MiB over the available in-memory history (up to 15 minutes) or persisted
history (up to 24 hours and 10,000 samples). Gaps, absent values and restarts break
lines. Hourly grid marks and angled time labels make the time axis readable.
Peak-preserving reduction to 120 display buckets keeps the graphic compact; the caption reports
the actual sample range and incomplete coverage. Viewing it does not enable
sampling or persistence. Older servers retain the existing memory display.
The server shares the chart for 60 seconds and subsequent refreshes fetch only
an overlapping recent tail. The caption gives the retained sample count and
chart age. Concurrent refreshes share the last result; temporary pool contention
uses bounded retries and retains the last successful chart with a delayed-refresh
notice. Incremental refreshes do not re-certify full-window coverage.

## Process, modules and database pools

The main Process page shows client and database versions beside each pool's
statistics when the driver implements `ns_db info` version reporting. It uses
`clientversionstring` and `serverversionstring` for display, falling back per
field to the raw numeric version when the string is absent or empty. Drivers
are responsible for formatting their own version encodings.

Collection briefly borrows a handle with a 1 ms pool wait timeout and releases
it even if version lookup fails. Busy or inaccessible pools and drivers without
version support show `Versions: unavailable`; their statistics remain visible.
This timeout bounds waiting for a free handle, not connecting to a database or
executing a driver's version query.

When the rendering request already owns a pool handle (as OpenACS commonly
owns a pool1 handle), version collection runs in a separate NaviServer thread
and borrows its own connection. It does not query, release, or reset the
request-owned handle. The 1 ms pool wait and unavailable fallback still apply.

Unavailable version lookups include an HTML-escaped diagnostic distinguishing
pool wait timeouts, connection/lookup failures, and missing driver support.
For SQLite open failures, the server log records the actual datasource path and
SQLite error. Relative datasources require the `<home>/data/sqlite` directory
(and any subdirectories) to exist and be writable by the NaviServer account.

Each virtual server section has an `Available DB-Pools` row. For the current
server it uses runtime access from `ns_db pools`; for other servers it resolves
the first configured `pools` value, expanding `*` or filtering comma-separated
names against known global pools, following NaviServer's initialization rules.
The `DB-Pools` statistics table remains global. This helps diagnose duplicate or
incorrect server `pools` entries independently of OpenACS `pools_main` mappings.

For each virtual server, `Loaded Modules` displays a metadata table from
`ns_server -server <server> modules` when supported. It includes registration
names, module names and types, versions, build tags, scopes, and
files. Missing optional metadata leaves blank cells. Earlier
NaviServer versions retain the sorted module-name list from `ns_ictl getmodules`.

On servers with `ns_module reload`, a circular-arrow button beside each registered
module with reloadable Tcl files in the current virtual server reloads its Tcl
definitions and dependent Tcl files, then publishes the updated blueprint. This
includes mixed C/Tcl modules such as nssmtpd: compiled code stays loaded and is
not reinitialized. It uses the normal admin access, POST and an admin-bound token.
Reload errors are reported directly. Startup-only `init.tcl` is excluded by the
core loader; module code must support repeated evaluation. Modules without
reloadable Tcl files and other virtual servers have no reload button.
Older NaviServer versions retain their existing display without this control.

### Tcl Libraries

Administration → **Tcl Libraries** (`?@page=tcl.libraries`) lists the current
virtual server's core Tcl files, module Tcl files (including mixed C/Tcl
modules), and loaded Tcl packages. One filter searches filenames, source paths,
module names/versions and package names/versions. Module versions come from
loaded NaviServer module metadata; unavailable versions show “Not reported”.
The Process page links to it.

Recorded effective paths show private overrides. Eligible core files have
individual reload controls; startup-only core files are grouped in a collapsed
section. Module controls use the existing module reload operation. All reloads
require the ordinary administrator authorization, POST, and the admin-bound
token. Core requests accept only recorded, eligible logical filenames. They
reload dependent core/module files and publish through `ns_eval`; compiled code
is unchanged. Bootstrap, configuration and resource-initialization files do not
receive core reload controls. Core inventory and actions require NaviServer's
`ns_module files` and `ns_module reload -core` support, and a restart after
installing that support so startup can record the inventory.

**Tcl packages are listed for information only. Package reloading is not
supported.** The package section has no reload controls and includes only
packages with a provided version in the current interpreter; it does not load
merely available packages. This is an interpreter inventory, not a process-wide
union of packages loaded by other threads or virtual servers.

When NaviServer package provenance is enabled, the package table also shows
**Provided by**, **Required by**, and **Requires**. Required by groups observed requirements from other Tcl packages by package
name and shows source locations for direct callers. Package names reflect
the observed loading context. Tcl runtime requirements are omitted from the
table. Provider and first-load details remain searchable alongside the
displayed requirements. File locations show filenames with full paths in
hover tooltips. Requires lists distinct successful require sites for
each package and marks the first-load site.

Records are shared per virtual server in `ns_package_provenance` NSVs and are
not copied into every interpreter blueprint. They include later worker loads,
but the displayed package inventory remains local to the viewing interpreter.
Registrations replayed from a blueprint do not become new loading events.
Packages present before tracing attaches are explicitly marked, rather than
assigned a guessed caller. Older servers without records show **Not recorded**.
Installing the new core startup code and restarting is required to observe
startup history. Viewing this page never loads packages or package scripts.


Recognized Git build tags for core modules and nsdbpg, nsdbsqlite, nsdns, and
nssmtpd link to commits in their GitHub repositories. Unknown modules or tags
without a commit hash remain plain text.

Servers without available database pools display `{}`. Module tables include
only database drivers used by pools available to that server; globally loaded
drivers used exclusively by other servers are omitted.

## SMTP logs and quarantine

The updated nssmtpd module supplies the SMTP sent/event pages through the
page registry, including their parsing, styles and quarantine actions. Install
both updated packages and restart to register the existing URLs. Later SMTP UI
changes deploy with nssmtpd alone. Older modules without registered pages do
not supply SMTP menu entries.

When nssmtpd provides `smtpd::quarantine`, **Logs →
SMTP sent log** page offers **Delivery log** and **Quarantine** views. No additional
menu entry is added.

Quarantine shows storage/retention settings, a paged message list, policy findings,
recipient delivery states and audit metadata. Inspection presents escaped plain-text
source (up to 64KiB), plus a complete `.eml` attachment download. Mail HTML and
attachments are never rendered in the admin page.

After inspection, tick the confirmation checkbox and select **Release pending
recipients**. This uses the normal nsstats admin access, a POST and a server/admin-bound
CSRF token. Delivered or uncertain recipients are not automatically resent.
Interrupted/uncertain outcomes remain visible; recovery and explicit retry stay in
nscp after inspecting upstream logs. Deletion and cleanup also remain nscp actions.
Quarantine pages and downloads are sent with `Cache-Control: no-store`.

Install the updated nssmtpd quarantine support first and configure its persistent
spool; nsstats does not enable quarantine or change its policy, limits or retention.

## Module-provided admin pages

Modules can publish reusable ADP pages without copying their UI into nsstats.
The server-scoped `nsstats:plugins` NSV array is the extension registry. Each
provider owns one key containing a dictionary of page IDs and descriptors:

```tcl
nsv_set nsstats:plugins mymodule [dict create mymodule.status [dict create \
    label {My module} title {My module status} group administration scope server \
    requires ::mymodule::Service adp /absolute/module/lib/status.adp]]
```

Required descriptor fields are `label`, `title`, `group`, `scope`, and `adp`.
`requires` optionally names a command that must exist in the current interpreter.
Groups are `overview`, `memory`, `background`, `logs`, and `administration`;
scopes are `global`, `server`, `mixed`, and `source`. Page IDs use lowercase
letters, digits, dots, underscores and hyphens, starting with a letter. Built-in
page IDs cannot be replaced. Providers should use a module prefix for new IDs.

Register during module startup; nsstats need not have loaded first. Each request
reads the registry for its virtual server, validates descriptors, and adds
available pages to menus, the directory and breadcrumbs. Invalid registrations,
missing/unreadable ADPs and absent required commands are omitted. Remove a
provider with `nsv_unset nsstats:plugins mymodule`. Registry entries are trusted
module configuration and must never come from browser parameters.

Requests use the normal `?@page=mymodule.status` URL and the existing nsstats
access check. Only an authorized request evaluates the registered ADP, using
`ns_adp_parse -file`. The host supplies global `::_ns_stats.header`, `::_ns_stats.footer`
and its regular table styles. A page sets its title/navigation through the
header helper and returns body HTML. An ADP that sends JSON or a download must
produce **no ADP output**, including whitespace; the host will then skip HTML
wrapping and complete the request, including in OpenACS. Mutating or inspecting
handlers remain responsible for their POST/CSRF and application permission checks.
Module lib directories need not be publicly served.

The MCP page is supplied by nsmcp as `lib/nsstats.adp` with companion
`lib/nsstats.tcl`. Its existing `?@page=mcp` URL remains
unchanged. MCP page changes deploy with nsmcp; the host registry
interface stays independent of those changes. Nsstats no longer embeds
MCP-specific code or browser libraries.

Host helper definitions and plugin calls use fully qualified global command
names. OpenACS can therefore source nsstats from a namespaced template procedure
without hiding the formatting API.

### MCP tool inspection

When nsmcp is active, Administration → MCP lists its tools and configuration.
Each tool's Details dialog offers **Inspect result** when the MCP protocol is
initialized. Edit its JSON arguments and click Run to view the JSON-RPC response,
including errors, coverage and redacted output. Page loading does not execute tools.

Inspection uses the existing nsstats admin access and the current virtual server.
It passes calls through nsmcp's protocol validation and authorization with an admin
identity, including peer-read permission. No bearer token is required or exposed.
Job, result and window handles belong to that admin identity; handles issued to a
bearer-token client cannot be reused here. Follow-up buttons poll jobs, read result
pages and follow history paging. Each call requires an explicit click.

Responses are shown in a scrollable panel and can be copied or downloaded as JSON.
Tool limits and paging still apply; a displayed page is not necessarily the complete
result. Reset arguments returns to the original tool without executing a call.

The MCP tools table also providesserver-wide runtime Enable/Disable
switches when supported by nsmcp. They affect discovery and invocation
for all MCP clients on the current virtual server. Disabled tools
still have readable descriptions.  Changes require a protected POST
and the admin page token, survive module reloads, and reset on process
restart. Existing jobs and collectors continue. These switches control
tool availability for the server; question answering uses the enabled
tools through nsmcp.

MCP question answers render Markdown using pinned marked and DOMPurify browser
scripts from cdnjs, with Subresource Integrity and no-referrer requests. No npm
installation or build step is required. Only the configured question panel loads
these scripts. Answers use a restricted set of HTML elements and link protocols;
raw HTML and images are disabled. If either script is unavailable or blocked by
Content Security Policy, answers remain plain text. Tool evidence remains JSON.

The MCP question settings show both Codex App Server and native Chat Completions
options. Default question backend reports the selected model, endpoint, streaming
and execution limits without reading or displaying credential file contents.

The question backend selector uses the configured adapters reported by nsmcp.
Changing provider starts a new conversation; active questions cannot be switched.
Selection is local to the administrator's browser session, and provider-specific
history remains with its originating backend. No restart is needed to select an
already configured backend.

### Lazy question evidence

With the updated nsmcp service, large question-tool results are fetched only when
expanded. Polling carries metadata and opaque evidence handles; results up to
4KiB remain inline. The same admin/CSRF protection and conversation ownership
checks apply to evidence retrieval. Expired, forgotten, quota-omitted or unavailable
evidence is reported explicitly. The MCP configuration page shows
`questionMaxBytes`, `questionMaxEvidenceBytes` and `questionEvidenceDirectory`.
The nsmcp package supplies this interface through its registered admin page.

### Background question jobs

The question panel shows background-job status, scanned bytes and the job handle
while the backend waits. Intermediate polls do not consume model tool calls.
After a timeout or cancellation, the handle stays in the conversation; ask a
follow-up to retrieve it. Background log jobs continue independently and remain
subject to their normal expiry and permissions.

If a conversation becomes unavailable, the question panel clears its stale
handle, stops polling and unlocks New conversation and backend selection. The
visible transcript and job handles remain available for inspection. Temporary
network failures continue to retry and keep cancellation available.

## Parameter documentation

This repository owns `doc/tcl/config-parameters.tcl`; its committed generated
reference is `doc/src/include/parameters.man`. The complete module manual is
`doc/src/nsstats.man`. With the updated NaviServer development tools:

```sh
make regen-config-parameters-includes
make check-doc
make build-doc
```

HTML is written to `doc/html`, nroff to `doc/man`. Ordinary builds and installation
use the committed fragment without running the documentation generator.
`DOC_TOOLS=/path/to/naviserver/doc/tools` selects source-checkout tools.
For combined documentation, run NaviServer's `make build-doc` with
`EXTERNAL_MODULE_DOCS` listing the selected local module repository directories.

The configuration page loads the core dictionary and installed module dictionaries
from the shared/private Tcl library locations. Missing optional dictionaries are
ignored; malformed dictionaries are reported without breaking the page.

## Authors

- **Vlad Seryakov** (<vlad@crystalballinc.com>)
- **Gustaf Neumann** (<neumann@wu-wien.ac.at>)

## Requirements and compatibility

- **Base interface:** NaviServer **4.99.27 or newer**, with Tcl **8.6 or newer**.
  Install the supplied ADP templates alongside `nsstats.tcl`; the compatibility
  template supports the 4.99 series.
- **No mandatory MCP or core sampler dependency:** base nsstats does not require
  nsmcp, NSF/NX, `ns_stats` or `ns_json`. Optional pages are omitted when their
  facilities are unavailable, and existing collectors remain the fallback.
- **Core sampling and history:** require a core providing `ns_stats` and its
  own runtime prerequisites. Display windows require `ns_stats sample -window`;
  older command versions can still expose the live samples or persisted history
  they support. Persistent history requires a configured SQLite history pool.
- **Optional runtime details:** module version metadata, process-scoped shared
  variables and other newer facilities are detected through their available
  APIs. Missing support does not raise the base runtime requirement.
- **Admin extensions:** discovery uses legacy server-scoped `nsv_array get` and
  ADP parsing APIs. An absent registry is harmless. Client modules such as nsmcp
  retain their own version requirements; they do not change nsstats' minimum.
- **SMTP quarantine:** inspection and release require an installed nssmtpd that
  provides `smtpd::quarantine`, with persistent quarantine storage configured.
- **Documentation builds:** require the shared NaviServer documentation tools
  and Tcllib DocTools. Ordinary installation uses committed parameter includes
  and does not require rendering the documentation.

The optional nsmcp question page loads its pinned browser Markdown libraries
from cdnjs. No npm installation or JavaScript build step is needed for nsstats.

Allocator history uses the compact `ns_stats history allocator` projection when
available, with a paged-reader fallback for older cores. Expand **Chart generation
timings** below the graph to inspect read and SVG times; compact queries also
report checkout, SQL read, decode time and the count of legacy snapshots decoded.
These timings are logged on refresh. Existing rows remain readable without a
bulk migration; new samples carry the compact projection. Compact chart reads do
not certify complete history-window coverage.


### Bounded log-file searches

The **Log File** page treats the filter as a case-sensitive literal (up to
4096 UTF-8 bytes; NUL and line breaks are rejected). It searches each distinct
configured access log once and the selected system log using `ns_fseekchars`.
Selecting a system-log rotation retains the existing corresponding access-log
suffix selection. At most 63 distinct access logs and one system log are selected;
any source-count limit or unreadable file is reported on the page.

Access matches return physical lines. System matches return the enclosing record,
including colon-prefixed continuations and unprefixed stack traces, delimited by
recognized timestamp/thread/severity headers. Multiple hits in one record produce
one result. This replaces the former `fgrep -A100` context expansion.

**Entries per result**, beside the filter and log selector, accepts **1–1000**
(default **200**). Pressing Enter or clicking **Search** starts a fresh search
with those settings; **Show more** preserves the selected size. A submit button
keeps Enter-to-search working when both filter and numeric fields are present.
Each result is additionally limited to **2 MiB of raw log content**, so it may
contain fewer entries than requested. A record
excerpt and backward header recovery are each limited to **128 KiB**. Oversized
records are labelled as excerpts; the reader skips their remaining content to
avoid duplicate results. A missing header within the backward limit produces a
labelled fragment rather than an inferred request association. These limits bound
retained content, not the bytes searched: a rare or absent literal can still
require scanning the whole selected file. HTML escaping and display labels can
make the rendered response larger than the raw-content limit.

When more content remains to search, the result heading shows cumulative entry
ranges, for example **Matching log entries 1–200**, then **201–400**. Ranges count
displayed entries across the selected access and system logs, not a known total.
The continuation hint appears on the same line as **Show more**, and is omitted
when there is no continuation button.

**Show more** resumes after the last returned record using an opaque,
server-side cursor. It retains file identities, original sizes, endpoint
fingerprints and offsets, not log content. Appends do not extend that search;
submit a fresh search to include new records. Replacement, truncation or changed
snapshot endpoints invalidate continuation. This is not a full-file checksum and
does not detect every possible in-place rewrite in the middle of a file.

Cursor metadata is kept in a **1 MiB cache**, with at most **64 KiB per entry**;
individual descriptors are restricted to 60,000 UTF-8 bytes. Cursors expire after
15 minutes and may be evicted earlier or lost at restart. They are bound to the
virtual server, literal filter and selected system log. Compressed rotations are
not decompressed by this page.

Regression checks: `tclsh tests/log-search.test` runs helper/UI fixtures with a
Tcl search substitute; run the same file in NaviServer command mode to exercise
native `ns_fseekchars`, hashing and cursor caching. The other `tests/*.test` files
remain standalone Tcl tests.

### Disk latency summary warnings (Linux)

The utilization summary checks mean read or write completion latency
(queue plus service time) over the selected measurement window. A threshold
crossing immediately colors the disk row and contributes qualified status;
no consecutive-interval requirement applies to the selected window.
These settings are in `ns/module/nsstats`:

| Parameter | Default | Meaning |
| --- | --- | --- |
| `diskLatencyWarningMs` | 20 | Warning threshold in milliseconds (positive integer). |
| `diskLatencyCriticalMs` | 100 | Critical threshold, at least the warning threshold. |
| `diskLatencySamples` | 3 | Consecutive background intervals required for the separate sustained assessment. |

**Sustained disk latency (background samples)** assesses the latest recorded
sampler intervals independently of the display-window size and page refreshes.
It reads a short recent slice of the existing in-memory history and includes the
latest background publication explicitly; it does not query SQLite, scan the
full day, start sampling or maintain a page-observation streak. Opening the page
after several high-latency samples detects a sustained condition immediately.
This assessment shows its own interval bounds and does not alter the selected
window's status. The two assessments can therefore differ when the selected
window is longer or shorter than the latest background intervals.

Tune thresholds for the storage workload. Idle I/O, counter resets and missing
devices break per-device streaks. Gaps, sampler restarts and unready intervals
break continuity; insufficient history, stopped sampling, stale publications or
unavailable disk probes are reported as unavailable/unknown. Warning counts
intervals at either threshold; sustained critical requires every interval to
meet the critical threshold. The reader is bounded to 10,000 records, and enough
continuous retained history must exist for the configured sample count.

Write queue depth alone does not raise an alert. When the selected window has
high write latency, the summary adds queue context if writes are in flight at
both endpoints; this does not establish a continuously nonempty queue. It also
says nothing about read queue occupancy. Unavailable Linux disk counters produce
an informational row without changing the overall status. Other platforms do not
show these diagnostics.


### Storage-stall evidence and low-volume latency

The utilization page distinguishes low-volume latency from high latency under load
and sustained contention evidence. With the defaults, a crossing with fewer than
20 completed operations or less than 1 operation/second is low-volume unless the
interval average device queue is at least 1. It remains an amber warning even if
its mean exceeds the critical latency threshold. Counts and rates accompany every
crossing. `diskLatencyMinOperations` (20) and `diskLatencyMinOpsPerSecond` (1) in
`ns/module/nsstats` control these volume qualifiers. Other critical conditions are
never downgraded. This is a diagnostic classification, not proof of user impact.

The separate background assessment requires queue evidence in every consecutive
high-latency interval before describing sustained contention. Repeated sparse slow
I/O is described separately. Queue depth includes requests in service; it does not
identify a process, distinguish controller from media time, or prove resource
competition. Missing/idle/reset/gapped data breaks continuity. Existing latency
thresholds continue to apply.

The Recent storage stalls panel is collapsed by default and uses the standard
nsstats table layout. Its table reads at most 20 entries from `ns_stats storage
stalls`, without probes or SQL. The core sampler records sparse interval observations
by default at 20 ms; `ns/stats` storageStallThresholdMs, storageStallRetention (1h),
and storageStallMaxRecords (128) bound this independently of the page and SQLite
history. It records completed operation counts/rates, mean latency, device queue,
utilization and endpoint server/pool request queues where available. It retains
low-volume stalls rather than hiding them. No slow-SQL events or statements are
collected; correlate the recorded interval with existing SQL logs separately.
A bounded buffer is not a complete incident log. It survives Tcl reload, not restart.
Deploy both core tcl/ns_stats.tcl and nsstats.tcl; binaries need not be rebuilt.

## Database version display

The process page prefers the `clientversionstring` and `serverversionstring`
fields returned by `ns_db info`. If a driver omits a display string or returns
an empty string, nsstats displays the corresponding raw numeric version.
Version encodings remain the responsibility of each database driver.
