# Development

> [!NOTE]
> The previous contents of this page described the old `repo.sh` and
> Packer/QEMU workflow. That path is historical, destructive, and incomplete.
> Current production builds and publishes through GitHub Actions.

> [!NOTE]
> The architecture and agent links below depend on
> [archzfs/archzfs#644](https://github.com/archzfs/archzfs/pull/644), and the
> contribution guide depends on
> [archzfs/.github#1](https://github.com/archzfs/.github/pull/1). Their final URLs
> will remain unavailable until those pull requests merge.

Read the main repository's architecture and agent guidance before changing
package generation, release workflows, signing, failover, or generated package
repositories:

- [Architecture](https://github.com/archzfs/archzfs/blob/master/docs/architecture.md)
- [Agent instructions](https://github.com/archzfs/archzfs/blob/master/AGENTS.md)
- [Organization contribution guide](https://github.com/archzfs/.github/blob/main/CONTRIBUTING.md)

Release-infrastructure changes should be validated in the disposable
`archzfs-testing` fork before a production pull request. The staging repository
is for CI behavior and release mutation, not an end-user package channel.

## Initcpio Hooks

The initcpio hook declares ash compatibility. Bash syntax checks alone are not
sufficient when changing it. A focused parse check can use `dash`:

```sh
dash
. src/zfs-utils/zfs-utils.initcpio.hook
```

Running `build.sh -U` rewrites the corresponding hashes in `conf.sh`; review
those changes as package inputs rather than incidental formatting.

Do not use `repo.sh`, `push.sh`, signing commands, remote rsync, or the legacy
VM test harness without explicit authorization and environment review.
