#### Ye be warned

So yeah. That's the most exciting part. It discusses the internal algorithm. This is about code. You only want to read this if you plan to fork, develop, study or copy the project's underlying architecture. You need to be comfortable with the Graphical User Interface and the GMDef file format. You need to be comfortable with SuperCollider, OOP, how code operates.

Still here? Good. Let's go.

#### OOP & Prototypes

ModHa follows the *Object Oriented Programing* paradigm. Everything is an Object, you get access to Classes, which allow you to create Instances, which you can manipulate using Methods.

SuperCollider's language is *interpreted*. This means your program isn't compiled. It is constructed on the fly, accessing pre-compiled functionalities. As such, SuperCollider doesn't allow Class creation after it has started. Before the interpreter starts, its whole Class library is compiled, and, after this, new Classes *cannot* be compiled without recompiling the whole Class Library again, which in turns requires the interpreter to restart completely, losing its current state.

ModHa is fully interpreted. It could be compiled: it would then be faster, but would also be very rigid. Since one of its goals is to provide a modular DAW system, it values flexibility over performance.

So ModHa is providing access to Classes but cannot compile Classes? Yep: it doesn't really provide access to Classes. SuperCollider implements a workaround to this compiling problem. Interpreting a certain type of `Dictionary`, an `Event`, allows to create an Object simulation called a *Prototype*. Prototypes are dicitonaries that are interpreted as objects even if they're not. This is what ModHa provides you.

One issue with this is to simulate the class variable / instance variable distinction. In short, this what it looks like:

```
var myClass = (
init: { |self|
    self[\instanceVariable] = "data"; 
},

classVariable: "sharedData",

method: { |self, argument|
    self[\instanceVariable] = argument;
},
);

var myInstance = ().parent_(myClass);
myInstance.init;
myInstance.method(value);
```

Keys explicitely set within the `myClass` event will be shared across every event that inherits from this event (like the `classVariable` key in this example). In other words, they will act as class variables. Here, `myInstance[\classVariable] = "foo";` would modify every 'instance' of 'myClass'.

However, when accessing a key that *do not* exist in a 'child event', this key will only be added to this particular 'child event'. As such, I'm using the `init` method to act as a constructor: in this case `myInstance[\instanceVariable]` will not be shared with any other 'instance' of this class.

I know this is confusing. It takes practice to understand what the problem is. But you'll only need to understand this properly if you need to implement your own classes. If you're just trying to understand how the algorithm works, just remember that instance variables are declared within `init`.

#### Signal system

<img src="img/signalSystem.png" title="" alt="" data-align="center">