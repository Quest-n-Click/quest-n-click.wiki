# Security policy

> [Français](FR-Contribuer-Politique-De-Securite) · Reference · Published, partly reviewed by a person · Applies from: 4.2.5

How to report a vulnerability in quest'n'click, which versions get a fix, and what the development tools trust and do
not trust. The repository's [`SECURITY.md`](https://github.com/Quest-n-Click/quest-n-click/blob/46dc48a2dcb270616358f001b95ba57975264d77/SECURITY.md) says the same in English; this page is its reference,
in both languages. The security of a hosted Studio is its own page ([Clever Cloud security](EN-Clever-Security)), and
the Reality Bridge's too ([Bridge security](EN-Bridge-Security)).

<details><summary>Audience, context, and the statuses of what this page rests on</summary>

> Audience: admin, contributor · Context: engine repository

</details>

<a name="reporting"></a>

## Reporting a vulnerability

### Form

Report it privately through GitHub's **Security Advisory** feature of `Quest-n-Click/quest-n-click` (the repository's
Security tab, "Report a vulnerability"), never in a public issue.

### What to include

- the affected commit (or release);
- the steps to reproduce;
- the impact.

Do not include provider keys or private game assets.

<a name="supported-versions"></a>

## Supported versions

Only the latest minor is supported: it gets every fix, security fixes included. An earlier minor gets none: upgrade
to the latest ([Upgrade](EN-Install-Upgrade)); a minor only adds. This holds from 4.7.0 (D59); the lines promised
security fixes before it keep their dates. At 4.8.0, the same table as
[Stability and support](EN-Start-Stability#versions):

| Line | Security fixes until |
| --- | --- |
| 4.8 | the next minor |
| 4.7 | 4.8.0: upgrade to 4.8 |
| 4.5 | 4 February 2027 (promised at 4.6.0) |
| 4.4 | 23 January 2027 |
| 4.3 | 22 January 2027 |
| 4.2.5 | 21 January 2027, on a branch from `v4.2.5` |

A fix for one of those older lines, until its date, is made on a branch from its last tag and released as a patch of
that line.

<a name="dev-studio"></a>

## The development Studio and dev server

### Values and default

- The local Studio (`npm run studio`) listens on **loopback** by default.
- `npm run studio:lan` and `npm run dev:lan` are explicit LAN modes: they generate a **one-session capability token**,
  require **same-origin writes** and print the authorised URL.

> **Guarantee** · `lan-token-required` · referenced · executed on `46dc48a2dcb2` · scope reviewed
> On the LAN, the Studio refuses a request without the session's token, and a write from another origin. The test covers
> the Studio's request check. What a browser on the same network can read: a game's `private/` folder is refused to
> everyone (4.7.3, #477, `tests/vite-private.test.ts`); the other files the dev server serves stay readable.

### Constraints

Do not forward these development ports to the Internet. A Studio that a team shares online is the Studio Server, with
its own login ([What runs where](EN-Team-What-Runs-Where)).

<a name="trusted-code"></a>

## Trusted code

A game's TypeScript modules and its custom commands are **trusted code**: they run with the engine's rights.
quest'n'click does not sandbox an untrusted `games/<id>/` directory. Open a game from someone you do not trust as you
would run their program.

> **Limit** · `no-game-sandbox`
> There is no sandbox for a game's code, in the player, the tools or the local Studio.

<a name="assistant-providers"></a>

## The Studio Assistant's providers

### Values and default

- The provider key is kept in the browser tab's **session storage** and sent with each request; the Studio never
  writes it to disk.
- The preset providers (OpenAI, Anthropic) and a local Ollama on this machine are accepted as they are. Any other
  address (a custom relay) requires the explicit opt-in `WEB_SCUMM_ALLOW_CUSTOM_PROVIDER=1` in the Studio's
  environment.
- Even then, the address must be **public HTTPS**: loopback, unspecified, private, link-local and local-name hosts are
  refused, in both IP families, including bracketed and IPv4-mapped IPv6 forms. A URL holding credentials is refused.
- A provider call **never follows a redirect**, **times out after 60 s** and reads **at most 8 MB** of answer.

> **Guarantee** · `policy-provider-no-redirect` · referenced · executed on `46dc48a2dcb2` · scope reviewed
> A provider that answers with a redirect is refused with an error.

### Constraints

```sh
# in the engine repository, for one Studio session
WEB_SCUMM_ALLOW_CUSTOM_PROVIDER=1 npm run studio
```

> **Limit** · `dns-rebinding`
> The host check is static: a public name that resolves to a private address (DNS rebinding) is not detected. Run the
> Studio on a trusted machine.

<a name="licensing"></a>

## Licensing questions

Every asset of the sample game is CC BY 4.0 since 3.7; `npm run verify:commercial` checks it. Licensing questions are
answered in [Licences and credits](EN-Contribute-Licences-And-Credits) (`CREDITS.md`, `LICENSE-ASSETS`).

<a name="related"></a>

## Related identifiers

- `WEB_SCUMM_ALLOW_CUSTOM_PROVIDER` ([Environment variables](EN-Reference-Environment-Variables)).
- `npm run studio:lan`, `npm run dev:lan`, `npm run verify:commercial`.
- [Local and LAN security](EN-Studio-Security), [The Assistant](EN-Studio-Assistant),
  [Code of conduct](EN-Contribute-Code-Of-Conduct).

---

[Edit the source of this page](https://github.com/Quest-n-Click/quest-n-click/edit/main/wiki/en/contribute.security-policy.md) · [Report an error](https://github.com/Quest-n-Click/quest-n-click/issues/new?title=%5Bbug%5D%20docs%3A%20contribute.security-policy%20(en%2C%204.8.0))
