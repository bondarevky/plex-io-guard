# Plex IO Guard — public distribution

This repository is the public distribution surface for the native Plex IO Guard
Unraid plugin. It contains release assets and stable/testing channel pointers.
The private source repository is `bondarevky/plex-io-guard-private`, with default
branch `dev`. Source history and credentials are kept separately.

## Channels

Use a channel once its PLG and matching `channel.json` have been published on
`main`. See the [testing channel manifest](https://github.com/bondarevky/plex-io-guard/blob/main/testing/channel.json)
for the version offered by testing. A release can be present in testing before a stable channel exists.

| Channel | Native Plugin Manager URL |
| --- | --- |
| stable | `https://raw.githubusercontent.com/bondarevky/plex-io-guard/main/stable/plex-io-guard.plg` |
| testing | `https://raw.githubusercontent.com/bondarevky/plex-io-guard/main/testing/plex-io-guard.plg` |

Stable selects published ordinary releases. Testing selects the newest published
ordinary release or prerelease by source version. Draft and check builds are
excluded. Both channels use plugin identity and basename `plex-io-guard` /
`plex-io-guard.plg` and download the same immutable TXZ for a given version.

## Installation and updates

Check your installed version against the selected channel's `channel.json`.
For a first installation with no running Guard controller, stop the Unraid
array and wait for it to unmount. An update from a running, reachable Guard
controller can keep the array started: the installer stops Guard's services
and verifies their shutdown before replacing the package.

Use the selected URL in Unraid Plugins → Install Plugin, or run this command as
root in the Unraid terminal to install from testing:

```sh
plugin install https://raw.githubusercontent.com/bondarevky/plex-io-guard/main/testing/plex-io-guard.plg
```

The same command installs a newer version or moves a compatible offline
installation to the channel. Keep the basename `plex-io-guard.plg`. A
same-version channel switch requires `forced` after the URL; an ordinary
upgrade to a newer version does not. The Guard updater still rejects an ordinary
downgrade. Do not remove the plugin or repeat enrollment to switch channels.

After Plugin Manager reports success, check the following:

- The saved PLG at `/boot/config/plugins/plex-io-guard.plg` contains the selected
  channel's `pluginURL`. Keep the matching TXZ in
  `/boot/config/plugins/plex-io-guard/`. Plugin Manager / CA Auto Update owns
  subsequent update checks and scheduling.
- With the array started, run `/usr/local/libexec/plex-io-guard/plex-io-guard-host status`
  to check the running version and state. Run
  `/usr/local/libexec/plex-io-guard/plex-io-guard-host config status` for
  `runtime_ready` and the configuration transaction phase. On a first
  installation the default is dry-run; enter credentials in Settings → Plex IO Guard.
- On reboot, Plugin Manager may run before Unraid knows the array state.
  A matching saved channel PLG, cached package and receipt from the preceding
  installation can restore that same release to RAM. A successful
  `boot_package_commit` with `waiting_for_startup_event` confirms package
  restoration; check runtime status separately after the array starts.
  An offline PLG generated without a TXZ `FILE/SHA256` entry cannot perform
  this early restore.

Ordinary updates preserve configuration, enrollment and recovery journals.
If an update fails, retain the exact target PLG, TXZ and diagnostics. Inspect
the failing phase before retrying the same target: a moving channel URL can
already point to a different release. Do not delete locks, receipts or journals
to force the replacement.

## Assets and trust

Each release contains its TXZ, three PLGs, release.json, distribution.json and
SHA256SUMS. The channel PLGs pin the immutable archive URL and hash. Feed pointers are advanced
only after all assets can be downloaded anonymously and verified. A later older
publish does not roll back a newer channel. A checksum validates bytes; it does
not prove live acceptance on a particular Unraid host.

No GitHub credentials are needed or stored in the installed plugin. This
repository must contain no private source history, user configurations or secrets.
