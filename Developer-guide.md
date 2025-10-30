# 🧑‍💻 Developer Guide

This tutorial explains how to develop a repository from the **control-toolbox** ecosystem, based on the template [CTAppTemplate.jl](https://github.com/control-toolbox/CTAppTemplate.jl).  
We assume you have installed [Julia](https://julialang.org/downloads/) and that your package is called `MyAwesomePackage.jl`.

---

## 1️⃣ Clone the repository

1. Navigate to the folder where you want to store the repository, e.g.:

```bash
cd ~/dev
```

2. Copy the **SSH** or **HTTPS** URL from GitHub (see screenshot):

<p align="center">
<img width="600" alt="clone repository screenshot" src="https://github.com/user-attachments/assets/720759ab-760f-450a-8ce7-b3abdd7643de">
</p>

3. Clone the repository:

```bash
git clone the-url-you-have-copied
```

---

## 2️⃣ Install VSCode

We recommend using [Visual Studio Code](https://code.visualstudio.com) to develop:

<p>
<img src="https://github.com/user-attachments/assets/793b0702-1838-4415-ba25-5d43c26168e8" width="16em"> VSCode
</p>

1. Install the [Julia extension](https://marketplace.visualstudio.com/items?itemName=julialang.language-julia).  
2. Optional but recommended extensions:
   - GitHub Actions  
   - GitHub Markdown Preview  
   - Jupyter & Jupyter Notebook Renderers  
   - Markdown Preview for GitHub Alerts  

---

## 3️⃣ Run unit tests

1. Open the folder of your package in VSCode:

<p>
<img width="300" alt="open folder in VSCode" src="https://github.com/user-attachments/assets/3d0d449b-3161-47d2-a95a-d35742e9e8dd">
</p>

2. Open a [terminal in VSCode](https://code.visualstudio.com/docs/terminal/basics) and start Julia's interactive session:  

```julia
using Pkg
Pkg.activate(".")
Pkg.test()
```

> [!TIP]  
> To add unit tests, see the [Unit Testing](https://docs.julialang.org/en/v1/stdlib/Test/) documentation.

---

## 4️⃣ Build the documentation

1. Open a terminal in VSCode and start Julia's interactive session.
2. Run:

```julia
using Pkg
Pkg.activate("docs")
Pkg.develop(path=pwd()); include("docs/make.jl"); Pkg.rm("MyAwesomePackage")
```

> [!NOTE] Explanation of the three commands:  
> - `Pkg.develop(path=pwd())`: Adds the package to `docs/Project.toml` so it can be used in `docs/make.jl` or markdown files.  
> - `include("docs/make.jl")`: Builds the documentation in `docs/build`. Open `docs/build/index.html` to view it.  
> - `Pkg.rm("MyAwesomePackage")`: Removes the package from `docs/Project.toml` after building.

> [!TIP]  
> Learn more about [Documenter.jl](https://documenter.juliadocs.org) for generating documentation from docstrings and markdown files.

---

✅ **Quick summary**

| Step | Action |
|------|--------|
| Clone | `git clone ...` |
| Dev environment | Install VSCode + Julia extension |
| Unit tests | `Pkg.activate("."); Pkg.test()` |
| Build docs | `Pkg.activate("docs"); Pkg.develop(...); include("docs/make.jl")` |

---

📚 **References:**  
- [Contribution Guidelines](https://github.com/control-toolbox/control-toolbox.github.io/wiki/Contribution-Guidelines)  
- [Dev Setup](https://github.com/control-toolbox/control-toolbox.github.io/wiki/Dev-setup)  
- [Make a release](https://github.com/control-toolbox/control-toolbox.github.io/wiki/Make-a-release)
