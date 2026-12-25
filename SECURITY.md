# Security policy

## Reporting a vulnerability

Please **do not open a public issue** for a security problem.

Report it privately instead: go to the **Security** tab of this repository and press **Report a vulnerability**. Only the maintainer can see the report. Please include:

- the Helon version (Help → About),
- what an attacker could do, and from where (the same computer, the lighting network, the internet, a show file),
- the steps to reproduce it.

You will get an answer within a week. Fixes ship as a normal update. Copies on Windows download it by themselves, and copies on a Mac say that it is out.

## Supported versions

Only the latest release gets security fixes. Keep the automatic update check on (Settings → General → Updates). On a Mac, install the new version when Helon says it is out.

## Verifying a download

Download Helon only from this repository's [releases page](https://github.com/iankinkade/helon/releases). Each release has a `SHA256SUMS.txt` file. To check a download on Windows, run this in PowerShell:

```powershell
Get-FileHash .\Helon-Setup-1.5.1.exe -Algorithm SHA256
```

On a Mac, run this in Terminal (use `x64` for an Intel Mac):

```sh
shasum -a 256 Helon-1.5.1-arm64.dmg
```

The hash must match the one in `SHA256SUMS.txt`. Releases on this repository are immutable: once published, their files and tag can't be changed.

The built-in updater checks every download against the SHA-512 hash published with the release before it installs anything.

## Running Helon safely

- The **phone remote**, **OSC**, and **DMX input** listen on the network. Keep them on a network only your crew uses, set an access code for the remote, and fill in **Accept from** for OSC and DMX input.
- Show files from other people can link songs, videos, and models by path. Helon only opens files on network shares you have chosen yourself.
