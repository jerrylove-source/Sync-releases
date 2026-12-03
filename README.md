# Sync releases

Installers for Sync, which keeps folders in sync through your own drive, NAS or S3-compatible
bucket, and the update feed that installed copies read. This repository holds releases only;
there is no source here.

To install, download `Sync-<version>-x64.msi` from the newest release and run it. It installs
for you alone, with no administrator rights. Once installed, Sync checks for new versions itself
and installs them in place (Settings → Updates).

Each release's `latest.json` is signed with Sync's release key, and installed copies refuse any
update that isn't. The installer itself isn't code-signed, so the first time Windows may say
"Windows protected your PC": choose More info → Run anyway.
