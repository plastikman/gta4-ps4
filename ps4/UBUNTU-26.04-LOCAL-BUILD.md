# Reproducing the PS4 build on Ubuntu 26.04

Community reproduction, 2026-12-01. Upstream: `plastikman/gta4-ps4`, branch `ps4-port`, tag `v0.0.1`, commit `d73f8f547831424b265e9ca98dba29c935694d74`. This records one successful local build and package validation, not a claim of byte-identical reproduction or gameplay compatibility.

## Host and tools

- Ubuntu 26.04 LTS, x86-64; Intel Core i5-13420H, 8 GB installed RAM (6.9 GiB reported usable).
- CMake 4.2.3, Ninja 1.13.2, NASM 3.01, Python 3.14.4. Clang 19 was selected for the build via PATH; the host also had Clang 21.1.8. Exact post-install Clang version was not captured in the shared output.
- 105 GB free before building; 12 GiB swap. The recursive checkout occupied 16 GB. Build with one job on this host. Exact elapsed build time was not recorded.
- Git, curl, tar, dpkg-deb, sha256sum, .NET, LLD and standard development tools were present.

The following commands reconstruct the observed workflow using portable local paths. They have not been re-run in a second clean environment. Run each block only if the preceding block succeeds.

## 1. Checkout and host dependencies

```bash
sudo apt update
sudo apt install -y build-essential cmake ninja-build nasm python3 \
  git curl unzip pkg-config clang-19 lld-19 llvm-19 glslang-tools
export ROOT="$HOME/Projetos/LibertyPS4"
mkdir -p "$ROOT"/{sdk,deps,build,logs,output}
cd "$ROOT"
git clone --recursive https://github.com/plastikman/gta4-ps4.git
cd gta4-ps4
git checkout --detach d73f8f547831424b265e9ca98dba29c935694d74
git submodule update --init --recursive
export PATH="/usr/lib/llvm-19/bin:$PATH"
```

A full recursive clone was tested. A shallow checkout may save substantial disk space and time, but was not tested here. The full clone downloaded large LLVM and sample media histories. Keep the upstream license and attribution intact.

## 2. Public SDK and DXC

```bash
cd "$ROOT/sdk"
curl -fL --retry 3 -o orbis-sdk-v1.tar.gz \
  https://github.com/orbis-ports/orbis-porting-kit/releases/download/orbis-sdk-v1/orbis-sdk-v1.tar.gz
echo 'f4f079a4df334b46a76996f895283904283d6a006f97102aafaa53d4ecfc9622  orbis-sdk-v1.tar.gz' | sha256sum -c -
tar -xzf orbis-sdk-v1.tar.gz
cd orbis-sdk-v1
echo 'b86155980a3f47d48f2dec7b55559afc41dcb6039020358ec001f5a0b6ec5639  BUNDLE.txt' | sha256sum -c -

cd "$ROOT/deps"
curl -fL --retry 3 -o dxc.tar.gz \
  https://github.com/microsoft/DirectXShaderCompiler/releases/download/v1.9.2609/linux_dxc_2026_09_28.x86_x64.tar.gz
echo '96faadc7f5c282d2ffda49804beb4c3ee38127bc252b723234e3c5cdf7aa39a1  dxc.tar.gz' | sha256sum -c -
mkdir -p dxc
tar -xzf dxc.tar.gz -C dxc
./dxc/bin/dxc --version
```

Both archive checks passed. The SDK manifest also matched the upstream fingerprint. Manifest reports OpenOrbis v0.5.4, Mesa 26.3.0-devel (`1a59cc147b54e3970814b37313e2f27357672e9d`), orbis-compat `314078413251644820955bd09335836ad19f88bd`, `pairing=ok`, `gate=pass`. Those last two are manifest declarations, not a separately repeated local gate test. DXC reported `1.9.2609.5`.

## 3. Compile

```bash
cd "$ROOT/gta4-ps4"
export PATH="/usr/lib/llvm-19/bin:$PATH"
export PS4_SDK_BUNDLE="$ROOT/sdk/orbis-sdk-v1"
export PS4_DXC_ROOT="$ROOT/deps/dxc"
export PS4_BUILD_DIR="$ROOT/build"
export PS4_BUILD_JOBS=1
set -o pipefail
bash ps4/build-clean.sh 2>&1 | tee "$ROOT/logs/build-001.log"
```

The build produced `gta4` (152 MiB displayed by `ls -lh`) and `eboot.bin` (135 MiB). The final output reported linking and `create-fself`, with SHA-256 values for both outputs. Generated sources emitted repeated `-Wdeprecated-volatile` warnings. The final link reported an unused `-pthread` argument. Neither prevented the observed build. Keep the matching unstripped ELF for symbolization locally; do not stage it in the console package.

For progress monitoring in a separate terminal:

