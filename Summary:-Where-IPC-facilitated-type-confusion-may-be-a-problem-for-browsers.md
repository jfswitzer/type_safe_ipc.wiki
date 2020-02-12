| Browser | Language(s) | Type of IPC | Interesting? | Documentation | Interesting example(s) |
|---|---|---|---|---|---|
| Chrome(ium) | C++, Java, JavaScript | Protobuf (mojom) | N | https://chromium.googlesource.com/chromium/src.git/+/51.0.2704.48/docs/mojo_in_chromium.md#Mojom | N/A |
| Firefox | C++/C++ | Protobuf (IPDL) | N | https://developer.mozilla.org/en-US/docs/Mozilla/IPDL | N/A |
| Firefox | C++/Rust | Traditional | Y | https://crates.io/crates/ffi-support | (1) https://github.com/mozilla/application-services/blob/master/components/fxa-client/src/migrator.rs#L24; (2) https://github.com/mozilla/application-services/blob/master/components/support/ffi/src/into_ffi.rs#L89 |
| Firefox | Rust/Rust | Traditional | Unsure | No standard library | https://github.com/mozilla/application-services/tree/master/components/sync15 |