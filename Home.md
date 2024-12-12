# Welcome to the Lisa Wiki #

Lisa is a production-quality expert-system shell, developed atop an optimized implementation of Charles Forgy's Rete
algorithm, a very efficient mechanism for solving the difficult many-to-many matching problem<sup>[1](#ReteCreds)</sup>. Lisa is written in
modern Common Lisp and the Common Lisp Object System (CLOS), with a smattering of the Meta Object Protocol (MOP)
sprinkled about.

Unique to Lisa is the ability to reason over CLOS objects without imposing special class hierarchy requirements; thus
it should be possible to easily augment existing CLOS applications with reasoning capabilities. As Lisa is an extension
to Common Lisp, the full power of the Lisp environment is always available. Lisa-enabled applications should run on any
ANSI-compliant Common Lisp platform.

## Project Goals ##

The Lisa project is driven by a number of important goals:

- _Unrestricted availability_: Lisa is intended to be freely available to anyone interested in applying classic
   expert-systems technologies to real-world problems today. Production-rule systems still have their place within the
   AI community, regardless of the infatuation of LLM AIs. Indeed, Lisa is known to be currently used for logistics and
   planning applications, along with numerous research projects within universities around the world.
  
- _Portability_: Vendor neutrality is a significant project goal, not because I disapprove of commercial software but to
  ensure Lisa is available on as many platforms as I can manage. As previously mentioned, Lisa is implemented in ANSI
  Common Lisp; currently, all development is being done using SBCL. Every effort will be made to avoid the use of
  implementation-specific functionality; in the cases where a non-ANSI feature must be used (e.g. multiprocessing
  support), Lisa will attempt to support the major Lisp implementations either through conditional evaluation or the use
  of a portable library.

- _Familiarity_: Lisa's production-rule system has its roots in CLIPS, making it readily familiar to developers who've
  worked with either that product, or something similar.

- _Flexibility_: Lisa reasons over CLOS objects without requiring changes to an application's class hierarchy. In
  addition, the full power of Common Lisp is available for use within productions; there is no dichotomy between Lisa's
  programming language and its implementation.

- _Simplicity_: Along with portability, the project strives for simplicity and elegance at the functional, architectural
  and source code levels. This doesn't mean Lisa should have limited usefulness or suffer from poor performance; rather,
  it should be possible for new developers to easily understand the code layout and behavior. Unless performance
  absolutely demands otherwise, clarity of design and implementation will take precedence.

## Project Status ##

Version 3.2 was the latest official release on SourceForge, with its major improvement being the addition of support for
Certainty Factors (CF), as described by Peter Norvig<sup>[2](#PAIP)</sup>.

As of December 2024, Lisa underwent a re-home effort to GitHub; it builds and runs successfully on SBCL 2.4.11. There are now numerous upgrades planned, including support for logging, metrics collection and new conditional elements.

Lisa should be considered stable and production quality. It is known to have been used in at least one commercial
system, as well as numerous university and corporate research projects.

## Documentation ##

Full documentation on the Lisa programming environment may be found [here](https://github.com/youngde811/Lisa/wiki/The-Lisa-Reference-Guide).
See the _Getting Started_ section first, for details on easily configuring your SBCL/Emacs environment for Lisa use and development.

## Example ##

Lisa, as it has for decades, successfully runs the Monkey and Bananas rulebase, a classic AI planning problem. SBCL 2.4.11 was used as the test Lisp implementation, and the CLOS version of the MaB rulebase was used:

```lisp
CL-USER> (load (translate-logical-pathname "lisa:examples;mab-clos.lisp"))
T
CL-USER> (in-package :lisa-user)
#<PACKAGE "LISA-USER">
LISA-USER> (run-mab)
Starting run.
Monkey jumps off the GREEN-COUCH onto the floor.
Monkey walks to T2-2.
Monkey climbs onto the RED-COUCH.
Monkey climbs onto the BIG-PILLOW.
Monkey grabs the RED-CHEST.
Monkey throws the RED-CHEST off the BIG-PILLOW onto the floor.
Monkey jumps off the BIG-PILLOW onto the floor.
Monkey walks to T1-3.
Monkey grabs the RED-KEY.
Monkey walks to T2-2 holding the RED-KEY.
Monkey opens the RED-CHEST with the RED-KEY revealing the LADDER.
Monkey drops the RED-KEY.
Monkey climbs onto the RED-CHEST.
Monkey grabs the LADDER.
Monkey jumps off the RED-CHEST onto the floor.
Monkey walks to T7-7 holding the LADDER.
Monkey drops the LADDER.
Monkey climbs onto the LADDER.
Monkey grabs the BLUE-CHEST.
Monkey throws the BLUE-CHEST off the LADDER onto the floor.
Monkey jumps off the LADDER onto the floor.
Monkey grabs the LADDER.
Monkey walks to T8-8 holding the LADDER.
Monkey drops the LADDER.
Monkey climbs onto the LADDER.
Monkey grabs the GREEN-CHEST.
Monkey throws the GREEN-CHEST off the LADDER onto the floor.
Monkey jumps off the LADDER onto the floor.
Monkey walks to T2-2.
Monkey grabs the RED-KEY.
Monkey walks to T8-8 holding the RED-KEY.
Monkey opens the GREEN-CHEST with the RED-KEY revealing the BLUE-KEY.
Monkey drops the RED-KEY.
Monkey climbs onto the GREEN-CHEST.
Monkey grabs the BLUE-KEY.
Monkey jumps off the GREEN-CHEST onto the floor.
Monkey walks to T7-7 holding the BLUE-KEY.
Monkey opens the BLUE-CHEST with the BLUE-KEY revealing the BANANAS.
Monkey drops the BLUE-KEY.
Monkey climbs onto the BLUE-CHEST.
Monkey grabs the BANANAS.
Monkey eats the BANANAS.
Monkey is satisfied: #<MONKEY {7005BDC793}>
Evaluation took:
  0.053 seconds of real time
  0.053909 seconds of total run time (0.049362 user, 0.004547 system)
  [ Real times consist of 0.011 seconds GC time, and 0.042 seconds non-GC time. ]
  [ Run times consist of 0.011 seconds GC time, and 0.043 seconds non-GC time. ]
  101.89% CPU
  572 lambdas converted
  27,305,904 bytes consed
  
NIL
```

## Author ##

[David E. Young](mailto://streetrod750@protonmail.com)

## Footnotes ##

<a name="ReteCreds">1</a>: "Rete: A Fast Algorithm for the Many Pattern/Many Object Pattern Match Problem" Charles L. Forgy, Artificial Intelligence 19(1982), 17-37.

<a name="PAIP">2</a>: "Paradigms of Artificial Intelligence Programming: Case Studies in Common Lisp" Peter Norvig, (1991).