## Semantic Versioning

See [Semantic Versioning](https://semver.org).

Given a version number MAJOR.MINOR.PATCH, increment the:

1. MAJOR version when you make incompatible API changes
2. MINOR version when you add functionality in a backwards compatible manner
3. PATCH version when you make backwards compatible bug fixes

Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

In `Julia`, the `version` is written is the `Project.toml` file at the root of the package.

## Register a new version of your package and tag it with `LocalRegistry`

We assume that we use a personal registry such as [ct-registry](https://github.com/control-toolbox/ct-registry) 
to manage the current package. This personal registry being managed by the package [LocalRegistry](https://github.com/GunnarFarneback/LocalRegistry.jl). The first time you want to register your package, follow
the following [guidelines](https://github.com/GunnarFarneback/LocalRegistry.jl#register-a-package).

**Step 1.** To register a new version of your package, go to the `main` branch (the `Project.toml` must be updated) and do
```julia
pkg> activate .
using LocalRegistry
using MyPackage
register()
```

**Remarks**. 

* When adding a new version of a package, the registry can be omitted. 
* The new version number is obtained from the `version` field of the package's `Project.toml` file.

**Step 2.** Then, to make the release visible on the `Github` repo, make a new "release" with a tag of the form `vx.y.z`.