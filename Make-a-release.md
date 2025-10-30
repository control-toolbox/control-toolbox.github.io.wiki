# 🚀 Make a Release

This page explains how to release a new version of a package within the **control-toolbox** ecosystem.

---

## 1️⃣ Semantic Versioning

See [Semantic Versioning](https://semver.org).

Version numbers follow the format:

```
MAJOR.MINOR.PATCH
```

- **MAJOR**: increment for incompatible API changes  
- **MINOR**: increment for new functionality in a backward-compatible way  
- **PATCH**: increment for backward-compatible bug fixes  

Additional labels for pre-release or build metadata are available.

> In Julia, the version is stored in the `Project.toml` file at the root of the package.

---

### ⚡ Creating a release from a previous commit

If you want to release a patch starting from an older release:

1. Find the commit ID in the **Releases** page.  
2. Checkout that commit:
```bash
git checkout commit_id
```
> You will see a “detached HEAD” warning.  

3. Switch to a new branch:
```bash
git switch -c patch_branch
```

4. Update the code (including the version in `Project.toml`), then commit and push.  
5. Trigger registration by commenting:
```text
@JuliaRegistrator register()
```
> It may take a few days for the new version to appear in the registry.

---

## 2️⃣ Register in the General Registry and Tag

Assuming your package is in the [General registry](https://github.com/JuliaRegistries/General):

1. Update the version in `Project.toml`.  
2. Add a comment in an issue, PR, or commit:
```text
@JuliaRegistrator register()
```

- This automatically creates a new tag in GitHub.  
- To enable automatic tagging in workflows, add [`TagBot.yml`](https://github.com/JuliaRegistries/TagBot) to your repository.

---

## 3️⃣ Register with LocalRegistry.jl (deprecated)

> ⚠️ **Note:** Using a personal registry such as [ct-registry](https://github.com/control-toolbox/ct-registry) is **obsolete**. Only use this for legacy packages.

If needed:

1. Go to the `main` branch with an updated `Project.toml`:

```julia
pkg> activate .
using LocalRegistry
using MyPackage
register()
```

2. Create a GitHub release with a tag of the form `vx.y.z`.

**Remarks:**  
- The registry can usually be omitted when adding a new version.  
- The version number comes from the `version` field of `Project.toml`.

---

✅ **Summary**

| Step | Action |
|------|--------|
| Update version | Edit `Project.toml` |
| Register in General Registry | `@JuliaRegistrator register()` |
| Optional legacy registry | `LocalRegistry.register()` (deprecated) |
| GitHub tag | Added automatically via TagBot |

---

📚 **References:**  
- [Semantic Versioning](https://semver.org)  
- [TagBot](https://github.com/JuliaRegistries/TagBot)  
- [LocalRegistry.jl](https://github.com/GunnarFarneback/LocalRegistry.jl)
