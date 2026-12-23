# General checks

The checks that apply on every platform. Run them with the procedure in [`SKILL.md`](../SKILL.md). Platform files use the same section names. The Chat sections (Fetching channels, Search, Unread counts, and the Chat bullets elsewhere) apply only when the app uses Stream Chat next to its video; otherwise mark the section N/A in one line.

## Initialization

- The client is built once per process, at app start. Building it lazily when chat opens delays push registration; building it twice drops state, and anything that cached the old instance keeps using it.
- The API secret is nowhere in the app, its build config, or source control. Anyone holding it can act as any user.
- No tokens bundled in the app, development or signed: anyone unpacking it can act as those users. Tokens expire and come from a token provider backed by the app's server. A constant or config file meant for pasted tokens counts as bundled, even while it holds placeholders.
- The provider can't hang or crash on network errors. The SDKs retry it.
- Every login type the app offers (account, guest, anonymous, SSO) builds every client its screens use. A screen that reaches a client that was never built crashes.

Docs: `tokens-and-authentication.md` in the `chat/<platform>` docs, and the SDK's go-live checklist (its path is in the platform file).

## Typical session

- The user connects once per session, from the app's session or login code, not from a chat screen. One connection per user, guarded against races and repeated calls on resume.
- A failed connect (invalid or revoked token) is handled: the user is sent back to login and stored credentials are cleared, not left on an empty screen.
- The app doesn't manage the socket by hand on background and foreground. The SDKs already do, and a manual disconnect usually stops reconnection.
- The session trace from step 2 makes no call the SDK already makes, and the code re-fetches nothing on every screen visit.

## Disconnecting

- Logout disconnects the user and removes the push device. Otherwise the previous user's notifications keep reaching the device after logout (and after the next login, if the app allows multi-user devices), and their offline data stays on it: a privacy finding, Fix now.
- The app waits for the disconnect before clearing its session or showing login, so a quick re-login doesn't race it. A worth-doing finding when the device is still removed.
- App-wide services (location, sync, calls) can start again after a logout and login in the same process.

## Fetching channels

- Every channel list filters on membership plus type, and sorts on `last_message_at` or `last_updated`. Type alone is slow and pages unstably. Sorting on anything else, `pinned_at` included, isn't indexed.
- No custom fields, `member_count`, or `frozen` in filters; no `$or` combined with `$and`; no `$ne`, `$nin`, or `$autocomplete` on hot lists. `api-budget.md` lists what's cheap and what's expensive.
- A predefined filter is reviewed like an inline one: its definition is in the dashboard. Unless the user saved it to a file, it's unverified.
- Channels are created when the user commits (first message, confirm), not on every selection change in a picker. Throwaway channels pile up in members' lists and force extra filter clauses to hide them. Source: the app code.
- `limit` stays within the documented maximum, and nothing pages past the maximum offset. For older data, add a time filter instead.
- Queries aren't re-issued on navigation, resume, or reconnect. The socket keeps watched channels current.
- Each list filters incoming events to its own filter before adding a channel. Events aren't filtered server-side, so with a default handler channels outside the filter appear, and with several lists they land in the wrong one.

Docs: `api-budget.md`, `query-channels.md` (filter best practices, pagination, performance), and `rate-limits.md` in the `chat/<platform>` docs.

## Fetching calls

- Call lists are scoped to the user (`members`, `created_by_user_id`) and bounded in time (`starts_at`, `ended_at`), not an unfiltered query over the app's calls.
- Sorting uses a field the docs list as sortable, and paging uses `next` / `prev` with a bounded `limit`.
- The list isn't re-queried on every visit, and `watch` is on only where the list shows live state. Source: the app code.

Docs: `guides/querying-calls.md` in the `video/<platform>` docs (filter fields, sort fields, paging).

## Search

- Message search scopes its channel filter to the user's channels, debounces input, and pages with `next`, not offset.
- User search (new-chat and member pickers) debounces input too, and avoids `$ne` and broad `$autocomplete`, which `api-budget.md` lists as expensive.
- No searching by filtering already loaded messages on the client: it misses everything not loaded.

Docs: `search.md` (paging) and `api-budget.md` (operators) in the `chat/<platform>` docs. Debouncing is general practice: cite the code.

