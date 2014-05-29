MOSA stands for the Managed Operating System Alliance. This framework is the result of the ongoing work of MOSA members, which specify [[Kernel Interfaces]], develop default implementations of these kernel interfaces and who spend their free time to build an advanced platform for managed operating systems. More general questions are answered in our [[Frequently Asked Questions]].

**Architecture**

MOSA provides a highly modular architecture in order to foster contributions and reuse. To achieve these goals, the architecture frequently uses interfaces to connect independent parts of an operating system together. For example all kernel services are specified by interfaces - we do not specify or force certain implementations. An operating system based on MOSA can choose to implement these kernel services differently. These interfaces are documented in the [[Architecture]] section and other wiki pages.

**Components of the MOSA framework**

The MOSA framework consists of many independent components, whose interfaces are described in [[Specifications]]. The components described below are part of the MOSA framework right now.

**MOSA Compiler Framework**

The MOSA [[Compiler Framework]] provides an highly modular, reusable and extensible compiler framework useable to create [JIT](http://en.wikipedia.org/wiki/Just-in-time_compilation) and [AOT](http://en.wikipedia.org/wiki/AOT_compiler compilers) for [CIL](http://en.wikipedia.org/wiki/Common_Intermediate_Language) with varying optimization levels easily.

**MOSA Device Drivers Framework**

The MOSA [[Device Drivers Framework]] is a framework to develop modular, layered device drivers. It is a subproject of the MOSA Framework.

**MOSA Kernel**

The MOSA [[Kernel]] component holds the interface definitions for [Specifications] published as part of the MOSA effort. These interfaces allow for the highly modular approach of MOSA. All components depend on these interfaces and these interfaces are the only means to communicate with other components.

**MOSA Runtime**

The MOSA [[Runtime]] component aims to provide an implementation of the Common Language Infrastructure. It includes the virtual execution system (VES), metadata support, the common type system and garbage collection algorithms.