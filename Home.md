V2 Release candidates
=====================


Version 2 of QualityAssistant brings some core changes of critics handling. These changes come from [Renraku](https://github.com/Uko/Renraku) model. At the moment you can install the latest release candidate from the configuration browser of Pharo5.

UX changes
----------

###Multiple critics

Now you will see more than one critic of the same rule, if there are multiple violations.

![critics](wiki/critics.png)

###Highlights & Prefixes

If possible, the critic text will be prefixed with the _name_ of the faulty part (variable, message, method, etc…). These prefixes as well as **source code highlight** are **not implemented** for many critics, although it is possible to do it. If you will find such a case, please report it here: https://github.com/Uko/Renraku/issues.

###Autofix

Autofix got more sophisticated, it can provide more solutions than just ones available in transformation rules. However, **previewing changes** (i.e. before-after diff) is **not** as **nice** as it was. Sorry for inconveniences, I hope that we will have a solution for this in the future.

###Inspector & Spotter Plugins

Now the plugins in Inspector and Spotter can be toggled in **settings** (QualityAssistant group) and are **disabled** by default.

Critic Objects
--------------