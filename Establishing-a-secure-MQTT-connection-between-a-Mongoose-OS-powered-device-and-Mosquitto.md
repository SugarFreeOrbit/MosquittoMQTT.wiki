1. Generate CA, server and a client certificate using [generate-CA.sh](https://github.com/owntracks/tools/blob/master/TLS/generate-CA.sh)
2. Install [Mosquitto](https://mosquitto.org/download/)
3. Add the following parameters to your mosquitto configuration file: 

```bash
require_certificates true
cafile PATH_TO_YOUR_CAFILE
```