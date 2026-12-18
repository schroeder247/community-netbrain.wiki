# Community NetBrain

A .NET SDK and a PowerShell module for the NetBrain REST API, from NetBrain 7.1 to R13. One client works with every
release: it asks the server which release it runs and sends each call in that release's form.

The full documentation is the **[documentation site](https://schroeder247.github.io/community-netbrain/)**. This wiki is its map, plus the pages you need
to get going. Every page here is generated from the repository, so it always matches the site. To change one,
edit it under [docs/](https://github.com/schroeder247/community-netbrain/tree/main/docs) and open a pull request.

## Start here

| If you want to | Read |
|---|---|
| Build and install the module or the SDK | [Install](Install) |
| Script NetBrain in PowerShell, in five minutes | [Quickstart: PowerShell](Quickstart-PowerShell) |
| Write C# against NetBrain, in five minutes | [Quickstart: .NET](Quickstart-dotnet) |
| Fix something that does not work | [Troubleshooting](Troubleshooting) |
| Learn step by step, from a first connection to production | [PowerShell path](https://schroeder247.github.io/community-netbrain/docs/learn/powershell/index.html) · [.NET path](https://schroeder247.github.io/community-netbrain/docs/learn/dotnet/index.html) |
| Ask a question or report a bug | [Issues](https://github.com/schroeder247/community-netbrain/issues) |

## Learn

- [PowerShell, for administrators](https://schroeder247.github.io/community-netbrain/docs/learn/powershell/index.html)
  - [The path](https://schroeder247.github.io/community-netbrain/docs/learn/powershell/index.html)
  - [1. Connect and look around](https://schroeder247.github.io/community-netbrain/docs/learn/powershell/01-connect.html)
  - [2. Find and read](https://schroeder247.github.io/community-netbrain/docs/learn/powershell/02-find-and-read.html)
  - [3. Change things safely](https://schroeder247.github.io/community-netbrain/docs/learn/powershell/03-change-safely.html)
  - [4. Long-running work](https://schroeder247.github.io/community-netbrain/docs/learn/powershell/04-long-running-work.html)
  - [5. Automate](https://schroeder247.github.io/community-netbrain/docs/learn/powershell/05-automate.html)
- [.NET, for developers](https://schroeder247.github.io/community-netbrain/docs/learn/dotnet/index.html)
  - [The path](https://schroeder247.github.io/community-netbrain/docs/learn/dotnet/index.html)
  - [1. A first client](https://schroeder247.github.io/community-netbrain/docs/learn/dotnet/01-first-client.html)
  - [2. Read data](https://schroeder247.github.io/community-netbrain/docs/learn/dotnet/02-read-data.html)
  - [3. Changes and refusals](https://schroeder247.github.io/community-netbrain/docs/learn/dotnet/03-changes-and-refusals.html)
  - [4. Long-running work](https://schroeder247.github.io/community-netbrain/docs/learn/dotnet/04-long-running-work.html)
  - [5. In an application](https://schroeder247.github.io/community-netbrain/docs/learn/dotnet/05-in-an-application.html)

## Guides

- [PowerShell](https://schroeder247.github.io/community-netbrain/docs/guides/powershell/index.html)
  - [All guides](https://schroeder247.github.io/community-netbrain/docs/guides/powershell/index.html)
  - [Update many devices from a CSV file](https://schroeder247.github.io/community-netbrain/docs/guides/powershell/update-from-csv.html)
  - [Set up a tenant, its domains and users](https://schroeder247.github.io/community-netbrain/docs/guides/powershell/tenants-domains-users.html)
  - [Calculate a path and save its map](https://schroeder247.github.io/community-netbrain/docs/guides/powershell/paths-and-maps.html)
  - [Work with several servers](https://schroeder247.github.io/community-netbrain/docs/guides/powershell/several-servers.html)
- [.NET](https://schroeder247.github.io/community-netbrain/docs/guides/dotnet/index.html)
  - [All guides](https://schroeder247.github.io/community-netbrain/docs/guides/dotnet/index.html)
  - [Change sites in a transaction](https://schroeder247.github.io/community-netbrain/docs/guides/dotnet/site-transactions.html)
  - [Support several NetBrain releases](https://schroeder247.github.io/community-netbrain/docs/guides/dotnet/several-releases.html)
  - [Test code that uses the SDK](https://schroeder247.github.io/community-netbrain/docs/guides/dotnet/testing.html)
  - [Log and diagnose](https://schroeder247.github.io/community-netbrain/docs/guides/dotnet/logging.html)
  - [Send NetBrain's events to OpenTelemetry](https://schroeder247.github.io/community-netbrain/docs/guides/dotnet/telemetry.html)

## Concepts

- [Overview](https://schroeder247.github.io/community-netbrain/docs/concepts/index.html)
- [Release families](https://schroeder247.github.io/community-netbrain/docs/concepts/release-families.html)
- [Sessions and sign-in](https://schroeder247.github.io/community-netbrain/docs/concepts/sessions.html)
- [Reading, filtering and paging](https://schroeder247.github.io/community-netbrain/docs/concepts/reading-and-paging.html)
- [Refusals and errors](https://schroeder247.github.io/community-netbrain/docs/concepts/refusals.html)
- [The endpoint catalog](https://schroeder247.github.io/community-netbrain/docs/concepts/endpoint-catalog.html)
- [Secrets and logs](https://schroeder247.github.io/community-netbrain/docs/concepts/secrets-and-logs.html)
- [Live events and telemetry](https://schroeder247.github.io/community-netbrain/docs/concepts/live-events-and-telemetry.html)
- [Output and help](https://schroeder247.github.io/community-netbrain/docs/concepts/output-and-help.html)
- [NetBrain's own documentation](https://schroeder247.github.io/community-netbrain/docs/concepts/upstream-documentation.html)

## Advanced

- [PowerShell](https://schroeder247.github.io/community-netbrain/docs/advanced/powershell/index.html)
  - [Overview](https://schroeder247.github.io/community-netbrain/docs/advanced/powershell/index.html)
  - [Pipelines and objects](https://schroeder247.github.io/community-netbrain/docs/advanced/powershell/pipelines.html)
  - [Errors you can act on](https://schroeder247.github.io/community-netbrain/docs/advanced/powershell/errors.html)
  - [Scripts for several releases](https://schroeder247.github.io/community-netbrain/docs/advanced/powershell/several-releases.html)
  - [The SDK from PowerShell](https://schroeder247.github.io/community-netbrain/docs/advanced/powershell/sdk-from-powershell.html)
- [.NET](https://schroeder247.github.io/community-netbrain/docs/advanced/dotnet/index.html)
  - [Overview](https://schroeder247.github.io/community-netbrain/docs/advanced/dotnet/index.html)
  - [Fluent builders and queries](https://schroeder247.github.io/community-netbrain/docs/advanced/dotnet/builders.html)
  - [LINQ and the server](https://schroeder247.github.io/community-netbrain/docs/advanced/dotnet/linq.html)
  - [Write for several releases](https://schroeder247.github.io/community-netbrain/docs/advanced/dotnet/release-families.html)
  - [Concurrency, lifetime and the HTTP pipeline](https://schroeder247.github.io/community-netbrain/docs/advanced/dotnet/http-pipeline.html)

## Reference

- [Cmdlets](https://schroeder247.github.io/community-netbrain/docs/reference/Community.NetBrain/Community.NetBrain.html)
- [.NET API](https://schroeder247.github.io/community-netbrain/api/index.html)

## Reports

- [Endpoints by release](https://schroeder247.github.io/community-netbrain/docs/api-versions.html)
- [SDK coverage by release](https://schroeder247.github.io/community-netbrain/docs/sdk-coverage.html)
- [Defects in NetBrain's documentation](https://schroeder247.github.io/community-netbrain/docs/upstream-defects.html)
- [Log events](https://schroeder247.github.io/community-netbrain/docs/reference/log-events.html)

## Project

- [Overview](https://schroeder247.github.io/community-netbrain/README.html)
- [Changelog](https://schroeder247.github.io/community-netbrain/CHANGELOG.html)
- [Migrating from NetBrain.Api](https://schroeder247.github.io/community-netbrain/docs/MIGRATING.html)
- [Contributing](https://schroeder247.github.io/community-netbrain/CONTRIBUTING.html)
- [Security](https://schroeder247.github.io/community-netbrain/SECURITY.html)
- [Licence, trademarks and warranty](https://schroeder247.github.io/community-netbrain/docs/LEGAL.html)
- [Decision records](https://schroeder247.github.io/community-netbrain/docs/adr/README.html)

---

This project is not affiliated with, endorsed by or sponsored by NetBrain Technologies, Inc. NetBrain is a
trademark of NetBrain Technologies, Inc. Provided as is, without warranty of any kind: see the
[licence, trademarks and warranty](https://schroeder247.github.io/community-netbrain/docs/LEGAL.html).
