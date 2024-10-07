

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

- First, you need to load ModHa's architecture so that SuperCollider can interpret its commands. This is done by evaluating *gmDefDecoder.scd*. You can either evaluate it directly after opening it, or execute it using code as done in this example. This will create a global variable, `~gmDef`, which will give you access to the tools you need to get the program started. You only need do this once.

- Once this is done, you can evaluate `~gmDef.invokeGrid(orchestra)` to invoke a window containing the desired orchestra. The orchestra is specified as an Array argument, containing 'sections' Arrays, which begin with a section name (a String), then an arbitrary number of valid ModHa synth Symbols:
  
  ```
  [
      ["Drum Section", \Kick, \CuboSnare],
      ["Note Section", \Rhodes, \Luce],
      ["Effect Section", \Reverb, \Reverb],
  ]
  ```

*note:* we'll be using this orchestra for the following examples

To get an overview of ModHa's available synth Symbols, evaluate `~gmDef.dumpSynthsByType;`. This will output available synths within SuperCollider's Post window, sorted by type. Currently, there are 4 synth types:

- _continuous_: a constant synth (a drone).
- _discrete_: a synth that starts then ends at specific points in time, like a guitar note.
- _effect_: a synth that takes other synths as inputs and modify their sound, like a guitar pedal.
- _input_: a synth that allows to plug external sources within the ModHa.

#### The interface

Now, that the program is started, let's get into it:

<img src="img/helloWorldDoc.png" title="" alt="" data-align="center">

ModHa tries to maintain as much simplicity as possible. Most of the time, the window will display one or two menus on the screen, and a specific interface.

When the program starts, it will display the 'Player Interface', which can be accessed by clicking the main menu's leftmost button.

The *Player* is the conductor of our orchestra. It will modify every instrument at once, so that they keep playing together. Mainly, it will ensure they play with the same rythm, and the same scale. It will also start and stop the orchestra.

We'll get back to the *Player* a little bit later.

In addition to the *Player*, the main menu allows access to every sections of the orchestra (which have been defined with `~gmDef.invokeGrid(orchestra)`):

<img src="img/mainMenu.png" title="" alt="" data-align="center">

Selecting a section will display its focused instrument (synth) interface, and will display an other menu on the left side, which allows to navigate between the section instruments:

<img src="img/sectionView.png" title="" alt="" data-align="center">

#### Making some sound

Let's stop explanations for now, and let's make some sound!

For now, the easiest way to do so is to use the 'Luce' instrument, a *continuous* synth, which is in the 'Note Section'. It can be activated by clicking/moving the mouse within its 2DSlider interface:

<img src="img/luceDemo.png" title="" alt="" data-align="center">

Once you've got some sound, you can start playing with the `BW Ratio` slider, the `spread` slider, and the `freq mul.` selector.

#### Tuning with the Player

You've probably noticed that the `freq mul.` selector allows you to jump by octaves, but that you cannot control the instrument frequency.

In the ModHa, most instruments do not have direct control of their frequency. Instead, they're all controlled at once by the *Player*. Let's get back to its interface, and play with the frequency interface:

<img src="img/freqInterface.png" title="" alt="" data-align="center">

Either by using the slider or the named buttons, you can tune the whole orchestra at once, ensuring every instrument plays the same scale. This is also true for the rythm interface.

#### Starting rythm

For now, *continuous* synths can be played and heard, but *discrete* cannot. This is because the *Player*'s rythm didn't start yet. Let's start it now using the dedicated button:

<img src="img/startStop.png" title="" alt="" data-align="center">

#### Drawing rythm

Now that the Player is giving rythm (like a conductor would conduct the orchestra with their baton), we can see how *discrete* instrument operates. Let's get back to the Drum Section, and assign a rythm to the Kick instrument:

![](img/sequencer.png)

This can be confusing at first, but playing a *discrete* instrument requires two steps:

- first, starting the *Player* rythm

- second, 'drawing' the rythm that should be played within the instrument sequencer

Again, you can also try out other controls to see how they modify the instrument sound.
