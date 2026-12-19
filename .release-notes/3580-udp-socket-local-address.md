Fix UDPSocket.local_address() returning loopback instead of bound address.

Previously, `UDPSocket.local_address()` (and `ConnectedUDPSocket.local_address()`)
would incorrectly return `127.0.0.1` (loopback) when the socket was bound to
`0.0.0.0` (INADDR_ANY). This was caused by `pony_os_sockname()` and
`pony_os_peername()` in the runtime applying a "map any to loopback"
transformation that was intended for connect/listen operations, not for
reporting the actual bound address.

The fix removes this transformation from `pony_os_sockname()` and
`pony_os_peername()` so that `local_address()` now correctly returns the
address the socket was actually bound to.

Fixes #3580.
