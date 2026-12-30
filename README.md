# musl-cross

This is a simple and lightweight project for making a cross-compilation
toolchain with the GCC compiler and the Musl C library.

These [ready-to-use](https://github.com/Matrix3600/musl-cross/releases) toolchains run on:

- Linux x86-64
- Linux ARM64
- Windows x86-64
- macOS ARM64 (Apple Silicon)

## Supported targets

| Target                         | Kernel  | Binutils | GCC    | Musl   | Mold   |
|--------------------------------|:-------:|:--------:|:------:|:------:|:------:|
| aarch64-unknown-linux-musl     | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| arm-unknown-linux-musleabi     | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| arm-unknown-linux-musleabihf   | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| armv7-unknown-linux-musleabi   | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| armv7-unknown-linux-musleabihf | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| i586-unknown-linux-musl        | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| i686-unknown-linux-musl        | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| loongarch64-unknown-linux-musl | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| m68k-unknown-linux-musl        | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| microblaze-xilinx-linux-musl   | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | N/A    |
| microblazeel-xilinx-linux-musl | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | N/A    |
| mips-unknown-linux-musl        | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | N/A    |
| mips-unknown-linux-muslsf      | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | N/A    |
| mipsel-unknown-linux-musl      | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | N/A    |
| mipsel-unknown-linux-muslsf    | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | N/A    |
| mips64-unknown-linux-musl      | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | N/A    |
| mips64el-unknown-linux-musl    | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | N/A    |
| or1k-unknown-linux-musl        | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | N/A    |
| powerpc-unknown-linux-musl     | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| powerpcle-unknown-linux-musl   | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| powerpc64-unknown-linux-musl   | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| powerpc64le-unknown-linux-musl | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| riscv32-unknown-linux-musl     | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| riscv64-unknown-linux-musl     | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| s390x-ibm-linux-musl           | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| sh4-multilib-linux-musl        | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |
| x86_64-unknown-linux-musl      | 6.1.196 | 2.47     | 16.2.0 | 1.2.6  | 2.42.1 |

## How to use

Download the tarball from the [release page](https://github.com/Matrix3600/musl-cross/releases).
Choose the one that corresponds to the `host` system on which the toolchain will run, and the `target` for which you want to generate executables (from the list above).

The tarball names are `<host>.<target>.tar.xz` for Linux,
or `<host>_<target>.7z` for Windows.

On Linux, extract the tarball to `/opt/x-tools`:
```
sudo mkdir -p /opt/x-tools
sudo tar -xf <host>.<target>.tar.xz -C /opt/x-tools

export PATH="/opt/x-tools/<target>/bin:$PATH"
<target>-gcc hello.c -o hello
```

On Windows, extract it to `C:\x-tools`:
```
mkdir C:\x-tools
tar -xf <host>.<target>.7z -C C:\x-tools

PATH=C:\x-tools\<target>\bin;%PATH%
<target>-gcc hello.c -o hello
```

## How to build

To build for your machine's architecture:
```
scripts/make <target>
```
To build for another host architecture:
```
scripts/make_canadian <host> <target>
```
where `<host>` is one of these values:

- "x86_64-unknown-linux-gnu" for Linux x86-64
- "aarch64-unknown-linux-gnu" for Linux ARM64
- "x86_64-w64-mingw32" for Windows x86-64

## License

MIT

## Acknowledgements

We would like to express our gratitude to the following individuals and projects:

- [cross-tools](https://github.com/cross-tools)
- [crosstool-ng](https://github.com/crosstool-ng/crosstool-ng)
- [musl-libc](https://musl.libc.org)
