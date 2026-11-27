# Scot's Notes

A small, self-hosted secure notes tool for personal use, written in Miva Script, for any site running Miva Empresa. Keep passwords and other private notes on your own server, encrypted with a key only you know. One file, no database, no outside services.

The full source is here so you can read it, compile it yourself and see exactly what it does.

![license](https://img.shields.io/badge/license-MIT-blue)

## What it does

- Lists your notes in a sidebar and opens them in a full-height editor (CodeMirror).
- Each note is either **plain text** (`.txt`) or **encrypted** (`.b64`) with its own key.
- You enter a note's key only after you choose the note. Keys are never stored anywhere.
- Saving a note with an empty body deletes it.

## How the encryption works

Everything uses Miva's built-in OpenSSL functions. Nothing is homemade.

| Part | What it uses |
|---|---|
| Cipher | AES-256-CBC (`crypto_evp_encrypt` / `crypto_evp_decrypt`) |
| IV | 16 new random bytes on every save (`crypto_rand_bytes`) |
| Key | PBKDF2-SHA256 of your passphrase with a random 16 byte salt, 300,000 iterations (`crypto_pbkdf2`). The 64 byte result is split into a 32 byte AES key and a 32 byte HMAC key. |
| Integrity | HMAC-SHA256 over the version, iterations, salt, IV and ciphertext (`crypto_hmac_sha256`). It is checked **before** anything is decrypted, so a wrong key or a changed file is detected and rejected. |

Each encrypted note is one line:

```
v1:iterations:base64(salt):base64(iv):base64(ciphertext):hex(hmac)
```

The iteration count is saved in each note, so you can raise `note_iterations()` later without breaking older notes.

There are no secrets in the source code. The security of a note depends only on its key.

## Requirements

- Miva Empresa / Miva VM with the OpenSSL crypto functions (tested on 5.52)
- HTTPS on the site that serves it

## Install

1. Compile `notes.mv` yourself with the Miva Script compiler (`mvc`). Don't use a compiled file from anyone else, including me.
2. Upload `notes.mvc` to a folder on your site.
3. Open it in a browser. On first run it creates a `notes2027` folder in your Miva **data** directory, which is outside the web root. To use a different folder, change `g.notes_data_dir` near the top of `notes.mv`.

## Front door password

With `g.main_password_hours` greater than 0 (the default is 12), the page shows nothing, not even your note names, until the front door password is entered.

- **First visit:** you choose the password. It's saved as a PBKDF2-SHA256 hash in `key/frontdoor.key` inside the notes data directory, so everything the page stores stays in that one folder. The password itself is never stored, and it's never in the source code.
- **After logging in:** forms and links carry a signed token instead of the password, so it never shows up in the page source or the address bar. The token expires after `g.main_password_hours` with no activity, and every page load renews it. A new window asks for the password again.
- **Turning it off:** set `g.main_password_hours` to 0. Any existing key file is deleted.
- **Forgot it, or want to change it?** Compile with 0, load the page once, then compile with your hours again and choose a new password.

**Set the password right after you install.** Until the key file exists, whoever opens the page first gets to choose it.

## Strongly recommended

Protect the page:

- **Serve it over HTTPS only.** Your note key travels in the form post.
- **Use the page password, a server login, or both**: the front door password, an `.htaccess` password or an IP allowlist. Without any of them, anyone who finds the URL can see your note names and read any plain text note.
- **Use a long passphrase for each encrypted note.** If you forget it, the note is gone. There is no recovery, by design.
- **Keep the server itself secure.** Anyone who can change the script on your server could make it record keys. That's true of every web app.

## Third-party files

Bootstrap 5.3, Bootstrap Icons and CodeMirror 5 load from the jsDelivr CDN. Every file has a Subresource Integrity (`integrity="sha384-..."`) hash, so the browser refuses to run a file that doesn't exactly match the published version. Nothing else is loaded, and the page doesn't send your data anywhere.

## License

MIT. See [LICENSE](LICENSE). Provided as is, with no warranty. You are responsible for your own notes.
