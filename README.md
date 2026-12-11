# @capgo/capacitor-stripe-identity

Verify your users' identity with Stripe Identity document and selfie checks in your Capacitor app, using Stripe's native verification sheet.

<a href="https://capgo.app/?ref=plugin_stripe_identity"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-stripe-identity" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_stripe_identity">➡️ Get started for free</a></h2>
  <p>14-day unlimited free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_stripe_identity) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-stripe-identity` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-stripe-identity to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_stripe_identity) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_stripe_identity)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-stripe-identity/main/.github/assets/readme-hero.webp" alt="@capgo/capacitor-stripe-identity for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **Setup**: call `initialize({ publishableKey })` on every platform. Web loads Stripe.js with the key, while iOS and Android accept it but do not use it.
- **Create**: `create()` prepares the sheet with your verification session ID and ephemeral key secret.
- **Present**: `present()` shows Stripe's document and selfie verification flow.
- **Listener events**: loaded, failed to load and verification result. The result is completed, canceled or failed.
- **Native SDKs**: Stripe Identity for iOS and Android.
- **Platforms**: iOS, Android and Web. Web uses Stripe.js `verifyIdentity()` with a client secret.

## Why this plugin

This plugin is a maintained fork of [@capacitor-community/stripe](https://github.com/capacitor-community/stripe). Capgo split the community project into focused packages, each with its own docs, example app, and CI.

We track open issues and pull requests in the community repository, merge relevant fixes into our repos, and ship them on current Stripe SDKs. Our goal is to be more reactive than the community maintainers when bugs land or platforms change.

This package covers **Stripe Identity**, document and selfie verification.

If you use the community package today, this is the maintained upgrade path from the community package.

## Documentation

The most complete documentation is available here: https://capgo.app/docs/plugins/stripe-identity/

## Compatibility

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.*.* | v9.*.* | ✅ |
| v8.*.* | v8.*.* | On demand |
| v7.*.*         | v7.*.*                  | On demand  |

> **Note:** The major version of this plugin follows the major version of Capacitor. Use the version that matches your Capacitor installation (e.g., plugin v9 for Capacitor 9). Only the latest major version is actively maintained.

## Migrating from v8 to v9

v9 of `@capgo/capacitor-stripe-identity` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-stripe-identity@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

No plugin API was removed: the JavaScript API of v9 is the same as v8.

## Install

You can use our AI-Assisted Setup to install the plugin. Add the Capgo skills to your AI tool using the following command:

```bash
npx skills add https://github.com/cap-go/capacitor-skills --skill capacitor-plugins
```

Then use the following prompt:

```text
Use the `capacitor-plugins` skill from `cap-go/capacitor-skills` to install the `@capgo/capacitor-stripe-identity` plugin in my project.
```

If you prefer Manual Setup, install the plugin by running the following commands and follow the platform-specific instructions below:

```bash
# Install (choose one)
npm install @capgo/capacitor-stripe-identity
pnpm add @capgo/capacitor-stripe-identity
yarn add @capgo/capacitor-stripe-identity
bun add @capgo/capacitor-stripe-identity

# Then sync Capacitor (choose one)
npx cap sync
pnpm exec cap sync
yarn cap sync
bunx cap sync
```

## Platform setup

### iOS

Add `NSCameraUsageDescription` to `Info.plist` with a string that explains why your app needs camera access for identity verification. See Stripe's [iOS camera authorization guide](https://stripe.com/docs/identity/verify-identity-documents?platform=ios&type=new-integration#set-up-camera-authorization) for details.

### Android

Set your app theme to a Material Components theme in `android/app/src/main/res/values/styles.xml`:

```diff xml: res/values/styles.xml
- <style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
+ <style name="AppTheme" parent="Theme.MaterialComponents.DayNight">
```

Any Material Components parent theme works. See [Material theming options](https://m2.material.io/develop/android/theming/dark/) and Stripe's [Android Material theme guide](https://stripe.com/docs/identity/verify-identity-documents?platform=android&type=new-integration#set-up-material-theme).

## Usage

For implementation details, see the [Stripe Identity documentation](https://stripe.com/docs/identity).

```ts
import { StripeIdentity, IdentityVerificationSheetEventsEnum } from '@capgo/capacitor-stripe-identity';

