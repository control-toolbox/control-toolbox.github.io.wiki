Welcome to the control-toolbox.github.io wiki!

## Start dev

In the following, `DEV_ROOT` is a variable standing for the root where the git repositories are stored. For example, 
```bash
export DEV_ROOT=${HOME}/dev.
```

#### Clone the git repository
```bash
cd $DEV_ROOT
git clone git@github.com:control-toolbox/control-toolbox.github.io.git
```

#### Create the ct conda environment 

##### Creation from scratch
```bash
cd $DEV_ROOT/control-toolbox.github.io
conda env create -f pkg/env/ct-<YOUR_OS>.yaml
```
Where <YOUR_OS> must be replaced by ```linux```, ```mac``` or ```windows```, according to the platform used.

##### Rebuild the environment
```bash
conda activate base
conda env remove --name ct
```
Then use the "Creation from scratch" to build the gallery environment.

#### Activate the ct conda environment
```bash
conda activate ct
```

#### You can use VSCode to code

See https://www.julia-vscode.org/docs/dev/gettingstarted/