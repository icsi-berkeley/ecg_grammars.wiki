_Contact: For questions, contact <seantrott@icsi.berkeley.edu>_

* [Overview](#overview)
* [Packaging System](#packaging-system)
* [Basic Phenomena](#basic-phenomena)
    * [Nominal Constructions](#nominal-constructions)
    * [Verbs and VP Constructions](#vp-constructions)
    * [Modification](#modification)
    * [Prepositional Phrases](#prepositional-phrases)
* [Packages for Specific Phenomena](#packages-for-specific-phenomena)
    * [Copulas](#copulas)
    * [Intransitive Constructions](#intransitive-constructions)
    * [Transitive Constructions](#transitive-constructions)
    * [Ditransitive constructions](#ditransitive-constructions)
    * [Change](#change)
    * [Negation](#negation)
    * [Mental Argument Structure](#mental-argument-structure)
    * [Control Argument Structure](#control-argument-structure)
    * [Explicit Causation](#explicit-causation)
    * [Catenatives](#catenatives)
    * [Auxiliaries](#auxiliaries)
    * [Modals](#modals)
    * [Gerunds](#gerunds)
    * [Adjunct VPs](#adjunct-vp)
    * [Serial VPs](#serial-vp)
    * [Particles](#particles)
    * [Conditionals](#conditionals)
    * [Temporality](#temporality)
    * [Metaphor](#metaphor)
    * [Indirect Speech Acts](#indirect-speech-acts)
    * [Relative Clauses](#relative-clauses)
* [Uncovered Phenomena](#uncovered-phenomena)
    * [Pleonastic Pronouns](#pleonastic-pronouns)
    * [Concealed Passives](#concealed-passives)
    * [Discourse](#discourse)

***

# Overview

This page describes the content and current state of the ["core" ECG grammar](https://github.com/icsi-berkeley/ecg_grammars/tree/master/core). The core grammar is meant to cover a range of English syntax and embodied semantics, and should be generalizable across various domains to enable language understanding and interaction with autonomous systems. 

# Packaging System

One valuable tool of the ECG 2.0 Environment is the ability to "package" subsets of grammar - constructions and/or schemas - to build dependency structures, and import into other grammars as needed. This functions much like modules or packages in code. Furthermore, since a grammar's size affects the efficiency of the [ECG Analyzer](https://github.com/icsi-berkeley/framework_code/wiki/Core-Language-Modules#ecg-analyzer), it gives a grammar designer or system integrator more control over the content of the grammar. For example, in a domain involving motion and force application, metaphor and abstract concepts might not be relevant, but in a domain involving inference about economic policies and states ([Narayanan, 1997](http://www1.icsi.berkeley.edu/~snarayan/thesis.pdf)), both packages might be needed.

Packages can be declared with the `package` keyword:

`package core`

Dependencies for a package can be declared with the `import` keyword:

`import auxiliaries`

All constructions and schemas listed under a package declaration are assigned to that package, and are only imported into the grammar if that package is "active". By default, the "global" package is active, but the user can also add the main packages in the prefs file:

```
PACKAGE_NAME ::==
   core
   universal-schemas
;
```

This means that any constructions or schemas in the "core" or "universal-schemas" package will be active, and that any packages explicitly imported by "core" or "universal-schemas" will also be imported in the grammar (and any packages imported by those, etc.): the packaging system has a "chaining" analogous to that found in code packaging dependencies.

See more documentation on the [prefs file here](https://github.com/icsi-berkeley/ecg_grammars/wiki/Preferences-File). 

# Basic Phenomena 

## Nominal Constructions

In ECG, [nominal constructions](https://github.com/icsi-berkeley/ecg_grammars/tree/master/core/nominal) (Nouns, NPs, Kernels, etc.) have a meaning of _RD_, or _ReferentDescriptor_. The _RD_ schema contains a number of roles, including:

`givenness`  
`ontological-category`  
`number`  
`gender`  
`referent`  
`bounding`  
`extensions`  
`scale`  
`extras`  

**RD Extras**

The _RD.extras_ role uses the _RDExtras_ schema, which itself contains several roles:

`event`  
`quantity`  
`specificWh`  

These roles are only filled if an utterances uses constructions that fill them, e.g. "his pushing the box", "2 boxes", or "which box". 

**Extensions**

The _extensions_ role has not been fully explored, but is intended to allow Nominals to evoke a frame-based meaning, such as you might find in [FrameNet](https://framenet.icsi.berkeley.edu/fndrupal/). This is useful for Nominals with particularly rich or relevant semantics, such as "hammer", which is an _Instrument_, or "house", which is a _Container_ and an _Artifact_.

**Kernels**

The [Kernel constructions](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/nominal/nominal-kernel.grm) enumerate a number of constructional patterns in which Nominals can be joined with other parts of speech, such as Adjectives and Prepositional Phrases.

**Types**

A major development in the ECG 2.0 Environment is the introduction of types and tokens. The "core" grammar comes with a wide range of [NounTypes](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/nominal/nominal-types.grm) built in, including...

`InstrumentNoun`  
`SubstanceNoun`  
`AbstractNoun`  

... and more. 

Tokens can be added to the grammar with the [Token Tool](https://github.com/icsi-berkeley/ecg_workbench_release/wiki/Token-Tool).

## VP Constructions

[Verbs and VPs](https://github.com/icsi-berkeley/ecg_grammars/tree/master/core/verbal) in ECG have a meaning of _Process_. _Process_ is a very high-level schema with the following roles:

`protagonist`  
`actionary`  
`p-features`
`ed`

The `p-features` role is mapped onto the _ProcessFeatures_ schema, which contains grammatical information such as:  
`tense`  
`perfect`  
`progressive`  
`temporality`  
`voice`  
`negated`

The `ed` role is mapped onto the _EventDescriptor_ schema (see description on [sentence constructions](#sentence-constructions) below). 

Constructionally, Verbs appear in _Argument Structure_ constructions. Most of this page is devoted to different types of _Argument Structure_ constructions, including [transitive constructions](transitive-constructions), [intransitive constructions](intransitive-constructions), and [ditransitive constructions](ditransitive-constructions).

**Types**

As with Nouns, lexical Verbs have been partitioned into [semantic/syntactic types](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/verbal/verb-lexicalverb.grm). These have a more significant impact on the grammar and SemSpec than the NounTypes, because in our implementation of ECG, Verbs take on richer and more nuanced frame-based meaning than Nouns (which always have a meaning of _RD_). 

The [Process schema lattice](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/schemas-core/schemas-process.grm) is quite complex, and includes semantics ranging from _MotionPath_ to _CauseHarm_ and _Perception_.

## Sentence Constructions

[Sentences](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/sentence/sentence.grm) in ECG have a meaning of _EventDescriptor_. An _EventDescriptor_ contains the following roles:

`eventProcess`  
`profiledProcess`   
`profiledParticipant`   
`e-features`   
`eventForm`  

The _EventDescriptor.e-features_ role maps onto the _EventFeatures_ schema, which contains the following roles:

`subord`  
`telicity`   
`duration`  
`time`  
`tense`  
`modality`  
`negated`  
`place`  

The standard [Sentence-With-Subject construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/sentence/sentence.grm#27-40) contains an NP subject and a finite VP. The subject is mapped onto the _profiledParticipant_ role. Once the VP's evoked _EventDescriptor_ is unified with the Sentence's meaning pole, the role bindings propagate downward, to the specific _eventProcess_ and _profiledProcess_ evoked by the verb. 

## Modification

**Properties/Adjectives**

Discrete properties, such as _red_ in _the red box_, are handled using the _PropertyModifier_ schema, and instantiated in the [PropertyAdjectiveType construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/adj/adj.grm#L24-29). The information from this schema is later inverted by the Core Specializer and added to the n-tuple. Similarly, statements like the box is red encode the property information as part of the “state” or predication. 

Continuous or scalar properties use a _ScalarModifier_ schema (subtype of _PropertyModifier)_, and instantiated in the [ScalarAdjectiveType construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/adj/adj.grm#L44-52). Here, the value is meant to be a @scalarValue, such as “.7”. This signals to the Core Specializer that the n-tuple value ought to be a number rather than a string. Structurally, these can be expressed using many of the same constructions as discrete modifiers, such as the big box or the box is big. There is also an additional role called scale, which maps onto the Scale schema. 

Examples:

`the red box`  
`the big red box`  

Adjectives are joined with nouns using a [Kernel-Adjective construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/nominal/nominal-kernel.grm#L16-34), and are used as predication in a sentence like _the box is red_ in the [CopularVPAdjective construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-copula.grm#L65-81).

**Adverbs**

[Adverbials](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/adverb/adverb.grm) also use the Modification schema, but the _modifiedThing_ is a _Process_, as opposed to an _RD_. We have implemented basic _AdverbialVP_ constructions, which combine an Adverb and a VP. The Core Specializer then incorporates the Adverbial information into the resulting n-tuple. 

## Prepositional Phrases

In ECG, [prepositional phrases](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/prepositions/pp.grm) are defined and organized semantically. The high-level [PP construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/prepositions/pp.grm#L3-8) defines a PP as containing a preposition and an NP, but does not impose any particular semantics. More specific PPs inherit from this general PP, and form a lattice structure.

For example, we have defined a general `SpatialPP`, which is further divided into notions of a `Locative-PP`...

`near the house`  
`in the room`  
`on the table`  

...and a _Path-PP_, which could include phrases like:

`into the room`  
`through the hallway`  
`from the house`  

Spatial-PPs have a meaning of _TrajectorLandmark_, which is a high-level concept in cognitive linguistics. More specific PPs, like a Path-PP, uses the _SPG_ schema (Source-Path-Goal). 

Other PPs we have defined include an _InstrumentPP_, _AccompanimentPP_, and _TemporalPP_, all of which are defined as _AdjunctPPs_ (see [adjunct vp](#adjunct-vp)), but which have different semantics.

**Prepositions**

Often, the [prepositions](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/prepositions/prep.grm) provide many of the semantic bindings. For example, both "from" and "through" evoke the _SPG_ schema, but they bind the _landmark_ role to the _source_ and _path_ roles, respectively.

# Packages for Specific Phenomena 

There are many packages in the grammar. We find it helpful to use a "main" file, such as [argstruct-packages](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-packages.grm) to govern which packages are active.

## Copulas

In general, the [copulas package](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-copula.grm) allows the ECG Analyzer to parse sentences involving a copula and some predication of a subject, e.g.:

`the box is in the room`  
`the box is red`  
`he is a doctor`

As well as the [NegatedCopula](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/verbal/verb-copulas.grm#L21-36) form...

`{X} is NOT {Y}`

...which marks the _ProcessFeatures.negated_ role to be _@yes_.

This uses the `Stasis` schema, which includes a `protagonist` and some `state`. Depending on the predication, the `state` can be mapped onto a type of `Modification`, `TrajectorLandmark`, or more.

## Intransitive Constructions

The [intransitive package](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-intransitive.grm) defines the general [IntransitiveArgumentStructure construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-intransitive.grm#L10-21), as well as more specific constructions, such as [BareIntransitive](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-intransitive.grm#L24-28)...

`he ran`  

...and [ActiveMotionPath](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-intransitive.grm#35-55):

`he ran into the room.`

## Transitive Constructions

The active/passive transitive constructions are handled compositionally, both conceptually and constructionally (as described in [Dodge, 2010](http://digitalassets.lib.berkeley.edu/etd/ucb/text/Dodge_berkeley_0028E_10846.pdf)). 

### Neutral Transitive Constructions

A set of ["neutral" transitive constructions](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-transitive.grm) defines the semantics and general argument bindings, such as a [Transitive-Perception construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-transitive.grm#L52-52). 

All of these are _general_ constructions, meaning they aren't used for parsing, and thus don't affect the ECG Analyzer's efficiency. 

Additionally, the "neutral" constructions can add optional or required valences, such as the _recipient_ in the transitive object-transfer construction:

`John gave the ball to Sally.`

### Active Transitive Constructions

The [active transitive constructions](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-active-transitive.grm) are partitioned into the _active-transitives_ package. A general [ActiveTransitive construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-active-transitive.grm#L29-45) defines high-level bindings between arguments (e.g., the NP[Object] is "arg2").

Then, more specific constructions subclass both this construction, and the "neutral" semantic construction, which allows the two poles to compose elegantly, as in [ActiveTransitivePerception](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-active-transitive.grm#L56-57).

Currently, the active-transitives package has a nice range of semantic coverage:  
`he saw the box`   
`he weighed the box`  
`he entered the room`  
`he painted the house blue`  
`he moved the box`  
`he pushed the box into the room`  
`he built the house`  
`he picked up the box`  
`he gave the box to the man`  

### Passive Transitive Constructions

The [passive transitive constructions](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-passive-transitive.grm) are partitioned in the _passive-transitives_ package. In addition to importing the "neutral" transitives package, they also import the _auxiliaries_ package. 

The [general PassiveTransitive construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-passive-transitive.grm#L22-39) defines the high-level bindings between grammatical constituents and arguments. Then, specific constructions, like [PassiveTransitivePerception](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-passive-transitive.grm#51-52), compose the "neutral" semantic construction with the high-level grammatical construction.

Includes:  
`the box was seen by the man`  
`the box was painted (by the man)`  
`the box was moved (by the man)`  
`the box was pushed into the room (by the man)`  
`the house was built (by the man)`  
`the box was picked up (by the man)`  
`the box was given to him (by the man)`  

### High-level Transitive Constructions

We are also experimenting with [high-level transitive constructions](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-transitiveTest.grm), which wouldn't require different argument structure constructions for each semantic domain. Instead, the high-level construction has a meaning of _TransitiveAction_, and verbs (such as _build_), have meanings (such as _Creation_) that inherit from _TransitiveAction_. This reduces the proliferation of argument structure constructions, and the schema inheritance allows the role bindings to propagate correctly (using the _agent_ and _patient_ dichotomy). 

These are contained in the _transitiveTest_ package.

## Ditransitive Constructions

The [Ditransitive construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-ditransitive.grm) is defined in the _ditransitive_ package.

This package is imported in the “mental” package (since one of the communication variants relies on the ditransitive construction). More generally, there is a “Central ditransitive” construction which deals with Object Transfer, such as:

`He gave Mary the box.`

There is also a “Cause_motion’ ditransitive construction (added from base), which restricts the verb’s meaning to be “cause_motion”, and binds the “theme” in object transfer to the “affected Entity”:

`He tossed John the ball.`  
`He threw Sally the bat.`  

Finally, there is a “Creation” ditransitive construction, which maps the NP1 onto the intended_recipient:

`He built Mary the house.`

For this last one, it’s possible we want to use a similar construction as the “cause_motion” ditransitive, but it’s not clear that an actual Object Transfer takes place.

## Change

The [change module](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-change.grm), found in the _change_ package, is still in development, but uses a general `Change` schema. The `Change` schema resembles the `Stasis` schema (above), but it also includes `finalValue` and `initialValue` roles. 

There are two sub-schemas of `Change`: `StateChange`, which suggests a qualitative change in some discrete property (e.g., _the box became red_), and `ScaleChange`, which suggests a quantitative or scalar change in a continuous property (e.g., _the box grew bigger_). Examples:

`the box became red`  
`the man grew (bigger)`  
`the box changed into a block`  

There is also a representation for `CauseChange` (which inherits from `CausalTransitiveAction`), in which some agent induces a change within a patient. This maps `Change` onto the `affectedProcess` role. Examples:

`the man changed the box to a block`  
`the man changed the box (from blue) to red`  
`the man made the box bigger`  
`the man painted the house blue`  

**Become**: We have, for the time being, lumped _become_ under the umbrella of `Change`. However, it is also usually categorized as a copula, so this requires further reconciliation. 

**Note**: As mentioned above, this package is still in development. The role names (`finalValue`, `initialValue`) are not finalized, and neither are the type-constraints on the `state` role (`PropertyModifier`, `ScalarModifier`). 


## Negation

In general, negation is usually encoded in p-features, unless it’s clearly negating some other schema, e.g. Modification (“the not red box”). By relegating negation to be a binary value (yes or no) in p-features, we suggest that the real “meaning” of the negation is application-dependent and will emerge in the simulation/solver. In many cases, the grammar/language has no way of determining the scope of the negation, particularly in auxiliary negation:

`He did not run to the store.`  

Without an idea of the phonetic stresses on the sentence, it is unclear which aspect is being negated. Thus, more context is required to determine the actual meaning. By widening the scope to p-features, we avoid over-specifying the meaning in the SemSpec, and allow the Problem Solver to determine the meaning.

The only source of potential confusion is that modals, as opposed to auxiliaries, place the negation constraint on EventFeatures instead of ProcessFeatures, since modals modify EventFeatures instead:

`He cannot push the box.`

## Mental Argument Structure

We’ve also implemented a [_mental_ argument structure package](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-mental.grm), which uses the Communication and Thought schemas. Importantly, we added a “media” role to Communication. The argument structure varies from Intransitive to Ditransitive (and thus imports both of those packages), and the sentences we can analyze include:

`John thought that the box was big.`  
`John said that the box was big.`  
`John told Mary that the box was big.`  
`John told Mary a story.`  

## Control Argument Structure

These constructions are included in the _control_ package. 

### Subject Control

Currently, [this package](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-control.grm) only contains subject-control argument structure, and only one constructional pattern for this type. Object-control argument structure (he caused John to move) is included within the explicit-causation package, though these could be reordered. Subject-control uses the same protagonist for the event-process and the embedded process. These sentences include:

`John tried to move.`  
`John tried moving.`  
`John wanted to push the box into the room.`  
`John intended to give Mary the ball.`  

### Object Control

See section on [explicit causation](#explicit-causation) below.

## Explicit Causation

Constructions for [explicit causation](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-explicit-causation.grm) are defined in the _explicit-causation_ package, and requires the _active-transitives_ and _gerunds_ package. Many of these can also be considered [object control](#object-control), but currently, we have packaged them as _explicit-causation_.

These constructions were originally defined with the Agent/Event distinction in mind. We are still testing and improving them, since they are somewhat outdated, but they allow the analysis of sentences like:

`he caused John to move`  
`he prevented John from moving`  
`he caused the crisis`  
`the storm moved the block`  
`his moving caused the crisis`  
`the storm prevented John from moving`  

**Note**: Our treatment of Force-Dynamics is not complete, and likely requires more complex semantics (though the constructions are mostly implemented). 

## Catenatives

Our implementation of [catenatives in ECG](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/argument_structure/argstruct-catenative.grm) is still in its early stages, but we have tested the implementation in the domain of _Perception_, and found that it works successfully. (See above for [control verbs](#control-argument-structure) and [explicit causation](#explicit-causation)). 

The _catenatives_ package defines several high-level CatenativeVP cxns, with varying constraints on the verbform (Base vs. PresentParticiple) then subclasses compositionally with the active/passive transitive alternation, to allow the following utterances:

`he saw the man run into the room`  
`he saw the man running into the room`  
`he was seen running into the room by the man`


## Auxiliaries 

The [auxiliaries constructions](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/verbal/verb-auxiliaries.grm) are used heavily in conjunction with the _passive-transitives_ package. Importantly, auxiliaries have a meaning of _ProcessFeatures_. Thus, when an auxiliary combines with a verb or VP (which has a meaning of _Process_), the _Process.p-features_ role unifies with the auxiliary's meaning.

Currently, there are constructions for the "do" auxiliary, the "have" auxiliary, and the "be" auxiliary. These combine with verbs and VPs by subclassing the general [AuxPlusVerb construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/verbal/verb-auxiliaries.grm#L168-188).

Examples:  
`the box was not moving`   
`the box was not being pushed`  
`the box was being pushed by the man`  
`the box was not pushed by the man`  
`did the man push the box?`  
`the man did (not) push the box`  
`the man had been pushing the box`

## Modals

[Modals constructions](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/verbal/verb-modals.grm) are found in the _modals_ package. The bulk of the modal work is in the [ModalPlusVP](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/verbal/verb-modals.grm#L83-101) construction. The two modals we have encoded thus far are “can” and “will” (and their conjugations).

Can:  
`The man can push the box.`  
`Could the man push the box?`

Will:  
`The man will push the box.`  
`Will the man push the box?`  

Modals have a meaning of _EventFeatures_. Unlike auxiliaries, which modify a _Process_, modals modify an _EventDescriptor_, and thus unify with the _EventDescriptor.e-features_ role. 

## Gerunds

The [gerund constructions](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/verbal/vp-gerund.grm) are found in the _gerunds_ package. This package is mostly self-contained, but can be imported into other packages. Gerunds allow VPs with a _PresentParticiple_ verbform to be used as NPs.

Examples:

`his pushing the box (caused it to move)`  
`building a house (is difficult)`  

In terms of the semantics, the _EventDescriptor_ evoked by the VP is bound to the _RD.extras.event_ role in the _RD_ schema.

## Adjunct VP

[These constructions](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/verbal/vp-adjunct.grm) are found in the _adjunct_ package. They attach an adjunct-phrase (usually a PP) to a VP, independent of any particular domain. They are in the adjunct package. So far, we have encoded the following types of adjunct PPs:

Temporal-PP (binds to duration/telicity in _EventFeatures_):  
`did X for 2 hours`  
`did X in 2 hours`  

Accompaniment-PP (action is performed with Y):  
`did X with Y `

Instrument-PP (using Y):  
`did X with Y`

Locative-VP (binds to _place_ role in _EventFeatures_):   
`did X in Y`

These do introduce the general notion of attachment ambiguity, some of which can be handled in the grammar, and some of which must be handled downstream. 

Another issue, for the instrument-PP, is constraining the instrument to be compatible with the action. This can be handled within the grammar, if “Instrument Nouns” are defined to be compatible with a certain set of actions. If necessary, this can be further resolved downstream, probably in the [Specializer](https://github.com/icsi-berkeley/framework_code/wiki/Core-Specializer#resolving-semantic-incompatibilities), since it’s domain-specific. Ideally, a system integrator could specify the appropriate relations between instruments and actions (and other types of relationships) in some sort of table, and the Specializer would then use this table for a compatibility check. (E.g., @hammer is a suitable @instrument for @building, etc.)

## Serial VP

The [Serial VP constructions](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/verbal/vp-serial.grm) allow the coordination of two VPs, and map them onto the _SerialProcess schema_, e.g.:

`he did X and then did Y`     
`he did X before doing Y`   
`he did X after doing Y`  

These constructions have been built compositionally, so that the individual conjunctions ("then", "before", "after") impose selectional constraints and also the semantic mappings of (X, Y) onto some temporal order. 

## Particles

The core ECG grammar handles [particles](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/verbal/verb-particles.grm) with the _particles_ package. The development here has been somewhat limited, but particles are treated, as suggested in [Huddleston and Pullum](http://www.cambridge.org/us/academic/subjects/languages-linguistics/grammar-and-syntax/cambridge-grammar-english-language?format=HB), as intransitive prepositions. 

Particles are unique in that they can appear between a transitive verb and its NP complement (Huddleston & Pullum, 2002), such as:

`she brought down the bed` 

We define a `VerbPlusParticle` construction, which positions a particle directly after a verb. The "value" of the particle is incorporated into the `particle` role in `ProcessFeatures`.

**Multi-words**: Particles are also related to the problem of multi-word expressions, such as verbs like `carry out`, `take off`, and `pick up`. Thus far, we have handled these verbs as specific phrasal constructions, but much more work is needed. (See [here](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/verbal/verb-multiword.grm) for an attempt to define multi-word expressions for the verb+particle phrase "pick up".)

## Conditionals

The core grammar has built-in several [conditional constructions](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/sentence/conditional-cxns.grm), which are included in the _conditionals_ package. 

From a cognitive linguistics perspective, conditionals are significant because they involve mental spaces, particularly in the case of counterfactuals and predictions, e.g.:

`if John had painted the house, it would have been blue`  
`if John paints the house, it will be blue`  

Our implementation of conditional semantics is based on previous work involving ECG and mental spaces ([Mok, Bryant, & Feldman 2004](http://www1.icsi.berkeley.edu/~jbryant/MokBryantFeldmanScanalu2004.pdf)). A _ConditionalStatement_ contains at least a _condition_ or _premise_ ("if X") and a _conclusion_ ("then Y"). This implementation is as general and compositional as possible, so more specific constructions allow the addition of an _alternative_ ("otherwise, Z"), and can impose more constraints on the discourse mood of the _conclusion_ (a prediction, a command, a counterfactual). 

Furthermore, as with our implementation of the [serial VPs](#serial-vp), the conditional conjunctions ("if", "while") are built compositionally, to map different bindings and use different fillers. For example, in the case of a command, "while" suggests that the addressee should execute the command as long as the _condition_ is True (see [temporality](#temporality) below). 

## Temporality 

The notion of temporality surfaces in various grammatical and semantic domains (Processes, States, etc.), and various references to temporality are delineated using the ontology:

`(type temporality)`  
`(type ongoing sub temporality)`  
`(type bounded sub temporality)`  
`(type atemporal sub temporality)`  

_@ongoing_ suggests that a described action or state does not have a defined end-state, and could be happening continuously. This is the case for conjunctions like "while", Present-Participles like "running", or Temporal-Prepositions like "for". 

_@bounded_ suggests that the action or state does have a defined end-state. This is particularly useful for describing the temporality of [copulas](#copulas), because it also solves the more general problem of information structure, e.g. the difference between the following two sentences:

`the big red box`   
`the red box is big`  

_@atemporal_ is the inverse of _@bounded_, from the perspective of information structure, and is encoded by the former of the above sentences. The latter is an example of _@bounded_ temporality. 

## Metaphor

Another major phenomenon in language is metaphor. Numerous articles and books have been published about Conceptual Metaphor Theory (Lakoff and Johnson, 2003, _Metaphors We Live By_), and other work has attempted to model metaphorical understanding using simulation semantics ([Narayanan, 1997](http://www1.icsi.berkeley.edu/~snarayan/thesis.pdf)).

We do not claim to have solved the general problem of metaphor analysis and inference with [our implementation in ECG](https://github.com/icsi-berkeley/ecg_grammars/tree/master/core/metaphor), but our implementation does allow for the detection and identification of metaphors, based on semantic type constraint violations.

We define a high-level [MetaphorSchema](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/metaphor/metaphor-schemas.grm#L51-55), which just a metaphor name, a role for the source, and a role for the target. Theoretically, this could be used to enumerate role mappings between the source and target domains, but most of our implementation has focused on reconstruing a target (such as an RD/Noun) in terms of the source. For example, the [InstitutionAsPerson metaphor](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/metaphor/metaphor-schemas.grm#L97-102) maps an _@institution_ onto the _@person_ value, and the [StatesAreLocations metaphor](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/metaphor/metaphor-schemas.grm#L104-109) maps an _@abstractState_ onto the _@location_ value.

**Metaphorical RDs**

These high-level _MetaphorSchemas_ can then be evoked by a [MetaphoricalRD](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/metaphor/metaphor-nominal.grm#L21-28), which is used in the [MetaphoricalNominal construction](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/metaphor/metaphor-nominal.grm#31-48). 

Much of the ECG grammar has strong semantic constraints to prevent incorrect parses; the metaphors allow abstract or unusual nouns to match with these semantic constraints, and identifies the metaphor in the process. Consider the sentence:

`the economy stumbled into the recession`

Using the aforementioned _InstitutionAsPerson_ metaphor and the _StatesAreLocations_ metaphor, the following metaphors would be identified...

`the economy[Institution-As-Person] stumbled into the recession[States-Are-Locations]`

...and the sentence would parse successfully, just as it would in the non-metaphorical case:

`the man stumbled into the room`

**Modification**

We have also implemented a version of [metaphorical modification](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/metaphor/metaphor-modification.grm). In some ways, this works as the inverse of the _MetaphoricalRD_, and is still very much in development. Consider the following phrase:

`the big idea`

Using just the aforementioned _MetaphoricalRD_ approach, we would reconstrue the sentence as:

`the big idea[Ideas-Are-Physical-Entities]`

However, the Modification approach allows us to reconstrue source-domain Adjectives in terms of the target, which would identify the more salient _Importance is Size_ metaphor:

`the big[Importance-Is-Size] idea`

**Events**

There has also been some experimentation with metaphorical events, but we have not developed anything concrete yet. Usually, the verb or "Process" is from the source domain, so it works fine to simply reconstrue an `NP[Object]` or `NP[Subject]` metaphorically, but this issue does merit additional consideration. 

## Indirect Speech Acts

ECG "core" also has a (limited) treatment of indirect speech acts - specifically, those of the form:

`could/would X do Y?`

The [package "indirect"](https://github.com/icsi-berkeley/ecg_grammars/blob/master/core/sentence/sentence-indirectSpeech.grm) defines a construction that reconstrues Y/N questions of this modal form to imperative commands, and marks the `self.m.speechAct` role with a value of `@indirect`. Thus, two SemSpecs are generated -- an indirect command, and a yes/no question. 

## Relative Clauses

Relative clauses, such as `that pushed the box` in `the man that pushed the box`, do have a treatment in the "core" grammar. A simple construction can be found in the `relative-clause` package, which also includes several constructions for the phenomenon of [apposition](https://en.wikipedia.org/wiki/Apposition). 

The embedded VP is bound to the `RD.extras.description` role:

`the man that pushed the box ran into the room.`

# Uncovered Phenomena

There are also grammatical and semantic phenomena that aren't covered in the current "core" grammar. Some of these are constructional peculiarities - e.g. a particular form of nominal apposition - but others are richer domains of grammar. Below is a list of the main phenomena not covered by the core grammar:

## Pleonastic Pronouns

A pleonastic or "dummy" pronoun is one used for syntax without explicit meaning. This frequently occurs with the pronoun "it", such as:

`It is obvious that the company is dysfunctional.`

"It" has no obvious antecedent. This is also used in the "weather" case, though there is some disagreement about whether the use there is truly pleonastic:

`It is raining today`.

Dummy pronouns can also be used in conjunction with other phenomena discussed above, such as raising:

`It seems that John loves coffee."

Related is the "there-construction", discussed extensively in Case study 3 in "Women, Fire, and Dangerous Things" (Lakoff).

## Concealed Passives

Passives usually take the past participle voicing, and are handled quite extensively in the "core" grammar. However, the core grammar does not handle concealed passives, which usually involve the verb "need":

`the house needs painting`

## Discourse

There is some treatment of discourse in the grammar with the DiscourseElement schema, used by the `Utterance` construction, as well as ontological pointers by pronouns (`@antecedent`). Theoretically, construction grammar could be used for discourse as well. Work has been done on this, but not in ECG. Pragmatically, it seems that _every_ construction in ECG ought to be somehow linked to a broader set of discourse knowledge, since all utterances (fragments or not) are part of a discourse. A serious treatment would perhaps involve the development of a Discourse Analyzer, which could link information in disparate SemSpecs.
