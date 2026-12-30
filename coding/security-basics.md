# Security Basics

## Input and output
- Treat all external input as untrusted: forms, URLs, headers, files and third-party APIs.
- Validate on the server for type, length, range and allowed values.
- Use parameterized queries; never build SQL by joining strings.
- Escape output for its context (HTML, shell, SQL).
- Avoid `eval` and `shell=True` with user data.
- Limit upload size and type; generate your own filenames.

## Authentication
- Prefer a trusted identity provider over building your own.
- If storing passwords, use Argon2id or bcrypt.
- Set cookies `HttpOnly`, `Secure` and `SameSite`.
- Expire sessions and tokens; rate limit login and reset endpoints.
- Offer multi-factor authentication.

## Authorization
- Check permission on every request, on the server.
- Verify ownership of the specific record, not just that the user is logged in.
- Grant the least privilege needed.

## Secrets
- Keep secrets in environment variables or a secret manager.
- Never commit them or ship them in client code.
- If one leaks, rotate it first, then clean up history.

## Operations
- Use HTTPS everywhere.
- Keep dependencies updated and run an audit tool.
- Do not log passwords, tokens or personal data.
- Show users generic errors; keep details in server logs.
- Back up data and test restoring it.

## AI features
- Treat model output as untrusted input.
- Assume prompts can be manipulated; require confirmation for destructive actions.