```bash
grep -E '^\[[0-9]+/[0-9]+\]' "$HOME/Projetos/LibertyPS4/logs/build-001.log" | tail -5
find "$HOME/Projetos/LibertyPS4/build" -name 'gta4_recomp.*.cpp.obj' | wc -l
free -h
```

The Ninja counter reached 966/988 during the observed run. Object files use `.obj`, not `.o`. Step count is not a time estimate.

## 4. Build source-based PRX stubs and isolate OpenSSL

```bash
cd "$ROOT/deps"
mkdir -p orbis-win
cd orbis-win
git init
git fetch --depth=1 https://github.com/plastikman/orbis-win.git \
  9791d98942851163a9b94548c04a7dbb07fe8895
git checkout --detach FETCH_HEAD
export OO_PS4_TOOLCHAIN="$ROOT/sdk/orbis-sdk-v1/sdk"
export PW_MODULE_STUBS_DIR="$ROOT/deps/openorbis-stubs"
bash scripts/build-openorbis-module-stubs.sh

cd "$ROOT/deps"
curl -fL --retry 3 -o libssl1.1.deb \
  https://security.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.1f-1ubuntu2.24_amd64.deb
dpkg-deb -x libssl1.1.deb openssl11
```

The two PRX modules were produced from the pinned source checkout. The linker warned about `_start`; packaging and installer launch later succeeded, but module behavior during gameplay is untested. OpenSSL 1.1 is a legacy dependency; use it only for the local package tool. The downloaded DEB was not independently checked against a signed package index in the observed session; verify its provenance before repeating. Do not replace host OpenSSL 3 or make the old library a global runtime dependency.

## 5. Package

```bash
cd "$ROOT/gta4-ps4"
export PS4_PACKAGE_DIR="$ROOT/output/package-001"
export PS4_STUBS_DIR="$ROOT/deps/openorbis-stubs"
export PS4_PKGTOOL_OPENSSL_LIB="$ROOT/deps/openssl11/usr/lib/x86_64-linux-gnu"
# Record locally built module fingerprints; these are not official reference hashes.
sha256sum "$PS4_STUBS_DIR"/*.prx
export PS4_EXPECTED_LIBC_SHA256="$(sha256sum "$PS4_STUBS_DIR/libc.prx" | cut -d' ' -f1)"
export PS4_EXPECTED_FIOS2_SHA256="$(sha256sum "$PS4_STUBS_DIR/libSceFios2.prx" | cut -d' ' -f1)"
set -o pipefail
bash ps4/package/build-package.sh 2>&1 | tee "$ROOT/logs/package-001.log"
cat "$PS4_PACKAGE_DIR/validate.log"
cat "$PS4_PACKAGE_DIR/SHA256SUMS"
```

Use a new package directory for subsequent runs. The upstream script checked 27 game-free package entries; the shared validator output contains 28 `[OK]` checks. Local module hashes differ from upstream pins; the documented override records local provenance, not a proof that a binary is equivalent to the upstream build. Never include commercial game data, title updates, third-party translation files or proprietary console files in the fork or package.

## 6. Local artifact fingerprints (2026-12-01)

```text
5dfba2036ebf5d07de83736c5ec184fec4e80853267926fd0853bdb4fd24745e  gta4
70b6b644ff14d61ec1b61631626e56e27f39256c5086070b04ec973937fb2459  eboot.bin
d87a3f17612c9b9ce163a9cf43865095caaba5a84cf2f9373dfb7ca8122070bd  libc.prx
044b42ae88b2242290aac025e477d7977f0de27775fb6ee13ec20767512eb911  libSceFios2.prx
24963f297704a2edb1b8c9a3db191e8c05ea87cb5923903b5a0c8ff38a7e4f30  IV0000-LBTY00001_00-GTA4PS4000000000.pkg
```

The package was 141 MiB (as displayed by `ls -lh`), installed on a base PS4 and launched to the installer. See the companion test report for the observed runtime status. These hashes identify our specific build only.

## Upstream references

- [Build instructions at tested commit](https://github.com/plastikman/gta4-ps4/blob/d73f8f5/ps4/BUILD.md)
- [Package instructions at tested commit](https://github.com/plastikman/gta4-ps4/blob/d73f8f5/ps4/package/README.md)
- [Pinned workflow](https://github.com/plastikman/gta4-ps4/blob/d73f8f5/.github/workflows/ps4.yml)
- [Orbis SDK release](https://github.com/orbis-ports/orbis-porting-kit/releases/tag/orbis-sdk-v1)
- [DXC release](https://github.com/microsoft/DirectXShaderCompiler/releases/tag/v1.9.2609)
- [Orbis-Win source](https://github.com/plastikman/orbis-win/tree/9791d98942851163a9b94548c04a7dbb07fe8895)
