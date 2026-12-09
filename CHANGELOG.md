
## v5.0.1 (2026-12-09)

- **Deps:** Update dependencies ([#61](https://github.com/watchexec/clearscreen/pull/61)) - ([d47a5fc](https://github.com/watchexec/clearscreen/commit/d47a5fcc56bbb3b81b430c523d94caf268d7b62a))
- **Deps:** Raise MSRV to 1.85 and lock windows-sys 0.101 ([#62](https://github.com/watchexec/clearscreen/pull/62)) - ([048e59d](https://github.com/watchexec/clearscreen/commit/048e59d957cc0fce4d4a21dc7b489fecf64004e1))

### Unix

- **Bugfix:** Keep the receiver enabled in cooked mode ([#58](https://github.com/watchexec/clearscreen/pull/58)) - ([d12a33d](https://github.com/watchexec/clearscreen/commit/d12a33da71de6e1142dc16af0bf5fbe97cac7825))


## v5.0.0 (2026-10-02)

- **Bugfix:** Keep echo on in the cooked and well-done modes (#50) - ([0e5d12a](https://github.com/watchexec/clearscreen/commit/0e5d12ae7167a738ef8015be14faef0af793f2e9))
- **Deps:** Upgrade nix from 0.31.1 to 0.31.2 (#37) - ([39889ba](https://github.com/watchexec/clearscreen/commit/39889bab8fb2e8a8fad55381de7e600b04125cb5))

### Win

- **Bugfix:** Read the version info the netapi functions actually return (#53) - ([cc70c37](https://github.com/watchexec/clearscreen/commit/cc70c37dde5fbc5e0c72d6fe6f323b1a5f84b529))
- **Feature:** Probe VT support instead of detecting Windows 10 (#54) - ([38a4392](https://github.com/watchexec/clearscreen/commit/38a4392fc2803fe655c5f8ad2a83205f6daf1c66))

## v4.0.6 (2026-03-16)

- **Bugfix:** Support Redox OS (#40) - ([48bb58a](https://github.com/watchexec/clearscreen/commit/48bb58ab60277c63726ce563b15a2104db5781ea))

## v4.0.5 (2026-02-22)

- **Deps:** Upgrade nix and transitives - ([310d148](https://github.com/watchexec/clearscreen/commit/310d148b27e4a5d6a8027e278562d1b85150b3ef))

## v4.0.4 (2026-02-22)

- **Bugfix:** On Windows, we were applying an input flag on the output handle - ([b74c182](https://github.com/watchexec/clearscreen/commit/b74c182b302d9ac5569b45b050714fc7d1ddb550))
- **Bugfix:** Justify all unsafe, and fix a safety buy - ([aa0e2d7](https://github.com/watchexec/clearscreen/commit/aa0e2d7bac2c04ee8081970a9b61a978ec294d6c))
- **Tweak:** Eliminate an iffy unsafe call - ([1341f38](https://github.com/watchexec/clearscreen/commit/1341f3827492df47cd6268d8af633e8863bfb68a))

## v4.0.3 (2026-01-20)

- **Deps:** Upgrade `nix`, allow `windows-sys` >=0.59, <=0.61 (#35) - ([9666a9a](https://github.com/watchexec/clearscreen/commit/9666a9a211170947f829e0ea3cfb447884be08d9))

## v4.0.2 (2025-06-25)

- **Deps:** Upgrade which from 7.0.2 to 8.0.0 (#34) - ([09bc029](https://github.com/watchexec/clearscreen/commit/09bc0299f4c3dee10b3e155a88beafa0f2b82747))

## v4.0.1 (2025-01-05)

- **Deps:** Update MSRV to 1.79 - ([6984714](https://github.com/watchexec/clearscreen/commit/69847147d4deea47808e317d8b5f34b16a616ef2))
- **Deps:** Switch from winapi to windows-sys (#26) - ([a13ea5a](https://github.com/watchexec/clearscreen/commit/a13ea5a6da2163a7f1efa8625f74cf84505c0845))
- **Repo:** Fix changelog format - ([d72ec08](https://github.com/watchexec/clearscreen/commit/d72ec08ad20fd3b32434ed285f062cd5d3e795c0))

## v4.0.0 (2025-01-01)

- **Deps:** Update which to 7.0.0 (#25) - ([207b3a4](https://github.com/watchexec/clearscreen/commit/207b3a4fdf7109faefc699250fb710dcfda18b83))
- **Deps:** Add lockfile to git - ([64180fe](https://github.com/watchexec/clearscreen/commit/64180fe2d7db612633a77337159b020fbac93e68))
- **Deps:** Upgrade thiserror to 2.0.9 - ([2b4b16f](https://github.com/watchexec/clearscreen/commit/2b4b16f6d18fefc2324a36dc4f005c84b5245684))
- **Deps:** Upgrade nix to 0.29.0 - ([556fd47](https://github.com/watchexec/clearscreen/commit/556fd4719a527fac463b6d70ea0539ff72bb0f93))
- **Documentation:** Update wezterm information - ([dd1430a](https://github.com/watchexec/clearscreen/commit/dd1430a5f8d106f4e9d5951e7c1358202c0994d2))
- **Feature:** Support wezterm (#23) - ([4225aae](https://github.com/watchexec/clearscreen/commit/4225aae53a68720072bcaa76edb1e00362684218))
- **Feature:** Decouple public API from dependencies - ([165fe96](https://github.com/watchexec/clearscreen/commit/165fe96b0f6a918d093001b827517c0e65c5dace))
- **Repo:** Replace custom script with cargo-release - ([8835973](https://github.com/watchexec/clearscreen/commit/8835973168a3c422afbcde4f39e1b60b3a87c795))
- **Repo:** Use cliff for changelog - ([0d4fe66](https://github.com/watchexec/clearscreen/commit/0d4fe669f7f4625ea86414d8d18aeab3e3c70fc8))

## v3.0.0 (2024-04-11)

- Update to nix 0.28. ([#21](https://github.com/watchexec/clearscreen/pull/21), thanks [@charliermarsh](https://github.com/charliermarsh))
- Update to which 6. ([#19](https://github.com/watchexec/clearscreen/pull/19))
- Update MSRV to 1.72.

## v2.0.1 (2023-04-04)

## v2.0.0 (2022-12-28)

- Don't use BORS.
- Update dependencies.
- Update to nix 0.26.
- Change MSRV policy to stable-5 supported, and bump MSRV to 1.60.0.
- Handle tmux explicitly ([#9](https://github.com/watchexec/clearscreen/pull/9)).
- Fall back to hardcoded sequence if terminfo is not available ([#9](https://github.com/watchexec/clearscreen/pull/9)).

## v1.0.10 (2022-06-01)

- Use BORS.
- Update to nix 0.24, limit features to only those used ([#6](https://github.com/watchexec/clearscreen/pull/6)).

## v1.0.9 (2021-12-02)

- Change CI test to test Windows 10 detection with a manifested test executable.
- Clarify in documentation the expected behaviour of `is_windows_10()` and what is or not a bug.

## ~~v1.0.8 (2021-12-02)~~ (yanked)

- Stop checking powershell's `PackageManagement` capability as a Win10 check
  ([#5](https://github.com/watchexec/clearscreen/issues/5)).

## v1.0.7 (2021-08-26)

- Flush after E3 sequence in `Terminfo` ([#4](https://github.com/watchexec/clearscreen/issues/4)).

## v1.0.6 (2021-07-22)

- Omit unsupported UTF8 input flag on non-Linux.

## v1.0.5 (2021-07-22)

- Update to nix 0.22.

## v1.0.4 (2021-05-22)

- Fix [#1](https://github.com/watchexec/clearscreen/issues/1): need to flush after writing sequences.

## v1.0.3 (2021-05-08)

- Drop unused `log` dependency.
- Generalise iTerm workaround from 1.0.1 to default behaviour on macOS when the `TERM` starts with
  `xterm` and the terminfo does not have `E3`.
- Hide `WindowsConsoleClear` and `WindowsConsoleBlank` under an undocumented feature as they are
  buggy/do not work as per my testing on Win10. `WindowsVtClear` and `Cls` are sufficient for clear.

## v1.0.2 (2021-04-29)

- Use `VtRis` for Kitty when using its own terminfo.
- Use `VtRis` for SyncTERM, Tess, any rxvt, Zellij, and Zutty.
- Use `XtermClear` for these when using their own terminfo:
  - GNOME Terminal,
  - Konsole,
  - screen,
  - Termite,
  - XFCE4 Terminal.

## v1.0.1 (2021-04-26)

- Use `XtermClear` on iTerm on macOS when `TERM` starts with `xterm`, to work around macOS not
  having the correct terminfo by default.

## v1.0.0 (2021-04-25)

Initial release
