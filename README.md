# software-projects

Standalone tools and small projects. Each project lives in its own folder under `projects/`, with its own README, docs, scripts, license notes and releases.

Android ROM, kernel and device work lives in a separate repo: [android-dev-lab](https://github.com/aknowna/android-dev-lab).

## Projects

| Project | What it is | Platform | Status |
|---|---|---|---|
| [phone-pentest-kit](projects/phone-pentest-kit/) | Turn a rooted Android phone into a portable security-testing box: Kali NetHunter chroot, offline package installs over adb, SSH over USB, chroot backup, and USB Wi-Fi drivers for monitor mode | Rooted arm64 Android + Windows PC | ✅ working, tested on one phone |

## Repository layout

```
projects/
  <project>/
    README.md        what it does, status, requirements, quick start, layout
    docs/            how-tos
    scripts/         grouped by where they run (windows/, chroot/, linux/ …)
    drivers/ …       any extra parts, each with its own README
_template/           copy this to start a new project
.github/             issue templates
```

## Conventions

- **One project per folder**, self-contained: nothing in one project depends on another.
- **Every project README** has the same sections: *What it is*, *Status*, *Requirements*, *Quick start*, *Layout*, *License*. Copy [_template](_template/).
- **Scripts never hard-code personal paths, serials or keys.** They take them from environment variables (for example `ANDROID_SERIAL`, `ADB`, `PYTHON`) or find tools on `PATH`.
- **Releases** are tagged `<project>-v<version>` (for example `phone-pentest-kit-mt76-v1.0`), with SHA-256 sums.
- **Scope:** only for testing systems you own or are authorised to test.

## License

MIT (see [LICENSE](LICENSE)) unless a project folder says otherwise. Kernel modules and anything derived from the Linux kernel are GPL-2.0-only.
