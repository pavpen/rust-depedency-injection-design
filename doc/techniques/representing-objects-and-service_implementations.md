# Representing Objects and Service Implementations

Imagine we want to implement a service for accessing USB devices.  The
service, and the objects that are part of its interface have the following
hierarchy.  The service, and each object implements an interface, so that they
can be easily replaced by a different service implementation.

```mermaid
---
config:
  theme: neo-dark
---
flowchart TB
    UsbService(["UsbService"])
    subgraph Session["UsbSession"]
        SessionProperties["`<code>configuration</code>`"]
    end
    subgraph DeviceDescription["UsbDeviceDescription"]
        DeviceDescriptionProperties["`
            <code>usb_session:&nbsp;&UsbSession,</code>
            <code>usb_device_descriptor</code>
        `"]
    end

    UsbService -- "<code>new_sesson(&self)</code>" --> Session
    Session -- "<code>request_devices(&self, device_filter)</code>" --> DeviceDescription
```

A `UsbService` instance's `new_session` method returns a `UsbSession`
instance.  A `UsbSession` instance's `request_devices` method returns a
collection of `UsbDeviceDescription` instances.  Each instance also has member
properties, such as `configuration`, `usb_session`, and
`usb_device_descriptor`.

## Representing Objects as `struct` Instances

A common, object-oriented-like approach is to represent service instances
(such as `UsbService`), and returned objects (such as `UsbSession`, and
`UsbDeviceDescription`) as `struct` instances, each of which implements a
trait, corresponding to the service, or object interface.

```rust
struct UsbLibUsbService {
    // . . .
}

impl UsbService for UsbLibUsbService {
    fn new_session(&self) -> UsbLibUsbSession {
        // . . .
    }
}

struct UsbLibUsbSession {
    // . . .
}

impl UsbSession for UsbLibUsbSession {
    fn configuration(&self) -> &UsbLibUsbSessionConfiguration {
        // . . .
    }
}

struct UsbLibUsbDeviceDescription<'usb_session> {
    session: &'usb_session UsbLibUsbSession,
    // . . .
}

impl<'usb_session> UsbDeviceDescription
for UsbLibUsbDeviceDescription<'usb_session> {
    fn usb_product_id(&self) -> u16 {
        // . . .
    }
    
    fn usb_vendor_id(&self) -> u16 {
        // . . .
    }
}
```

* New functionality can be added to a struct only in a crate
  defining a trait, or by wrapping it in a
  [`newtype`](https://doc.rust-lang.org/rust-by-example/generics/new_types.html).
* All the generic type parameters (such as `'usb_session`) become part of the
  `struct` interface.
* Each time we implement a trait for a `struct` we have to repeat, and pass
  through all generic type parameters.

## Representing Objects as Traits Requiring Super-traits (CGP-Style)

This is a more functional-programming approach, in which an object's
functionality is not defined by its type, but by the traits (e.g., functions)
it implements (regardless of the specific type).

We can achive this by defining a trait for each implementation `struct` above,
and a 'Context' `struct` that implements the trait.  This also abstracts
`struct` details, such as fields, and generic type parameters, from method
implementations.

Let's consider just `struct UsbLibUsbDeviceDescription<'usb_session>` from the
example above, since it demonstrates abstracting the generic type parameter
from method implementations.

```rust
struct UsbLibUsbDeviceDescriptionContext<'usb_session> {
    session: &'usb_session UsbLibUsbSession,
    // . . .
}

// We can treat any type implementing this trait as the `UsbLib`
// implementation of `UsbDeviceDescription`.
trait UsbLibUsbDeviceDescription {
    fn session(&self) -> &UsbLibUsbSession;
}

impl<'usb_session> UsbLibUsbDeviceDescription
for UsbLibUsbDeviceDescriptionContext<'usb_session> {
    fn session(&self) -> &UsbLibUsbSession {
        self.session
    }

    // . . .
}

// We don't need to specify all the generic parameters of 
// `UsbLibUsbDeviceDescriptionContext` here.
impl<Context> UsbDeviceDescription for Context
where
    Context: UsbLibUsbDeviceDescription
{
    fn usb_product_id(&self) -> u16 {
        self.session().get_usb_product_id(self.device_description_handle())
    }
    
    fn usb_vendor_id(&self) -> u16 {
        // . . .
    }
}
```

* To extend the functionality of `UsbLibUsbDeviceDescription`, we use a
  blanket trait implementation.  This doesn't require wrapping in a `newtype`.
* We can use all the functionality from previous blanket implementations when
  defining new functions.
