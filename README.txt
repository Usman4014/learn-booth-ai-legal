# Learn Booth AI Legal Pages

Files:
- `privacy-policy.html`
- `account-deletion.html`

Publish both files at the root of the `learn-booth-ai-legal` GitHub repository.

Important deployment note:
The account deletion page calls the Cloudflare Worker from the GitHub Pages origin. The Worker must permit the published GitHub Pages origin in its CORS policy for `DELETE` requests and the `Authorization` header. The Worker source was not available for this page-generation step, so CORS support must be confirmed/configured before relying on the external deletion form.

The policy intentionally does not promise a fixed retention period or complete deletion from every database table, Storage object, backup, or third-party AI provider because the reviewed project documentation does not establish those claims.
