# Blipr GitHub Action

[![release](https://img.shields.io/github/v/release/applogico/blipr-action)](https://github.com/applogico/blipr-action/releases)
[![CI](https://github.com/applogico/blipr-action/actions/workflows/ci.yml/badge.svg)](https://github.com/applogico/blipr-action/actions/workflows/ci.yml)
[![license: MIT](https://img.shields.io/github/license/applogico/blipr-action)](./LICENSE)

Send a [Blipr](https://apps.apple.com/us/app/blipr-notifications/id6785094245) push notification from your CI — **curl your phone.**

Subscribe to a topic in the Blipr app, then have any workflow publish to it. Priority 5 alerts arrive as Time-Sensitive, so the one that matters breaks through Focus and Do Not Disturb.

It's a composite action: just `curl`, no build step, runs on any GitHub-hosted or self-hosted runner.

## Quick start

```yaml
- uses: applogico/blipr-action@v1
  with:
    topic: my-ci-alerts
    message: Build finished
```

That's the whole thing. `topic` is the only required input.

The topic has to exist first: on blipr.dev you create it by signing in to the Blipr app and subscribing to the name, and publishing to a name that does not exist returns 404. A self-hosted notify server still creates the topic on the first publish.

## Notify on failure

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: make build

      - name: Blip me if the build fails
        if: failure()
        uses: applogico/blipr-action@v1
        with:
          topic: my-ci-alerts
          title: Build failed
          message: "${{ github.workflow }} broke on ${{ github.ref_name }}"
          priority: 5
          tags: rotating_light
```

## Notify on success, with a tap-through link

```yaml
- name: Ship it
  if: success()
  uses: applogico/blipr-action@v1
  with:
    topic: deploys
    title: Deployed 🚀
    message: "${{ github.sha }} is live"
    priority: 4
    tags: white_check_mark
    click: https://status.example.com   # defaults to this workflow run if omitted
```

## Inputs

| Input      | Required | Default            | Description |
|------------|----------|--------------------|-------------|
| `topic`    | **yes**  | —                  | Topic to publish to. Must already exist. A public topic is `A–Z a–z 0–9 - _`, ≤64 chars, and anyone who knows its name can publish, so keep it unguessable. A protected topic is `@handle/topic` and needs a `token`. |
| `token`    | no       | —                  | Token for a protected `@handle/topic`, sent as `Authorization: Bearer`. Pass it from a secret. |
| `message`  | no       | run summary        | Message body. Defaults to `"<workflow> on <repo> (run #<n>)"`. |
| `title`    | no       | —                  | Notification title. |
| `priority` | no       | `default` (3)      | `1`–`5`, or `min`/`low`/`default`/`high`/`max`/`urgent`. 5 is Time-Sensitive. |
| `tags`     | no       | —                  | Comma-separated tags / emoji shortcodes, e.g. `rocket,white_check_mark`. |
| `click`    | no       | this workflow run  | URL to open when the notification is tapped. |
| `icon`     | no       | —                  | URL of an icon image to display. |
| `markdown` | no       | `false`            | Render the body as Markdown. |
| `reply`    | no       | —                  | Ask for a reply: `binary`, `ack`, `choice` or `text`. See below. |
| `options`  | no       | —                  | Comma-separated choices (2–5), required when `reply: choice`. |
| `callback` | no       | —                  | URL POSTed the reply when it lands. |
| `server`   | no       | `https://blipr.dev`| Base URL of the Blipr / notify server. Point at your own host to self-host. |
| `dry_run`  | no       | `false`            | Print the request and exit without publishing. Handy for testing. |

Every input except `message` travels as an HTTP header, and a header is a single line: a line break in one of those values is replaced with a space and noted as a warning in the log. Only `message` keeps its line breaks.

## Outputs

| Output       | Description                                   |
|--------------|-----------------------------------------------|
| `message_id` | ID of the published message.                  |
| `http_code`  | HTTP status returned by the server.           |

## Ask for a reply (advanced)

Blipr can ask the recipient a question and collect the answer. The reply is delivered asynchronously to your `callback` URL — CI fires it and moves on; it does not wait.

```yaml
- name: Ask before promoting to prod
  uses: applogico/blipr-action@v1
  with:
    topic: deploys
    title: Promote to prod?
    message: "${{ github.sha }} passed staging."
    reply: choice
    options: "Promote,Hold,Rollback"
    callback: https://ci.example.com/blipr-hook
```

`reply: binary` gives a Yes/No, `reply: ack` a single Acknowledge, `reply: text` a typed answer of up to 120 characters. The first reply on the topic wins and locks the answer.

## Protected topics

A protected topic is addressed as `@handle/topic`, and only a token with write access can publish to it. Keep the token in a repository secret:

```yaml
- uses: applogico/blipr-action@v1
  with:
    topic: '@alice/deploys'
    token: ${{ secrets.BLIPR_TOKEN }}
    message: Build finished
```

Quote the topic: YAML reads a bare leading `@` as reserved. The handle is 3 to 30 letters, digits and `_`, and doesn't start with a digit; the topic part follows the usual topic rules. The token is masked in the log, including on a dry run.

## Self-hosting

Point `server` at your own notify host:

```yaml
- uses: applogico/blipr-action@v1
  with:
    server: https://notify.mycompany.internal
    topic: alerts
    message: Nightly job done
```

## How it works

The action `POST`s to `<server>/blip/<topic>` with the message as the raw body and metadata as `X-*` headers — the same [ntfy-style](https://ntfy.sh) contract the Blipr app publishes with. Publishing to a public topic needs no token or API key once the topic exists; a protected `@handle/topic` is posted to `<server>/blip/@handle/topic` with the token as a Bearer header.

## License

MIT © Applogico
