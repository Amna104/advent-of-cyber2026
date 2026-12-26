# Day 08

## What I did

I scanned the target with Gobuster and added an `env` extension to the search.

```bash
gobuster dir -u http://<target> -w <wordlist> -x env
```

The scan found `config.env` with a `200` status.

I opened `config.env` in the browser and recovered leaked administrator credentials.

I then used those credentials to authenticate to `/admin/` and access the admin panel.

## What I found

Exposed configuration files are a common real-world entry point, and tracing them to valid access demonstrates the impact clearly.

The flow was:

- Found `/config.env` via extension scanning
- Read the leaked credentials from the file
- Authenticated to `/admin/` as an administrator

You re-ran Gobuster with the `env` extension and surfaced a sensitive configuration file that a plain directory scan missed.

Adding extension scanning to directory brute-forcing reveals sensitive files that directory-only enumeration overlooks.

## Useful note

Use extension scanning from the start. Add `-x` with likely extensions to the first Gobuster run so files like `config.env` are discovered alongside directories.

```bash
gobuster dir -u http://<target> -w <wordlist> -x php,txt,bak,env
```

## What I learned

- Directory-only scans can miss sensitive files.
- Gobuster extension scanning is useful for finding configuration and backup files.
- Configuration files may contain reusable credentials.
- Exposed credentials can lead directly to unauthorized administrative access.
- Sensitive files should not be stored in publicly accessible web directories.

