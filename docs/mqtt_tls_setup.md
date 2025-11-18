# Connecting Malla to `mqtt.meshtastic.kz`

This guide captures the exact values you shared for the Kazakhstan Meshtastic broker and shows how to wire the capture + web stack to it with TLS enabled end to end.

## 1. Broker & TLS requirements

- Hostname: `mqtt.meshtastic.kz` (public IP `77.246.247.216`).
- Port: `8883` (TLS only). Plain MQTT is disabled for external clients.
- Certificate: Let's Encrypt (publicly trusted). Keep verification **enabled**; only override the CA path if your distro stores certs outside of `/etc/ssl/certs`.
- Client certificates: not required (username/password only).
- Optional CA override: `MALLA_MQTT_TLS_CA_PATH=/etc/ssl/certs` if you want to be explicit.
- Leave `MALLA_MQTT_TLS_INSECURE_SKIP_VERIFY=false` unless you are debugging a staging broker with self-signed certs.

## 2. Credentials & ACLs

- Read-only account for the map/UI: `mqtt_username=map`.
- Password: use the value you manage in `mosquitto_passwd` (rotate as needed). Do **not** commit it to git; store it in `.env`, systemd unit, or secrets manager.
- ACL grants that account read access to `msh/EU_433/Kazakhstan/#` only.
- Nodes publish with the separate `gateway` user; nothing in Malla needs to publish.

## 3. Topic layout

Meshtastic JSON map reports live under:

```
msh/{region}/{country}/{network_id}/json/{stream}/{node_id}
```

For the Kazakhstan deployment:

- `region = EU_433`
- `country = Kazakhstan`
- `network_id = 2`
- `stream = LongFast` (plus other JSON streams you may add later)

To capture **all** JSON payloads for network `2`, configure:

- `mqtt_topic_prefix = "msh/EU_433/Kazakhstan"`
- `mqtt_topic_suffix = "/2/json/#"`

The capture worker internally concatenates them into `msh/EU_433/Kazakhstan/2/json/#`.

## 4. Example `config.yaml`

```yaml
mqtt_broker_address: "mqtt.meshtastic.kz"
mqtt_port: 8883
mqtt_username: "map"
mqtt_password: "<map password>"
mqtt_topic_prefix: "msh/EU_433/Kazakhstan"
mqtt_topic_suffix: "/2/json/#"
mqtt_tls_enabled: true
mqtt_tls_ca_path: "/etc/ssl/certs"
mqtt_client_id: "malla-map"
```

## 5. Example `.env` / environment variables

```dotenv
MALLA_MQTT_BROKER_ADDRESS=mqtt.meshtastic.kz
MALLA_MQTT_PORT=8883
MALLA_MQTT_USERNAME=map
MALLA_MQTT_PASSWORD="<map password>"
MALLA_MQTT_TOPIC_PREFIX=msh/EU_433/Kazakhstan
MALLA_MQTT_TOPIC_SUFFIX=/2/json/#
MALLA_MQTT_TLS_ENABLED=true
MALLA_MQTT_TLS_CA_PATH=/etc/ssl/certs
MALLA_MQTT_CLIENT_ID=malla-map
```

Set these variables for both `malla-capture` and `malla-web` so they read the same SQLite database and broker settings.

## 6. Smoke-test with `mosquitto_sub`

Use the broker's own tooling to confirm the credentials still work before starting Malla:

```bash
mosquitto_sub -h mqtt.meshtastic.kz -p 8883 --capath /etc/ssl/certs \
  -u map -P '<map password>' \
  -t 'msh/EU_433/Kazakhstan/2/json/#' -v
```

Seeing JSON payloads here means the TLS chain, ACLs, and topic filters are correct.

## 7. Run the stack

```bash
uv run malla-capture   # captures JSON map reports into SQLite
uv run malla-web       # serves the dashboard using the same DB
```

Or bring up the Docker compose stack after copying these values into `.env`.
