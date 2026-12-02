# Building ArchZFS

> [!WARNING]
> The production-equivalent build is privileged, uses nested clean chroots,
> requires network access, and can change ownership and generated files in the
> mounted checkout. It is not a lightweight test command.

Run all repository scripts from the repository root. Paths under
`packages/*/*` are Git submodules. Once initialized, their worktrees contain
generated package repositories; do not treat their PKGBUILDs as the source of
truth. Change `conf.sh`, definitions under `src/kernels/`, or templates under
`src/zfs*` instead.

## Container Build

The closest local equivalent to the current GitHub Actions build is:

```sh
docker build -t archzfs-builder build-container
docker run -e FAILOVER_RELEASE_NAME=failover --privileged --rm \
  -v "$(pwd):/src" archzfs-builder
```

The unsigned packages and Pacman database are written to `repo/`. To require all kernel flavours to compile locally, pass `-e FAILOVER_RELEASE_NAME=`.

Production additionally supplies signing material through the GitHub `Release`
environment. Never place private signing material in local commands, logs, or
commits.

## Direct Build

For direct builds on Arch, install `devtools` and configure the non-root build
account named in `conf.sh`. Run the following commands as root through sudo.
The first build creates a base chroot under `/var/lib/archbuild/archzfs`.
Each package builds in a clean working copy.

Generate and build utilities first:

```sh
sudo bash build.sh -s utils update make
```

Then build DKMS or a kernel family:

```sh
sudo bash build.sh -s dkms update make
sudo bash build.sh -s std update make
sudo bash build.sh -s lts update make
```

Common modes are:

- `utils`: userspace utilities.
- `dkms`: DKMS package.
- `std`: standard `linux` kernel.
- `lts`: `linux-lts` kernel.
- `hardened`: `linux-hardened` kernel.
- `zen`: `linux-zen` kernel.

`all` excludes `iso` and `vfio`. The `-s` option skips Git and release-candidate
variants and matches the stable-version package generation used by current CI.

Although listed by `build.sh --help`, `test` and `update-test` have no execution
path and must not be reported as validation. See the [Testing](Testing) page for
the current test boundary.
