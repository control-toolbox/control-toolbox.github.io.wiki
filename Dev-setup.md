Work into a project:
- add, if necessary, officially unregistered packages according to
```shell
pkg> registry add https://github.com/control-toolbox/ct-registry.git
     Cloning registry from "https://github.com/control-toolbox/ct-registry.git"
       Added registry `ct-registry` to `~/.julia/registries/ct-registry`
```
- activate the project from its root dir (containing `Project.toml`)
```julia
pkg> activate .
```
- NB : pour utiliser un module interne au projet, faire `using .[module name]`.

Set up julia environment for dev:
- add local registry in the package REPL
```shell
pkg> registry add https://github.com/control-toolbox/ct-registry.git
     Cloning registry from "https://github.com/control-toolbox/ct-registry.git"
       Added registry `ct-registry` to `~/.julia/registries/ct-registry`
```
- add resource for dev
```shell
pkg> dev /home/user/OptimalControl.jl
   Resolving package versions...
```
- notebook run: package is known thanks to `dev` (`dev` replaces an `add` command for an under dev package)
- running test in a shell:
```shell
julia --project=. -e 'using Pkg; Pkg.test()' |& tee -a tmp/log
```