# General requirements

1. xdrlib2 must enable the definition of Python classes (XDR classes) that correspond to arbitrary XDR type definitions.
1. xdrlib2 must be able to encode any XDR class instances into a bytes object that conforms to the XDR standard described in RFC 4506.
1. xdrlib2 must be able to decode any bytes-like object that corresponds to a valid XDR-encoded value into its corresponding XDR class.
1. Given a valid XDR-encoded bytes-like object _enc_, decoding _enc_ and subsequently encoding the decoded value must produce a byte string identical to _enc_.
1. Given an XDR class instance _obj_, encoding _obj_ and subsequently decoding the resulting bytestring must produce an XDR class instance that is identical to _obj_. 

# Backwards compatibility

1. xdrlib2 must be able to function as a drop-in replacement for the standard library's xdrlib module.

# Usage requirements

1. xdrlib2 must provide a utiltiy that can translate any valid XDR-specification file `spec.xdr` into a corresponding Python module `spec.py` that contains the Python code (XDR classes, constant definitions, etc.) that corresponds to the definitions in `spec.xdr`.
1. xdrlib2 must provide a mechanism such that when a user uses `import spec`, Python will automatically search for a corresponding `spec.xdr` file, and if found, translate it into a corresponding Python module which is then imported into the user's code.