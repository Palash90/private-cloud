# `/dav/` — phone photo backup endpoint

WebDAV upload endpoint for Polu's Cloud Sync (the Android app):
`https://home.palashkantikundu.in/dav/` → SFTPGo on the Pi's HDD.

Documented in PART-7 of the blog series (`site-assets/blogs/building-cloud`).

## Request path

```
phone ──HTTPS──> GCP nginx (TLS termination, 443 only)
                    │  WireGuard (10.66.66.0/24)
                    ▼
                 blr-pi nginx ──/dav/──> SFTPGo WebDAV 127.0.0.1:10080
                                            │
                                            ▼
                             /mnt/hdd/Data/backup/<user>/
```

- GCP has **no `/dav/` location**: `location /` proxies everything to the
  `home_backend` upstream (blr-pi primary, bwn-pi backup), and the
  server-level upload directives in `gcp-nginx-home.conf` cover `/dav/`
  ("no limit for everyone" — only this vhost takes big payloads).
- blr-pi nginx forwards `/dav/` to SFTPGo on localhost; SFTPGo's WebDAV
  `prefix` is `/dav`, so the path lines up end-to-end.
- SFTPGo bindings are locked down in `sftpgo.env`: WebAdmin on the
  WireGuard address only, WebDAV on localhost only, SFTP/FTP off.

## Files

| File | Lives at | Notes |
|---|---|---|
| `gcp-nginx-home.conf` | GCP nginx, the `home.palashkantikundu.in` 443 vhost | Verbatim live copy (26 Dec). Upload tuning is server-level. |
| `blr-pi-nginx-dav.conf` | blr-pi `/etc/nginx/sites-available/home`, inside the 443 server block | Verbatim live copy (26 Dec). |
| `sftpgo.env` | blr-pi `/etc/sftpgo/sftpgo.env` | Root-owned on the Pi; repo copy reconstructed from the blog + verified via `ss` listeners — diff against `sudo cat` before trusting. |

## Gotchas (learned the hard way — see PART-7 Step 2)

- **Do not add `include proxy_params;` to the `/dav/` location.** It sets
  `Host $proxy_host`; together with the explicit `proxy_set_header Host
  $host` the upstream receives two Host headers, and Go's HTTP parser
  rejects the request with a bare `400 Bad Request` (no matching `webdavd`
  line in the SFTPGo journal). Headers are set exactly once, explicitly.
- **`proxy_pass` carries no URI part** on purpose: the full path
  (`/dav/...`) must reach SFTPGo so its `/dav` prefix matches end-to-end.
- **Config edits need a reload**: `sudo nginx -t && sudo systemctl reload
  nginx`. Verify what is *actually* loaded with `sudo nginx -T | grep ...`.
- SFTPGo user permissions still include `delete`/`rename` for the pilot;
  the design rule is that the phone never deletes Pi copies — tighten
  before real backup traffic (PART-7 carried-forward items).

## Status (26 Dec)

- blr-pi: piloted and verified end-to-end (upload + download over the full
  public chain; first multi-MB photo landed on the HDD).
- bwn-pi: SFTPGo + local `/dav/` leg not yet installed.
- Syncthing pi↔pi replication: not yet set up.