const listener = await StripeIdentity.addListener(IdentityVerificationSheetEventsEnum.VerificationResult, (result) => {
  console.log(result);
  listener.remove();
});

// initialize is needed only for Web Platform
await StripeIdentity.initialize({
  publishableKey,
});
await StripeIdentity.create({
  ephemeralKeySecret,
  verificationId,
  // clientSecret is needed only for Web Platform
  clientSecret
});
await StripeIdentity.present();
```

<!-- capgo-related-plugins:start -->
## Related Capgo Plugins

### Related & complementary Capgo plugins

- [`@capgo/capacitor-stripe-pay`](https://github.com/Cap-go/capacitor-stripe-pay) ([docs](https://capgo.app/docs/plugins/stripe-pay/)) — Stripe Identity document & selfie verification sheet. Stripe KYC verification sibling to `capacitor-stripe-pay`.

<!-- capgo-related-plugins:end -->

## API

<docgen-index>

* [`initialize(...)`](#initialize)
* [`create(...)`](#create)
* [`present()`](#present)
* [`addListener(IdentityVerificationSheetEventsEnum.Loaded, ...)`](#addlisteneridentityverificationsheeteventsenumloaded-)
* [`addListener(IdentityVerificationSheetEventsEnum.FailedToLoad, ...)`](#addlisteneridentityverificationsheeteventsenumfailedtoload-)
* [`addListener(IdentityVerificationSheetEventsEnum.VerificationResult, ...)`](#addlisteneridentityverificationsheeteventsenumverificationresult-)
* [`getPluginVersion()`](#getpluginversion)
* [Interfaces](#interfaces)
* [Type Aliases](#type-aliases)
* [Enums](#enums)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

### initialize(...)

```typescript
initialize(options: InitializeIdentityVerificationSheetOption) => Promise<void>
```

| Param         | Type                                                                                                            |
| ------------- | --------------------------------------------------------------------------------------------------------------- |
| **`options`** | <code><a href="#initializeidentityverificationsheetoption">InitializeIdentityVerificationSheetOption</a></code> |

--------------------


### create(...)

```typescript
create(options: CreateIdentityVerificationSheetOption) => Promise<void>
```

| Param         | Type                                                                                                    |
| ------------- | ------------------------------------------------------------------------------------------------------- |
| **`options`** | <code><a href="#createidentityverificationsheetoption">CreateIdentityVerificationSheetOption</a></code> |

--------------------


### present()

```typescript
present() => Promise<void>
```

--------------------


### addListener(IdentityVerificationSheetEventsEnum.Loaded, ...)

```typescript
addListener(eventName: IdentityVerificationSheetEventsEnum.Loaded, listenerFunc: () => void) => Promise<PluginListenerHandle>
```

| Param              | Type                                                                                                       |
| ------------------ | ---------------------------------------------------------------------------------------------------------- |
| **`eventName`**    | <code><a href="#identityverificationsheeteventsenum">IdentityVerificationSheetEventsEnum.Loaded</a></code> |
| **`listenerFunc`** | <code>() =&gt; void</code>                                                                                 |

**Returns:** <code>Promise&lt;<a href="#pluginlistenerhandle">PluginListenerHandle</a>&gt;</code>

--------------------


### addListener(IdentityVerificationSheetEventsEnum.FailedToLoad, ...)

```typescript
addListener(eventName: IdentityVerificationSheetEventsEnum.FailedToLoad, listenerFunc: (info: StripeIdentityError) => void) => Promise<PluginListenerHandle>
```

| Param              | Type                                                                                                             |
| ------------------ | ---------------------------------------------------------------------------------------------------------------- |
| **`eventName`**    | <code><a href="#identityverificationsheeteventsenum">IdentityVerificationSheetEventsEnum.FailedToLoad</a></code> |
| **`listenerFunc`** | <code>(info: <a href="#stripeidentityerror">StripeIdentityError</a>) =&gt; void</code>                           |

**Returns:** <code>Promise&lt;<a href="#pluginlistenerhandle">PluginListenerHandle</a>&gt;</code>

--------------------


### addListener(IdentityVerificationSheetEventsEnum.VerificationResult, ...)

```typescript
addListener(eventName: IdentityVerificationSheetEventsEnum.VerificationResult, listenerFunc: (result: IdentityVerificationResult) => void) => Promise<PluginListenerHandle>
```

| Param              | Type                                                                                                                   |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| **`eventName`**    | <code><a href="#identityverificationsheeteventsenum">IdentityVerificationSheetEventsEnum.VerificationResult</a></code> |
| **`listenerFunc`** | <code>(result: <a href="#identityverificationresult">IdentityVerificationResult</a>) =&gt; void</code>                 |

**Returns:** <code>Promise&lt;<a href="#pluginlistenerhandle">PluginListenerHandle</a>&gt;</code>

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<{ version: string; }>
```

