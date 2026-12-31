# Errors

Every failure but a reached cap, an unreachable service (see below)
and a cancelled task (kind `"cancelled"`, see below) is a
`virtualboxws.VirtualboxwsError` (kind `"virtualboxws"`), its message starting with `virtualboxws: `. Its `reason` says which case it
is, so no code needs to read the message:

- an argument the deck refuses before sending anything: an unusable URL,
  plain `http` to another machine without `withPlainHttp`, an empty name, a
  control character, a number out of range;
- the service sends no complete reply (`reason` `"unreachable"`), answers past the
  deadline (`"timeout"`), an HTTP
  error (`"http"`, with `status`) or something it should not (`"reply"`): not
  SOAP, or a memory size, processor or snapshot count that is not a number;
- `logon` is refused, or VirtualBox is older than 7;
- VirtualBox refuses a call, or a long operation fails or passes its
  deadline (it is then cancelled). The message carries VirtualBox's text and
  its result code: `virtualboxws: findMachine web: Could not find a
  registered machine named 'web' (VBOX_E_OBJECT_NOT_FOUND)`.
  `reason` is `"fault"` for a refused call and `"operation"` for a failed
  long operation (`"timeout"` past its deadline, or when `waitForIp` finds no
  address in time), `code` holds the code
  (`virtualboxws.errorCode(e)` returns it too); `INVALID_OBJECT` means the
  service no longer knows the session (it ended an idle one).

A reached cap is one exception: an `Error` of kind `"limit"`, the kind every
library uses for it, with the same `virtualboxws: ` message. The caps are
`maxBytes`, the nesting and node caps of `xml.decode` (whatever the HTTP
status), and for `snapshots` the machine's own snapshot count: a tree that
holds more ends there (a snapshot taken during the call can do that; call
again). A service that cannot be reached at all (connection refused or
reset, DNS, TLS, a close before any answer) is the other: the `http`
module's `net.NetError` (kind `"net"`), passed on with its fields; `reason`
says which, and `sent` false means the service never got the request.

A cancelled task throws kind `"cancelled"` at once. A long operation it
waited for is cancelled, the machine unlocked and the references released by
requests that go out in the background; a `defer logoff($s)` ends the web
session the same way.

```jennifer
use io;

try {
    virtualboxws.start($s, "web");
} catch (e) {
    if ($e.kind == "virtualboxws" and $e.code == "VBOX_E_INVALID_OBJECT_STATE") {
        io.printf("web is already running\n");
    } else {
        io.printf("%s\n", $e.message);
    }
}
```
