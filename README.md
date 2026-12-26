# terminus-ipa-build

Builds unsigned IPAs of [Revealer-team/Terminus](https://github.com/Revealer-team/Terminus)
(kernel read/write primitive for iOS 27.0–27.2.1) with GitHub Actions,
so they can be signed and installed with SideStore / SideKite / AltStore.

## How to build

1. Open the **Actions** tab → **Build unsigned Terminus IPA** → **Run workflow**.
   Optionally specify an upstream branch/tag/commit (default: `main`).
2. When the run finishes, download the `terminus-unsigned-ipa-<commit>` artifact.
   It contains:
   - `Terminus-unsigned-<commit>.ipa` — kernel R/W test app ("RUN TESTS").
     Exact machine/build profiles only; includes iPhone 18 Pro and
     iPhone SE (2nd gen) on iOS 27.0.1 (24A446).
   - `TerminusDemo-unsigned-<commit>.ipa` — SpringBoard RemoteCall demo.
     Only runs on iPhone SE (2nd gen) iOS 27.2.1 and iPhone Duo iOS 27.1.
   - `SHA256SUMS.txt`
3. Sign the IPA with your usual signer and install.

## Notes

- Builds use the `xcode-27` runner image (iOS 27 deployment target)
  and `ARCHS=arm64e`, unsigned (`CODE_SIGNING_ALLOWED=NO`).
- This is a kernel exploit test app, not a jailbreak. A failed run can
  kernel-panic and reboot the device. First run downloads the exact-build
  kernelcache from Apple's firmware CDN, so it needs network access.
- Upstream is GPL-3.0; this repo only contains the build workflow.

Built with Muse feat.Garnet.
