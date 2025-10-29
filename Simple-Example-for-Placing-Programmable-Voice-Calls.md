# Simple Example for Placing Programmable Voice Calls

This quickstart shows how to place an outbound call with **NextGenSwitch Programmable Voice**, play a greeting, and (optionally) receive live status callbacks or modify the call while it’s in progress.

> **What you’ll build**
> 1) A tiny XML “voice response” that plays to the callee  
> 2) A POST request to create the call (cURL + Node.js + PHP + Python)  
> 3) (Optional) A status callback receiver  
> 4) (Optional) A PUT request to modify the live call

---

## Prerequisites

- A running NextGenSwitch instance and API credentials.  
- Your base URL (e.g., `https://cloud.example-ngs.com`) and a reachable `from` and `to`.  
- A web server if you want to **host** XML (you can also send XML **inline**).

**Key concepts & endpoints**

- NextGenSwitch uses **XML response verbs** like `<Say>`, `<Play>`, `<Gather>`, `<Dial>`, `<Record>` plus control verbs such as `<Hangup>`, `<Pause>`, `<Redirect>`, `<Bridge>`, `<Leave>`.
- Create a call with `POST /api/v1/call`. Modify a live call with `PUT /api/v1/call/{call_id}`.

---

## 1) Create a simple Voice XML

You can host the XML at a URL *or* send it inline.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Say>Hello, world! This call is powered by NextGenSwitch.</Say>
</Response>
```

Prefer to generate XML in code? You can use a helper like `VoiceResponse` (example shown in the official docs).

---

## 2) Place an outbound call (Create)

Supply your instructions by **URL** (`response`) or **inline** (`responseXml`). You can also pass an optional `statusCallback` to receive live updates (`DIALING`, `RINGING`, `ESTABLISHED`, `DISCONNECTED`).

> **Auth headers (as shown in the docs):**  
> `X-Authorization: YOUR_AUTH_ID`  
> `X-Authorization-Secre: YOUR_AUTH_SECRET`  
> *(The current docs show `Secre` without the trailing “t”; use whatever your server is configured to expect.)*

### Option A — Hosted XML (`response`)
**cURL**
```bash
curl -X POST   -H "X-Authorization: YOUR_AUTH_ID"   -H "X-Authorization-Secre: YOUR_AUTH_SECRET"   -d "to=1002"   -d "from=1001"   -d "statusCallback=https://example.com/voice/status"   -d "response=https://example.com/voice/hello.xml"   https://YOUR_NGS_BASE_URL/api/v1/call
```

### Option B — Inline XML (`responseXml`)
**cURL**
```bash
curl -X POST   -H "X-Authorization: YOUR_AUTH_ID"   -H "X-Authorization-Secre: YOUR_AUTH_SECRET"   --data-urlencode 'to=1002'   --data-urlencode 'from=1001'   --data-urlencode 'statusCallback=https://example.com/voice/status'   --data-urlencode 'responseXml=<?xml version="1.0" encoding="UTF-8"?><Response><Say>Hello from inline XML</Say></Response>'   https://YOUR_NGS_BASE_URL/api/v1/call
```

**Node.js (fetch)**
```js
import fetch from "node-fetch"; // or Node 18+ global fetch

const base = "https://YOUR_NGS_BASE_URL";
const res = await fetch(`${base}/api/v1/call`, {
  method: "POST",
  headers: {
    "Content-Type": "application/x-www-form-urlencoded",
    "X-Authorization": "YOUR_AUTH_ID",
    "X-Authorization-Secre": "YOUR_AUTH_SECRET"
  },
  body: new URLSearchParams({
    to: "1002",
    from: "1001",
    statusCallback: "https://example.com/voice/status",
    responseXml: `<?xml version="1.0" encoding="UTF-8"?><Response><Say>Hello from Node</Say></Response>`
  })
});

console.log(await res.text());
```

**PHP (Guzzle)**
```php
<?php
require 'vendor/autoload.php';
use GuzzleHttp\Client;

$client = new Client(['base_uri' => 'https://YOUR_NGS_BASE_URL']);
$response = $client->post('/api/v1/call', [
  'headers' => [
    'X-Authorization' => 'YOUR_AUTH_ID',
    'X-Authorization-Secre' => 'YOUR_AUTH_SECRET'
  ],
  'form_params' => [
    'to' => '1002',
    'from' => '1001',
    'statusCallback' => 'https://example.com/voice/status',
    'responseXml' => '<?xml version="1.0" encoding="UTF-8"?><Response><Say>Hello from PHP</Say></Response>'
  ]
]);

echo $response->getBody();
```

**Python (requests)**
```python
import requests

base = "https://YOUR_NGS_BASE_URL"
headers = {
    "X-Authorization": "YOUR_AUTH_ID",
    "X-Authorization-Secre": "YOUR_AUTH_SECRET",
}
data = {
    "to": "1002",
    "from": "1001",
    "statusCallback": "https://example.com/voice/status",
    "responseXml": '<?xml version="1.0" encoding="UTF-8"?><Response><Say>Hello from Python</Say></Response>'
}
r = requests.post(f"{base}/api/v1/call", headers=headers, data=data)
print(r.text)
```

---

## 3) (Optional) Receive live status callbacks

If you provided `statusCallback`, NextGenSwitch will POST call status updates to your URL. Log them to track call progress.

**Node/Express example**
```js
import express from "express";
const app = express();
app.use(express.urlencoded({ extended: false }));

app.post("/voice/status", (req, res) => {
  console.log("NGS status callback:", req.body);
  res.sendStatus(200);
});

app.listen(3000, () => console.log("Status callback listening on 3000"));
```

---

## 4) (Optional) Modify a live call

Send new XML instructions to the **Modify Call** endpoint:

```
PUT https://YOUR_NGS_BASE_URL/api/v1/call/{call_id}
```

**cURL**
```bash
curl -X PUT   -H "X-Authorization: YOUR_AUTH_ID"   -H "X-Authorization-Secre: YOUR_AUTH_SECRET"   --data-urlencode 'responseXml=<Response><Pause length="2"/><Say>Call has been modified</Say><Dial>1000</Dial></Response>'   https://YOUR_NGS_BASE_URL/api/v1/call/REPLACE_WITH_CALL_ID
```

---

## Test checklist

- ✅ XML is well-formed (`<Response> ... </Response>`).  
- ✅ Headers match what your NGS server expects.  
- ✅ If using `response` (hosted XML), the URL is publicly reachable.  
- ✅ If using `statusCallback`, your endpoint accepts **form-encoded POSTs** and returns **200 OK**.
