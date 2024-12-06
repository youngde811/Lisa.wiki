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

_Macro_. Creates an internal Lisa class identified by _name_ that can be instantiated as a fact within the knowledge base. The _slot-names_ are analogous to class slots, but without any of the keyword arguments. Templates are a convenient way of specifying concepts that don't need the full support of CLOS, but frankly they're really only in place to ease the transition from CLIPS and related systems.

`(defimport class-name)`

_Macro_. A convenience macro that imports the symbols associated with a class into whatever Lisa-related package the developer wishes. The symbols imported reflect the name of the class and all of its immediate slots. If taxonomic reasoning is enabled, then the class's ancestors are imported as well.

`(deffacts deffact-name (key*) fact-list*)`

_Macro_. Registers a list of facts that will be automatically inserted into the knowledge base upon each RESET. The _deffact-name_ is the symbolic name that will be attached to this group of facts; _fact-list_ is a list of fact specifiers. The format of each fact specifier is identical to that found in an ASSERT form, minus the assert keyword. There are currently no supported keywords for this macro.

`(assert (fact-specifier))`

_Macro_. Inserts a fact identified by _fact-specifier_ into the knowledge base. There are two forms of ASSERT: the first operates on template-based facts, the other on CLOS instances. For templates, ASSERT takes a symbol representing the name of the template, followed by a list of _(slot-name value)_ pairs:

`(assert (frodo (name frodo) (age 100))`

If the template associated with a fact has not been declared prior to its assertion, Lisa will signal a continuable error.

For instances of user-defined classes, ASSERT takes a form that must evaluate to a CLOS instance:

`(assert ((make-instance 'frodo :name 'frodo :age 100)))`

or:

```
(let ((?instance (make-instance 'frodo :name 'frodo)))
  (assert (?instance)))
```

or:

```
(defun add-my-instance (frodo-object)
  (assert (#?frodo-object)))
```

This last example makes use of the #? reader macro, which Lisa offers as a user-customizable feature. It's simply a short-hand notation for `(identity frodo-object)`.

`(retract fact-or-instance)`

_Function_: Removes a fact or instance from the knowledge base. In the case of a template-based fact, _fact-or-instance_ may be either a symbol representing the name of the fact, or an integer mapping to the fact identifier; for CLOS objects _fact-or-instance_ must be an instance of STANDARD-OBJECT.

`(assert-instance instance)`

_Function_: Inserts a CLOS instance into the knowledge base.

`(retract-instance instance)`

_Function_: Removes a CLOS instance from the knowledge base.
