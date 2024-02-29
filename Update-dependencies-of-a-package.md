Check for outdated packages and then update the compatibility written in the `Project.toml`file.

```julia
julia> ]
pkg> activate .
pkg> update
pkg> st --outdated
pkg> compat
```
