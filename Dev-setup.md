Set up julia environment for dev:
- add local registry in the package REPL
```shell
pkg> registry add https://github.com/control-toolbox/ct-registry.git
     Cloning registry from "https://github.com/control-toolbox/ct-registry.git"
       Added registry `ct-registry` to `~/.julia/registries/ct-registry`
```
- add resource for dev
```shell
pkg> dev /home/caillau/OptimalControl.jl
   Resolving package versions...
```