Get the native Capacitor plugin version.

On web, resolves with `{ version: 'web' }`.

On a native binary built before this method existed (9.1.0), the call rejects with
code `UNIMPLEMENTED`: treat that as a plugin version older than 9.1.0.
A binary without this plugin also rejects with `UNIMPLEMENTED`, so check
`Capacitor.isPluginAvailable('StripeIdentity')` first: when it returns `false`, the
binary has no plugin version and every StripeIdentity method fails.

**Returns:** <code>Promise&lt;{ version: string; }&gt;</code>

**Since:** 9.1.0

--------------------


### Interfaces


#### InitializeIdentityVerificationSheetOption

| Prop                 | Type                |
| -------------------- | ------------------- |
| **`publishableKey`** | <code>string</code> |


#### CreateIdentityVerificationSheetOption

| Prop                     | Type                | Description                                           |
| ------------------------ | ------------------- | ----------------------------------------------------- |
| **`verificationId`**     | <code>string</code> |                                                       |
| **`ephemeralKeySecret`** | <code>string</code> |                                                       |
| **`clientSecret`**       | <code>string</code> | This client secret is used only for the web platform. |


#### PluginListenerHandle

| Prop         | Type                                      |
| ------------ | ----------------------------------------- |
| **`remove`** | <code>() =&gt; Promise&lt;void&gt;</code> |


#### StripeIdentityError

| Prop          | Type                |
| ------------- | ------------------- |
| **`code`**    | <code>string</code> |
| **`message`** | <code>string</code> |


#### IdentityVerificationResult

| Prop         | Type                                                                                                          |
| ------------ | ------------------------------------------------------------------------------------------------------------- |
| **`result`** | <code><a href="#identityverificationsheetresultinterface">IdentityVerificationSheetResultInterface</a></code> |
| **`error`**  | <code><a href="#stripeidentityerror">StripeIdentityError</a></code>                                           |


### Type Aliases


#### IdentityVerificationSheetResultInterface

<code><a href="#identityverificationsheeteventsenum">IdentityVerificationSheetEventsEnum.Completed</a> | <a href="#identityverificationsheeteventsenum">IdentityVerificationSheetEventsEnum.Canceled</a> | <a href="#identityverificationsheeteventsenum">IdentityVerificationSheetEventsEnum.Failed</a></code>


### Enums


#### IdentityVerificationSheetEventsEnum

| Members                  | Value                                                |
| ------------------------ | ---------------------------------------------------- |
| **`Loaded`**             | <code>'identityVerificationSheetLoaded'</code>       |
| **`FailedToLoad`**       | <code>'identityVerificationSheetFailedToLoad'</code> |
| **`Completed`**          | <code>'identityVerificationSheetCompleted'</code>    |
| **`Canceled`**           | <code>'identityVerificationSheetCanceled'</code>     |
| **`Failed`**             | <code>'identityVerificationSheetFailed'</code>       |
| **`VerificationResult`** | <code>'identityVerificationResult'</code>            |

</docgen-api>
