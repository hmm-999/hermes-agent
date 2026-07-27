# AI-found changes: needs human review

**Provenance:** These changes were found and written by an AI assistant (Claude
Code) operating a single production deployment of hermes-agent: WSL2 (Debian)
on Windows, Google Chat as the primary platform, repo checked out at
`~/.hermes/hermes-agent` (i.e. *inside* `HERMES_HOME`). They fix real problems
observed on that one setup. None of this has been reviewed by a human or
tested on any other environment. Treat every claim below as "reproduced on one
machine," not "correct in general."

## Change 1: Google Chat per-user OAuth token routing (adapter + tests)

Google Chat events sometimes omit `sender.email`. Upstream keys per-user OAuth
file tokens on the email at `/setup-files` time (`user_id_alt`) but on a
different identity at file-delivery time, so when the email is missing the two
sides disagree and attachments can go out under the wrong or no user token.
The patch keys both sides on the same canonical identity: email when present,
otherwise the stable `users/<id>` resource name. Two tests pin the behavior.

**Review wanted on:** whether `user_id` is guaranteed to carry the canonical
identity on every event shape (DM, space, app command), and whether existing
token files keyed by the old scheme need a migration path.

## Change 2: `latency="high"` on the voice-mode input stream

WSL-only cold-start fix. The default small PortAudio buffer requires the
callback thread to start faster than WSL's ALSA-to-PulseAudio handshake
reliably allows, failing with `paTimedOut (-9987)` on first open. Bigger
buffers give it slack.

**Review wanted on:** whether this should be conditional (WSL detection or
config knob) instead of unconditional; added input latency may matter for
real-time voice on native Linux/macOS.

## Verification status

`tests/gateway/test_google_chat.py`: 162/162 pass with these changes, **when
run from a working directory outside the deployment tree**. Two pre-existing
upstream test-isolation quirks were observed while verifying (neither is
caused by these changes, both reproduce on pristine `main`):

1. `load_gateway_config()` picks up a production `.env` found by walking up
   from the current working directory. With the repo nested inside
   `HERMES_HOME`, `TestEnvConfigLoading::test_missing_subscription_does_not_enable`
   fails when pytest runs from inside the repo, and passes from any neutral
   cwd. The test does `monkeypatch.delenv(...)`, but config loading re-reads
   the `.env` from disk afterward.
2. `TestAuthorizationEmailMatch` allowlist tests depend on the plugin
   platform registry being populated by adapter fixtures from *earlier* tests
   in the file. They fail when the class is run in isolation (or under a
   clean `HERMES_HOME`) because `platform_registry.get("google_chat")`
   returns `None` and the allowlist env var is never consulted.

Both quirks may be worth upstream issues on their own; they are documented
here rather than fixed.
