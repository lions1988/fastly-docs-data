# Fastly VCL Types

> **Source:** https://www.fastly.com/documentation/reference/vcl/types/

## Overview

VCL is a statically typed language that provides several primitive and specialized types for handling different kinds of data in Fastly's edge computing environment.

## Type Categories

### Primitive Types

VCL provides familiar primitive types for scalar values:

- **[STRING](https://www.fastly.com/documentation/reference/vcl/types/string/)** - Text values
- **[FLOAT](https://www.fastly.com/documentation/reference/vcl/types/float/)** - Floating-point numbers
- **[BOOL](https://www.fastly.com/documentation/reference/vcl/types/bool/)** - Boolean values (true/false)
- **[INTEGER](https://www.fastly.com/documentation/reference/vcl/types/integer/)** - Whole numbers

These types may be assigned values from literals and have implicit conversions to strings.

### Complex Scalar Types

Other types represent scalar values in more complex formats or with units:

- **[RTIME](https://www.fastly.com/documentation/reference/vcl/types/rtime/)** - Relative time values
- **[TIME](https://www.fastly.com/documentation/reference/vcl/types/time/)** - Absolute time values

### Special Semantic Types

VCL supports types with special semantics for built-in data structures:

- **[IP](https://www.fastly.com/documentation/reference/vcl/types/ip/)** - IP addresses
- **[ACL](https://www.fastly.com/documentation/reference/vcl/types/acl/)** - Access Control Lists

## String Conversion

All VCL types have implicit conversions to strings, allowing their values to be used in contexts where a `STRING` value is necessary.

## Not Set Values

`IP` and `STRING` types may be **not set** (as opposed to being set to an empty string). When a variable has no value:

- The variable is considered to have no value
- Various functions and operators treat "not set" values differently:
  - Some render them as empty strings
  - Some render them as "(null)"
- This handling is a property of the function or operator, not the type itself

## Available Types

For detailed information about each type, refer to the individual type documentation linked above.

---

*This documentation is part of the Fastly VCL reference and covers the fundamental type system used in Fastly's VCL (Varnish Configuration Language).*