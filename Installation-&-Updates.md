### Installation
#### SuperCollider installation
ModHa is built with the SuperCollider language. So you'll need it installed!

Check the [official SuperCollider download page](https://supercollider.github.io/downloads.html) to get started.

#### Graphical-Module installation
On top of SuperCollider, you will need the Graphical-Module Quark (extension) installed to display the software controls.

You can either use the dedicated interface (in ScIDE, Language > Quarks), or evaluate `Quarks.install("GraphicalModule");` to fetch the repository. Once the Quark is installed, you'll need to recompile the Class Library (CTRL + SHIFT + L, or restart ScIDE).

#### ModHa files
When this is done, simply fetch the Git repository, either by hand or using `git clone https://github.com/SimonDeplat/ModHa.git`.

Then, you're ready to [get started](https://github.com/SimonDeplat/ModHa/wiki/Usage).

### Updates
Since the ModHa is still in BETA, I'd advocate making a copy of your presets folder before updating, if needed.

Usually, you should update the Graphical-Module Quark when updating the ModHa, as their development is strongly tied. Simply evaluate `Quarks.update("GraphicalModule");`, then recompile.

Then, either re-download the Git repository or `git pull` to update your local repo.

Keeping SuperCollider up-to-date might be a plus, although everything should work fine except if you run a very old version of SuperCollider.