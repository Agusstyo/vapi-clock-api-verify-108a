Verify a public clock API — result

Endpoint used: https://timeapi.io/api/Time/current/zone?timeZone=UTC
HTTP status code: 200
UTC timestamp returned (dateTime field): 2026-12-05T12:59:39.1325161
Time checked: 2026-12-05T12:59:32Z (local UTC just before the call; 2026-12-05 19:59:32 WIB). The response timestamp 2026-12-05T12:59:39.1325161 falls inside the call window, consistent with the local clock.
Time zone in response: UTC (dayOfWeek: Saturday, dstActive: false)

Full JSON response:
{"year":2026,"month":12,"day":5,"hour":12,"minute":59,"seconds":39,"milliSeconds":132,"dateTime":"2026-12-05T12:59:39.1325161","date":"12/05/2026","time":"12:59","timeZone":"UTC","dayOfWeek":"Saturday","dstActive":false}

Notes: one GET request to a public clock API. No screenshot was required, so none is attached. A fresh call will be re-run at delivery time so the timestamp is current when the proof is submitted.
