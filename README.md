# Rusty Builder

A Rust project template demonstrating automated multi-platform builds using GitHub Actions.

## Purpose

This project serves as a starting point for Rust applications that need to be built and distributed across multiple platforms. It includes pre-configured GitHub Actions workflows that automatically build binaries for Linux, Windows, and macOS (both Intel and Apple Silicon).

## Features

- Simple "Hello World" Rust application
- Automated builds for multiple platforms:
  - Linux x86_64
  - Linux ARM64 (aarch64)
  - Windows x86_64
  - macOS Intel (x86_64)
  - macOS Apple Silicon (ARM64)
- Continuous Integration on every push/pull request
- Automated release creation with downloadable binaries

## How It Works

### Build Workflow
The `build.yml` workflow runs on every push and pull request to the main branch. It:
- Builds the project on all target platforms
- Runs tests to ensure everything works
- Uploads build artifacts for inspection

### Release Workflow
The `release.yml` workflow triggers when you push a version tag (e.g., `v1.0.0`). It:
- Builds release binaries for all platforms
- Creates a GitHub Release
- Attaches all binaries as downloadable assets

## Using This Template

### For Your Own Project

1. Click "Use this template" on GitHub or fork this repository
2. Clone your new repository
3. Modify `src/main.rs` with your own code
4. Update `Cargo.toml` with your project name and details
5. Push your changes - GitHub Actions will automatically build and test

### Creating a Release

1. Commit all your changes
2. Create and push a version tag:
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```
3. GitHub Actions will automatically create a release with binaries for all platforms

### Downloading Binaries

Users can download pre-built binaries from the [Releases](../../releases) page:
- `rusty-builder-linux-x86_64` - for Linux x86_64
- `rusty-builder-linux-aarch64` - for Linux ARM64
- `rusty-builder-windows-x86_64.exe` - for Windows
- `rusty-builder-macos-x86_64` - for Intel Macs
- `rusty-builder-macos-aarch64` - for Apple Silicon Macs

## Building Locally

```bash
# Clone the repository
git clone <your-repo-url>
cd rusty-builder

# Build
cargo build --release

# Run
cargo run
```

## Requirements

- Rust 2024 edition or later
- GitHub account (for automated builds)

## License

This is a template project - use it however you'd like!
