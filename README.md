# Secure key exchange

An internal Salt Techno tool for receiving API keys and credentials from clients, replacing plain-text email.

**Live:** https://yadusalt.github.io/secure-key-exchange/

## Why

Credentials sent by email stay in both mailboxes permanently — in sent folders, on both mail providers' servers, in backups, and in every forward. If either mailbox is breached later, everything ever shared that way is still readable and still valid.

## How it works

Each request gets its own freshly generated keypair.

| Half | Where it goes |
|---|---|
| Public key | Into the link we email the client. It can only lock. Useless to anyone who intercepts it. |
| Private key | Shown once to whoever created the request, saved straight to the shared team vault. Never emailed, never uploaded, never stored on any server. |

The client's browser encrypts with the public key before anything leaves their device. What comes back is ciphertext only our private key can open — so it is safe to send over email or chat.

A new pair per request means one leaked private key exposes one client's one submission, not the whole archive.

## Using it

**Requesting a key**

1. Open the tool, enter a short description of what you are asking for (the client sees this)
2. Press **Create request**
3. **Save the unlock key to the shared team vault before you send anything**
4. Email the client the generated link

**Opening a response**

1. Go to the **Open a response** tab
2. Paste the unlock key from the vault and the text the client sent back
3. Press **Open it**
4. Move the credential to its proper home, then delete the unlock key from the vault

## The one rule

If the unlock key is lost, the client's submission cannot be opened by anyone — not by us, not by them, not by any administrator. There is no reset and no override.

That is the direct consequence of nobody else holding a copy, and it is the price of the security. **Vault first, email the client second.**

## Technical

- One static HTML file. No backend, no database, no build step, no dependencies.
- ECDH on P-256 to agree a key, AES-256-GCM to encrypt, via the browser's built-in Web Crypto API.
- Nothing is transmitted or stored by the page. The decrypt step works with the network switched off.
- Needs HTTPS (or localhost) because the Web Crypto API requires a secure context.

## Status

Working, pending review. Not yet the agreed standard procedure — see the architecture proposal for the open decisions, including which shared vault we standardise on.

For client-facing use this should move to a `salttechno.com` address, so clients are not asked to paste credentials into a `github.io` URL. GitHub Pages supports a custom domain, so the hosting can stay as it is.
