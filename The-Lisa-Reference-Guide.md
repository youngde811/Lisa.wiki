# Welcome to the Lisa Reference Guide #

This guide describes in detail the programming interface to Lisa. It is *not* a tutorial on production-rule systems; readers are assumed to have a working knowledge of rule-based systems and their development. This document also does not cover a detailed description of Lisa's implementation of the Rete algorithm; it is simply a reference to programming with Lisa.

## The Programming Language ##

This section describes the publicly-available operators in the LISA language, separated into various categories:

- _Fact-related operators_: Language elements dealing with facts.
- _Rule-related operators_: Language elements dealing with rules.
- _CLOS-related operators_: Language elements dealing with CLOS instances.
- _Engine-related operators_: Language elements dealing with operations on an inference engine.
- _Environment-related operators_: Language elements dealing with the Lisa environment.
- _Debugging-related operators_: Language elements useful during system development.

### Fact-Related Operators ###

`(deftemplate name () (slot-name*))`

Macro. Creates an internal Lisa class identified by _name_ that can be instantiated as a fact within the knowledge base. The _slot-names_ are analogous to class slots, but without any of the keyword arguments. Templates are a convenient way of specifying concepts that don't need the full support of CLOS, but frankly they're really only in place to ease the transition from CLIPS and related systems. 
