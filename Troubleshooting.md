# Troubleshooting

**401 / 403**  
Check `X-Authorization` / secret headers and permissions. (Docs show `X-Authorization-Secre` as the header name; use what your server expects.)

**400**  
Invalid or missing XML. Start with a minimal `<Response><Say>...</Say></Response>`.

**Rings but never speaks**  
If using `response`, verify the XML URL is publicly reachable and returns valid XML. If using `responseXml`, verify your inline XML has a `<Response>` root.

**No status updates**  
Ensure `statusCallback` is correct and publicly accessible; log incoming POSTs to confirm delivery.
