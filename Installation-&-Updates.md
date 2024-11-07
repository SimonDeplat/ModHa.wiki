### Installation

#### SuperCollider installation

ModHa is built with the SuperCollider language. So you'll need it installed!

Check the [official SuperCollider download page](https://supercollider.github.io/downloads.html) to get started.

#### Downloading the project

Once SuperCollider is installed, you can fetch the ModHa Git repository, either using the GitHub interface (Code -> Download ZIP), or using `git clone https://github.com/SimonDeplat/ModHa.git` within a terminal.

Once this is done, I recommend you opening the `demo.scd` file within SuperCollider, which covers the rest of the installation.

Then, you'll be ready to [get started using the interface](Usage).

#### GraphicalModule installation

This is can be done easily by following the `demo.scd` file instructions.

On top of SuperCollider, you will need the [GraphicalModule](https://github.com/SimonDeplat/Graphical-Module) Quark (extension) installed to display the software GUI.

You can either use the dedicated interface (in ScIDE, Language > Quarks), or evaluate `Quarks.install("GraphicalModule");` to fetch the repository.

Once the Quark is installed, you'll need to recompile the Class Library (CTRL + SHIFT + L, `thisProcess.recompile`, or restart ScIDE).

### Updates

Since the ModHa is still in BETA, I'd advocate making a copy of your presets folder before updating, if needed.

Usually, you should update the Graphical-Module Quark when updating the ModHa, as their development is strongly tied. Simply evaluate `Quarks.update("GraphicalModule");`, then recompile.

Then, either re-download the Git repository or `git pull` to update your local repo.

Keeping SuperCollider up-to-date might be a plus, although everything should work fine, except if you run a very old version of SuperCollider.