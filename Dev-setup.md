## Packages (1/2): official / local registry
- add, if necessary, local (= non officially registered packages) according to (SSH)
```shell
pkg> registry add git@github.com:control-toolbox/ct-registry.git
```
or (HTTP)
```shell
pkg> registry add https://github.com/control-toolbox/ct-registry.git
```

## [Packages (2/2): add / dev](https://pkgdocs.julialang.org/v1/managing-packages/#developing)
- either use a stable version of a package (pinned version using `Project.toml`)
```shell
pkg> add MyPackage
```
- or use an under development one (referenced either from a local path, or from a git repo):
```shell
pkg> dev /home/user/OptimalControl.jl
   Resolving package versions...
```
- to go back to a registered version, do
```julia
pkg> free OptimalControl.jl
```

## Person: developer / user
- as a developer, activate the project from its root dir (containing `Project.toml`)
```shell
pkg> activate .
```
- followed by an (to create the `Manifest.toml`)
```shell
pkg> instantiate
```
- and run the test like this
```shell
pkg> test
```
- or from the shell
```shell
julia --project=. -e 'using Pkg; Pkg.test()' |& tee -a /tmp/log
```
- as a user, I just want to use the developed package, for instance inside a notebook:
```julia
using MyPackage
```

## Misc
- to use a module that is inside the current project
```julia
using .MyModule
```

## Update a dependency of your package

Check for outdated packages and then update the compatibility written in the `Project.toml`file.

```julia
julia> ]
pkg> activate .
pkg> update
pkg> st --outdated
pkg> compat
```
