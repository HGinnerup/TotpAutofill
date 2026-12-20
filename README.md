# TotpAutofill

A browser userscript that generates the current TOTP code (the 6-digit code from an authenticator app) and types it into a site's two-step verification field for you.

It is for a site that asks for an authenticator code at every login, even after you tick "remember me on this device".
Instead of reaching for your phone each time, the code is already filled in when the verification page opens.

![A two-step verification page with the 6-digit code already filled in by the userscript](docs/autofill-demo.png)

*The built userscript on a local test page, with a public example secret: it filled in `504315`, the same code an independent TOTP library gave for that secret and moment.*

## Warning

Use at own risk. It **significantly reduces the security** of 2FA by effectively reducing it to 1-factor.

The secret that is meant to live only in your authenticator app is copied into the userscript in plain text.
Anyone who can read your browser profile or userscripts, or anything else running on your computer, can then make your codes as well as your password.
Only use it where you accept that trade-off, and never share the built script.
This is a convenience tool, not a security tool.

## How it works

- `src/totp-config.js` holds your TOTP secret (the base32 text a site shows when you choose "I can't scan the QR code").
- `src/index.ts` computes the current code with the [totp-generator](https://www.npmjs.com/package/totp-generator) library, which follows the TOTP standard (RFC 6238: 30-second periods, 6 digits, SHA-1).
  It prints the code to the browser console as `TOTP:123456`, then checks every half second for the page's code field and fills it once it appears.
- Webpack bundles the TypeScript, the config and the library into one self-contained file, `dist/totp-autofill.user.js`.
- `post-build.js` then puts the userscript header (name, version, licence, which pages it runs on) at the top of that file, from `package.json`, so it can be pasted straight into a userscript manager.

The build setup comes from the [greasemonkey-webpack-typescript-boilerplate](https://github.com/tarkant/greasemonkey-webpack-typescript-boilerplate) template by tarkant; the TOTP autofill is built on top of it.

## Requirements

- **To use it:** a userscript manager in your browser, such as [Tampermonkey](https://www.tampermonkey.net/) (Chrome, Firefox, Edge and others) or [Greasemonkey](https://www.greasespot.net/) (Firefox).
- **To build it:** [Node.js](https://nodejs.org/) with npm.

## Setup

1. Clone this repository.
2. On the site you want this for, add a new authenticator.
   When it shows a QR code, choose the option that says you cannot scan it.
   You then get a *secret*: a random string of roughly 16 letters and digits.
3. Copy the secret.
4. In `src/totp-config.js`, put the secret in place of `ENTER TOTP SECRET HERE`.
5. In a terminal in the project folder, run:

   ```sh
   npm install
   npm run build
   ```

6. The built userscript is `dist/totp-autofill.user.js`.
7. If the site asks for a code to confirm the new authenticator, paste the contents of `dist/totp-autofill.user.js` into the browser's JavaScript console.
   It prints the current code as `TOTP:123456`.
8. In Tampermonkey or Greasemonkey, add a new userscript and paste in the contents of `dist/totp-autofill.user.js`.
9. At the top of the script, replace `// @match        http*://example.com/` with `// @match        [the URL of the site's verification page]`.

Next time the verification page opens, the code is filled in.

## Limits

- It looks for a field with the id `verificationCodeInput`.
  A site whose code field has another id needs that selector changed in `src/index.ts` before building.
- It fills the field but does not submit the form.
- One secret per build: for a second site, build a second copy with its own secret and `@match`.
- The secret sits in plain text in the built script (see [Warning](#warning)).

## Licence

[GPL-3.0](LICENSE).
