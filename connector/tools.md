# Tools and permissions

The Connector discovers tools from the live MCP server. This guide groups the
public tool names by task; it is not an executable schema or a promise that every
device enables every tool. Start with `list_devices` without arguments. Answer
presence questions from the list. Before operating on a device, select a unique
online target and use its ID with `device_info` to verify permissions, roots and
limits. Never treat the directory as an authorization check. Stop on denial.

Each row below groups several MCP tools; the Connector itself is the single MCP
service. Every advertised tool has its own title, description, input schema,
and permission hints. Check `readOnlyHint` separately from `destructiveHint`:
creating a directory and reserving a receipt are not read-only even though
neither is marked destructive. Listing local tools can launch a service.
Hints never replace account authorization, host approval or device permissions.

| Task | Tools | Behavior and limits |
| --- | --- | --- |
| Discover devices | `list_devices`, `device_info` | The list gives identity, role, status and available OS/version. Only the selected device's details give permissions, roots and limits. |
| Browse files | `list_directory`, `file_info`, `read_file`, `read_file_chunk`, `read_multiple_files` | Named roots and relative paths; bounded reads and pagination |
| Search files | `search_files`, `start_search`, `get_search_results`, `list_searches`, `stop_search` | Literal search or managed asynchronous search; preserve task IDs and offsets |
| Change files | `write_file`, `edit_file`, `make_directory`, `move_file` | Write permission, create-only checks, current whole-file hashes for edits, destination checks for moves |
| Use local MCP services | `list_mcp_servers`, `list_mcp_tools`, `call_mcp_tool` | Owner only. The Agent lists configured services and allowed tools. Check the schema and obtain authorization before calling a tool. |
| Run processes | `start_process`, `read_process`, `list_processes`, `write_process_stdin`, `terminate_process` | Shell permission; explicit job IDs; verify output and terminal status |
| Inspect browser state (off by default) | `browser_read`, `browser_see`, `browser_files` | Sessions, tabs, page text, diagnostics, screenshots, downloads and upload approvals |
| Operate a browser (off by default) | `browser_do` | Run ordered steps to open a page, interact, hand control to a person, or close the session |
| Recover an operation | `prepare_operation`, `get_operation_status`, `list_operations`, `get_call_status`, `list_calls` | Keep the returned ID for supported changes. Reserve one in advance when needed. |
| Check account allowance | `get_billing_status` | Read entitlement and quota information; no checkout or payment operation |

## Availability and sharing

Check `complete` and `unavailable_cells` before interpreting a missing device.
`connection_status: "unknown"` means the current state is unconfirmed. Older
servers may provide only `online`. On an online device, `agent_version` is the
reported release and `online_update_status` describes console support only.
A shared `readonly` member can read and search. An `operator` may also write
and run commands within Agent policy. Members manage only their own jobs
under the current grant.

## File and process boundaries

File paths are relative to the named roots returned by the device. A bounded
preview or chunk hash is not a whole-file hash. Creating a new file with
`write_file` uses an empty `expected_sha256` to require that the path does not
exist; replacing or editing an existing file requires its current whole-file
hash. Read back the result before reporting success.

Commands run with the Agent's operating-system account permissions. The selected
working directory and file roots do not confine shell commands. A denied file
operation must not be bypassed through a command. Track the `job_id` returned by
`start_process`; a job ID alone is not evidence of completion. If it already
exited with a known exit code, no pending cleanup and complete output (from zero,
under 32768 characters, no loss or truncation), do not read it again. Otherwise
use `read_process` with `next_offset` for progress or more output. The file tool
set does not include a general delete-file tool.

## Browser boundaries

Browser access is off by default for each device. Only the owner with active Pro can use it. One-time and auto-renewing Pro purchases both qualify. Credits alone do not. Shared members cannot use the device browser.

Open [Devices](https://rdh.easelian.com/devices), select your device and turn on **Allow remote browser access on this device** under **Device overview**. The Agent must support the browser and allow it locally. Refresh the tool list or reconnect after a change.

An `open` step in `browser_do` uses a temporary profile by default. On supported
Linux x86_64 builds with local permission, `profile` can retain login state.
List saved profiles with `browser_read` and `what: "profiles"`. Use
`delete_profile` only with explicit authorization for the unused profile.
A fresh `browser_see` screenshot permits one coordinate action on a canvas
or closed component while the view stays unchanged. Name controls by their label and read the page when you need more
context. Screenshots can include sensitive page data. For login or another
human-only step, pause with `browser_do` and give the user the authenticated RDH
link returned by the tool. Wait for handback before resuming.

Use the authenticated `files_url` returned by `browser_files` for downloads and
upload approvals. An upload step needs the user's one-use grant for that site.
Selecting a file can disclose it to the site. The user can delete or cancel
downloads on the files page.

## Uncertain results

Call supported tools directly and save the returned operation ID. Reserve an ID
first if you need it even when the initial response is lost. Without an ID, check
`list_operations` and verify the resulting state before taking further action. Receipts contain status and limited summaries, not a full
copy of every output. An `unknown` result must remain unknown until independent
inspection establishes the outcome. Never blindly replay a command, page
submission, or one-use upload grant.
