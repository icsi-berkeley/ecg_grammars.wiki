# Overview

This page describes the content and current state of the ["core" ECG grammar](https://github.com/icsi-berkeley/ecg_grammars/tree/master/core). The core grammar is meant to cover a range of English syntax and embodied semantics, and should be generalizable across various domains to enable language understanding and interaction with autonomous systems. 

One valuable tool of the ECG 2.0 Environment is the ability to "package" subsets of grammar - constructions and/or schemas - to build dependency structures, and import into other grammars as needed. This functions much like modules or packages in code. Furthermore, since a grammar's size affects the efficiency of the [ECG Analyzer](https://github.com/icsi-berkeley/framework_code/wiki/Core-Language-Modules#ecg-analyzer), it gives a grammar designer or system integrator more control over the content of the grammar. For example, in a domain involving motion and force application, metaphor and abstract concepts might not be relevant, but in a domain involving inference about economic policies and states ([Narayanan, 1997](http://www1.icsi.berkeley.edu/~snarayan/thesis.pdf)), both packages might be needed.

# Packages