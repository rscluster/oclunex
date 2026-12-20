name: Oclunex Release

on:
  pull_request:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    name: Build (${{ matrix.os }})
    runs-on: ${{ matrix.os }}

    strategy:
      fail-fast: false
      matrix:
        os:
          - ubuntu-latest
          - windows-latest
          - macos-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7
        with:
          persist-credentials: false

      - name: Install Rust
        run: rustup toolchain install stable --profile minimal

      - name: Build release binary
        run: cargo +stable build --release --locked --all-features --bin oclunex

      - name: Validate publication
        if: runner.os == 'Linux'
        run: cargo +stable publish --locked --dry-run

      - name: Package binary
        shell: bash
        run: |
          binary="oclunex"
          if [[ "$RUNNER_OS" == "Windows" ]]; then
            binary="oclunex.exe"
          fi
          mkdir -p package
          cp "target/release/$binary" package/
          cp LICENSE NOTICE README.md package/
          tar -czf "oclunex-${RUNNER_OS}-${RUNNER_ARCH}.tar.gz" -C package .

      - name: Upload binary
        uses: actions/upload-artifact@v4
        with:
          name: oclunex-${{ runner.os }}-${{ runner.arch }}
          path: oclunex-*.tar.gz
          if-no-files-found: error
          retention-days: 7

  publish:
    name: Publish to crates.io
    needs: build
    if: github.event_name == 'workflow_dispatch' && github.ref == 'refs/heads/main' && github.repository == 'rscluster/oclunex'
    runs-on: ubuntu-latest
    environment: crates-io

    permissions:
      contents: read
      id-token: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7
        with:
          persist-credentials: false

      - name: Install Rust
        run: rustup toolchain install stable --profile minimal

      - name: Authenticate with crates.io
        id: auth
        uses: rust-lang/crates-io-auth-action@v1

      - name: Publish package
        run: cargo +stable publish --locked
        env:
          CARGO_REGISTRY_TOKEN: ${{ steps.auth.outputs.token }}

  release:
    name: Create GitHub release
    needs: publish
    runs-on: ubuntu-latest

    permissions:
      contents: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7
        with:
          persist-credentials: false

      - name: Download binaries
        uses: actions/download-artifact@v4
        with:
          path: dist
          merge-multiple: true

      - name: Generate checksums
        run: |
          cd dist
          sha256sum *.tar.gz > SHA256SUMS

      - name: Create release
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          VERSION=$(python3 -c 'import tomllib; print(tomllib.load(open("Cargo.toml","rb"))["package"]["version"])')
          gh release create "v${VERSION}" dist/* \
            --target "$GITHUB_SHA" \
            --title "Oclunex v${VERSION}" \
            --generate-notes
