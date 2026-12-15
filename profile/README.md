# LicenseChain

<div align="center">

![LicenseChain](https://img.shields.io/badge/LicenseChain-License%20Management-00D9FF?style=for-the-badge&logo=github)

**Production-grade license management with multi-language SDK support**

[![Website](https://img.shields.io/badge/Website-licensechain.app-00D9FF?style=flat-square)](https://www.licensechain.app)
[![Documentation](https://img.shields.io/badge/Docs-docs.licensechain.app-00D9FF?style=flat-square)](https://docs.licensechain.app)
[![API](https://img.shields.io/badge/API-api.licensechain.app-00D9FF?style=flat-square)](https://api.licensechain.app)
[![Dashboard](https://img.shields.io/badge/Dashboard-dashboard.licensechain.app-00D9FF?style=flat-square)](https://dashboard.licensechain.app)
[![Status](https://img.shields.io/badge/Status-status.licensechain.app-00D9FF?style=flat-square)](https://status.licensechain.app)
[![License](https://img.shields.io/badge/License-Elastic--2.0-yellow?style=flat-square)](https://www.elastic.co/licensing/elastic-license)

</div>

---

## What is LicenseChain?

LicenseChain helps developers and businesses manage, validate, and track software licenses across platforms and programming languages.

- Secure API-key authentication
- Create, verify, update, and revoke licenses
- Hardware ID binding
- Webhooks for license lifecycle events
- Multi-language SDKs

---

## Public SDKs

### JavaScript / TypeScript

- [Node.js SDK](https://github.com/LicenseChain/LicenseChain-NodeJS-SDK) — `@licensechain/nodejs-sdk`
- [JavaScript SDK](https://github.com/LicenseChain/LicenseChain-JavaScript-SDK) — `@licensechain/javascript-sdk`

### Backend languages

- [Python SDK](https://github.com/LicenseChain/LicenseChain-Python-SDK) — `licensechain-sdk` (PyPI)
- [Go SDK](https://github.com/LicenseChain/LicenseChain-Go-SDK) — `github.com/licensechain/licensechain-go-sdk`
- [Rust SDK](https://github.com/LicenseChain/LicenseChain-Rust-SDK) — `licensechain` (crates.io)
- [Ruby SDK](https://github.com/LicenseChain/LicenseChain-Ruby-SDK) — [`licensechain_ruby_sdk`](https://rubygems.org/gems/licensechain_ruby_sdk) (RubyGems)
- [PHP SDK](https://github.com/LicenseChain/LicenseChain-PHP-SDK) — [`licensechain/sdk`](https://packagist.org/packages/licensechain/sdk) (Packagist, through v1.0.3)
- [Java SDK](https://github.com/LicenseChain/LicenseChain-Java-SDK) — [`io.github.licensechain:licensechain-java-sdk`](https://central.sonatype.com/artifact/io.github.licensechain/licensechain-java-sdk) (Maven Central)
- [C# SDK](https://github.com/LicenseChain/LicenseChain-CSharp-SDK) — `LicenseChain.CSharp.SDK` (NuGet)
- [VB.NET SDK](https://github.com/LicenseChain/LicenseChain-VB-SDK) — `LicenseChain.VB.SDK` (NuGet)
- [Perl SDK](https://github.com/LicenseChain/LicenseChain-Perl-SDK) — [`LicenseChain-SDK`](https://metacpan.org/dist/LicenseChain-SDK) / [`LicenseChain::SDK`](https://metacpan.org/pod/LicenseChain%3A%3ASDK) (MetaCPAN) **1.0.2**
- [C++ SDK](https://github.com/LicenseChain/LicenseChain-CPP-SDK) — CMake from GitHub source

### Mobile, desktop & game

- [Android SDK](https://github.com/LicenseChain/LicenseChain-Android-SDK) — [`io.github.licensechain:licensechain-android-sdk`](https://central.sonatype.com/artifact/io.github.licensechain/licensechain-android-sdk) **1.0.2** (Maven Central)
- [iOS SDK](https://github.com/LicenseChain/LicenseChain-iOS-SDK) — SPM (git); CocoaPods [`LicenseChainiOS`](https://cocoapods.org/pods/LicenseChainiOS) **1.0.3**
- [macOS SDK](https://github.com/LicenseChain/LicenseChain-macOS-SDK) — SPM (git); CocoaPods [`LicenseChainmacOS`](https://cocoapods.org/pods/LicenseChainmacOS) **1.0.3**
- [Unity SDK](https://github.com/LicenseChain/LicenseChain-Unity-SDK) — [`com.licensechain.sdk`](https://openupm.com/packages/com.licensechain.sdk/) (OpenUPM) / git URL
- [Luau SDK](https://github.com/LicenseChain/LicenseChain-Luau-SDK) — Wally blocked on scope claim ([UpliftGames/wally#271](https://github.com/UpliftGames/wally/issues/271))

---

## Quick start

```bash
# Node.js
npm install @licensechain/nodejs-sdk

# Python
pip install licensechain-sdk

# Go
go get github.com/licensechain/licensechain-go-sdk

# Rust
cargo add licensechain

# Perl
cpanm LicenseChain::SDK

# C# / .NET
dotnet add package LicenseChain.CSharp.SDK
```

```javascript
import LicenseChain from '@licensechain/nodejs-sdk';

const client = new LicenseChain({
  apiKey: process.env.LICENSECHAIN_API_KEY,
  baseUrl: 'https://api.licensechain.app/v1'
});

const license = await client.licenses.verify('LICENSE-KEY-HERE');
console.log('License status:', license.status);
```

Full guides: [docs.licensechain.app/en/sdk](https://docs.licensechain.app/en/sdk)

---

## Documentation

- [Getting started](https://docs.licensechain.app/en/getting-started)
- [API reference](https://docs.licensechain.app/en/api-reference)
- [SDK documentation](https://docs.licensechain.app/en/sdk)
- [Integration guides](https://docs.licensechain.app/en/ecosystem)

---

## Contributing

- Open issues on the relevant **public** SDK repository
- Follow that repository’s contribution guidelines and code style
- Include tests and docs updates with pull requests

---

## License

Public LicenseChain SDK repositories use the **Elastic License 2.0**. See each repository’s `LICENSE` file.

---

## Links

- Website: [licensechain.app](https://www.licensechain.app)
- API: [api.licensechain.app](https://api.licensechain.app)
- Dashboard: [dashboard.licensechain.app](https://dashboard.licensechain.app)
- Status: [status.licensechain.app](https://status.licensechain.app)
- Docs: [docs.licensechain.app](https://docs.licensechain.app)
- Support: [support@licensechain.app](mailto:support@licensechain.app)

<div align="center">

**[LicenseChain LLC](https://www.licensechain.app)**

</div>
