# Herringbone Quick Start

Run Herringbone Core locally with Docker Compose and [hbctl](https://github.com/herringbonedev/hbctl). Use Linux, macOS or WSL2 with Bash and Docker Compose v2. Verify that `docker info` and `docker compose version` work before starting.

## 1. Install hbctl

Download the binary for your OS and architecture from [hbctl releases](https://github.com/herringbonedev/hbctl/releases). Check the release notes for compatibility with your Herringbone release. With the downloaded binary named `hbctl`, run the following commands.

```bash
chmod +x hbctl
sudo mv hbctl /usr/local/bin/
hbctl version
```

## 2. Download Herringbone

Extract a compatible [Herringbone release](https://github.com/herringbonedev/Herringbone/releases) and open its directory. From the project root, enter the Compose directory.

```bash
cd docker
ls compose.*.yml
```

If your release already opens in the directory containing the Compose files, stay there. Run the remaining commands from that directory.

## 3. Configure secrets

For a fresh installation, choose a strong MongoDB password and a separate random JWT secret. Keep the passphrase for the encrypted store at `~/.hbctl/secrets.enc`. Skip this step if your installation already has working secrets.

```bash
read -rsp 'MongoDB password: ' mongo_password && echo
hbctl login mongodb --user herringbone --password "$mongo_password" --host mongodb
unset mongo_password

read -rsp 'JWT secret: ' jwt_secret && echo
hbctl login jwtsecret --secret "$jwt_secret"
unset jwt_secret

hbctl login servicekey --generate
```

Use the MongoDB service name from your Compose files. For a custom deployment, see `hbctl login mongodb --help` for port, database, authentication source and replica set options.

## 4. Verify the working directory

```bash
pwd
ls compose.mongo.yml compose.herringbone.auth.yml
```

If the files are missing, check the extracted release and locate its Compose files before continuing.

## 5. Discover units and elements

```bash
hbctl units
hbctl elements
```

A unit groups related services. An element is an individual service such as `parser-extractor`.

## 6. Start the stack

```bash
hbctl start --all
```

Start a receiver separately if you want to ingest UDP logs on port 7004.

```bash
hbctl receiver start --type udp --port 7004
```

For first-time administrator setup, follow the [first user bootstrap guide](https://github.com/herringbonedev/hbctl#first-user-bootstrap).

## 7. Check status

```bash
hbctl status
hbctl status --unit parser
```

Check that the services you started are running. If a service exits or keeps restarting, inspect its logs.

## 8. View logs

```bash
hbctl logs herringbone-auth --tail 200
hbctl logs --unit parser --follow
```

Press Ctrl+C to stop following logs.

## 9. Restart or stop services

Restart a single element with `hbctl restart --element parser-extractor`. To stop application services, run `hbctl stop --all`. Protected infrastructure such as MongoDB may remain running. See [hbctl lifecycle behavior](https://github.com/herringbonedev/hbctl#safer-lifecycle-behavior).

## Troubleshooting

- **Missing MongoDB, JWT or service credentials** — Check the store path and passphrase. Configure any missing credential from step 3.
- **Receiver requires a type** — Specify both protocol and port as shown in step 6.
- **MongoDB runs but services cannot connect** — Check the host stored by `hbctl login mongodb`. Inside a container, `localhost` points to that container. Use the MongoDB Compose service name.
- **No units or elements found** — Run `hbctl` from the directory containing `compose.*.yml`.
