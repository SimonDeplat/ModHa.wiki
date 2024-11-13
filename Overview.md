### ModHa!

ModHa is a Digital Audio Workstation (DAW) built with the [SuperCollider language](https://supercollider.github.io/).

It provides an easy-to-use interface to build musical loops quickly, simulating an orchestra directed by a conductor:

![](img/singleViewDemo.jpg)

As illustrated in this picture, it focuses on simplicity!

Still, it provides several modular graphical interfaces depending on your needs:

- live music production

- single track production

- multi track production

- drone generation

- applying effects to external instruments

- and more!

See the [[usage page|Usage]] for an extended graphical interface overview, or the [[installation page|Installation-&-Updates]] to get started.

Have fun!

### A programmable software

But there's more. ModHa's default graphical interface is self-sufficient, and allows you to produce complex music.

However, for those interested in programming, two additional steps are provided.

First, one can add new synths to the software. Using the [SuperCollider language](https://supercollider.github.io/), users can write their own sound synthesis units, following a simplified file format which will bind the synth to ModHa's internal algorithm automagically, and automate GUI construction. See the [[GMDef documentation page|Adding-new-Synths-(GMDef)]] for more on this topic.

Second, ModHa (or rather its underlying architecture, *gmDefDecoder*) tries to provide a framework architecture that allows advanced users to define their own algorithms. In short, it follows OOP paradigm and provides ready-made classes that you can either use or override to modify the software. This, however, requires good programming knowledge, and SuperCollider skills. But if you're interested, see the [[GMDefDecoder (internal algorithm)|GMDefDecoder:-Internal-Algorithm]] to learn more about this.