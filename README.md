<div align="center">

<img src="PocketWallet.Bkash/icon.png" alt="PocketWallet" width="84">

# PocketWallet

**bKash payments for .NET in a few lines: create, execute, query and refund through one typed client, with tokens handled for you.**

[![NuGet](https://img.shields.io/nuget/v/Dipjyoti.PocketWallet.Bkash?label=NuGet&color=004880)](https://www.nuget.org/packages/Dipjyoti.PocketWallet.Bkash)
[![Downloads](https://img.shields.io/nuget/dt/Dipjyoti.PocketWallet.Bkash?label=downloads&color=0f766e)](https://www.nuget.org/packages/Dipjyoti.PocketWallet.Bkash)
[![Build](https://github.com/dipjyotisikder/PocketWallet/actions/workflows/dotnet.yml/badge.svg)](https://github.com/dipjyotisikder/PocketWallet/actions/workflows/dotnet.yml)
[![.NET Standard 2.0](https://img.shields.io/badge/.NET%20Standard-2.0-512BD4)](https://learn.microsoft.com/dotnet/standard/net-standard)
[![License: MIT](https://img.shields.io/badge/license-MIT-0f766e)](LICENSE)

[Install](#install) · [Quick start](#quick-start) · [Payment flow](#payment-flow) · [Full guide](PocketWallet.Bkash/README.md) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)

</div>

---

## Why PocketWallet

bKash's tokenized checkout API asks you to grant and refresh tokens, sign every call with the right headers, and translate its field names. PocketWallet does that part, so your code only says what it means: create a payment, execute it when bKash calls back, check it, refund it.

- **One interface.** `IBkashPayment` with `Create`, `Execute`, `Query` and `Refund`.
- **Tokens handled.** Grant and refresh happen inside the client; you never see them.
- **No exceptions for business errors.** Every call returns `Result<T>`, with `IsSucceeded`, `Data` and a `Problem` that carries bKash's status code and message.
- **Sandbox and production** from one switch, `ProductionMode`.
- **Runs almost anywhere.** .NET Standard 2.0: .NET Framework 4.6.1+, .NET Core 2.0+, .NET 5 and later.

## Install

```bash
dotnet add package Dipjyoti.PocketWallet.Bkash
```

## Quick start

Register the client with your merchant credentials:

```csharp
using PocketWallet.Bkash.DependencyInjection;

builder.Services.AddBkash(options =>
{
    options.MerchantUserName = builder.Configuration["Bkash:MerchantUserName"];
    options.MerchantPassword = builder.Configuration["Bkash:MerchantPassword"];
    options.AppKey           = builder.Configuration["Bkash:AppKey"];
    options.AppSecret        = builder.Configuration["Bkash:AppSecret"];
    options.ProductionMode   = false; // true for live payments
});
```

Create a payment and send the customer to bKash:

```csharp
using PocketWallet.Bkash;

var result = await bkash.Create(new CreatePaymentCommand
{
    Amount = 500,
    MerchantInvoiceNumber = "INV-1001",
    CallbackURL = "https://yourshop.com/payments/bkash/callback",
});

if (result.IsSucceeded)
    return Redirect(result.Data!.BkashURL);

return BadRequest(result.Problem!.Message);
```

Execute it when bKash calls you back:

```csharp
[HttpGet("payments/bkash/callback")]
public async Task<IActionResult> Callback(string paymentID, string status)
{
    if (status != "success")
        return Redirect("/checkout/cancelled");

    var result = await bkash.Execute(new ExecutePaymentCommand { PaymentId = paymentID });
    return result.IsSucceeded ? Redirect("/checkout/done") : Redirect("/checkout/failed");
}
```

## Payment flow

```text
Your app ──Create──▶ bKash ──BkashURL──▶ customer pays in bKash
   ▲                                          │
   └──────────── callback?paymentID&status ◀──┘
Your app ──Execute──▶ bKash   (money moves only now)
         ──Query────▶ bKash   (check any time)
         ──Refund───▶ bKash   (full or partial)
```

The [full guide](PocketWallet.Bkash/README.md) covers every request and response, transaction statuses, refunds, callback options and troubleshooting.

## Try the sample API

The `PocketWallet` project is a small ASP.NET Core API with Swagger that calls every method.

```bash
git clone https://github.com/dipjyotisikder/PocketWallet.git
cd PocketWallet/PocketWallet
dotnet run
```

`appsettings.json` ships with **bKash's public sandbox credentials** (the ones bKash publishes for testing), so it works out of the box against the sandbox. They can't move real money. Put your own merchant credentials in [user secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) or environment variables, never in source control.

## Roadmap

| Provider | Status |
|---|---|
| bKash (tokenized checkout) | ✅ Released on NuGet |
| Nagad | 🚧 In progress in `PocketWallet.Nagad`, not published yet |

## Contributing

Bug reports, fixes and new providers are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md), then open an issue or a pull request.

## License

[MIT](LICENSE) © Dipjyoti Sikder. bKash is a trademark of bKash Limited; this project is not affiliated with bKash.
