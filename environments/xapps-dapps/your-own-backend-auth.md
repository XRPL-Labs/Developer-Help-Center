---
description: >-
  Xumm xApps yield a JWT that can be used to make subsequent calls from the user
  context to the Xumm API's. You can also use this JWT for your own backend.
---

# Your own backend (Auth)

{% hint style="info" %}
If you want to identify a Xumm xApp user with your own backend, you can rely on the xApp JWT's issued by Xumm: the **secret used to sign the JWT is your own Xumm application secret** (HMAC, HS256).
{% endhint %}

This makes it really convenient to obtain three things at once, making calls to your own backend with an `Autorization: Bearer {The Xumm JWT}` header:

1. You obtain basic user information, like the r-address and network the user is connected to, as this information is encoded in the JWT (the r-address is the selected account; the claim `accountaccess` tells you if it is proven: see below).
2. You can verify the authenticity of the JWT, as it is signed with your own Xumm API Secret.
3. You can make calls from the user context to the Xumm backend with this JWT (for as long as it is valid: 24h).

Every time when a user opens your xApp, a new JWT is issued, valid for 24h.

### The account in the JWT: check `accountaccess`

{% hint style="danger" %}
**The account (r-address) in the xApp JWT (`sub`) and in the OTT data (`account`) is the account that was selected in Xumm when the xApp was opened. On its own it is not proof that the user owns that account.** Anybody can open your xApp with any r-address selected: a read-only account can be added to Xumm without a key, and a script can send any address.

**If your backend uses the account as a login without a check, anybody can read or change the data that your backend keeps for another person's account.**
{% endhint %}

The xApp JWT has a claim that tells you if the account is proven: **`accountaccess`**.

| `accountaccess` | Meaning | Use the account as a login? |
| --------------- | ------- | --------------------------- |
| `FULL`          | Xumm checked it on its own backend: the user who opened the xApp has proven this account to Xumm with a signature (or holds the Regular Key of the account). | Yes |
| `READONLY`      | Not proven. The account is only what was selected or sent when the xApp was opened. | **No** |

Rules for your backend:

* Compare with **exactly** `FULL`. Do not test for "not `READONLY`".
* A JWT **without** the claim: treat it as **not proven**. (xApp JWTs issued before the claim existed do not have it; a JWT is valid for 24 hours.)
* The claim is in the JWT, which is signed with your API Secret. Do not take the access level from a value that the browser sends to your backend next to the JWT.
* The OTT data has a field with the same name (`accountaccess`). It is also set by the Xumm backend, so you can use it when your **backend** fetched the OTT data itself. A value that passed through the browser is not proof.

What is fine for an account that is **not** proven (`READONLY`, or no claim):

* show public, on-ledger information for that account,
* prepare Sign Requests (payloads) for that account: nothing happens on the ledger until the owner of the account signs.

What needs a proven account (`FULL`):

* everything that lives on your own backend for that account: private data (names, addresses, e-mail, orders), settings, off-ledger balances, and actions on behalf of that account.

{% hint style="warning" %}
**For sensitive actions, ask for a signature.** `FULL` means that the user proved the account to Xumm at some moment. For an action with a high value (a payout, a change of personal data, an order) ask the user to sign a [**SignIn** Sign Request](../../concepts/special-transaction-types/signin.md) and use the account that **signed** it (`response.account` of the resolved payload). A fresh signature is the strongest proof.
{% endhint %}

{% hint style="success" %}
Please note: if you are using the OAuth2 flow instead of an xApp to obtain your JWT, you can verify the OAuth2 issued RS256 JWT using the certificate info publised as per OpenID specifications: [https://oauth2.xumm.app/certs](https://oauth2.xumm.app/certs)
{% endhint %}

### How to validate a JWT

When using the JWT for authorization, you need to validate it before you can make sure that the user is who they say they are. Validation has two parts: the signature of the JWT (is it from Xumm, for your application?) and the claim `accountaccess` (is the account proven?). This is a brief explanation in how to verify the JWT using a npm package called [`jsonwebtoken`](https://www.npmjs.com/package/jsonwebtoken) and the bearer provided by the Xumm SDK.

You can obtain the JWT associated with the OTT by initiating the Xumm SDK:

```
const xumm = new Xumm(apiKey, xAppToken)
```

Then get the bearer by awaiting the environment:

```
const bearer = await xumm.environment.bearer
```

{% hint style="danger" %}
**This bearer is the JWT. You must check if the JWT is valid.**
{% endhint %}

First, run:

```
npm install jsonwebtoken
```

After this, use the code underneath to verify the JWT. You'll need the xApp API Secret to sign the JWT and check it's validity.

This xApp API Secret is found in the developer console at [https://apps.xumm.dev](https://apps.xumm.dev).

```javascript
const jwt = require('jsonwebtoken')

const apiKey = '' // Your Xumm API key here
const apiSecret = '' // Your Xumm API secret (BACKEND ONLY!)
const bearer = await xumm.environment.bearer

try {
  // If decoded comes back as an object, the JWT is valid.
  // Otherwise, the catch block is activated
  const decoded = jwt.verify(bearer, apiSecret);

  // For extra security, check if the decoded JWT contains
  // the client_id of your xApp, e.g. the API Key from the developer console  
  if(decoded.client_id === apiKey) {
    // JWT is valid and signed for this client (client_id matched)

    // Is the account proven? Only then use it as a login for
    // data or actions that live on your own backend.
    const account = decoded.sub
    const accountIsProven = decoded.accountaccess === 'FULL'

    if (accountIsProven) {
      // The user owns `account`: you can show / change the data
      // that your backend keeps for this account.
    } else {
      // READONLY, or no claim: `account` is only the selected account.
      // Public (on-ledger) information only, or ask for a SignIn first.
    }
  } else {
    // Valid JWT, but for another client? There's something
    // wrong with an otherwise valid JWT.
  }
} catch (error) {
  // Handle your error here and inform the user that their access is denied.
}
```
