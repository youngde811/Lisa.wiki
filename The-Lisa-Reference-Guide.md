# Welcome to the Lisa Reference Guide #

This guide describes in detail the programming interface to Lisa. It is *not* a tutorial on production-rule systems; readers are assumed to have a working knowledge of rule-based systems and their development. This document also does not cover a detailed description of Lisa's implementation of the Rete algorithm; it is simply a reference to programming with Lisa.

## Getting Started ##

Lisa requires at least ASDF 3.3.1 for system management, along with Quicklisp. The latest releases of SBCL may be
customized to include newer versions of ASDF within a core file. See the _References_ section below for useful links.

### SBCL ###

Lisa is now currently being developed on SBCL version 2.5.0, and requires both ASDF 3.3.1 and Quicklisp. The former is
available from your SBCL installation; the latter may be retrieved and installed via a convenience script in the Lisa
distribution: _bin/sbcl-config.sh_. **NB**: if you use _sbcl-config.sh_ to configure your SBCL environment, then ASDF
will be loaded for you. Alternatively, you may build a custom SBCL core file using Lisa's _sbcl/sbcl-core.lisp_.

**Configuring SBCL the Easy Way**

For Emacs users: if you're on a UNIX-en system (including MacOS), simply run _bin/sbcl-config.sh_. This script will
download Quicklisp, install it properly, and configure the Emacs Slime helper that understands both SBCL and
Quicklisp. Once completed successfully, you simply need to evaluate _M-x slime_; you should have an SBCL instance
running that is ready for Lisa.

Now, from within SBCL (in the CL-USER package), evaluate _(load "install")_. Lisa's DEFSYSTEM should load and compile
all of Lisa's components. Now you're ready to go.

To build a knowledge base, write your production rules using the various source examples (and this document) as your
guide and load the file(s) into Lisp. You can then change to the LISA-USER package and experiment. Look for the examples
in _lisa:examples;_.

A note to CLISP users. Lisa requires that CLISP be run with full ANSI support enabled. Also, the baseline version with which Lisa has been tested is 2.25.1. Earlier releases might work as well, but no guarantees.

## The Lisa Programming Language ##

This section describes the publicly-available operators in the Lisa language, separated into various categories:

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

`(assert (key*) (fact-specifier))`

_Macro_. Inserts a fact identified by _fact-specifier_ into the knowledge base.

_:belief float_: As with DEFRULE, a floating-point value indicating a fact's "certainty factor".<sup>[1](#PAIP)</sup>

There are two forms of ASSERT: the first operates on template-based facts, the other on CLOS instances. For templates, ASSERT takes a symbol representing the name of the template, followed by a list of _(slot-name value)_ pairs:

`(assert (frodo (name frodo) (age 100))`

If the template associated with a fact has not been declared prior to its assertion, Lisa will signal a continuable error.

For instances of user-defined classes, ASSERT takes a form that must evaluate to a CLOS instance:

`(assert ((make-instance 'frodo :name "frodo" :age 100)))`

or:

```
(let ((?instance (make-instance 'frodo :name "frodo")))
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

`(modify fact (slot-name value)*)`

_Macro_: Makes changes to the fact instance identified by _fact_. Affected slots and their new values are specified by _(slot-name value)_. Note that _value_ can be an arbitrary Lisp expression that will be evaluated at execution time.

### Rule-Related Operators ###

`(defrule name (key*) pattern* => action*)`

_Macro_: Creates a rule identified by _name_ and compiles it into the Rete network. _Name_ is any Lisp form that evaluates to a symbol. The keyword arguments modify the rule as follows:

- _:salience integer_: Assigns a priority to the rule that will affect the firing order. The salience value is a small integer in the range (-250, 250). By default, all rules have salience 0.
- _:context name_: Binds the rule to a context identified by the symbol _name_. The context must have been previously defined, or Lisa will signal an error.
- _:auto-focus t_: Identifies the rule as requiring "auto focus" behavior. This means that whenever the rule is activated, its context will be made the active context after the rule firing completes.
- _:belief float_: A floating-point value that indicates the "certainty factor" of the rule. Lisa's implementation is taken directly from Peter Norvig's implementation.<sup>[1](#PAIP)</sup>

If the rule identified by _name_ already exists in the Rete network it is replaced by the new definition.

**Patterns**

Each rule consists of zero or more patterns, or Conditional Elements (CEs). Collectively these patterns are known as the rule's Left Hand Side (LHS), and are the entities that participate in the pattern-matching process. Lisa currently defines three pattern types:

_Generic pattern_: This pattern type matches against facts in the knowledge base. The head of the pattern matches equivalently-named facts; the pattern body is optionally composed of slot-names, values, variables and predicates. The best way to understand these things is to look at some examples:

`(simple-pattern)`

The simplest type of pattern. This example will match any fact of class _simple-pattern_.

`(goal-is-to (action unlock))`

This pattern matches facts of class _goal-is-to_. In addition, it specifies that the slot named action must have as its value the symbol _unlock_.

`(thing (name ?chest) (on-top-of (not floor)))`

A bit more interesting. Matches facts of class _thing_. Assuming this is the first appearance of the variable _?chest_, binds it to the value of the slot _name_; specifies that the slot _on-top-of_ should not have as its value the symbol _floor_.

`(?monkey (monkey (holding ?chest)))`

Assuming the variable _?chest_ was bound in a previous pattern, matches facts of class _monkey_ whose slot _holding_ has the same value as _?chest_. Additionally, if the pattern is successfully matched, binds the fact object to the variable _?monkey_. The variable _?monkey_ is called a pattern binding.

`(pump (flow-rate ?flow-rate (< ?flow-rate 25)))`

More interesting still. This pattern matches facts of class _pump_, and binds the value of the slot _flow-rate_ to the variable _?flow-rate_. In addition, there is a constraint on this slot declaring that the value of _?flow-rate_ must be less than 25. In general, constraints can be arbitrary Lisp expressions that serve as predicates.

`(fact-with-list (list '(1 2 three)))`

Patterns can perform matching on lists as well as simpler data types. Here, the slot _list_ must have the value _'(1 2 three)_. More complicated list analysis can be done using user-defined predicates.

_Negated pattern_: This pattern type is the complement of most variations of the generic pattern. Negated patterns have the symbol _not_ as their head, and match if a fact satisfying the pattern is not found. For example:

`(not (tank-level-warning (tank ?tank) (type low)))`

Note that negated patterns are not allowed to have pattern bindings.

_Test pattern_: The test conditional element allows one to evaluate arbitrary Lisp code on the rule LHS; these Lisp forms serve as a predicate that determines whether or not the pattern will match. For example, the pattern

`(test (and (high-p ?tank) (intact-p ?tank)))`

will succeed if the AND form returns non-nil; i.e. the functions HIGH-P and INTACT-P both return non-nil values.

_Logical pattern_: The _logical_ conditional element implements Lisa's notion of truth maintenance. Patterns appearing within a LOGICAL form in a rule are conditionally bound to facts asserted from that rule's RHS. If, during inferencing, one or more logical facts are retracted (or asserted in the case of negated patterns), all facts bound to those logical facts are retracted. Here's an example:

```
(defrule frodo ()
  (logical 
    (bilbo) 
    (not (gandalf)))
  (frodo)
  =>
  (assert (pippin)))
```

When rule _frodo_ fires, it asserts a _pippin_ fact that is dependent on the existence of _bilbo_ and the absence of _gandalf_. If either _bilbo_ is retracted or _gandalf_ asserted, _pippin_ will be removed as a consequence.

A LOGICAL conditional element must be the first pattern in a rule. Multiple LOGICAL forms within the same rule are allowed, but they must be contiguous.

**NB**: A rule beginning with the LOGICAL conditional element implicitly matches the INITIAL-FACT; thus, in order for rules employing truth maintenance to function correctly, a RESET must be always be performed prior to running the inference engine. Lisa's behavior is undefined otherwise.

_Exists pattern_: The EXISTS conditional element performs an existential test on a pattern. The pattern will match exactly once, even if there are many facts that might satisfy it. For example, this rule:

```
(defrule frodo ()
  (exists (frodo (has-ring t)))
  =>
  (format t "Rule frodo fired!~%"))
```

will activate just once if there is at least one _frodo_ fact whose _has-ring_ slot has the value T.

**The Initial Fact**

If a rule provides no conditional elements, then it is said to match the _initial-fact_, which is asserted as the result of a call to reset. Thus, the following rule will always activate after each reset:

```
(defrule always-fires ()
  =>
  (format t "always-fires fired!~%"))
```
**CLOS Instances**

Every fact asserted into working memory is backed by a corresponding CLOS instance. In the case of DEFTEMPLATEs, Lisa creates an internal class mirroring the template; user-defined class instances are simply bound to a fact during assertions. Instances associated with facts are accessible on rule LHSs via the :OBJECT special slot:

`(tank (name ?name) (:object ?tank-object))`

Once bound, method and function calls can be made on this object from the rule's LHS and RHS.

When reasoning over CLOS objects, Lisa is capable of considering an instance's object hierarchy during pattern matching. In other words, it is possible to write rules that apply to many facts that share a common ancestry. The following code fragment provides an example:
 
```
(defclass fundamental () ())
(defclass rocky (fundamental) ())
(defclass boris (fundamental) ())
 
(defrule cleanup (:salience -100)
  (?fact (fundamental))
  =>
  (retract ?fact))
```
 
The rule _cleanup_ will fire for every instance of _rocky_ and _boris_ in the knowledge base, retracting each in turn. Note that taxonomic reasoning is disabled by default. To use the feature, evaluate `(setf (lisa:consider-taxonomy) t)`.

**Actions**

Following the conditional elements are the rule's actions, if any. Collectively known as the Right Hand Side (RHS), actions consist of arbitrary Lisp forms. All variables declared on the LHS are available, along with the special operator _engine_, which evaluates to the rule's inference engine object. Currently, each rule's RHS is given to the Lisp compiler during rule compilation, and executes within a special lexical environment established by Lisa for each firing.

`(undefrule rule-name)`

_Macro_: Undefines, or removes, a rule from the Rete network. _Rule-name_ is a symbol representing the name of the rule. If _rule-name_ is not qualified with a context name (e.g. _context.rulename_), then the Initial Context is assumed.

### CLOS-Related Operators ###

There are a few special features that Lisa provides for keeping CLOS instances synchronized with their corresponding facts in working memory. If an instance is altered outside of Lisa's control, then Lisa must somehow be informed of the change to maintain working memory consistency. The basic mechanism is manual notification, in which an application explicitly invokes a special function to initiate synchronization. Users of the two commercial Lisps supported by Lisa also have the option of employing _Auto Notification_, a very handy feature that removes the burden of synchronization from the application.

`(mark-instance-as-changed instance &key slot-name)`

_Function_: Notifies Lisa that a change has been made to instance outside of the knowledge-base (i.e. not via the _modify_ operator), and synchronizes the instance with its associated fact. _Slot-name_ is either the symbolic name of a slot belonging to _instance_ that has changed value, or NIL (the default), in which case all slots are synchronized. An application **must** call this method whenever a slot change occurs outside of Lisa's control.

### Engine-Related Operators ###

These operators provide an interface to instances of the inference engine itself.

`(inference-engine)`

_Function_: Evaluates to the currently active instance of the inference engine.

`(reset)`

_Function_: Re-initializes the knowledge base, removing facts, clearing all context agendas, and asserting the _initial-fact_.

`(clear)`

_Function_: Re-initializes the Lisa environment, mostly by creating a new instance of the default inference engine.

`(run &optional focus-list)`

_Function_: Runs the inference engine, optionally pushing the context names in _focus-list_ onto the focus stack before doing so. Execution will continue until either all agendas are exhausted or a rule calls HALT.

`(walk &optional step)`

_Function_: Runs the engine in _step_ increments, single-stepping by default. Here, "single-stepping" means "one rule at a time".

`(halt)`

_Function_: Halts the inference engine, even if the agendas still have activations. Typically used only on rule RHSs.

### Environment-Related Operators ###

These operators are used to manipulate and inspect the Lisa environment.

`(with-inference-engine (engine) forms*)`

_Macro_: Evaluates _forms_ within the context of the inference engine _engine_. Under most circumstances, use this macro in a multi-processing environment to safely load a knowledge base into _engine_.

`(make-inference-engine)`

_Function_: Creates an instance of Lisa's default inference engine.

`(rule)`

_Function_: Within the context of an executing rule, returns the CLOS object representing that rule.

`(consider-taxonomy)`

_Function_: Returns the current setting for taxonomic reasoning. Use `(setf (consider-taxonomy) value)` to change the setting. The default (NIL) means Lisa ignores class taxonomy during pattern matching.

`(allow-duplicate-facts)`

_Function_: Returns the current setting for duplicate fact checking. Use `(setf (allow-duplicate-facts) value)` to change the setting. By default, Lisa allows duplicate facts to be asserted. If checking is enabled and an application attempts to assert a duplicate fact, Lisa signals a DUPLICATE-FACT error.

`(use-fancy-assert)`

_Function_: Returns the current setting for fancy assertions. If enabled (the default), the _#?_ reader macro is installed in the global readtable.

### Debugging-Related Operators ###

These operators are typically used interactively to inspect the state of an inference engine. Some of these operators are only loosely defined and need further work.

`(facts)`

_Function_: Prints on _trace output_ the contents of the active inference engine's fact base.

`(rules &optional context-name)`

_Function_: Prints on _trace output_ the contents of the active inference engine's rule base. By default, all rules and all contexts will be printed. If _context-name_ is provided, then only those rules in that context are printed.

`(agenda &optional context-name)`

_Function_: Prints on _trace output_ the contents of the active inference engine's agenda. By default, the agendas for all contexts will be printed, unless _context-name_ is supplied.

`(watch event)`

_Function_: Asks Lisa to report the occurrence of _event_ to _trace output_. Currently, Lisa allows the monitoring of these events:

- _:facts_: Triggers an event each time a fact is asserted or retracted.
- _:activations_: Triggers an event each time a rule is added to or removed from the agenda.
- _:rules_: Triggers an event each time a rule is fired.
- _:all_: Watch all allowable events.

`(unwatch event)`

_Function_: Disables the monitoring of _event_. See the documentation for WATCH to see the allowable event types.

`(watching)`

_Function_: Displays the list of events currently being monitored.

`(show-network rete-network)`

_Function_: Displays _rete-network_ in its compiled form. This function is specifically targeted at Lisa developers who thoroughly understand its Rete implementation; the output won't make much sense to you otherwise. For example, after loading _examples/cf.lisp_ you may see how Lisa compiles the DEFRULE forms into its Rete network (on SBCL; other Lisps will likely format their output differently):

```
LISA-USER> (load "examples/cf")
T
LISA-USER> (show-network (rete-network (inference-engine)))
#<LISA::NODE1 #<FUNCTION (LAMBDA (TOKEN) :IN LISA::MAKE-CLASS-TEST) {7006349C8B}> ; 6 {70062FB913}>
   #<LISA::NODE1 #<FUNCTION (LAMBDA (TOKEN) :IN LISA::MAKE-SIMPLE-SLOT-TEST-AUX) {7006349D7B}> ; 1 {70062FBA13}>
      #<LISA::TERMINAL-NODE INITIAL-CONTEXT.FRODO>
   #<LISA::NODE1 #<FUNCTION (LAMBDA (TOKEN) :IN LISA::MAKE-SIMPLE-SLOT-TEST-AUX) {700637EC3B}> ; 2 {70062FE6A3}>
      #<LISA::TERMINAL-NODE INITIAL-CONTEXT.BILBO>
      #<LISA::NODE2 left 0 ; right 0 ; tests 0 {70063C3F43}>
         #<LISA::TERMINAL-NODE INITIAL-CONTEXT.COMBINE-2>
   #<LISA::NODE1 #<FUNCTION (LAMBDA (TOKEN) :IN LISA::MAKE-SIMPLE-SLOT-TEST-AUX) {70063E39EB}> ; 1 {70063C1163}>
      #<LISA::NODE2 left 0 ; right 0 ; tests 0 {70063C1213}>
         #<LISA::TERMINAL-NODE INITIAL-CONTEXT.COMBINE>
   #<LISA::NODE1 #<FUNCTION (LAMBDA (TOKEN) :IN LISA::MAKE-SIMPLE-SLOT-TEST-AUX) {70063E3AFB}> ; 1 {70063C11B3}>
      #<LISA::NODE2 left 0 ; right 0 ; tests 0 {70063C1213}>
         #<LISA::TERMINAL-NODE INITIAL-CONTEXT.COMBINE>
   #<LISA::NODE1 #<FUNCTION (LAMBDA (TOKEN) :IN LISA::MAKE-SIMPLE-SLOT-TEST-AUX) {70064187AB}> ; 1 {70063C3E93}>
      #<LISA::NODE2 left 0 ; right 0 ; tests 0 {70063C3F43}>
         #<LISA::TERMINAL-NODE INITIAL-CONTEXT.COMBINE-2>
NIL
```

## The Environment ##

For application developers, Lisa makes available two different types of environments. Package LISA-USER contains all of Lisa's exported symbols, plus those of COMMON-LISP. User-level work can safely be done in this package. Alternatively, package LISA-LISP can be used with DEFPACKAGE forms to import a Lisa environment into user-defined packages:

```
(defpackage "FRODO"
  (:use "LISA-LISP"))
```

As with LISA-USER, LISA-LISP exports all external symbols in the LISA and COMMON-LISP packages. See the various examples provided in _lisa:misc;_.

There are a few aspects of Lisa that may be customized prior to building. The file _lisa:src;config;config.lisp_ contains a set of default behaviors; feel free to edit this file to your liking.

## Contexts ##

Lisa contexts are a way of partitioning a knowledge base into distinct groups of rules. The mechanism is similar to modules in CLIPS, in that individual rule groups can be invoked "procedurally" without resorting to the use of control facts to manipulate firing order. Contexts can also serve as an organizational construct when working with larger knowledge bases. Each context has its own agenda and conflict resolution strategy.

Each inference engine instance created in Lisa contains a default context, named _The Initial Context_ (or INITIAL-CONTEXT). Unless arrangements are made otherwise, all rules will reside in this context.  The DEFCONTEXT macro creates a new context; rules may then be loaded into the new context by supplying the :CONTEXT keyword to DEFRULE. Contexts serve as a form of namespace for rules; thus, it is legal for identically named rules to reside in different contexts. Rules are distinctly identified by qualifying the rule name with the context name; for example, rule _wizards.gandalf_ is a rule named _gandalf_ that resides within the _wizards_ context.

Activations in the _Initial Context_ are always available for firing. Otherwise, activations in other contexts will only fire if those contexts are explicitly given control, via the FOCUS operator. Each inference engine maintains its own focus stack; before a new context is given control, the active context is pushed onto the focus stack. The REFOCUS operator may be used on a rule's RHS (or, perhaps, interactively) to leave the active context and return control to the previous context on the stack. Control automatically returns to the previous context if the active context runs out of activations. When all contexts have exhausted their activations, the inference engine halts.

A rule can be tagged with the _auto-focus_ attribute by supplying the AUTO-FOCUS keyword to DEFRULE. If an auto-focus rule activates, that rule's context is automatically pushed onto the focus stack and given control when the rule completes its firing.

Note carefully that while the rules in a knowledge base may be partitioned, there remains a single working memory per inference engine. At any given time, all facts in an _inference-engine_ instance are visible to all rules in that knowledge base, regardless of context.

## Conflict Resolution ##

Conflict Resolution (CR) is the mechanism Lisa employs to determine the order in which multiple activations will fire. Currently, Lisa offers two built-in strategies; _breadth-first_ and _depth-first_. It is possible to implement new CR algorithms by creating a class derived from LISA:STRATEGY and implementing a few generic functions; instances of this new strategy can then be given to MAKE-INFERENCE-ENGINE.

`(add-activation strategy activation)`

_Generic Function_: Makes a new activation eligible for firing.

`(find-activation strategy rule token)`

_Generic Function_: Locates an activation associated with _rule_ and _token_.

`(next-activation strategy)`

_Generic Function_: Returns the next eligible activation.

`(list-activations strategy)`

_Generic Function_: Returns a list of eligible activations.

## The Lisa Debugger ##

The Lisa debugger is a simple monitoring and inspection utility that may be used to "debug" production rules. Although one cannot step through a rule pattern by pattern, breakpoints may be set to trigger just before a rule fires. When a breakpoint is reached, one can then interactively examine the token stack, display all pattern bindings and their values, single-step into the next activation, etc.

By default, Lisa builds without the debugger loaded to avoid a slight performance drag on rule firings. To use the debugger, in the CL-USER package evaluate the form `(require 'lisa-debugger (lisa-debugger))`. If you're running Allegro Common Lisp, Lisa understands how to hook into the module search list; thus you may instead evaluate `(require 'lisa-debugger)`.

The functionality available via the Lisa debugger may increase as user needs dictate; here is the command set as of this writing:

`(set-break rule-name)`

_Function_: Sets a breakpoint in the rule identified by the symbol _rule-name_.

`(clear-break rule-name)`

_Function_: Clears the breakpoint previously set on the rule identified by the symbol _rule-name_.

`(clear-breaks)`

_Function_: Removes all breakpoints.

`*break-on-subrules*`

_Special Variable_: Setting this variable to a non-NIL value will cause the debugger to manage breakpoints for a primary rule and all of its subrules. **TODO**.

`(next)`

_Function_: Fires the currently suspended rule, then single-steps into the next activation, if there is one. If there isn't one, the debugger exits.

`(resume)`

_Function_: Resumes normal execution, until the next breakpoint is reached.

`(tokens &key (verbose nil))`

_Function_: Displays the token stack, which contains the facts that activated this particular rule. If _verbose_ is non-nil, then the fact instances themselves are printed; otherwise, a shorthand notation is used.

`(bindings)`

_Function_: Displays the bindings (pattern variables) found on the rule's LHS, along with their values.

`(fact fact-id)`

_Function_: Returns the fact instance associated with _fact-id_, a small integer assigned to each fact by the inference engine.

`(breakpoints)`

_Function_: Displays all breakpoints.

`(rule)`

_Function_: Returns the rule instance representing the suspended activation.

## References ##

- [SBCL](https://www.sbcl.org/)
- [ASDF](https://asdf.common-lisp.dev/)
- [Quicklisp](https://www.quicklisp.org/beta/)
- [Peter Norvig](https://github.com/norvig/paip-lisp): _"Principles of Artificial Intelligence Programming: Case Studies in Common Lisp"_.

## Footnotes ##

<a name="PAIP">1</a>: "Paradigms of Artificial Intelligence Programming: Case Studies in Common Lisp" Peter Norvig, (1991).