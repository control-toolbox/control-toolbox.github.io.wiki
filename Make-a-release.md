## Semantic Versioning

See [Semantic Versioning](https://semver.org).

Given a version number MAJOR.MINOR.PATCH, increment the:

1. MAJOR version when you make incompatible API changes
2. MINOR version when you add functionality in a backwards compatible manner
3. PATCH version when you make backwards compatible bug fixes

Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

In `Julia`, the `version` is written is the `Project.toml` file at the root of the package.

## Register a new version of your package and tag it

We assume that we use a personal registry such as [ct-registry](https://github.com/control-toolbox/ct-registry) 
to manage the current package. This personal registry being managed by the package [LocalRegistry](https://github.com/GunnarFarneback/LocalRegistry.jl). The first time you want to register your package, follow
the following [guidelines](https://github.com/GunnarFarneback/LocalRegistry.jl#register-a-package).

### A) First possibility: use `LocalRegistry`

To register a new version of your package, do
```julia
using LocalRegistry
register(package)
```

When adding a new version of a package, the registry can be
omitted. The new version number is obtained from the `version` field
of the package's `Project.toml` file.

To add a tag:
```bash
git tag -a v0.1.0 -m "<description of version>" git-tree-sha
git push origin v0.1.0
```
where `git-tree-sha` may be found in the `Versions.toml` of the package directory in [ct-registry](https://github.com/control-toolbox/ct-registry).

To make a release, then you can do it via Github web page.

### (NOT WORKING) B) Second possibility: use `PkgDev` and `TagBot`

The simplest way to tag a new release is to use [PkgDev.jl](https://github.com/JuliaLang/PkgDev.jl) with [TagBot](https://github.com/marketplace/actions/julia-tagbot). You need to create a [TagBot.yml](https://github.com/control-toolbox/HamiltonianFlows.jl/blob/main/.github/workflows/TagBot.yml) file for the configuration.

```julia
PkgDev.tag(package_name, version=nothing; registry=nothing, release_notes=nothing)
```

Tag a new release for package `package_name`. The package you want to tag must be deved in the current Julia environment. You pass the package name `package_name` as a `String`. The git commit that is the `HEAD` in the package folder will form the basis for the version to be tagged.

If you don't specify a `version`, then the `version` field in the `Project.toml` _must_ have the format `x.y.z-DEV`, and the command will tag version `x.y.z` as the next release. Alternatively you can specify one of `:major`, `:minor` or `:patch` for the `version` parameter. In that case `PkgDev.tag` will increase that part of the version number by 1 and tag that version. Finally, you can also specify a full `VersionNumber` as the value for the `version` parameter, in which case that version will be tagged.

The only situation where you would specify a value for `registry` is when you want to register a new package for the first time in a registry that is not `General`. In all other situations, `PkgDev.tag` will automatically figure out in which registry your package is registered. When you do pass a value for `registry`, it should simply be the short name of a registry that is one of the registries your local system is connected with.

If you want to add custom release notes for [TagBot](https://github.com/JuliaRegistries/TagBot), do so with the `release_notes` keyword.

`PkgDev.tag` runs through the following process when it tags a new version:
1. Create a new release branch called `release-x.y.z`.
2. Change the version field in `Project.toml` and commit that change on the release branch.
3. Change the version field in `Project.toml` to `x.y.z+1-DEV` and commit that change also to the release branch.
4a. For packages in the General registry: add a comment that triggers [Registrator](https://github.com/JuliaRegistries/Registrator.jl).
4b. For packages in other registries: Open a pull request against the registry that tags the first new commit on the release branch as a new version `x.y.z`.
5. Open a pull request against the package repository to merge the release branch into `master`.

If you have [TagBot](https://github.com/JuliaRegistries/TagBot) installed for your package with the `branches: true` setting, it will automatically merge the `release-x.y.z` branch into `master` once the pull request for the registry has been merged. If you use the package butler (desribed below) it auto-configures your repository for this workflow.
