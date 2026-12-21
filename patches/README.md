# Kernel Patch Series

Place the reviewed OMAP I²C driver changes in this directory as a numbered `git format-patch` series. Record the tested base commit and configuration in the [design notes](../docs/design.md).

From your kernel worktree, with the intended changes already committed and your working branch checked out, run the following. Replace `BASE_COMMIT` with the exact commit immediately before the series.

```sh
git log --oneline BASE_COMMIT..HEAD
git format-patch --output-directory /path/to/I2C_MultiMaster/patches BASE_COMMIT..HEAD
```

Review the listed commits and generated patches before uploading. If the range contains unrelated commits, prepare a clean branch before exporting. In a clean kernel worktree at the recorded base commit, validate that the series applies in order.

```sh
git am /path/to/I2C_MultiMaster/patches/*.patch
```

Build using the board’s normal kernel configuration, then follow the [hardware validation plan](../docs/validation.md). Retain the upstream licensing notices on any Linux kernel changes and include only material you have permission to share.
