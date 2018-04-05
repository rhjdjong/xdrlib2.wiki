# Integer types

`Integer`, `UnsignedInteger`, `Hyper`, and `UnsignedHyper `are subclasses of the abstract `XdrInteger` class.
Each of these subclasses has two explicit parameters that are supplied with the subclass creation:

* `min`: the lower bound for values allowed for this subclass (inclusive)
* `max`: the upper bound for values allowed for this subclass (exclusive)

If `T` is one of these subclasses, and `t` is an instance of `T`, then
`T.min`&nbsp;&le;&nbsp;`t`&nbsp;&lt;&nbsp;`T.max`

Each of these subclasses also has two calculated parameters:

* `signed`: `True` if `min`&nbsp;&lt;&nbsp;0, `False` otherwise
* `packed_size`:  the minimum number of bytes required to represent the full range of values of the subclass.

Instantiation of these subclasses is delegated to the Python `int` class.
The constraint on the value of the instance is checked after the instance has been created.
If the constraint is not satisfied (i.e. the value is outside the range `min` to `max`),
then an `OverflowError` exception is raised.
Any other exceptions on instantiation are raised by the Python `int` class.

When no arguments are provided when one of these subclasses is instantiated,
the resulting value is 0, just as it is for Python `int`s.


# Enumeration

`Enumeration `is an abstract subclass of `Integer`.
It must be subclassed with a series of enumeration-identifiers with their corresponding `Integer` values,
as in:

    >>> class Colors(Enumeration):
    ...     RED = 2
    ...     YELLOW = 3
    ...     BLUE = 5

The XDR standard implicitly states that the enumeration identifiers live
in the specification's name space.
In other words, an `enum` declaration does not create a separate namespace.
To achieve this effect in Python code, global names must be defined for each of
the enumeration identifiers:

    >>> RED = Colors.RED
    >>> YELLOW = Colors.YELLOW
    >>> BLUE = Colors.BLUE

The instances of an enumeration are singletons, i.e. both `Colors.RED` and `Colors(2)` result in the same object.
This allows for identity comparison between enumeration values:

    >>> RED is Colors(2)
    True

To allow programmatic access to enumeration values (e.g. when the name of the enumeration identifier
is provided dynamically), the enumeration values can also be retrieved via indexing:

    >>> name = 'RED'
    >>> Colors[name] is Colors.RED
    True

Note that because `Enumeration` is a subclass of `Integer`,
each `Enumeration` subclass also has the `min`, `max`, `signed`, and `packed_size` attributes.
These are normal integer values, not singletons like `Colors.RED`.
Also note that an Enumeration subclass can define enumeration-identifiers that shadow
these attributes inherited from `Integer`:

    class Shadow(Enumeration):
        min = 1
        max = -5

`Shadow.min` and `Shadow.max` are singleton `Shadow` instances with the values 1 and -5 respectively,
and they are not related to the superclass `Integer.min` and `Integer.max` attributes.

Because the range of enumeration values does not necessarily include the value 0,
the result of an instantiation without arguments returns the first defined enumeration value:

    >>> Colors() is Colors.RED
    True
    >>> Shadow() is Shadow.min
    True

The XDR standard allows identifiers that match Python keywords.
By convention, such identifiers are converted to attribute names
by appending trailing underscore(s) to achieve a unique identifier.
So, the following XDR specification

    enum { def = 3, if = 4, break = 5 } keywords

corresponds to the following Python class definition:

    class keywords(Enumeration):
        def_ = 3
        if_ = 4
        break_ = 5
