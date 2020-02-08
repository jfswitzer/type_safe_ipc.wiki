Note: Work in progress.

# Mozilla application services #

Mozilla provides several libraries to help client-side code interface with Firefox's application services [1]. Each of these libraries (called components), is written in Rust, but provides FFI wrappers to other languages. These wrappers are built using the ffi-support crate [2].

## Case study: `rc_log` and the dangers of `FfiStr` ##

A simple example of FFI usage, and a (potentially exploitable?) vulnerability.

The rc_log component is used to connect component output to the application's log stream (its source code can be found at `application-services/components/rc_log`). 

A simple example of FFI usage is this log function (`rc_log/src/lib.rs:119`):

```Rust
// Used just to allow tests to produce logs.
#[no_mangle]
pub extern "C" fn rc_log_adapter_test__log_msg(msg: ffi_support::FfiStr<'_>) {
    ffi_support::abort_on_panic::call_with_output(|| {
        log::info!("testing: {}", msg.as_str());
    });
}
```

The `FfiStr` struct provides a wrapper around C strings, and is defined in `application-services/support/ffi/src/ffistr.rs`. It allows the function above to accept and print a C string from the calling application.

The authors note that `FfiStr` can be misused in the following way to trigger a use-after-free violation:

```Rust
/// ## Caveats
///
/// An effort has been made to make this struct hard to misuse, however it is
/// still possible, if the `'static` lifetime is manually specified in the
/// struct. E.g.
///
# use ffi_support::FfiStr;
// NEVER DO THIS
#[no_mangle]
extern "C" fn never_do_this(s: FfiStr<'static>) {
    // save `s` somewhere, and access it after this
    // function returns.
}
```
It might be worth looking into whether this `FfiStr` limitation is exploitable/whether it could be considered within the scope of the project (it would be pretty easy to augment the current analysis to detect the `static`, but it isn't quite type confusion).

In this (and many other Firefox FFI examples), the received type is an `FFiStr`, which can be converted to a Rust `&str` or `String` type (using built-in methods defined in `application-services/support/ffi/src/ffistr.rs`). There does not seem to be any possibility of type confusion occurring with this type of conversion, unless the resulting string is further processed/transmuted.

## Other FFI type conversions ##

The `support` component provides built-in conversions of Rust types into C objects for strings, booleans, and numerical primitives. It also provides macros for the conversion of user types into JSON. Users can also implement the `IntoFFi` trait and define their own conversion, as shown below.

```Rust
/// ### Conversion to another type (which is returned over the FFI)
///
/// In the FxA FFI, we used to have a `SyncKeys` type, which was converted to a different type before
/// returning over the FFI. (The real FxA FFI is a little different, and more complex, but this is
/// relatively close, and more widely recommendable than the one the FxA FFI uses):
///
/// This is fairly easy to do by performing the conversion inside `IntoFfi`.
///

# use ffi_support::{self, IntoFfi};
# use std::{ptr, os::raw::c_char};
pub struct SyncKeys(pub String, pub String);

#[repr(C)]
pub struct SyncKeysC {
    pub sync_key: *mut c_char,
    pub xcs: *mut c_char,
}
unsafe impl IntoFfi for SyncKeys {
    type Value = SyncKeysC;
    #[inline]
    fn ffi_default() -> SyncKeysC {
        SyncKeysC {
            sync_key: ptr::null_mut(),
             xcs: ptr::null_mut(),
        }
    }

     #[inline]
     fn into_ffi_value(self) -> SyncKeysC {
         SyncKeysC {
             sync_key: ffi_support::rust_string_to_c(self.0),
             xcs:      ffi_support::rust_string_to_c(self.1),
        }
     }
}
```
The only example that I found of current code that implements `IntoFfi` was in the `fxa-clent` component, which is responsible for managing logins via FxA. (can be found at `components/fxa-client/src/migrator.rs:15`)

It's a pretty simple usage that converts from an enum to a numerical representation of the same information.

```Rust
pub enum MigrationState {
    // No in-flight migration.
    None,
    // An in-flight migration that will copy the sessionToken.
    CopySessionToken,
    // An in-flight migration that will re-use the sessionToken.
    ReuseSessionToken,
}

unsafe impl IntoFfi for MigrationState {
    type Value = u8;
    fn ffi_default() -> u8 {
        0
    }
    fn into_ffi_value(self) -> u8 {
        match self {
            MigrationState::None => 0,
            MigrationState::CopySessionToken => 1,
            MigrationState::ReuseSessionToken => 2,
        }
    }
}
```

This could easily go wrong if, for instance, the programmer had accidentally flipped the values of the `None` and `CopySessionToken` states, causing the mapping to be incompatible from what is expected on the C side. However, this would likely be impossible to detect.

References:

1. mozilla application services source code:https://github.com/mozilla/application-services
2. ffi-support documentation: https://docs.rs/ffi-support/0.4.0/ffi_support
