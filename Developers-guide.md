This tutorial explains how to develop on a repository from the control-toolbox ecosystem based on the template [CTApp.jl](https://github.com/control-toolbox/CTApp.jl). We suppose you have installed [Julia](https://julialang.org/downloads/) and that your package is called `MyAwsomePackage.jl`.

## Clone the repository

Got to the location of your choice where the repository will be put. For instance,

```bash
cd ~/dev
```

Copy the `ssh` or `html` url, see where to click on the following image:

<img width="600" alt="clone" src="https://github.com/user-attachments/assets/720759ab-760f-450a-8ce7-b3abdd7643de">

<p>
<p>
and clone the repository:

```bash
git clone the-url-you-have-copied
```

## Install VSCode

We recommend to use &nbsp; <a href="https://code.visualstudio.com">
<img src="https://github.com/user-attachments/assets/793b0702-1838-4415-ba25-5d43c26168e8" width="16em">
 Visual Studio Code
</a> &nbsp; to develop. Install Visual Studio Code (denoted also VSCode).

Then, install the [Julia extension](https://marketplace.visualstudio.com/items?itemName=julialang.language-julia).

We recommend to install the following extensions but there are not necessary for a basic usage:

- [Github Actions](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-github-actions)
- [GitHub Markdown Preview](https://marketplace.visualstudio.com/items?itemName=bierner.github-markdown-preview)
- [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)
- [Jupyter Notebook Renderers](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter-renderers)
- [Markdown Preview for Github Alerts](https://marketplace.visualstudio.com/items?itemName=yahyabatulu.vscode-markdown-alert)

## Run unit tests

- Run VSCode and open the folder `~/dev/MyAwsomePackage.jl`.

<img width="300" alt="open folder" src="https://github.com/user-attachments/assets/3d0d449b-3161-47d2-a95a-d35742e9e8dd">

<p>
<p>

- Open a [terminal in VSCode](https://code.visualstudio.com/docs/terminal/basics), open <a href="https://docs.julialang.org/en/v1/manual/getting-started/">Julia's interactive session</a> and then write the following commands.

```julia
using Pkg
Pkg.activate(".")
Pkg.test()
```

>[!TIP]
> If you want to add some unit tests, please visit the [Unit Testing](https://docs.julialang.org/en/v1/stdlib/Test/) page.

## Build the documentation

- Open a [terminal in VSCode](https://code.visualstudio.com/docs/terminal/basics), open <a href="https://docs.julialang.org/en/v1/manual/getting-started/">Julia's interactive session</a> and then write the following commands.

```julia
using Pkg
Pkg.activate("docs")
Pkg.develop(path=pwd()); include("docs/make.jl"); Pkg.rm("MyAwsomePackage")
```

>[!NOTE]
> There are three commands in the last line.
> - The first command `Pkg.develop(path=pwd())` adds the package in `docs/Project.toml` to make it visible for the documentation. Thanks to this command, you can add `using MyAwsomePackage` in `docs/make.jl` or in the markdown files to get access to methods from your package to generate the documentation or to add docstrings. 
> - The second command `include("docs/make.jl")` builds the documentation and put it in `docs/build`. Open `docs/build/index.html` to see your documentation.
> - The third command `Pkg.rm("MyAwsomePackage")` simply removes `MyAwsomePackage` to `docs/Project.toml`.

>[!TIP]
> See the Julia documentation generator [Documenter.jl](https://documenter.juliadocs.org) to learn how to build the documentation from the docstrings and markdown files.