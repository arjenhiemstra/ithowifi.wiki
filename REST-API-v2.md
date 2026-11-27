# REST API v2

From firmware 3.0 the add-on has a REST API at `http://[hostname or IP]/api/v2/` with proper HTTP methods and JSON request and response bodies.

* **Interactive explorer:** open the API page in the web interface of the add-on and click "Interactive API Explorer (Swagger UI)". It lists every endpoint with its parameters and lets you try them on your own add-on.
* **OpenAPI specification:** `http://[hostname or IP]/api/openapi.json`, served by the add-on itself, so it always matches the installed firmware.

Examples:
```
GET  /api/v2/speed                      current fan speed
POST /api/v2/command   {"command":"low"}
POST /api/v2/command   {"speed":150,"timer":15}
GET  /api/v2/remotes                    remotes with their capabilities
POST /api/v2/rfremote/setpoint          setpoint of an Itho Spider thermostat
POST /api/v2/rfco2     {"co2":800,"index":2}
```

Authentication follows the "API authentication" setting in System settings. The classic `api.html` interface keeps working, see [Web API](https://github.com/arjenhiemstra/ithowifi/wiki/Web-API).
