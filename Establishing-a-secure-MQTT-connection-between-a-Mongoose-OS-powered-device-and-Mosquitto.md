1. Generate CA, server and a client certificate using [generate-CA.sh](https://github.com/owntracks/tools/blob/master/TLS/generate-CA.sh)
2. Install [Mosquitto](https://mosquitto.org/download/)
3. Add the following parameters to your mosquitto configuration file:

  `require_certificates true

  cafile <path to your CA certificate>

  certfile <path to your server certificate>

  keyfile <path to the key for your server certificate>

  port 8883`