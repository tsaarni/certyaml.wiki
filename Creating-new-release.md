# Creating new release

New release artifacts are automatically built by pushing tag that conforms with `v*`:

```console
$ git tag v0.6.0
$ git push --tags
```

To force refresh API documentation, visit link https://pkg.go.dev/github.com/tsaarni/certyaml@master.