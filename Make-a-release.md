## Semantic Versioning

See [Semantic Versioning](https://semver.org).

Given a version number MAJOR.MINOR.PATCH, increment the:

1. MAJOR version when you make incompatible API changes
2. MINOR version when you add functionality in a backwards compatible manner
3. PATCH version when you make backwards compatible bug fixes

Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

In `Julia`, the `version` is written is the `Project.toml` file at the root of the package.

## Register a new version of your package

We assume that we use a personal registry such as [ct-registry](https://github.com/control-toolbox/ct-registry) 
to manage the current package. This personal registry being managed by the package [LocalRegistry](https://github.com/GunnarFarneback/LocalRegistry.jl). The first time you want to register your package, follow
the following [guidelines](https://github.com/GunnarFarneback/LocalRegistry.jl#register-a-package).

To register a new version of your package, do
```julia
using LocalRegistry
register(package)
```

When adding a new version of a package, the registry can be
omitted. The new version number is obtained from the `version` field
of the package's `Project.toml` file.

## Simplified registration of active package or current directory

If you start Julia with the `--project` flag or use `Pkg.activate` to
activate a developed package, this package can be registered simply by

```julia
using LocalRegistry
register()
```

This is also sufficient for registering a new package, provided that
you have exactly one installed registry beside the `General` registry.

If you run `register()` but the active project is not a package, it
will look for a package in the current directory.

## Make a Github tag

 




