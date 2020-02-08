# Mojo #
Chromium recently introduced Mojo, an IPC overhaul aimed to provide more robust usability and security. They've identified IPC as a potential source of critical bugs [1], especially as they move Chromium into a set of smaller services [2]. 

Mojo includes a suite of IPC primitives, including message and data pipes, and shared buffers. It also supports cross-language communication between C++, Java, and JavaScript. (I don't believe the Chromium code base includes any Rust).

## Mojom ##

Mojom is an integrated design language (IDL) for Mojo that automatically generates output bindings for any of the three supported languages. These bindings hide the details of serializing and deserializing messages. Mojom is the analog to IPDL in Firefox.

## Type conversion ##
There are still instances where the data sent/received can not be specified as a Mojo type. In this case, it is still up to the programmer to specialize how type conversion occurs [3]. As a result, it seems there is still the opportunity for IPC-related type confusion to occur.

References:

1. https://blog.chromium.org/2012/05/tale-of-two-pwnies-part-1.html
2. https://chromium.googlesource.com/chromium/src.git/+/51.0.2704.48/docs/mojo_in_chromium.md#Mojom
3. https://chromium.googlesource.com/chromium/src/+/master/docs/security/mojo.md