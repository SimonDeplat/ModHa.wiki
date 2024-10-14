This page documents functionalities that are planned to be added to the ModHa. They are listed by order of priority, but this order might be subject to change depending on various conditions.

#### To be fixed asap

- all clear

#### To be fixed

- all clear

#### Before BETA

- synth name indexing (reverb, reverb 2, etc)

- standard effects implementation
  
  - Compander
  - Sidechain
  - Echo
  - Distortion
  - Multi EQ (?)
  - LFO: need to think about it -> SinLFOAmp?
  - Spatialisation
  - Ringmod
  - Flanger
  - Repanner
  - MonoToStereo
  - StereoToMono
  - Resonator

- out views
  
  - amp -> limiter (+ spectro)

- BETA documentation

#### After BETA Release

- 'sticky' implementation
- save/load global project
  - save synth interconnections, fallback to defaultOut if needed
  - how to store this ?
    - A project folder should contain every save file to be easy to share
    - But reusing some part of a project within an other project would be cool too
- keyboard shortcuts
  - SHIFT + letter: global command | letter: synth command ?
  - enter: play/stop
  - tab | ctrl + tab: switch tab
  - SHIFT + s: show/hide sticky
  - ctrl + s: save (but what ?)
  - ctrl + shift + s: save as (but what ?)
  - ctrl + o: load (but what ?)
  - ctrl + q: quit
  - ctrl + f: fullscreen
- synth addition/deletion (UI)
  - are synths global or local ?
- synth parameters:
  - time parameter
  - frequency parameter
  - 'continuous' integer parameter
- pianoRoll
  - ambitus selection
  - copy-paste
  - octave selection
- sample player
- sample player with pianoRoll
- node view for synths wiring (effects / out)
- synths rythms can be shorter or larger than conductor's reference rythm
- ability to defer modifications to a point in time (start of a cycle)
- group modifications before applying at once (deferred or not)
- MIDI implementation
- panoptical view of orchestra / 'groups'
  - ability to mute from here
  - ability to access an instrument directly
- single synth effect chain
- scopeView 'chain'
- external inputs: save/load on project save/load
- difficulty levels
- clear semantic definitions
- documentation redaction
- tutorial redaction
- video tutorials production
- sound design, more synths
- GMStyle modification interface
- player != playerView to implement multi-windowing system, with signal alogrithm
- protos/ folder should contain classes/ & instances/ folders, maybe a better system
- is copy-paste system global or local to windows ?

#### After v1.0 Release

- pattern presets
- implement scale selection for every available scale (maqams, scriabin, etc)
  - implement scale tuning (just, pythagorean, etc)
- synths params can be controlled by autonomous controls (most notably envs, and single control manipulating several synths)
- chord progression utility
  - scale is updated according chord progression (V degree with major third issue)
- freqscope / scope bridge to see musical datas everywhere a bus can be plugged
- synthView: handles allow to resize controls
- keyboard / MIDI allows to focus and manipulate widgets
- multi sampler (with piano roll)
- multi-computer setup