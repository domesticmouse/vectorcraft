# apps/vectorcraft/src/linux_screen_color

## Overview
The `apps/vectorcraft/src/linux_screen_color` directory provides the Linux XDG Desktop Portal integration for sampling a screen color via `org.freedesktop.portal.Screenshot.PickColor`. It encapsulates connecting to D-Bus with an explicit method-call timeout, invoking the asynchronous request-response portal protocol over a blocking `zbus` connection, and translating D-Bus or response-payload errors into structured user-facing and loggable failure states.

Its sole module, `portal.rs`, isolates `zbus` and `zvariant` details behind `pub(super)` helpers (`connect`, `pick`, and `Failure`). It pairs with `crate::portal_request` to allocate a `handle_token` and listen for the portal's `Response` signal before issuing the D-Bus call, returning either an unclamped `[f32; 3]` sRGB sample, `None` on user cancellation, or a categorized `Failure`.

## Interface
- [portal.rs:Failure] pub(super) enum Failure with variants Unavailable(String), NoAnswer(String), and Failed(String) representing screen color sampling failure categories.
- [portal.rs:Failure::message] pub(super) fn message(&self) -> &'static str returning an English status-bar message for each Failure variant.
- [portal.rs:Failure::detail] pub(super) fn detail(&self) -> &str returning the underlying error detail string for logging.
- [portal.rs:connect] pub(super) fn connect(builder: zbus::Result<zbus::blocking::connection::Builder<'_>>) -> Result<Connection, Failure> building a blocking zbus Connection with CALL_TIMEOUT applied.
- [portal.rs:pick] pub(super) fn pick(conn: &Connection, parent: &str) -> Result<Option<[f32; 3]>, Failure> invoking org.freedesktop.portal.Screenshot.PickColor and returning Ok(Some([r, g, b])) as f32 components or Ok(None) if canceled.

## Invariants
- [portal.rs:CALL_TIMEOUT] Method calls on the zbus Connection returned by [portal.rs:connect] use a 25-second method_timeout, whereas waiting on the Response signal in [portal.rs:pick] has no timeout bound and terminates when the portal answers or leaves the bus.
- [portal.rs:pick] Subscribes to portal replies via crate::portal_request::Responses::new(conn) before calling PickColor so responses emitted before the method call returns are captured.
- [portal.rs:call_failure] Maps D-Bus MethodError names in [portal.rs:UNAVAILABLE] (ServiceUnknown, NameHasNoOwner, UnknownMethod, UnknownInterface, UnknownObject) to Failure::Unavailable, TimedOut InputOutput errors to Failure::NoAnswer, and other zbus errors to Failure::Failed.
- [portal.rs:answer] Enforces non-panicking Result handling for portal responses: response code 1 yields Ok(None), codes other than 0 or 1 yield Err(Failure::Failed), and code 0 requires a "color" Value::Structure containing exactly three Value::F64 fields (matched field-by-field to avoid zvariant tuple-conversion panics) cast to [f32; 3] without clamping.

## Side Effects
- [portal.rs:connect] Establishes a blocking D-Bus connection via zbus::blocking::connection::Builder::build.
- [portal.rs:pick] Performs D-Bus IPC by registering a response listener on conn, generating a handle token via crate::portal_request::token, calling org.freedesktop.portal.Screenshot.PickColor on org.freedesktop.portal.Desktop (/org/freedesktop/portal/desktop), and blocking in replies.wait(&call) for the user/portal response.

## Verification
- Run: `cargo test -p vectorcraft`
