# Contributing to `@asteng88` Projects

Thank you for your interest in contributing! Whether you are fixing a bug, adding support for new retro hardware, improving cross-platform packaging, or clarifying documentation, your help is genuinely appreciated.

## Ways to Contribute

- **Report bugs** using the repository's Issue form (please include OS, version, and reproduction steps).
- **Suggest features or hardware improvements** via **GitHub Discussions** or a Feature Request issue.
- **Test releases** on Windows, Linux (Fedora / Arch / Omarchy / Ubuntu), macOS, or real 8-bit hardware and share feedback.
- **Submit pull requests** for bug fixes, docs, tests, or new features.

## Pull Request Workflow

1. **Discuss larger changes first** in an Issue or Discussion so we align on approach before you invest heavy effort.
2. **Fork & branch** from the repository's default branch (`main`):
   ```bash
   git checkout -b feat/short-description
   ```
3. **Keep changes focused** and follow the repository's existing formatting and conventions:
   - **Rust:** `cargo fmt --check`, `cargo clippy`, `cargo test`
   - **Python:** `uv run pytest` (or the repo's documented test runner)
   - **C++ / Qt:** follow the repo's build/test instructions in `README.md`
4. **Open a Pull Request** describing *what* changed, *why*, and *how you tested it* (screenshots or short GIFs are hugely helpful for UI changes!).

## Community Standards

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md) in all issues, discussions, and pull requests.
