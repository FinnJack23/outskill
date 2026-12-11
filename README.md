# outskill

Claude Managed Agents definitions, kept as files and synced with the `ant` CLI (`ant apply`).

| Agent | What it does | Environment |
|---|---|---|
| `agents/video-explainer-maker/` | Turns a topic into a 30 to 60 second captioned video with code-generated music. Builds scenes one at a time (dynamic workflows off, to keep cost down). | `offline-sandbox`: no network, no package installs |
| `agents/structured-extractor/` | Parses unstructured text into JSON that matches a schema you give it. Web tools off. | Reuses `offline-sandbox` |
| `agents/deep-researcher/` | Multi-step web research with cited sources and a confidence-and-gaps section. | `web-research`: unrestricted networking |

All three run on `claude-opus-5-5` at `low` effort, with tools under the `auto` permission policy (the server judges each tool call; it runs, is denied, or waits for you). Managed Agents is in beta, and sessions bill session runtime on top of tokens.

## Run it locally

### 1. Install the CLI and sign in

```sh
# macOS
brew install anthropics/tap/ant
# Linux / WSL: download a release from https://github.com/anthropics/anthropic-cli/releases
#   (or, with Go 1.25+: go install github.com/anthropics/anthropic-cli/v2/cmd/ant@latest)

ant auth login     # opens a browser; signs in to your Claude Console account (not claude.ai)
ant auth status    # read the Credentials block: the profile should be the (active) row
```

`ant auth login` stores a profile under `~/.config/anthropic/`, so there's no API key to create or paste. If you'd rather use a key, `export ANTHROPIC_API_KEY=...` instead.

- An exported `ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN` (even an empty one) outranks the login profile. If `ant auth status` shows one of those winning, `unset` it.
- The login is tied to one organization and workspace. Agents only show up in that workspace.
- If you use Claude Code and it warns that its own `/login` is expiring or has ended, run `/login` in Claude Code first. Otherwise Claude Code can switch to this Console sign-in, which bills that conversation to the Console organization.

### 2. Apply the agents and environments

Run from the repository root. Check the plan first, then apply by naming the files:

```sh
FILES="agents/video-explainer-maker/environment.yaml agents/video-explainer-maker/agent.md \
  agents/structured-extractor/agent.md \
  agents/deep-researcher/environment.yaml agents/deep-researcher/agent.md"

ant apply --dry-run agents      # walk check: should list exactly the 5 files above, nothing else
ant apply --dry-run -v $FILES   # full plan; check the organization and workspace in the header
ant apply $FILES                # answer y to create them
```

The first apply writes `claude-lock.json` with the IDs of everything it created. **Commit it**, so the next `ant apply` updates these agents instead of creating new ones. To change an agent later, edit its file and run `ant apply` again (each change is a new agent version).

### 3. Start a test session

The environment is picked per session, so the extractor runs in the video maker's offline sandbox:

```sh
lock() { jq -r --arg k "./$1" '.resources[$k].id' claude-lock.json; }

OFFLINE_ENV=$(lock agents/video-explainer-maker/environment.yaml)
WEB_ENV=$(lock agents/deep-researcher/environment.yaml)

# Deep researcher: a question plus an outcome rubric that a grader scores the report against
SID=$(ant beta:sessions create --agent "$(lock agents/deep-researcher/agent.md)" \
  --environment-id "$WEB_ENV" --async-tools '{type: enabled}' --transform id -r)
ant beta:sessions:events send --session-id "$SID" < agents/deep-researcher/kickoff.yaml
ant beta:sessions connect "$SID"    # watch it work

# Video explainer maker: output lands in /mnt/session/outputs (explainer.mp4, preview gif, stills)
SID=$(ant beta:sessions create --agent "$(lock agents/video-explainer-maker/agent.md)" \
  --environment-id "$OFFLINE_ENV" --async-tools '{type: enabled}' --transform id -r)
ant beta:sessions:events send --session-id "$SID" < agents/video-explainer-maker/kickoff.yaml
ant beta:sessions connect "$SID"

# Structured extractor: send your text and target JSON schema as a message
SID=$(ant beta:sessions create --agent "$(lock agents/structured-extractor/agent.md)" \
  --environment-id "$OFFLINE_ENV" --async-tools '{type: enabled}' --transform id -r)
ant beta:sessions connect "$SID"
```

`--async-tools '{type: enabled}'` lets the agent keep working while its tool calls run. It can add cost; leave the flag out (or pass `'{type: disabled}'`) to turn it off. Sessions keep their history until you delete them.

The `kickoff.yaml` files are not `ant apply` resources: they have no top-level `type:`, so a walk skips them. Edit the message text to test something else.
