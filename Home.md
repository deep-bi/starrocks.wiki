# Deep.BI Patched StarRocks Releases

Deep.BI publishes open-source builds of StarRocks with security patches, bug fixes and other improvements. Start with the table below to find a build for your version line. Each [GitHub release](https://github.com/deep-bi/starrocks/releases) lists what changed, what to check before upgrading and where to download the build.

## Downloads and Docker Images

Choose a build from the [release table](#latest-patched-releases-by-starrocks-version), then open its release page for downloads and checksums.

- **Linux binaries.** Open the **Binaries** section of the release page to choose a package for your OS and architecture and get its SHA-256 checksum.
- **Docker images.** Browse the [Frontend (FE)](https://hub.docker.com/r/deepbi/starrocks-fe-ubuntu/tags), [Backend (BE)](https://hub.docker.com/r/deepbi/starrocks-be-ubuntu/tags) and [Compute Node (CN)](https://hub.docker.com/r/deepbi/starrocks-cn-ubuntu/tags) images on Docker Hub. Use the exact tags listed in the release notes. If a release patches only some components, the notes specify which Deep.BI and upstream images to run together.
- **Extensions.** Deep.BI extensions are available starting with StarRocks 4.1. Check the release notes for downloads and compatibility. For example, [4.1.8-deepbi1](https://github.com/deep-bi/starrocks/releases/tag/4.1.8-deepbi1) includes an experimental warehouse extension for shared-data clusters, also available as a separate download for upstream `4.1.8` frontends.

## Latest Patched Releases by StarRocks Version

| StarRocks version line | Latest Deep.BI release |
|---|---|
| 3.5 | [3.5.21-deepbi2](https://github.com/deep-bi/starrocks/releases/tag/3.5.21-deepbi2) |
| 4.0 | [4.0.17-deepbi1](https://github.com/deep-bi/starrocks/releases/tag/4.0.17-deepbi1) |
| 4.1 | [4.1.8-deepbi1](https://github.com/deep-bi/starrocks/releases/tag/4.1.8-deepbi1) |
| 4.2 | Contact [starrocks@deep.bi](mailto:starrocks@deep.bi) for availability |

## How to Choose the Right Version

If you’re staying on your current line, start with the latest Deep.BI build listed for that line. If you’re moving to a newer line, check the target build’s **Upgrade notes** and the [upstream StarRocks deployment and upgrade guide](https://docs.starrocks.io/docs/deployment/) for your upgrade path.

## Versioning and Compatibility

Deep.BI releases use `<starrocks-version>-deepbiN`. Revisions are cumulative for each upstream version. When we adopt a newer upstream patch version, we reset `N` to `1` and carry forward applicable fixes.

The release notes link to the full diff against the upstream base. For the first Deep.BI release in a line, they describe changes from that base. For later releases, they describe changes since the previous published Deep.BI release in the same line.

Patched releases include security updates, bug fixes, stability and performance improvements, and selected new features. They are designed to preserve compatibility with the corresponding upstream StarRocks version. Check the release notes for changes that affect your upgrade.

## Kubernetes Operator

The Deep.BI StarRocks Kubernetes Operator has its own versions and release notes. For Kubernetes deployments, see the [operator repository](https://github.com/deep-bi/starrocks-kubernetes-operator) and [operator releases](https://github.com/deep-bi/starrocks-kubernetes-operator/releases).

## Support and Maintenance

For help choosing a build, planning an upgrade or arranging maintenance for an older version, email [starrocks@deep.bi](mailto:starrocks@deep.bi). See [Deep.BI StarRocks support](https://www.deep.bi/starrocks/services) for commercial support options.