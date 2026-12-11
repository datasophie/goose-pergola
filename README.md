# Deploy goose on Pergola

[Pergola](https://docs.pergola.cloud/docs/overview) is a deployment and runtime platform for web and server applications, a high-availability cluster with auto-scaling, failover handling, fully managed TLS certificates and much more.

[goose](https://github.com/aaif-goose/goose) is an open-source AI agent. It installs packages, runs commands, edits files and tests code with the LLM provider of your choice. You use it from goose Desktop or from the `goose` CLI.

This template runs `goose serve`, the goose server, on Pergola. goose Desktop connects to it as an external backend. The agent then works on Pergola, and your scheduled recipes run while your laptop is closed. goose has no browser UI, so you need goose Desktop or the `goose` CLI to use it.

You can deploy your personal isolated goose instance on Pergola in a matter of minutes, just follow the steps below.

---
## Deployment Steps

If you do not have a Pergola account yet, signup here: https://console.pergola.cloud

You can use the [CLI](https://get.pergo.la/cli) as described below, or follow the same steps in the [web UI](https://console.pergola.cloud).

### 1. Create your Project

```sh
# Generate a unique project ID
PROJECT_ID="my-goose-$(openssl rand -hex 2)"

pergola create project $PROJECT_ID \
  --git-url https://github.com/datasophie/goose-pergola.git \
  --display-name "My goose"
```

---
### 2. Push Build
Push the build, it will run in the background:
```sh
pergola push build -p $PROJECT_ID
```
This may take a few minutes, but you can proceed with the next steps.

---
### 3. Create a Stage
This will be your personal goose environment:
```sh
pergola create stage dev -p $PROJECT_ID --type dev
```
You can create as many Stages as you wish. Each Stage is a separate goose server with its own home directory.

---
### 4. Set environment variable `GOOSE_SERVER__SECRET_KEY`
This secret key protects the goose server, which is reachable via a public URL. goose Desktop sends it with every connection.
Generate a random secret and bind it to your Stage:
```sh
# Generate a random secret key
GOOSE_SERVER__SECRET_KEY=$(openssl rand -hex 32)

# Bind the secret key to the stage
pergola add config-data default -p $PROJECT_ID -s dev \
  --env GOOSE_SERVER__SECRET_KEY=$GOOSE_SERVER__SECRET_KEY

# Show the secret key
echo "your GOOSE_SERVER__SECRET_KEY: $GOOSE_SERVER__SECRET_KEY"
# or retrieve it anytime from Pergola
pergola list config-data -p $PROJECT_ID -s dev default --with-values
```

---
### 5. Push Release once Build is ready
```sh
# Check if your build is ready
pergola list builds -p $PROJECT_ID

# Once ready, push a new release with the latest build and your configuration
pergola push release -p $PROJECT_ID -s dev -b main_b1 -c default

# Get URL of the just deployed goose server
pergola list components -p $PROJECT_ID -s dev
```

👍 The part on Pergola is done. Now you can connect goose Desktop.

---
### 6. Connect goose Desktop
Install [goose Desktop](https://goose-docs.ai/docs/getting-started/installation). Open **Settings**, then **Agent**, then **External Backend (ACP)**, switch on **Use external backend** and fill in:

| Setting | Value |
|---|---|
| **Backend Base URL** | `https://<your_goose_url>`, the URL Pergola has provided above |
| **Remote Working Directory** | `/home/goose`. goose runs its tools in this directory on the Stage. If you leave it empty, goose Desktop sends the path of your local directory instead |
| **Secret Key** | Your `GOOSE_SERVER__SECRET_KEY` |
| **Certificate Fingerprint** | Leave it empty. Pergola renews the TLS certificate of your URL, and a pinned fingerprint stops matching after a renewal |

The settings apply to new chat windows. Open a new window, then choose your provider and model and enter your provider API key. goose saves them on the Stage.

🚀 **That's it! Your goose is live at the URL Pergola has provided above.**

---
## Operate

You can launch the goose CLI via:
```sh
pergola exec goose -p $PROJECT_ID -s dev -- goose session
```

or `bash` into your environment then run the commands you need:
```sh
pergola exec goose -p $PROJECT_ID -s dev -- bash
```

The CLI uses the same provider settings and sessions as goose Desktop. You can also set up your provider with `goose configure` here, instead of goose Desktop.
Create scheduled recipes in goose Desktop, not with `goose schedule add` here. The goose server reads its schedules only at start, so it does not run a schedule the CLI adds, and it overwrites that schedule when it saves its own.
See [goose documentation](https://goose-docs.ai/docs/guides/goose-cli-commands) for further CLI options and details.

goose writes its logs to files in `/home/goose/.local/state/goose/logs`, not to the Stage logs. Every `goose` command you run creates its own log file there. Follow the log of the goose server with:
```sh
pergola exec goose -p $PROJECT_ID -s dev -- \
  sh -c 'tail -f "$(ls -t $(grep -l "Starting ACP server" /home/goose/.local/state/goose/logs/cli/*/*.log) | head -1)"'
```

**Any command you run is executed seamlessly *inside* the Stage, not on your local machine.**

---

### More instances

Every Stage is one goose server with its own provider settings, sessions, schedules and home directory. Use one Stage per purpose. For example, keep `dev` for your daily work and add a `reports` Stage that only runs scheduled recipes, with its own provider account:
```sh
pergola create stage reports -p $PROJECT_ID --type dev

REPORTS_SECRET_KEY=$(openssl rand -hex 32)
pergola add config-data default -p $PROJECT_ID -s reports \
  --env GOOSE_SERVER__SECRET_KEY=$REPORTS_SECRET_KEY

pergola push release -p $PROJECT_ID -s reports -b main_b1 -c default
pergola list components -p $PROJECT_ID -s reports
```

goose Desktop connects to one external backend at a time. To switch, change **Backend Base URL** and **Secret Key** in its settings and open a new window. The `goose` CLI reaches every Stage directly with `pergola exec ... -s <stage>`.

---

### Configuration options

The [pergola.yaml](pergola.yaml) maps one persistent storage, so a restart does not delete your data:

| Path | Content |
|---|---|
| `/home/goose` | Configuration and provider API keys in `.config/goose`, sessions and schedules in `.local/share/goose`, logs in `.local/state/goose`, and every file the agent creates in its working directory |

You can manage the following configuration data on Pergola:

| Key | Description | Default |
|---|---|---|
| `GOOSE_SERVER__SECRET_KEY` | Secret key that goose Desktop sends to the goose server | *(none)* must be set before first Release |

Re-release (with same Build) after changing any of the configuration data keys above. See [Pergola Stage Configuration](https://docs.pergola.cloud/docs/reference/configurations) for further details. After a change, enter the new key in goose Desktop as well.

Run a single instance per Stage, because goose keeps sessions in a SQLite database and schedules in a file on the persistent storage.

Anyone with your secret key has full access to the agent, its shell and all files on the Stage. The container has no system keyring, so the [pergola.yaml](pergola.yaml) sets `GOOSE_DISABLE_KEYRING`. goose then stores your provider API keys unencrypted in `/home/goose/.config/goose/secrets.yaml`.

---
### Runtime dependencies

The agent runs its commands inside this container as the unprivileged user `goose`. The image comes with git and curl. The container filesystem is ephemeral - every restart wipes manual installs or changes outside `/home/goose`. For persistent dependencies or further customisations, fork this repository, add a Dockerfile based on the goose image and point your [Pergola Project](https://docs.pergola.cloud/docs/reference/projects) to your new repository. To upgrade goose, change the pinned image tag in the [pergola.yaml](pergola.yaml) of your fork.

## Contributing

Pull requests are always welcome! Thank you.
