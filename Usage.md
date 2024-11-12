### Introduction

Please note that ModHa is currently under BETA. This means it might be unstable, subject to change, not quite as good as you'd like, etc.

This helpfile documents the `demo.scd` file, which provides an introduction to the ModHa functionalities. It starts at the `Usage` section.

### Setting up the ModHa

After starting SuperCollider's IDE, two steps are needed to be able to use it.

First, one needs to boot SuperCollider's server so it can perform sound synthesis.

This can be done by *evaluating* this command (placing the text cursor on the line, or within the *( block )*, and pressing CTRL + ENTER):

```
s.boot;
```

Please note that you can alternatively press CTRL + B, or right-click the Server window, then select `Boot Server`.

Then, one needs to load the ModHa itself. This is done by evaluating the `gmDefDecoder.scd` file. Within the `demo.scd` file, this can be done remotely by evaluating:

```
(
this.executeFile(
    thisProcess.nowExecutingPath.dirname
    +/+ "gmDefDecoder.scd");
)
```

When evaluating this file, a global variable will be created within SuperCollider: `~gmDef`. This global variable gives access to several commands. Let's see the first one.

### Invoking single instruments

The easiest command to start with is:

```
~gmDef.invokeSingleView(\Luce);
```

When evaluated, this command will bring forth a simple window:

![](img/usage_singleView_luce_1.jpg)

This is our first instrument, let's start making some noise:

![](img/usage_singleView_luce_2.jpg)

 This is pretty self-explanatory. Let's do the same with an other instrument:

```~gmDef.invokeSingleView(\Rhodes);
~gmDef.invokeSingleView(\Rhodes);
```

Now the interface is a little bit different:

![](img/usage_singleView_rhodes_1.jpg)

Before detailing those differences, let's just see quickly how to use it:

![](img/usage_singleView_rhodes_2.jpg)

Do not hesitate to try out controls to see what they change ! I won't detail those interfaces here, see their relative help page (yet to be redacted).

But as you noticed, those two instruments have slightly different interfaces. This is because instruments themselves are different: Luce is a drone, it is a continuous synth that keeps playing indefinitely (like a didgeridoo would with circular breathing). Rhodes, on the other hand, is an instrument that emits discrete notes: sounds start at a precise point in time, last a certain duration, and vanish after some time (like a guitar, when plucked).

Hence, they imply different interfaces. Currently, there are four instrument types within the ModHa:

- continuous instruments: drones that keep playing indefinitely.

- discrete instruments: instruments that emit discrete sounds.

- effects: instruments that do not produce sound by themselves, but modify the sound they receive (like effect pedals). Please note that those synths cannot be used when using the  `invokeSingleView` command.

- inputs: instruments that interface an external source, like a microphne, via the computer's soundcard.

To get a list of every available instrument, sorted by type, evaluate this command:

```
~gmDef.dumpSynthsByType;
```

This will give you a list of symbols associated with each instrument, that you can use to invoke their windows:

```
~gmDef.invokeSingleView(symbol);
```

### Invoking several instruments

Let's get further and see the next command:

```
~gmDef.invokeInvoker;
```

This will bring front an interesting window:

![](img/invoker.jpg)

This window is split in two: on the bottom, a list of every available instrument the ModHa provides. They are sorted by types, then again by categories. On top, an interface we already saw in the previous example. Let's try clicking the `Luce` button (*continuous* > *drone*) right now to see what happens:

![](img/singleLuce.jpg)

Looks familiar? Ok, use the 2D slider to turn it on, and get back to the previous window. Let's create another instrument: Bougie (*continuous* > *drone*). Again, use the 2D slider to turn it on. You should now have two distinct drones running.

Let's get back to the first window, and click the "A" button:

![](img/invokerRootFreq.jpg)

Let's slow down a bit to explain what's going on here. But before we do, as drones can be tiring running constantly: most instrument have a mute button.

![](img/mutedNotMuted.jpg)

So if we only inspect the 'Luce' window just above, we'll quickly notice that there is no way to tune it. It is possible to change its octave, but not the note it plays. Same goes for the Bougie window. In fact, same goes with every instrument.

However, we were able to tune both at once using this little interface:

![](img/miniPlayerView.jpg)

### Orchestra, Conductor & Instruments

Let's get back to good ol' times, when computer music was but a crazy dream. How did composers play complex music ? They would use *orchestras*. What's an orchestra: a  bunch of *instruments*, all directed by a *conductor*.

This is what ModHa simulates. When using ModHa, you can see yourself as a *conductor*, deciding which *instruments* compose their *orchestra*, giving them *individual scores* to play, but *directing them all at once*.

It is time for some definitions.

We're mixing two semantic contexts:

- the *orchestra* context, a mental image that we're using to understand how this works.

- the *ModHa* context, a software architecture, which is technical and what not, but is *inspired* by the 'real' orchestra.

They're not quite the same. For example, what's called a *conductor* in the orchestra is called a *player* in the ModHa. More precisely, I use the *conductor* word as an analogy to explain what the *player* approximately does.

Here's our first key concepts:

- Player (*conductor*): it controls every connected *synth* at once when changing global parameters (parameters that are supposed to be the same for every synth): root frequency, tempo, rythm, scale, current beat, etc.

- Synth (*instrument*): this is what makes sound! It is a parametric sound synthesis unit, with a dedicated graphical interface. It could be a kick, a drone, an effect, etc. There's four types of them: *continuous*, *discrete*, *effect*, or *input*.

- Orchestra (*orchestra*): a collection of one or more *synth(s)*, usually connected to a single *player*. The *player* manipulates the whole *orchestra* at once (each of its *synths*).

- Section (*section*): an *orchestra* subsection, containing one or more *synth(s)*. As an example, a 'rythm' *section* could regroup a kick, a snare and a cymbal.

### Invoking *a player and* several instruments

Now that we have a better understanding of the ModHa context, let's see the previous example again:

```
~gmDef.invokeInvoker;
```

What this command really does is:

- creating a *player* and an interface to control it

- creating an interface to add *synths* to your *orchestra*

![](img/invokerExplained.jpg)

This will allow you to create your *orchestra* dynamically. When a new *synth* is added, it will be tuned to the correct root note if needed, its rythm signature will be the same as every other *synths*, and it will access to every effects the *orchestra* has available.

As an additionnal example, once every *synth* is playing, one can use the *player*'s bpm slider to accelerate every *synth* at once.

### Invoking a *player* and an *orchestra*

Now that we have those notions in mind, let's see the last command the ModHa provides:

```
~gmDef.invokeOrchestra;
```

This is similar to the previous one, but this time, instead of creating new windows, the *player* and every *synth* are contained within the same window.

It starts with a different *player* interface:



In fact, this interface almost doesn't provide more control than the previous one over the *player*, it is, however, much easier to manipulate.

In addition to the *player*, this interface starts with an empty *orchestra*. Unlike previous example, *synths* can't be added directly. First, one needs to create a *section*, which can be seen as a *synth* subgroup within the orchestra:



Once the section has been created, it appears on the top menu and can be accessed from here. Now, one can add synths to the *section*:



As before, this will bring up a *synth* selection menu, and once the *synth* is selected, it will appear within the interface:



Which concludes this general introduction to the ModHa.

We got a glimpse of this *player*/*synth* duality which is the heart of the software, and hopefully, this gave you an idea on its design.

Topics are covered in depth in their own helpfiles.

Have fun making music!

# TO BE REMOVED:

#### Getting started

This is a two steps process:

- load ModHa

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
