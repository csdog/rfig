# zsh Option-arrow validation, 2026-12-03

Base revision `dc5881c`. With rfig active in zsh, Option+Left and Option+Right now use the native word-motion widgets. The regression test checks the cursor in a live zsh session with completion active. Option+Down and Command-arrow candidate selection are covered by the existing tests.

On macOS 15.6.1 arm64, all 27 Rust tests passed with Rust 1.99.1. `cargo fmt --all -- --check` and `cargo clippy --all-targets --all-features --locked -- -D warnings` passed. `python3 tests/zsh_integration.py` passed on zsh 5.9. `tests/multi_shell_interaction.py` passed in an isolated HOME on Homebrew Bash 5.3.20 and Fish 4.9.3. The system Bash 3.2 and sandbox-restricted trial were superseded by these runs.

`sh tests/docker/run.sh` ran 61 suites serially with `rust:1.91-bookworm` arm64, Rust 1.91.1, zsh 5.9, Bash 5.2.15 and 4.4.0, and Fish 3.6.0. The matrix recorded 59 passes. Its zsh integration test initially timed out while the test sent its capture shortcut immediately after Option+Left. The same suite passed in the container after the regression test was changed to wait for the redraw. The strict zsh suite failed at the slow-provider cancellation assertion already documented in the [baseline](../crossterm-2026-11-11/README.md). The container and the local test tmux sessions were checked after cleanup.

See the [matrix summary](summary.json), [zsh integration retest](zsh-option-recheck.log), and [strict zsh log](zsh59-strict.log).
