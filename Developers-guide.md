This tutorial explains how to develop on a repository from the control-toolbox ecosystem. For the presentation, we consider the [CTApp.jl](https://github.com/control-toolbox/CTApp.jl) repository. We suppose you have installed [Julia](https://julialang.org/downloads/).

## Clone the repository on local disk

Got to the location of your choice where the repository will be put. For instance,

```bash
cd ~/dev
```

Copy the `ssh` or `html` url:

<img width="600" alt="clone" src="https://github.com/user-attachments/assets/720759ab-760f-450a-8ce7-b3abdd7643de">

<p>
<p>
and clone the repository:

```bash
git clone git@github.com:control-toolbox/CTApp.jl.git
```

## Install VSCode

We recommend to use &nbsp; <a href="https://code.visualstudio.com">
<img src="https://github.com/user-attachments/assets/793b0702-1838-4415-ba25-5d43c26168e8" width="16em">
 Visual Studio Code
</a> &nbsp; to develop. Install Visual Studio Code (denoted also VSCode).

Then, install the [Julia extension](https://marketplace.visualstudio.com/items?itemName=julialang.language-julia).

We recommend to install the following extensions which are not necessary for a basic usage:

- [Github Actions](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-github-actions)
- [GitHub Markdown Preview](https://marketplace.visualstudio.com/items?itemName=bierner.github-markdown-preview)
- [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)
- [Jupyter Notebook Renderers](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter-renderers)
- [Markdown Preview for Github Alerts](https://marketplace.visualstudio.com/items?itemName=yahyabatulu.vscode-markdown-alert)

## Run unit tests

- Run VSCode and open the folder `~/dev/CTApp.jl`.

<img width="300" alt="open folder" src="https://github.com/user-attachments/assets/3d0d449b-3161-47d2-a95a-d35742e9e8dd">

<p>
<p>

- Open a [terminal in VSCode](https://code.visualstudio.com/docs/terminal/basics), open <a href="https://docs.julialang.org/en/v1/manual/getting-started/">Julia's interactive session (known as REPL)</a> and then write the following commands.

```julia
using Pkg
Pkg.activate(".")
Pkg.test()
```

## Build the documentation

- Open a [terminal in VSCode](https://code.visualstudio.com/docs/terminal/basics), open <a href="https://docs.julialang.org/en/v1/manual/getting-started/">Julia's interactive session (known as REPL)</a> and then write the following commands, replacing `CTApp` by the name of your package.

```julia
using Pkg
Pkg.activate("docs")
Pkg.develop(path=pwd()); include("docs/make.jl"); Pkg.rm("CTApp")
```



