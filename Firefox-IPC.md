# Between multiple C++ processes #
Messages between two processes both written in C++ must be declared in Firefox's Inter-process-communication Protocol Definition Language (IPDL) [1]. 

Communications occur between a parent and a child process, which are referred to as actors. Each IPDL protocol definition includes: the types of messages that can be sent; a state machine describing when messages are allowed to be sent; and a specification of whether the protocol supports asynchronous or synchronous communications.

Each _message type_ includes the following information:
1. **Direction**: Specifies whether the message can be sent from parent to child, child to parent, or both ways.
2. **Parameters**: The type of data sent with the message (IPDL has support for built-in and custom types, unions, and arrays)
The IPDL compiler generates multiple C++ headers for each declared protocol. This generated code manages underlying implementation details (such as the creation of pipes); constructs and sends messages; performs serialization and deserialization; and ensures that the protocol is adhered to.

Given this contract-like system, it seems unlikely that type or serialization errors would occur between two such processes.

# Between C++ and Rust #
Communication between Rust and C++ components in Firefox is not as well-defined, and is acknowledged by Mozilla as a difficult problem that is a barrier to oxidation (their term for switching Firefox over to Rust) [2].

Expanding IPDL to support Rust has been suggested but, from what I can tell, not actually pursued. The bug report created for the expansion is three years old but had activity as recently as five days ago [3]. 

Mozilla links a bit of a guide for performing IPC between C and Rust in [4]. They suggest transferring only simple types, such as booleans, integers, and pointers. I would imagine this is due to the lack of shared type definitions between the two languages.

It seems like communication between C++ and Rust is a much more likely source of type/serialization errors than communication within C++ processes. In particular, defining type coherence between Rust and C++ seems like it could be an interesting research problem.

References:
* [1] https://developer.mozilla.org/en-US/docs/Mozilla/IPDL
* [2] https://bugzilla.mozilla.org/show_bug.cgi?id=1379739
* [3] https://wiki.mozilla.org/Oxidation
* [4] https://gist.github.com/zbraniecki/b251714d77ffebbc73c03447f2b2c69f