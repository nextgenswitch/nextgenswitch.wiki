# Modify a Live Call

Use the **Modify Call** endpoint to change call flow mid-call by sending new XML in `responseXml`.

**Endpoint**
```
PUT https://YOUR_NGS_BASE_URL/api/v1/call/{call_id}
```

**Example: pause, speak, then dial an internal extension**
```bash
curl -X PUT   -H "X-Authorization: YOUR_AUTH_ID"   -H "X-Authorization-Secre: YOUR_AUTH_SECRET"   --data-urlencode 'responseXml=<Response><Pause length="2"/><Say>We will connect you now</Say><Dial>1000</Dial></Response>'   https://YOUR_NGS_BASE_URL/api/v1/call/REPLACE_WITH_CALL_ID
```
