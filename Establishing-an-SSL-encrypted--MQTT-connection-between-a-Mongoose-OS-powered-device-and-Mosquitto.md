1. Generate CA, server and a client certificate using [generate-CA.sh](https://github.com/owntracks/tools/blob/master/TLS/generate-CA.sh)
2. Install [Mosquitto](https://mosquitto.org/download/)
3. Add the following parameters to your mosquitto configuration file: 

```bash
require_certificates true
cafile PATH_TO_YOUR_CAFILE
certfile PATH_TO_YOUR_SERVER_CERTIFICATE
keyfile PATH_TO_YOUR_CLIENT_CERTIFICATE
port 8883
```
4. Launch Mosquitto with the modified configuration file
5. Upload your CA and client certificate to ESP8266 using the following command `mos put PATH_TO_YOUR_CERTIFICATE`
6. Make the following changes to your Mongoose OS MQTT  configuration:
  ```json
  "mqtt": {
    "enable": true,
    "server": "YOUR_IP:8883",
    "ssl_cert": "YOUR_CLIENT_CERTIFICATE.crt",
    "ssl_key": "YOUR_CLIENT_KEY.key",
    "ssl_ca_cert": "YOUR_CA_CERTIFICATE.crt",  
  ```