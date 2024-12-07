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
   medical applications, along with numerous research projects within universities around the world.
  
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

As of December 2024, Lisa is undergoing a re-home effort to GitHub. Once accomplished, there are numerous upgrades
planned, including support for logging, metrics collection and new conditional elements.

Lisa should be considered stable and production quality. It is known to have been used in at least one commercial
system, as well as numerous university and corporate research projects.

## Documentation ##

Full documentation on the Lisa programming environment may be found [here](https://github.com/youngde811/Lisa/wiki/The-Lisa-Reference-Guide).

## Authors ##

[David E. Young](mailto://streetrod750@protonmail.com)

## Footnotes ##

<a name="ReteCreds">1</a>: "Rete: A Fast Algorithm for the Many Pattern/Many Object Pattern Match Problem" Charles L. Forgy, Artificial Intelligence 19(1982), 17-37.

<a name="PAIP">2</a>: "Paradigms of Artificial Intelligence Programming: Case Studies in Common Lisp" Peter Norvig, (1991).