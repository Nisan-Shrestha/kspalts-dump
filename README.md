# kspalts-dump

Gaussian-splat files for the 3Drishya 2.0 demo site, served through GitHub Pages:

```
https://nisan-shrestha.github.io/kspalts-dump/data/ksplats/<name>.ksplat
```

The site loads them because its `VITE_ASSET_BASE` points at `https://nisan-shrestha.github.io/kspalts-dump`.
Keep each file under 100 MB, and don't use Git LFS: Pages doesn't serve LFS files.
`.nojekyll` stops Pages from running Jekyll over the files.
