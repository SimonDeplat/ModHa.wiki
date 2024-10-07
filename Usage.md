#### Foreword

Please note that ModHa is currently under BETA. This means it might be unstable, subject to change, not quite as good as you'd like, etc.

#### Getting started

First, you need to boot the SuperCollider server. To do so, either to press CTRL + B, evaluate `s.boot;`, or right-click the Server window, then select `Boot Server`.

The best way to use the ModHa is to use the *invokeGrid.scd* file as a template:

```
(
this.executeFile(
    thisProcess.nowExecutingPath.dirname
    +/+ "gmDefDecoder.scd");

~gmDef.invokeGrid([
    ["Drum Section", \Kick, \CuboSnare],
    ["Note Section", \Rhodes, \Luce],
    ["Effect Section", \Reverb, \Reverb],
]);
)
```

Evaluating this file (CTRL + ENTER) will bring forth a ModHa window instance with several available instruments, allowing you to make music.

This is a two steps process:

- First, you need to load ModHa's architecture so that SuperCollider can interpret its commands. This is done by evaluating *gmDefDecoder.scd*. This will create a global variable, `~gmDef`, which will give you access to the tools you need to get the program started. You only need to do it once.

- Once this is done, you can evaluate `~gmDef.invokeGrid(orchestra)` to invoke a window containing the desired orchestra. The orchestra is specified as an Array argument, containing 'sections' Arrays, which begin with a section name (a String), then an arbitrary number of valid ModHa synth Symbols:
  
  ```
  [
      ["Drum Section", \Kick, \CuboSnare],
      ["Note Section", \Rhodes, \Luce],
      ["Effect Section", \Reverb, \Reverb],
  ]
  ```

*NOTE:* we'll be using this orchestra for the following examples

To get an overview of ModHa's available synth Symbols, evaluate `~gmDef.dumpSynthsByType;`. This will output available synths within SuperCollider's Post window, sorted by type. Currently, there are 4 synth types:

- _\continuous_: a constant synth (a drone).
- _\discrete_: a synth that starts then ends at specific points in time, like a guitar note.
- _\effect_: a synth that takes other synths as inputs and modify their sound, like a guitar pedal.
- _\input_: a synth that allows to plug external sources within the ModHa.

#### The interface

Now, that the program is started, let's get into it:

![](img/helloWorldDoc.png)

ModHa tries to maintain as much simplicity as possible. Most of the time, the window will display one or two menus on the screen, and a specific interface.

When the program starts, it will display the 'Player Interface', which can be accessed by clicking the main menu's leftmost button.

The *Player* is the conductor of our orchestra. It will modify every instrument at once, so that they keep playing together. Mainly, it will ensure they play with the same rythm, and the same scale. It will also start and stop the orchestra.

We'll get back to the *Player* a little bit later.

In addition to the *Player*, the main menu allows access to every sections of the orchestra (which have been defined with `~gmDef.invokeGrid(orchestra)`):

![](img/mainMenu.png)

Selecting a section will display its focused instrument (synth) interface, and will display an other menu on the left side, which allows to navigate between the section instruments:

![](img/sectionView.png)

#### Make some sound

Let's stop explanations for now, and make some sound
