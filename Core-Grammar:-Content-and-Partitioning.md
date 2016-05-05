# Overview

This page describes the content and current state of the ["core" ECG grammar](https://github.com/icsi-berkeley/ecg_grammars/tree/master/core). The core grammar is meant to cover a range of English syntax and embodied semantics, and should be generalizable across various domains to enable language understanding and interaction with autonomous systems. 

One valuable tool of the ECG 2.0 Environment is the ability to "package" subsets of grammar - constructions and/or schemas - to build dependency structures, and import into other grammars as needed. This functions much like modules or packages in code. Furthermore, since a grammar's size affects the efficiency of the [ECG Analyzer](https://github.com/icsi-berkeley/framework_code/wiki/Core-Language-Modules#ecg-analyzer), it gives a grammar designer or system integrator more control over the content of the grammar. For example, in a domain involving motion and force application, metaphor and abstract concepts might not be relevant, but in a domain involving inference about economic policies and states ([Narayanan, 1997](http://www1.icsi.berkeley.edu/~snarayan/thesis.pdf)), both packages might be needed.

# Packages

As part of our work in developing the "core" grammar, we have attempted to partition the grammar as much as possible, particularly for various categories of Argument-Structure. Not all of the constructions/schemas below are partitioned into packages, but they are discussed according to a grammatical and semantic domain.

## Properties

Discrete properties, such as _red_ in _the red box_, are handled using the _PropertyModifier_ schema, and instantiated in the [PropertyAdjectiveType construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/adj/adj.grm#L24-29). The information from this schema is later inverted by the Core Specializer and added to the n-tuple. Similarly, statements like the box is red encode the property information as part of the “state” or predication. 

Continuous or scalar properties use a _ScalarModifier_ schema (subtype of _PropertyModifier)_, and instantiated in the [ScalarAdjectiveType construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/adj/adj.grm#L44-52). Here, the value is meant to be a @scalarValue, such as “.7”. This signals to the Core Specializer that the n-tuple value ought to be a number rather than a string. Structurally, these can be expressed using many of the same constructions as discrete modifiers, such as the big box or the box is big. There is also an additional role called scale, which maps onto the Scale schema. 

Examples:

`the red box`  
`the big red box`  

Adjectives are joined with nouns using a [Kernel-Adjective construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/nominal/nominal-kernel.grm#L16-34), and are used as predication in a sentence like _the box is red_ in the [CopularVPAdjective construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-copula.grm#L65-81).

## Copulas

In general, the [copulas package](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-copula.grm) allows the ECG Analyzer to parse sentences involving a copula and some predication of a subject, e.g.:

`the box is in the room`  
`the box is red`  
`he is a doctor`

As well as the [NegatedCopula](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/verbal/verb-copulas.grm#L21-36) form...

`{X} is NOT {Y}`

...which marks the _ProcessFeatures.negated_ role to be _@yes_.