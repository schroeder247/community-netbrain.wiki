# Quickstart: .NET

In five minutes you create a console application that connects to NetBrain and lists devices. Nothing in this
quickstart changes your server.

> [!NOTE]
> Scripting in PowerShell instead? See the [PowerShell quickstart](Quickstart-PowerShell).

## Before you start

- The .NET 10 or .NET 11 SDK, and the package in a local source as [Install](Install) describes.
- A NetBrain server and an account that can read devices. A lab server is best.

## 1. Create the project

```bash
dotnet new console --name NetBrainQuickstart
cd NetBrainQuickstart
dotnet add package Community.NetBrain.Sdk --prerelease
```

## 2. Write the program

Replace `Program.cs` with these three lines:

```csharp
using Community.NetBrain;
using Community.NetBrain.Devices;
using Community.NetBrain.Services;
```

followed by this program, with the server, account, tenant and domain changed to yours:

```csharp
// Program.cs: read the password from the environment, never from source.
string password = Environment.GetEnvironmentVariable("NETBRAIN_PASSWORD")
    ?? throw new InvalidOperationException("Set NETBRAIN_PASSWORD first.");

await using NetBrainClient client = NetBrainClient.CreateBuilder()
    .WithEndpoint("netbrain.example.com")
    .WithLogin("api-reader", password)
    .WithDomain("Initial Tenant", "Production")
    .Build();

// Signs in, asks the server which release it runs, and answers that release family's service.
NetBrainService netbrain = await client.GetServiceAsync();
NetBrainProductVersion version = await netbrain.GetProductVersionAsync();
Console.WriteLine($"Connected to NetBrain {version.ProductVersion}");

// NetBrain evaluates the filter; pages are fetched only as the loop asks for them.
await foreach (NetBrainDevice device in netbrain.Devices.EnumerateAsync(d => d.Vendor == "Cisco"))
{
    Console.WriteLine($"{device.Hostname,-24} {device.ManagementIp,-16} {device.Model}");
}
```

- `NetBrainClient` holds the connection settings and one NetBrain session. It signs in on first use and signs out when
  disposed, which `await using` does for you.
- `GetServiceAsync` answers the service for your server's **release family**. Its type tells you what that release
  can do: `NetBrainR12Service` and later have the newer endpoints.
- `EnumerateAsync` turns the lambda into NetBrain's own filter, and fetches pages only while you keep reading.

## 3. Run it

```bash
export NETBRAIN_PASSWORD='...'
dotnet run
```

On Windows PowerShell, set the variable with `$env:NETBRAIN_PASSWORD = '...'`.

## 4. Handle a refusal

When NetBrain refuses a call, the SDK throws one exception type, `NetBrainApiException`, whatever HTTP status NetBrain
used. Its `Kind` says why:

```csharp
try
{
    // A lookup by name answers null when nothing matches.
    NetBrainDevice? core = await netbrain.Devices.GetAsync("core1");
    Console.WriteLine(core is null ? "No device named core1." : $"{core.Hostname}: {core.Vendor} {core.Model}, site {core.Site}");
}
catch (NetBrainApiException refusal)
{
    // Every refusal is this one exception, with NetBrain's status code and a Kind to branch on.
    Console.WriteLine($"NetBrain refused: {refusal.Kind} ({refusal.StatusCode} {refusal.StatusDescription})");
}
```

## Next steps

- [Learn the .NET SDK](https://schroeder247.github.io/community-netbrain/docs/learn/dotnet/index.html): five lessons, from a first client to a hosted application.
- [How-to guides](https://schroeder247.github.io/community-netbrain/docs/guides/dotnet/index.html): logging, several releases, site transactions, testing.
- [API reference](https://schroeder247.github.io/community-netbrain/api/index.html): every type and member.
- [Troubleshooting](Troubleshooting), if something does not work.

---

*This page is [docs/start/quickstart-dotnet.md](https://github.com/schroeder247/community-netbrain/blob/main/docs/start/quickstart-dotnet.md) from the repository, also on the [documentation site](https://schroeder247.github.io/community-netbrain/docs/start/quickstart-dotnet.html).*
