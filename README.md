# Calculator Admin

Private web viewer for personal typed-text sync. Single static page (`index.html`).

- Data is stored in the owner's own Firebase project, protected by email/password auth.
- Message text is end-to-end encrypted (AES-256-GCM); it is decrypted only in the browser
  with a passphrase that is never uploaded. The server only ever stores ciphertext.
- No build step. Deploys as a static site (Netlify: publish directory = repo root).
