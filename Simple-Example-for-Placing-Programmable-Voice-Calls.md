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

- NextGenSwitch uses **XML response verbs** like `<Say>`, `<Play>`, `<Gather>`, `<Dial>`, `<Record>` plus control verbs such as `<Hangup>`, `<Pause>`, `<Redirect>`, `<Bridge>`, `<Leave>`. :contentReference[oaicite:1]{index=1}  
- Create a call with `POST /api/v1/call`. Modify a live call with `PUT /api/v1/call/{call_id}`. :contentReference[oaicite:2]{index=2}

---

## 1) Create a simple Voice XML

You can host the XML at a URL *or* send it inline.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Say>Hello, world! This call is powered by NextGenSwitch.</Say>
</Response>


