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

`(modify fact (slot-name value)*)`

_Macro_: Makes changes to the fact instance identified by _fact_. Affected slots and their new values are specified by _(slot-name value)_. Note that _value_ can be an arbitrary Lisp expression that will be evaluated at execution time.

### Rule-Related Operators ###

`(defrule name (key*) pattern* => action*)`

_Macro_: Creates a rule identified by _name_ and compiles it into the Rete network. _Name_ is any Lisp form that evaluates to a symbol. The keyword arguments modify the rule as follows:

- _:salience integer_: Assigns a priority to the rule that will affect the firing order. The salience value is a small integer in the range (-250, 250). By default, all rules have salience 0.
- _:context name_: Binds the rule to a context identified by the symbol _name_. The context must have been previously defined, or Lisa will signal an error.
- _:auto-focus t_: Identifies the rule as requiring "auto focus" behavior. This means that whenever the rule is activated, its context will be made the active context after the rule firing completes.

If the rule identified by _name_ already exists in the Rete network it is replaced by the new definition.

**Patterns**

Each rule consists of zero or more patterns, or Conditional Elements (CEs). Collectively these patterns are known as the rule's Left Hand Side (LHS), and are the entities that participate in the pattern-matching process. Lisa currently defines three pattern types:

- _Generic pattern_: This pattern type matches against facts in the knowledge base. The head of the pattern matches equivalently-named facts; the pattern body is optionally composed of slot-names, values, variables and predicates. The best way to understand these things is to look at some examples:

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

- _Negated pattern_: This pattern type is the complement of most variations of the generic pattern. Negated patterns have the symbol _not_ as their head, and match if a fact satisfying the pattern is not found. For example:

`(not (tank-level-warning (tank ?tank) (type low)))`

Note that negated patterns are not allowed to have pattern bindings.

- _Test pattern_: The test conditional element allows one to evaluate arbitrary Lisp code on the rule LHS; these Lisp forms serve as a predicate that determines whether or not the pattern will match. For example, the pattern

`(test (and (high-p ?tank) (intact-p ?tank)))`

will succeed if the AND form returns non-nil; i.e. the functions HIGH-P and INTACT-P both return non-nil values.

- _OR pattern_: The OR conditional element collects any number of patterns into a logical group, and matches if any of the patterns inside the OR match. If more than one of the sub-patterns matches, the OR group matches more than once. Lisa implements a rule containing an OR CE as a collection of related rules, with each rule representing exactly one branch. For example, given the following DEFRULE form:

```
(defrule frodo () 
    (frodo) 
    (or (bilbo) 
         (gandalf)) 
    (samwise)
=>)
```

Lisa will generate two rules into the Rete network, a primary rule and a single sub-rule:

`frodo: (frodo), (bilbo), (samwise)`
`frodo~1: (frodo), (gandalf), (samwise)`

Notice that Lisa separates the example DEFRULE into the primary rule _frodo_, and a single sub-rule, _frodo~1_. Lisa maintains the relationship between a primary rule and its sub-rules; if a primary rule is removed, every related sub-rule is also eliminated.

logical pattern
The logical conditional element implements LISA's notion of truth maintenance. Patterns appearing within a LOGICAL form in a rule are conditionally bound to facts asserted from that rule's RHS. If during inferencing one or more logical facts are retracted (or asserted in the case of negated patterns), all facts bound to those logical facts are retracted. Here's an example:

(defrule frodo ()
    (logical 
      (bilbo) 
      (not (gandalf)))
              (frodo)
=>
(assert (pippin)))
When rule FRODO fires, it asserts a PIPPIN fact that is dependent on the existence of BILBO and the absence of GANDALF. If either BILBO is retracted or GANDALF asserted, PIPPIN will be removed as a consequence.

A LOGICAL conditional element must be the first pattern in a rule. Multiple LOGICAL forms within the same rule are allowed, but they must be contiguous.

NB: A rule beginning with the LOGICAL conditional element implicitly matches the INITIAL-FACT; thus, in order for rules employing truth maintenance to function correctly, a RESET must be always be performed prior to any operation affecting working memory. LISA's behavior is undefined otherwise.

exists pattern
The EXISTS conditional element performs an existential test on a pattern. The pattern will match exactly once, even if there are many facts that might satisfy it. For example, this rule:

(defrule frodo ()
    (exists (frodo (has-ring t)))
    =>)

will activate just once if there is at least one FRODO fact whose HAS-RING slot has the value T.

The initial fact
If a rule provides no conditional elements, then it is said to match the initial-fact, which is asserted as the result of a call to reset. Thus, the following rule will always activate after each reset:

(defrule always-fires ()
   =>
   (format t "always-fires fired!~%"))
CLOS instances
Every fact asserted into working memory is backed by a corresponding CLOS instance. In the case of DEFTEMPLATEs, LISA creates an internal class mirroring the template; user-defined class instances are simply bound to a fact during assertions. Instances associated with facts are accessible on rule LHSs via the :OBJECT special slot:

(tank (name ?name) (:object  ?tank-object))
Once bound, method and function calls can be made on this object from the rule's LHS and RHS.

When reasoning over CLOS objects, LISA is capable of considering an instance's object hierarchy during pattern matching. In other words, it is possible to write rules that apply to many facts that share a common ancestry. The following code fragment provides an example:
 

(defclass fundamental () ())
(defclass rocky (fundamental) ())
(defclass boris (fundamental) ())
 
 
(defrule cleanup (:salience -100)
    (?fact (fundamental))
     =>
    (retract ?fact))
 
The rule cleanup will fire for every instance of rocky and boris in the knowledge base, retracting each in turn. Note that taxonomic reasoning is disabled by default. To use the feature, evaluate (setf (lisa:consider-taxonomy) t).

Actions
Following any conditional elements are the rule's actions, if any. Collectively known as the Right Hand Side (RHS), actions consist of arbitrary Lisp forms. All variables declared on the LHS are available, along with the special operator engine, which evaluates to the rule's inference engine object. Currently, each rule's RHS is given to the Lisp compiler during rule compilation, and executes within a special lexical environment established by LISA for each firing.
