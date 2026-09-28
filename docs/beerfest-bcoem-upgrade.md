# Beerfest BCOE&M Upgrade Runbook

This runbook covers upgrades of the Beerfest BCOE&M installation at
`https://beerfest.melbournebrewers.org/` on the Lightsail instance with public
IP `3.24.8.103`.

The server has a deployment helper installed at:

```text
/home/bitnami/deploy-bcoem.sh
```

The helper downloads an official GitHub release into a staging directory,
checks the PHP syntax, backs up the live files and database, preserves
Beerfest-specific data, switches the application tree, and checks that HTTPS
responds. Database migrations are deliberately completed through BCOE&M's
normal administrator UI.

## What the helper preserves

The following are copied from the live installation into each new release:

- `site/config.php`
- `site/config.mail.php`
- `user_images/`
- `user_docs/`
- `user_temp/`
- `mods/`
- `results/`
- `summer/`
- `img/`
- `templates/`
- `503.html`

Everything else comes from a clean release archive. This avoids retaining
obsolete PHP files from previous versions.

Never commit or upload the live `site/config.php` or `site/config.mail.php` to
GitHub. They may contain credentials.

## 1. Find the current production release

Use the GitHub Releases page, not a search-engine result:

<https://github.com/geoffhumphrey/brewcompetitiononlineentry/releases/latest>

Record the exact release tag. For example, the September 2026 production tag
was:

```text
v3.1.0-09142026
```

If GitHub CLI is available locally, the same information can be retrieved with:

```powershell
gh release view --repo geoffhumphrey/brewcompetitiononlineentry `
  --json tagName,name,publishedAt,url
```

Do not deploy `master` to production. Use an official, non-prerelease tag.

## 2. Connect to the server

The easiest method is **Lightsail → Beerfest instance → Connect using SSH**.

For local SSH, use the Lightsail key stored on your computer:

```powershell
ssh -i "C:\path\to\LightsailKey.pem" bitnami@3.24.8.103
```

Do not copy the private key onto the server or into a repository.

## 3. Run preflight checks

```bash
sudo /home/bitnami/deploy-bcoem.sh status
sudo /opt/bitnami/ctlscript.sh status
df -h /opt/bitnami/apache/htdocs
```

Before continuing, confirm:

- `Pending deployment` is `none`.
- Apache, MariaDB, and PHP-FPM are running.
- There is enough free space for another application archive and database
  backup. Allow at least 1 GB; more is preferable.

If a pending deployment is listed, do not prepare another release until the
existing one has been understood, activated, or deliberately discarded.

## 4. Prepare the release

Replace `<release-tag>` with the exact GitHub tag:

```bash
sudo /home/bitnami/deploy-bcoem.sh prepare <release-tag>
```

Example:

```bash
sudo /home/bitnami/deploy-bcoem.sh prepare v3.1.0-09142026
```

Preparation does **not** modify the running website. It:

1. downloads the tagged source archive from GitHub;
2. applies any reviewed patch files stored under
   `/home/bitnami/bcoem-patches/<release-tag>/`;
3. checks that expected application files exist;
4. runs `php -l` against every PHP file; and
5. records the staged release as pending.

The final output should say that the requested BCOE&M version was prepared and
that no live files were changed.

If syntax checking or download validation fails, do not activate the release.
The existing site remains live.

## 5. Activate the prepared release

Activation briefly stops Apache while it creates consistent backups and
switches application directories:

```bash
sudo /home/bitnami/deploy-bcoem.sh activate
```

Normally this takes around one minute on the current Lightsail plan. The script
will:

1. stop Apache;
2. create and validate a compressed application backup;
3. create and validate a compressed MariaDB backup;
4. merge the persistent Beerfest files into the staged release;
5. retain the old application directory as a rollback tree;
6. start Apache;
7. wait for the HTTPS site to respond; and
8. automatically restore the old application tree if the health check fails.

Save the `Backup` and `Rollback tree` paths printed at the end.

## 6. Run the BCOE&M database update

Open:

<https://beerfest.melbournebrewers.org/update.php>

Then:

1. refresh the page so it reflects the new code version;
2. log in as a top-level administrator;
3. review the source and target versions;
4. choose **Begin the Update**;
5. confirm the update when prompted; and
6. wait for the completion summary before leaving the page.

If the page reports that no database updates are necessary, continue with the
verification checks.

## 7. Verify the upgraded site

Check all of the following:

- The home page loads over HTTPS.
- The footer reports the expected BCOE&M version.
- Administrator login works.
- The update page reports that the installation is current.
- Existing uploaded images and documents are available.
- Custom Beerfest modules and historical results are visible.
- The current results PDF loads.
- Admin → Preferences → Email can send a test email.

Also check the services and deployment state:

```bash
sudo /opt/bitnami/ctlscript.sh status
sudo /home/bitnami/deploy-bcoem.sh status
```

The deployment status should show the new live version and no pending
deployment.

## Backups and rollback

Backups are stored under:

```text
/opt/bitnami/backups/bcoem/
```

Each successful activation creates:

- `webroot.tar.gz` — complete pre-upgrade application tree;
- `database.sql.gz` — pre-upgrade MariaDB dump;
- `SHA256SUMS` — checksums for both archives; and
- `metadata` — release and rollback information.

The previous unpacked application tree is retained under a timestamped path
similar to:

```text
/opt/bitnami/apache/htdocs.previous-YYYYMMDDTHHMMSSZ
```

Do not delete the newest backup or rollback tree until the application,
database migration, login, email, uploads, and results have all been tested.

### Before a database migration

The activation helper automatically restores the prior application tree when
its HTTP health check fails. If a problem is discovered after activation but
before running `/update.php`, the timestamped rollback tree can be switched
back with Apache stopped.

### After a database migration

Application files and database schema/data must be rolled back as a matching
pair. Restoring only the old files can leave them incompatible with the newer
database. A database restore is destructive and is intentionally not automated
by the current helper. Use the matching `webroot.tar.gz` and `database.sql.gz`,
and take an additional snapshot of the failed state before restoring anything.

## Normal upgrade command summary

```bash
sudo /home/bitnami/deploy-bcoem.sh status
sudo /home/bitnami/deploy-bcoem.sh prepare <release-tag>
sudo /home/bitnami/deploy-bcoem.sh activate
```

Then complete `/update.php` and run the verification checklist.

## Current limitations

The helper is specific to the Beerfest Lightsail server. It currently:

- requires the release tag to be supplied manually;
- trusts the GitHub HTTPS download but does not verify a publisher signature;
- uses server-specific Bitnami paths and the Beerfest hostname;
- performs only syntax and HTTP health checks, not a complete functional test;
- does not run the administrator database migration automatically;
- does not automatically prune old backups or rollback trees; and
- cannot automatically undo a completed database migration.

These are the main areas that would need to be addressed before turning the
helper into a general BCOE&M UI feature.
