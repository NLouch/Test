# NLouch/Test

Trial site for deploying GitHub Actions to one folder on [niklouch.com](https://niklouch.com):

`public_html/projects/test` → [https://niklouch.com/projects/test/](https://niklouch.com/projects/test/)

Pushes to `main` upload the contents of `site/` over SFTP. The workflow refuses any remote path that does not end with `public_html/projects/test`, so the splash page and the WordPress blog are left alone.

## One-time Hostinger setup

1. In hPanel, open the niklouch.com website and enable **Advanced → SSH Access**. Shared hosting uses port **65002**.
2. Note the SSH/SFTP username. The host is usually the FTP IP from that page, or `ftp.niklouch.com`.
3. Prefer a dedicated deploy key:
   ```bash
   ssh-keygen -t ed25519 -f hostinger-nlouch-test -C "github-actions-nlouch-test" -N ""
   ```
   Add `hostinger-nlouch-test.pub` under **SSH Access → SSH keys**. Keep the private key for the GitHub secret below.
4. In File Manager, confirm the site folder. The remote path is typically one of:
   - `domains/niklouch.com/public_html/projects/test`
   - `/home/YOUR_USERNAME/domains/niklouch.com/public_html/projects/test`

The workflow creates `projects/test` if it is missing.

## GitHub secrets

In [NLouch/Test → Settings → Secrets and variables → Actions](https://github.com/NLouch/Test/settings/secrets/actions), add:

| Secret | Value |
| --- | --- |
| `SFTP_USERNAME` | Hostinger SSH/SFTP username |
| `SFTP_REMOTE_PATH` | Full path ending in `public_html/projects/test` |
| `SFTP_PRIVATE_KEY` | Deploy private key, including the BEGIN/END lines |
| `SFTP_PASSWORD` | Only if you are not using a key. Same as the Hostinger SSH/FTP password |
| `SFTP_HOST` | Optional. Defaults to `ftp.niklouch.com` |
| `SFTP_PORT` | Optional. Defaults to `65002` |

Do not paste these values into chat or commit them.

## Deploy

After the secrets are saved, push to `main` or run **Deploy to projects/test** from the Actions tab.

The first successful run should make [https://niklouch.com/projects/test/](https://niklouch.com/projects/test/) show the trial page.

## Local preview

```bash
python3 -m http.server 4173 --directory site
```
