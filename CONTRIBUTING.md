# Contributing to Vitro

请将 PR 提交到 [Vitro桌面](https://github.com/shiyi-0x7f/vitro-desktop) 的 `main` 分支。中英文均可。涉及账户簿时请使用模拟数据。

Vitro is an independently maintained fork of [Atrium Desktop](https://github.com/wynter-yaxley/atrium-desktop). We welcome contributions in English or Chinese, especially:

- **Reports from other machines**: stable Windows 11 builds, multiple monitors, HDR, high refresh rates, desktop icons enabled, AMD/NVIDIA-only systems. Describe what you saw and share only relevant, redacted log excerpts.
- **Design review**: the design language is in [docs/DESIGN.md](docs/DESIGN.md).
- **Compatibility reports** for tray icons, task grouping and Show Desktop behaviour with specific applications.

## Ground rules

- Vitro must never require disabling security features, replacing system files, injecting into Explorer or DWM, or killing Explorer. Proposals that depend on these will not be merged into the core.
- Prefer public, documented Windows APIs. If an undocumented behaviour is unavoidable, isolate it behind a compatibility module and explain it in the pull request.
- Report results honestly: a test is `PASS`, `FAIL` or `SKIP`. Missing hardware is a skip, not "should work".
- Do not commit screenshots or data that show other people's windows, notifications or personal content. Use synthetic data for the AI Account Book. Keep real account files, backups, crash dumps and sign-in details out of the repository and PR discussion.

## Architecture at a glance

- **Native core (`native/core/`)**: strictly one-way layers enforced by `tools/lint.ps1` (no include cycles):
  - **`base/`** provides logging, crash capture, data directory and development-mode handling, generated product constants, and common helpers. It may not include other layers of `native/core/`.
  - **`config/`** owns settings, persistence, generated settings contracts, and localization. It may use `base/`. Keep WinRT JSON dependencies in implementation files.
  - **`ipc/`** provides named-pipe transport in `pipe_io.h` and cross-process window commands in `host_commands.h`. Access to the transport does not grant access to host commands. Keep system callbacks and process-local messages in `host_messages.h`.
  - **`render/`** (DirectX/D2D glass, backdrop capture, `CapturePolicy`) and **`shell/`** (task model, tray, displays, system status) — independent siblings; neither includes the other.
  - **`ui/`** (popups, control center, stage manager) — builds on `base/`, `config/`, `render/`, `shell/`, and `accounts/`.
  - **`services/`** coordinates the lifecycle and settings pipes, snapshots, and desktop workspaces. Only the lifecycle server may use `ipc/host_commands.h` within this layer. Services may use UI models, while `ui/` must not include service headers. Within `services/`, only the three settings server implementations may include `host_messages.h`.
  - **`app/`** owns the process entry point and coordinates startup, shutdown and host events. Keep shared crash capture in `base/` so the bar can report render stalls without depending on `app/`.
- The native settings center lives in `native/core/ui/settings/`. Open it with `Vitro.exe --settings`.
- Edit `schema/settings.schema.json` and run `python tools/SchemaGen` (Python 3.10+) to regenerate native settings and documentation. The `doc` field supplies the key description in `docs/SETTINGS-PROTOCOL.md`. Handle custom keys in `native/core/config/settings.{h,cpp}`. Add controls to the native settings center.
- Update `locales/*.json` when adding UI strings. The localization check verifies completeness and format specifiers.

## Local checks

Run these from the repository root before opening a pull request:

```powershell
# Build core, Settings, tests, and EXE installer (requires Inno Setup 6)
./tools/build.ps1 -Tests -Ninja

# Native unit tests & settings / localization checks
ctest --test-dir native/build/win-x64 --output-on-failure --timeout 60
python tools/SchemaGen --check
python tools/tests/test_resources.py
./tools/check-localization.ps1
./tools/tests/check-localization.tests.ps1

# Lint & script checks (add -Base origin/main for PR diffs)
./tools/lint.ps1 -Tidy -BuildDir native/build/win-x64
./tools/tests/lint.tests.ps1
```

If your change touches `Uninstall.ps1`, or packaging scripts, also run:

```powershell
./tools/tests/installer-upgrade.tests.ps1
./tools/tests/uninstall.tests.ps1
./tools/tests/verify-package.tests.ps1 -CandidateZipPath <zip> -RequireRealPackage
```

## Pull requests

1. Start from the latest `main` of [shiyi-0x7f/vitro-desktop](https://github.com/shiyi-0x7f/vitro-desktop). Check the base repository when opening a PR from a fork. GitHub may suggest the original project.
2. Target `shiyi-0x7f/vitro-desktop:main` and keep the change focused. A draft PR is a good place to discuss larger changes. An issue is optional.
3. Use the [PR template](.github/pull_request_template.md). Include relevant test commands and results. For documentation changes, check the links and examples. For desktop changes, include the Windows build and what you tried.
4. If the change affects storage or packaging, explain how an existing installation upgrades, how to roll back, and what happens to local data. For a release build, verify `dist/Vitro-<version>-win-x64-Setup.exe` on a clean Windows runner with `tools/installer/test.ps1`.

Documents under `docs/` are currently written in Chinese; English contributions and translations are welcome.

## Contributor License Agreement (CLA) / 贡献者许可协议

Because Vitro is dual-licensed under [GNU AGPL-3.0](LICENSE) and a commercial license, any contribution (code, documentation, translations, or original assets) submitted via pull request, issue, or patch is subject to the following terms:

- By contributing you agree that your contributions are licensed under the project's [GNU Affero General Public License v3.0](LICENSE), and—while retaining copyright to your own work—you grant the maintainer (拾壹0x7f / shiyi-0x7f) a perpetual, worldwide, non-exclusive, royalty-free, irrevocable and sublicensable copyright and patent license to also use, modify, distribute, and relicense your contributions under other terms, including commercial or closed-source licenses.
- You confirm that your contribution is your original work (or properly licensed for this grant), does not infringe any third-party copyright, trademark, or trade secret, and that you have the authority to make this grant (including employer approval where applicable).

由于 Vitro 桌面采用 [GNU AGPL-3.0](LICENSE) 与商业授权双许可，通过 Pull Request、Issue 或补丁提交的任何贡献（包括代码、文档、翻译或原创素材）均适用以下条款：

- 提交贡献即表示你同意将贡献按本项目的 [GNU AGPL-3.0](LICENSE) 许可发布，并在保留自身著作权的前提下，向项目维护者（拾壹0x7f / shiyi-0x7f）授予一项永久、全球性、非独占、免版税、不可撤销且可再许可的著作权与专利许可，允许维护者在商业版本、闭源版本或独立商业授权协议中使用、修改、分发和再许可你的贡献。
- 你确认所提交内容为本人原创（或已取得作出上述授权所需的合法许可），不侵犯任何第三方的著作权、商标权或商业秘密，且你有权作出该授权（如涉及职务作品，已取得所在单位同意）。
