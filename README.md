# secbuildon-releases

Prebuilt binary releases for [Secbuildon](https://secbuildon.example.com), a
Linux server-security agent.

This repository contains **compiled binaries only** — no source code.
Secbuildon's source is closed and lives in a private repository; this repo
exists solely so `install.sh` and `secbuildon-web`'s `/download` endpoint can
fetch release archives without requiring an auth token, the same way a
closed-source CLI installer works.

## Verifying a download

Every release includes a `checksums.txt`:

```bash
sha256sum -c checksums.txt
```

## Support

support@secbuildon.example
