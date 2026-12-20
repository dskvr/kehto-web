# Kehto experimental package snapshots

These tarballs let the Wubl experiment install the draft shell and its matching runtime and firewall before a registry release. The package versions still refer to the base release. Use the commit-pinned URLs and lockfile integrity hashes from the experiment.

[Source at 910fb0ab](https://github.com/dskvr/kehto-web/tree/910fb0ab299890939b731de0890561d16ef87434) · Node 26.14.0 · pnpm 10.8.0

To rebuild from that source in a clean checkout, install with `pnpm install --frozen-lockfile`, build the workspace with `pnpm build`, then run the following at its root.

```sh
mkdir -p preview
for pkg in firewall runtime shell; do
  pnpm --dir "packages/$pkg" pack --pack-destination "$PWD/preview"
done
```

Check the distributed downloads with `shasum -a 256 -c SHA256SUMS`. These files are for testing the draft only.
