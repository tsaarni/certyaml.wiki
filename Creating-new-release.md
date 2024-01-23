New release artifacts are automatically built by pushing tag that conforms with `v*`:

```console
$ git tag v0.6.0
$ git push --tags
```

Wait for [release action](https://github.com/tsaarni/certyaml/blob/master/.github/workflows/release.yml) to run.

To force refresh API documentation, visit link https://pkg.go.dev/github.com/tsaarni/certyaml@master.