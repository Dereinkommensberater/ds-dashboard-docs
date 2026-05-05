# Security Notes

## Do Not Publish

- Environment files with real credentials
- Database dumps
- Logs
- Payment provider secrets
- SMTP credentials
- CAPTCHA secret keys
- Customer uploads
- Backup archives
- Local helper scripts that create users or administrators

## Recovery Notice

The project was prepared from a recovered backup. Credentials and data found in backups must be treated as exposed until they have been reviewed and rotated.

Recommended rotation targets:

- Laravel application key
- SMTP and mail credentials
- CAPTCHA secret keys
- Database credentials
- Payment provider and API credentials
- Admin and user passwords from the backup

## Repository Split

- Private repository: application source code and internal technical documentation.
- Public repository: sanitized product documentation, changelog and release notes.

Keep the public repository free of source code, private data and implementation-specific secrets.
