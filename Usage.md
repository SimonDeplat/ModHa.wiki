#### Foreword
Please note that ModHa is currently under BETA. This means it might be unstable, subject to change, not quite as good as you'd like, etc.

#### Getting started
The best way to use the ModHa is to use the *invokeGrid.scd* file as a template:

```
(
this.executeFile(
    thisProcess.nowExecutingPath.dirname
    +/+ "gmDefDecoder.scd");

~gmDef.invokeGrid([
    ["DrumKit", \Kick, \CuboSnare, \WhiteEnv],
    ["Bass", \BassSaw],
    ["Keyboards", \EnvSine, \Pulsar, \TwoModsFM2, \Rhodes],
    ["Drones", \Bougie, \Luce, \Lizard],
    ["Inputs", \MonoIn],
    ["Effects", \Reverb, \Feedback],
]);
)
```

Evaluating this file will bring forth a ModHa window instance with several available instruments, allowing you to make music.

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

To get an overview of ModHa's available synth Symbols, evaluate `~gmDef.dumpSynthsByType;`. This will output available synths within SuperCollider's Post window, sorted by type. Currently, there are 4 synth types:

- _\continuous_: a constant synth (a drone).
- _\discrete_: a synth that starts then ends at specific points in time, like a guitar note.
- _\effect_: a synth that takes other synths as inputs and modify their sound, like a guitar pedal.
- _\input_: a synth that allows to plug external sources within the ModHa.

#### The interface

Now, that the program is started, let's get into it:

![](img/helloWorldDoc.jpg)
