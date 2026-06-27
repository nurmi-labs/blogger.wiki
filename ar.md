## Debian

Extract a .zst file from a .deb package.

```
bash-5.1# unzip -q debs_20260222.zip
bash-5.1# ar p debs/darling-cli-devenv-gui-stubs-common_0.1.20260222~noble_amd64.deb data.tar.zst \
> | tar --zstd -xf -
bash-5.1#
```
 
[Darling](https://github.com/darlinghq/darling/releases/tag/v0.1.20260222)