## Rendering and customization

What matters is how the app customized, not how much: anything that will break on the next SDK upgrade is a finding.

- Customization goes through the SDK's extension points: theming, component overrides or factories, and the documented customization hooks.
- No SDK source copied into the app. Look for Stream copyright headers, files named like SDK components, or packages mirroring the SDK's; in Stream's own samples every file has the header, so compare contents with the SDK file. Record which extension point was missing under "Ask Stream".
- An override of a composite component falls back to the SDK default for the cases it doesn't handle. Otherwise those messages or rows lose what the default drew.
- Message and channel actions are gated on the channel's own capabilities, not hardcoded roles that drift from dashboard permissions.
- Prebuilt screens get their state from the SDK's own view models or hooks. A custom UI watches the channel or call for updates instead of a one-off fetch plus polling, and releases listeners when the screen goes away. Docs: the platform file names the customization pages.

## Calls

- A call object lives as long as the call screen, not recreated on each render, and the screen leaves the call when it closes. A call that is never left keeps publishing audio and video.
- Join and device errors are handled and shown, not swallowed: a failed join otherwise leaves the user on a blank call screen.
- Camera and microphone permissions are requested before joining, and a denial is handled.
- The UI follows the call's calling state: reconnecting is shown as such, and a temporary disconnect doesn't end the call.
- One call at a time: an accepted incoming call leaves the active one first, or busy users auto-reject.
- Ringing calls list every participant as a member, caller included, and use a new call ID each time: ringing fires once per ID.
- A caller cancelling rejects and then leaves; a callee declining does the same. Reject notifies the others, but only leave cleans up locally.

Docs: the React and React Native "Integration best practices" pages in the `video/<platform>` docs (leaving, errors, permissions, concurrency), and each platform's ringing or incoming-calls pages (members, reject then leave). The once-per-ID rule is in the iOS and Flutter troubleshooting pages and the React and React Native ringing pages; cite one of those on platforms whose docs don't state it.

## Push

Check the chain in order. Every broken link looks the same to the user:

1. Push is enabled in the client config.
2. The device is registered after connect, and re-registered on token rotation.
3. A custom push service forwards Stream payloads to the SDK.
4. The provider name in the app matches the dashboard, for every build variant and every Stream app the build can point at.
5. Push can still be shown when the app was killed and the Stream token has expired.

For ringing calls the chain is the same, plus:

6. The Video client is built at process start from the stored session, so it exists when a ringing push arrives with the app killed.
7. The incoming-call screen can show over the lock screen. On iOS that means a VoIP token and CallKit.

A product with push off entirely, such as Chat used only inside a call screen, is N/A with a scope question, not a FAIL.

Whether a user's device is registered can't be read from the code: list it as unverified, and tell the developer to check that user's device list. No device means the cause is in the app.

## Unread counts

- Badges come from the server's counts over the socket, not summed from loaded channels.
- The app doesn't poll the REST unread endpoint on a timer while connected: the socket already delivers counts. One fetch at app load, or a badge without a connection, is what the endpoint is for.
- A custom message list marks the channel read when the user sees the newest message, not on every incoming message.

Docs: `unread.md` in the `chat/<platform>` docs.

## Scale and release

- High-volume channel types (livestreams) use a livestream channel type, and the app keeps them out of offline storage and caps messages held in memory.
- Large groups or livestreams were load-tested before launch. The go-live checklist points to the load-test tool.
- Release builds don't log at the most verbose level: it costs performance and logs message content. The app's own HTTP logging doesn't log the token endpoint's bodies in release either. No debug-only tooling ships.
- Calls that matter handle failure: connect, send, channel creation, uploads. Ignored errors there hide failed sends and rate limits. Don't list every fire-and-forget call.
- The SDK's own artifacts are on one version, on a current major. Helper libraries can have their own version lines.

Docs: `livestream-best-practices.md` in the `chat/<platform>` docs, and the SDK's go-live checklist. Livestream video, and the rest of livestream chat, are in [`livestream.md`](livestream.md).

## Feeds

Out of scope for this skill. Name the Feeds screens under "not covered" and point to the best-practices pages in the `activity-feeds/<platform>` docs.
