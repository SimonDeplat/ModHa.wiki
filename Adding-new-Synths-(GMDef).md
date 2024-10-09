One of the purpose of the ModHa is to be able to quickly add new synths to your orchestras so you don't depend on built-in synths presets. Sound design is at the heart of electronic music, and as such, I wanted to give as much liberty to the user as possible.

#### Context: SuperCollider & the Graphical Module

SuperCollider is an awesome tool to produce music. Any kind of music. However, I personally find that typing code can be a slow and tedious process, especially when you don't know how programming works. Graphical User Interfaces (GUI), on the other hand, sacrifices some liberty to give you quick control over the sound your making.

SuperCollider comes with a rather simple GUI system which, in my opinion, is lacking two features. First, it is visually outdated, with a Windows 95 feeling that doesn't feel as aesthetic as the sound SC produces. Second, widgets it provides are standard computer widgets. What I mean by that, is that music context calls for sliders that responds to mouse and keyboard inputs the way a guitar responds to hand movement. Music widgets can be designed to include advanced behaviours that allow live improvisation, that are adapted to some kind of sounds, etc.

Hence the reason why I started to develop the Graphical Module Quark, an extension which provides a new collection of SuperCollider widgets to developers who are interested in exploring the context of GUI interactions.

#### What is Modha ?

ModHa simulates what a conductor & his orchestra might do. This is the SuperCollider part: a software architecture that deals with musicians and instruments, allowing to change someone's score, plug someone else into a reverb, change everyone's tempo at once, etc. In order for you to control this, it provides a window with big shiny buttons, which is a simplified representation, a mirror, of the underlying algorithm.

#### GMDef

Now why am I explaining all this cryptic stuff ? Well, here we go: within the ModHa, instrument (Synths) are defined in a special file format called GMDef. If you write a GMDef file and place it inside the right folder, the ModHa will read it automatically when it starts, build its graphical interface, connect it to the Player, allow you to plug it into effects, provide a save file system, etc. In other words, you've just added a new instrument to your orchestra.

GMDef stands for **G**raphical **M**odule Synth **Def**inition. An other way to define the ModHa is just a GMDef decoder that will build a DAW around it.

#### SynthDef

Let's get back to SuperCollider. You can do a lot of different things with it, but if you plan to make some music, there's one thing you'll always have to do regardless of the rest: build a synth. This is a two step process.

First, you need to describe how the synth will sound. This follows a particular syntax:

```
(
SynthDef(\mySynth, { |out = 0, amp = 0.2, freq = 440|
    var snd = SinOsc.ar(freq);
    var env = EnvGen.kr(
        Env.perc,
        doneAction: Done.freeSelf
    );
    snd = snd * env;
    snd = snd * amp;
    snd!2;
    Out.ar(out, snd);
}).add;
)
```

Evaluating this once within SuperCollider will make it accessible. This is a simple sine with a percussive envelope.

There's three distinct information that are important here:

- `\mySynth`

This is the synth definition name, a unique identifier that allows SuperCollider to retrieve the SynthDef when it should be played.

- `|out = 0, amp = 0.2, freq = 440|`

Those are the synth parameters, which can modified. Notably, here, the changing the `freq` parameter will allow to pitch the synth.

- ```var
  var env = EnvGen.kr(
    Env.perc,
    doneAction: Done.freeSelf
  );
  snd = snd * env;
  snd = snd * amp;
  snd!2;
  Out.ar(out, snd);
  ```

This is the definition itself: a formula that describes the physics of the sound. In other word, this is signal processing.

Now that the definition is loaded, we can use it to trigger actual synths:

`Synth(\mySynth)`

`Synth(\mySynth, [\freq, 330])`

#### Grahical incertitude

At this point, we produce sound, but we have no graphical interface. It would be good to have, let's say, a slider to control the synth frequency.

But a problem arises at this point: the computer has absolutely no idea what he's doing! Since we're humans, we have the ability to think about the problem quickly. This is a frequency parameter, but we can only hear frequencies between 20 and 20K Hz, so the slider should be restricted to those values. And since frequencies follow an exponential scale, so should the slider.

The computer can't make those statements easily. I guess an AI could do it, but maybe we know our synth is a bass synth, and even if it has a frequency parameter, it should only span between 50 and 1000 Hz ? This makes the problem even more difficult.

So we can't only provide a SynthDef to the computer. We also need to provide metadatas about the SynthDef so the computer knows how to handle it.

Here's how our `freq` parameter metadatas could look like:

```
(
    symbol: \freq,
    default: 440,
    min: 20,
    max: 20000,
    scale: \exp,
)
```

Since we're here, maybe metadatas aren't restricted to the synth parameter, but concern the whole SynthDef itself ? We could indicate a synth name, whether it is discrete or continuous, if it should be re-tuned when the scale changes...

```
(
    name: "PercussiveSine",
    symbol: \mySynth,
    category: \basic,
    type: \discrete,
    tunable: true,
)
```

So this is what a GMDef file is: a SynthDef along some metadatas that can be interpreted by the ModHa to include it inside its DAW architecture:

![](img/overallArchitecture.png)

#### GMDef file specifications

/!\ IN CONSTRUCTION /!\
