# Security baseline

- The first owner account must be bootstrapped through a one-time setup flow, not public registration.
- Public registration must never be able to assign OWNER or ADMIN roles.
- OWNER cannot be deleted, demoted, or reassigned through ordinary admin APIs.
- Enforce authorization on the server for every mutation; hiding UI controls is not security.
- Store password hashes only; never log passwords, bot tokens, or session secrets.
- Keep production secrets outside source control.
- Require a recovery procedure and tested database backups before production launch.

The owner identity and recovery channel must be verified before production authentication is enabled.
