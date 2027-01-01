# `passkey.js` Module Documentation

*[Bahasa Indonesia](../passkey)*

`passkey.js` (since 0.0.44) handles the browser side of signing in with a **passkey** (WebAuthn): fingerprint, face, or device PIN, without a password or OTP. Passkeys are bound to the domain, so a fake site can't phish them. The module imports `api.js`.

> **The signature must be verified on your server.** This module only carries data between the browser and your server. Use a proven server library, such as [go-webauthn](https://github.com/go-webauthn/webauthn) (Go), [SimpleWebAuthn](https://simplewebauthn.dev/) (Node.js), or [py_webauthn](https://github.com/duo-labs/py_webauthn) (Python). The flow is tested against py_webauthn.

Requirements: the page is served over https (or `localhost`), and the server's `rpId` is the page's domain or a parent of it.

## Registering a Passkey

For a user who already signed in another way, from a button click:

```javascript
import { registerPasskey, passkeySupport } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/passkey.js";
import { onClick } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/element.js";
import { toastError, toastSuccess } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/toast.js";

const { platform } = await passkeySupport();
document.getElementById("add-passkey").hidden = !platform;

onClick("add-passkey", async () => {
    const { status, step, error } = await registerPasskey("/passkey/register/start", "/passkey/register/finish");
    if (step === "verify" && status === 200) toastSuccess("Passkey saved.");
    else if (error === "exists") toastError("This device is already registered.");
    else if (error !== "cancelled") toastError("Could not save the passkey. Try again.");
});
```

## Signing In

```javascript
import { loginPasskey } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/passkey.js";
import { onClick } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/element.js";
import { redirect } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/url.js";

function done({ status, step }) {
    if (step === "verify" && status === 200) redirect("/dashboard/");
}

onClick("passkey-login", () => loginPasskey("/passkey/login/start", "/passkey/login/finish", done));
```

### In the autofill suggestions

Passkeys can also be offered right in the username field, without a button. Call this once when the page opens:

```html
<input id="username" name="username" autocomplete="username webauthn">
```

```javascript
const { autofill } = await passkeySupport();
if (autofill) loginPasskey("/passkey/login/start", "/passkey/login/finish", done, { autofill: true });
```

This request waits as long as the page is open. When the user clicks the sign-in button, the waiting request is cancelled automatically (its result is `error: "abort"`). Give the challenge a long enough lifetime on the server for this flow.

## Flow and Server Endpoints

`registerPasskey(optionsUrl, verifyUrl, responseFunction, options)` and `loginPasskey`, with the same arguments, take three steps:

1. `POST optionsUrl` with `options.data` as the body (default `{}`). The server answers with `PublicKeyCredentialCreationOptionsJSON` (register) or `PublicKeyCredentialRequestOptionsJSON` (sign in), directly or inside `{ "publicKey": ... }` like go-webauthn.
2. The browser asks for a fingerprint, face, or PIN.
3. `POST verifyUrl` with `RegistrationResponseJSON` or `AuthenticationResponseJSON`. The server verifies the signature and, for signing in, creates a session.

All binary values are base64url without `=`, following the WebAuthn Level 3 standard used by the three libraries above.

| Option | Description |
|---|---|
| `data` | Body of the first request, e.g. `{ username }` |
| `headers` | Headers for both requests, e.g. a token |
| `verifyHeaders` | Function `(optionsData, optionsHeaders) => object` with extra headers for the second request |
| `timeout` | Milliseconds per request to the server (not how long the user takes). Default 15000 |
| `signal` | `AbortSignal` to cancel |
| `autofill` | `loginPasskey` only, see above |

The server must know which challenge is being answered. If the API is on the same domain as the page, a session cookie is enough. On another domain cookies aren't sent; put a session identifier in the first answer and return it through `verifyHeaders`:

```javascript
loginPasskey(start, finish, done, { verifyHeaders: data => ({ "X-Session": data.session }) });
```

## Result

Both call `responseFunction` (may be `null`) and return a Promise with the same result, which never rejects: `{ status, data, headers, error, step }`. **Success = `step` `"verify"` and a 2xx `status`.**

`step` is the last step reached: `"options"`, `"browser"`, or `"verify"`. For `"options"` and `"verify"` the rest is the same as an [api.js](api/) result. For `"browser"`, `status` is 0 and `error` is:

| `error` | Meaning |
|---|---|
| `"cancelled"` | Closed by the user or timed out (browsers don't say which). No error message needed |
| `"exists"` | This device already has a passkey for that account |
| `"unsupported"` | The browser, the address (not https), or the algorithm the server asked for isn't supported |
| `"domain"` | The server's `rpId` doesn't match the page's domain |
| `"abort"` | Cancelled through `signal` or by another passkey request |
| `"failed"` | Anything else; details in the console |

## `passkeySupport()`

Returns a Promise of `{ supported, platform, autofill }`:

- `supported`: passkeys can be used at all.
- `platform`: this device itself can store a passkey (fingerprint, face, PIN). Use it to decide whether to invite the user to register.
- `autofill`: passkeys can be offered in autofill suggestions.

Always keep another way to sign in for devices that don't support passkeys or get lost.

## Notes

- WebAuthn extensions with binary inputs (`prf`, `largeBlob`) aren't converted from base64url yet; their binary outputs are.
- Example page: [croot.js.org/examples/element/passkey/](https://croot.js.org/examples/element/passkey/).
