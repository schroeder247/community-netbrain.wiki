# Troubleshooting

Start with what the module or the SDK tells you: every refusal names NetBrain's status code and a **kind**, and both
can show every call they make. Most problems are one of those below.

## See what is happening

In PowerShell, `-Verbose` shows each sign-in and `-Debug` shows every call by endpoint:

```powershell
Get-NBDevice core1 -Debug
```

In .NET, pass a logger factory to the builder with `UseLogging`; [Logging](https://schroeder247.github.io/community-netbrain/docs/guides/dotnet/logging.html) shows how. Tokens,
passwords and request bodies are never logged. [Log events](https://schroeder247.github.io/community-netbrain/docs/reference/log-events.html) lists every event by id.

## Common problems

| Symptom | Likely cause | What to do |
|---|---|---|
| The connection fails with a certificate error | The server uses a self-signed or internal certificate | Trust the issuing certificate on your machine. On a lab server only, `Connect-NBServer -SkipCertificateCheck` |
| `LoginFailed` | Wrong account or password, or the account comes from AD, LDAP or TACACS+ | Name its server with `-AuthenticationServer` (PowerShell) or `WithLogin`'s `authenticationServer` argument (.NET) |
| `InvalidToken` after a long pause | NetBrain ended the idle session | Nothing: the client signs in again once and retries. If it repeats, check that no other tool shares the account's session |
| `NotSupported` | Your server's release does not document the call | The message names the release that added it. Every command's synopsis says when it arrived, such as "(R12.3 and later)" |
| `Permission` | The account's role does not allow the call | Ask a NetBrain administrator for the privilege, or use another account |
| `NotFound` | The name or id matches nothing in the working domain | Check the tenant and domain: `Get-NBConnection -Current` shows them |
| `Busy` | NetBrain is running work that blocks this call, such as discovery | Wait and try again |
| A command works on one server and not another | The servers run different release families | See [Release families](https://schroeder247.github.io/community-netbrain/docs/concepts/release-families.html) and [Several releases](https://schroeder247.github.io/community-netbrain/docs/guides/dotnet/several-releases.html) |
| An endpoint has no command or method | Not every endpoint is typed yet | Call it with `Invoke-NBApi` or `SendAsync`; see [The endpoint catalog](https://schroeder247.github.io/community-netbrain/docs/concepts/endpoint-catalog.html) |

## When NetBrain's documentation is wrong

NetBrain's published API documentation has defects: wrong paths, missing fields, shapes that differ from what servers
send. [Defects in NetBrain's documentation](https://schroeder247.github.io/community-netbrain/docs/upstream-defects.html) lists each one and how this project works around it.

## Still stuck

- Read [Refusals and errors](https://schroeder247.github.io/community-netbrain/docs/concepts/refusals.html) for how each kind is reported.
- Search the [issues](https://github.com/schroeder247/community-netbrain/issues), or open one with the command or code,
  the NetBrain release (`Get-NBProductVersion`) and the full error. Remove host names, addresses and accounts first.
- Report security problems privately, as the [security policy](https://github.com/schroeder247/community-netbrain/blob/main/SECURITY.md) describes.

---

*This page is [docs/start/troubleshooting.md](https://github.com/schroeder247/community-netbrain/blob/main/docs/start/troubleshooting.md) from the repository, also on the [documentation site](https://schroeder247.github.io/community-netbrain/docs/start/troubleshooting.html).*
