# Soln Custom Login Demo

Build a branded sign-in page for a Soln workspace. This repository includes a responsive English login page, a browser SDK, and examples for password sign-in, email codes, first-time password setup, and hosted verification.

[Preview locally](#preview-locally) · [Connect a workspace](#connect-a-workspace) · [Adapt your own page](examples/README.md) · [Download the release](https://github.com/solnsu/soln-custom-login-demo/releases/tag/v0.1.0)

## Preview locally

The compiled SDK is included. Use Git and Python 3, or download and extract the [standalone ZIP](https://github.com/solnsu/soln-custom-login-demo/releases/download/v0.1.0/custom-login-page-demo.zip) and run the last command from its root directory.

```sh
git clone https://github.com/solnsu/soln-custom-login-demo.git
cd soln-custom-login-demo
python3 -m http.server 4176 --bind 127.0.0.1
```

Open [http://127.0.0.1:4176/examples/](http://127.0.0.1:4176/examples/). You can switch between password and email-code forms. Preview mode displays the interface only. To sign in, you need a workspace connected to a Soln control plane that supports custom login.

## Connect a workspace

1. Edit [examples/config.js](examples/config.js). Set `issuer` to your trusted control plane's HTTPS origin, such as `https://console.example.com`. Use a fixed configuration value. Never take the issuer from a query parameter.
2. Set `workspaceLoginUrl` to the workspace sign-in URL, such as `https://work.example.com/auth/start`, to start a real sign-in when someone visits the page directly. Leave it `null` for a standalone preview.
3. Customize the brand name and favicon in the configuration, the logo in [index.html](examples/index.html), and the copy in [messages.js](examples/messages.js). The layout and ribbon artwork are bundled locally.
4. Serve `examples/` and `dist/` together over HTTPS, preserving their relative paths. Register the final page URL in **System Management → Organization Profile → Custom Login Page URL** at `/system/organization`. The URL may include query parameters. Omit embedded credentials and fragments, and avoid cross-origin redirects.
5. Start from the workspace's normal login entry. Confirm that sign-in returns to the workspace. Explicit enterprise SSO and platform operator sign-in keep their existing flows.

You can also configure and inspect the page with the Soln CLI.

```sh
sl system organization profile update --custom-login-page-url https://login.example.com/examples/
sl system organization profile get --json
```

To restore the built-in page, clear the URL in settings or run the following command.

```sh
sl system organization profile update --use-default-login-page
```

## Use the SDK in another frontend

Download the [SDK archive](https://github.com/solnsu/soln-custom-login-demo/releases/download/v0.1.0/soln-custom-login-sdk-0.1.0.tgz) and install it from the local file.

```sh
npm install ./soln-custom-login-sdk-0.1.0.tgz
```

Create the client before your router changes the URL fragment. The client reads the short-lived transaction ID, removes it from the address bar, and uses session storage to support refreshes in the same tab.

```ts
import { createSolnLoginClient } from '@soln/custom-login-sdk';

const login = createSolnLoginClient({
  issuer: 'https://console.example.com',
  locale: 'en',
});

const context = await login.getContext();
// If context.passwordSetup is present, show the password setup form.
```

Connect the appropriate method to each form action. The complete handlers are in [examples/login.js](examples/login.js).

| Action | SDK call |
| --- | --- |
| Submit an email and password | `login.loginWithPassword({ email, password })` |
| Request a six-digit code | `login.sendEmailCode({ email })` |
| Verify a code | `login.verifyEmailCode({ email, code })` |
| Set the initial password | `login.setupPassword({ newPassword })` |
| Finish a successful sign-in | `login.complete(result)` |

When `result.nextStep` is `set_password`, ask for a password of at least eight characters. For `complete`, pass the original result to the SDK. It navigates to the single-use completion URL and returns the browser to the workspace.

Prevent duplicate submissions and show a resend countdown. Use the structured `status`, `code`, `reason`, and `domain` fields on `SolnLoginError` to decide what to do. Render error messages as text. Never store or log passwords, codes, transaction IDs, or completion URLs yourself. The optional Remember email checkbox stores only the email address.

## Hosted verification

The control plane handles identity, workspace selection, and human verification. Register the issuer hostname with the verification provider. Allow that trusted origin in the login site's `connect-src` and `frame-src` policies. Preserve the verification frame's restrictive `frame-ancestors` policy and avoid conflicting `X-Frame-Options` headers.

On an HTTP 428 challenge, the SDK opens a hosted frame and retries the action once with a short-lived proof bound to the transaction, email, and action. Cancelling raises `AbortError`. The provider token stays between the hosted frame and the control plane.

## Protocol v1

The workspace starts the OAuth flow. The control plane validates the request and binds the transaction to the original browser. The login page receives a ten-minute transaction identifier in `#soln_login_request=...`. The SDK sends JSON requests to the trusted issuer without cross-site cookies. Completion uses top-level navigation.

| Method | Path under `/api/auth/custom-login/` | Purpose |
| --- | --- | --- |
| GET | `context` | Read the workspace name, expiry, verification settings, and pending password setup |
| POST | `password` | Submit email and password, with verification if requested |
| POST | `send-code` | Request an email code |
| POST | `verify-code` | Verify the code and determine the next step |
| POST | `setup-password` | Set the initial password |
| GET | `complete` | Establish the session and continue OAuth in the original browser |
| GET | `captcha/frame` | Display the hosted challenge in the SDK frame |
| POST | `captcha/verify` | Exchange the provider token for a proof from the hosted frame |

## Build and test

Use Node.js 22 and npm to rebuild the compiled SDK or run its tests.

```sh
npm ci
npm run typecheck
npm run build
npm test
```
