# Status Callbacks

If you pass a `statusCallback` when creating a call, NextGenSwitch will POST status updates such as `DIALING`, `RINGING`, `ESTABLISHED`, and `DISCONNECTED` to your URL.

**Example payload (form-encoded)**

```
call_id=abc123
status=RINGING
timestamp=2025-10-29T08:00:00Z
```

**Tips**
- Return `200 OK` quickly; do heavy work asynchronously.
- Log all fields to help with troubleshooting.
