# Introduction

The XDR standard requires the support for single-precision, double-precision, and
quadruple-precision floating point representations, i.e. the interchange formats
binary32, binary64, and binary128 as defined in IEEE&nbsp;754.
This poses some challenges for the `xdrlib2` implementation.
For one thing, most PCs do not support quadruple-precisison floating points natively.
But there are other (potential) issues:
the handling of floating point numbers in Python
is dependent on the underlying machine architecture
and the C or Java implemention in which Python is written.
This means that Python offers no guarantee as to which
floating point precisions are supported.
A hypothetical Python implementation that only supports floating point numbers
in the binary16 format (see IEEE&nbsp;754) would still comply with the
Python language as defined in the Python Language Reference.

With the above considerations, it is not feasible to represent
the XDR floating point numbers as a subclass of Python's `float`.
With the XDR integer types there is no such problem,
because Python's integer type is essentially unlimited in range.

On the other hand, the XDR protocol is intended for data transfer,
not for high-precision calculations.
It is up to the user of the XDR protocol to provide any high-precision
numerical libraries (e.g. `gmpy`) if they require to do calculations
with instances of the XDR float types (in particular the quadruple-precision type).

For that reason I have decided to treat the XDR floating point number types
as `float` subclasses.
The problem of quadruple-precision values is then reduced to generating
such a value programmatically,
and to reconstruct such values from their packed format.

It is obvious that using a Python `float` value to construct a
quadruple-precision value will only allow the creation of a very small subset
of possible quadruple-precision values.
To allow the full range of values, a quadruple-precision value most be
constructed from a string.
Note that the `decimal.Decimal` class uses a similar approach.

# Theoretical basis

The following is extracted from IEEE 754.
For more information on IEEE 754 see e.g. the [IEEE 754](https://en.wikipedia.org/wiki/IEEE_754) page on wikipedia.
Since XDR is primarily about the representation of data, this section focussus
on the interchange format, not on the in-memory encoding of floating point values
or the operations that can be performed on them.

A floating point format (i.e. a set of numbers and symbols) contains
* finite numbers
* plus and minus infinity
* NaN values

The XDR standard uses a subset of the full IEEE 754 interchange formats, namely the
binary32, binary64, and binary128 formats.
Each interchange format uses a packed sequence of three integers
_signbit_, _exponent_, and _fraction_ (_s_,&nbsp;_e_,&nbsp;_f_)
to represent numbers.
A representation format has a fixed number of bits,
therefore the number of bits available for the representation of these integers is limited.
The _signbit_ always uses 1 bit:
0 indicates a positive value, 1 indicates a negative value.
The number of bits used for _e_ is indicated with _E_,
and the number of bits used for _f_ is indicated with _F_.
Different representation formats have different values for _E_ and _F_.

| *format*  | *size* | *_E_* | *_F_* | *bias* | *q<sub>min</sub>* | *q<sub>max</sub>* | *v<sub>min</sub>* | *v<sub>max</sub>* |
|-----------|-------:|------:|------:|-------:|-------:|------:|--------------------------|-------|
| binary32  |  32    |    8  |  23   |   127  |   -126 |   127 | 2<sup>&minus;149</sup>   | (2&minus;2<sup>&minus;23</sup>)&#8239;&times;&#8239;2<sup>127</sup> |
| binary64  |  64    |   11  |  52   |  1023  |  -1022 |  1023 | 2<sup>&minus;1074</sup>  | (2&minus;2<sup>&minus;52</sup>)&#8239;&times;&#8239;2<sup>1023</sup> |
| binary128 | 128    |   15  | 112   | 16383  | -16382 | 16383 | 2<sup>&minus;16494</sup> | (2&minus;2<sup>&minus;112</sup>)&#8239;&times;&#8239;2<sup>16383</sup> |

The integer _e_ is used to represent the exponent.
The minumum and maximum possible values of _e_ (0 and 2<sup>_E_</sup>&minus;1)
are used to indicate special numbers.
All other values 1&#8239;&le;&#8239;_e_&#8239;&lt;&#8239;2<sup>_E_</sup>-1
are used to represent normal numbers.
Any normal number _v_ that is representable in a floating point format
can be described by three integer values:
a _signbit_ (_s_) with values 0 (for positive values) or 1 (for negative values),
a _coefficient_ (_c_),
and an _exponent_ (_q_),
such that
_v_&#8239;=&#8239;(-1)<sup>_s_</sup>&#8239;&times;&#8239;_c_&#8239;&times;&#8239;2<sup>_q_</sup>,
and 1&#8239;&le;&#8239;_c_&#8239;&lt;&#8239;2.

To allow the representation of negative exponents, the value of _e_ (which is always a positive number)
is assumed to have a bias _b_ so that:
_q_&#8239;=&#8239;_e_&#8239;&minus;&#8239;_b_,
with 
b&#8239;=&#8239;2<sup>_E_&minus;1</sup>&#8239;&minus;&#8239;1,
i.e. a leading 0-bit followed by _E_&minus;1 1-bits.

To maximize the precision of the _coefficient_,
the most significant bit of _c_ (which is always 1) is not represented,
only the bits that form the binary fraction are encoded in _f_.
The integer value _f_ has therefore an implied factor of 2<sup>&minus;_F_</sup>.
This means that _c_&#8239;=&#8239;1&#8239;&plus;&#8239;_f_&#8239;&times;&#8239;2<sup>&minus;_F_</sup>.

The smallest representable _q_ value is _q_<sub>min</sub>&#8239;=&#8239;1&#8239;&minus;&#8239;_b_.
Numbers _v_ with an absolute value less than 2<sup>1&#8239;&minus;&#8239;_b_</sup>
cannot be represented in the way described above.
Instead, such subnormal numbers are represented
with _e_&#8239;=&#8239;0, and their value is 
_v_&#8239;=&#8239;(-1)<sup>_s_</sup>&#8239;&times;&#8239;_f_&#8239;&times;2<sup>1&minus;_b_&minus;_F_</sup>.
The absolute minimal value greater than 0 that can be represented in this way is
_v_<sub>min</sub>&#8239;=&#8239;2<sup>1&minus;_b_&minus;_F_</sup>.
Any value less than _v_<sub>min</sub> is represented with _e_ and _f_ equal to 0,
which is equivalent to &plusmn;0.0,
depending on the value of the _signbit_.

Similarly, the largest representable value _v_<sub>max</sub> has
_e_&#8239;=&#8239;2<sup>_E_</sup>&minus;2 and _f_&#8239;=&#8239;2<sup>_F_</sup>&minus;1,
corresponding with
_v_<sub>max</sub>&#8239;=&#8239;(2&minus;2<sup>&minus;_F_</sup>)&#8239;&times;&#8239;2<sup>_b_</sup>.
Numbers with an absolute value
&vert;&#8239;_v_&#8239;&vert;&#8239;&gt;&#8239;_v_<sub>max</sub>
cannot be represented as normal numbers.
Such values are equivalent to &plusmn;infinity, and are represented with
_e_&#8239;=&#8239;2<sup>_E_</sup>&#8239;&minus;&#8239;1
and _f_&#8239;=&#8239;0.

Finally, each format has representations for Not-a-Number (NaN) values.
Such representations have _e_&#8239;=&#8239;2<sup>_E_</sup>&#8239;&minus;&#8239;1,
and _f_&#8239;&ne;&#8239;0.
Signaling NaNs have 0&#8239;&lt;&#8239;_f_&#8239;&lt;&#8239;2<sup>_F_&minus;1</sup>,
meaning that they have a leading 0-bit in _f_.
Quiet NaNs have 2<sup>_F_&minus;1</sup>&#8239;&le;&#8239;_f_&#8239;&lt;&#8239;2<sup>_F_</sup>,
meaning that they have a leading 1-bit in _f_.
The other bits in _f_ act as an opaque payload
and have no significance for the floating point format.

# Constructing a value from a string

A string representation of a positive value takes the form
`<int_str>.<dec_str>E<exp_str>`,
where _int_str_ represents the integer part,
_dec_str_ the decimal part,
and _exp_str_ the power-of-10 with which
`<int_str>.<dec_str>`
must be multiplied.

The only power-of-10 that equals a power-of-two is for the exponent&nbsp;0:
both 10<sup>0</sup> and 2<sup>0</sup> are equal to&nbsp;1.
The first step is therefore to re-write the string so that the power-of-10 is gone.
This can easily be done by shifting the decimal point,
and adding '0' characters as necessary.
The result is another string representation of the same number,
but now without a power-of-10:
`<norm_int_str>.<norm_dec_str>`.

The two strings _norm_int_str_ and _norm_dec_str_
can be converted into integers:

    c = int(norm_int_str)
    d = int(norm_dec_str)

At this point it is important to realize that the integer _d_
represents the numerator of a fraction.
The denominator of that fraction is 10<sup>_D_</sup>,
where _D_ the length of _norm_dec_str_.
The value that is represented by this string is therefore
_c_&#8239;&plus;&#8239;_d_&#8239;&times;&#8239;10<sup>&minus;_D_</sup>.

The challenge is to convert this into a float representation.
In other words, we must find integers _f_ and _q_
such that (1&#8239;&plus;_f_&#8239;&times;&#8239;2<sup>&minus;_F_</sup>)&#8239;&times;&#8239;2<sup>_q_</sup>
represents the same value, within the precision allowed by
the number of bits _F_.
This must be done without using floating-point operations,
otherwise the result will be inexact, especially for
quadruple-precision numbers.

There are several cases to consider:

## _c_ = 0

When _c_ is 0, only _d_ and _D_ are relevant for the transformation
(and of course the number of bits _F_ available for the binary representation of _f_).
The number that is represented by _d_ is _d_&#8239;&times;&#8239;10<sup>&minus;_D_</sup>.
By definition, this number is less than 1.
To get _f_ and _q_, we apply the following procedure:
we multiply _d_ by 2 until it becomes greater than the denominator
(in other words, the quotient becomes greater than 1).
The binary exponent _q_ is equal to minus the number of times _d_ has been
multiplied by 2,
and the binary fraction _f_ is equal to the integer value represented
by the bits of _d_ that follow the left-most 1-bit.

    q = 0
    denominator = 10 ** D
    while d < denominator:
        d << 1
        q -= 1
    f_bits = d.bit_length() - 1
    f = d & ((1 << f_bits) - 1)

The number of bits represented by _f_ is _f_bits_.
This may be more or less than the field size _F_.
If so, we must adjust _f_ to fit the field size _F_,
taking care of correct rounding-to-even if _f_bits_
is greater than _F_:

    if f_bits <= F:
        f <<= (F - f_bits)
    else:
        discard_bits = f_bits - F
        discard_mask = (1 << discard_bits) - 1
        rounding_threshold = 1 << (discard_bits - 1)
        discarded_part = f & discard_mask
        f >>= discard_bits
        if discarded_part > rounding_threshold:
            f += 1
        elif discarded_part == rounding_threshold:
            f += f % 2

Because of the rounding it can happen that _f_ becomes too large again.
If that is the case, we must divide _f_ by two, and increment the exponent.

        if f >= 1 << F:
            f >>= 1
            q += 1

# _d_ == 0

To support most conceivable use cases,
the XDR floating point classes support methods such as `hex()`
(to get a hexadecimal string representation of the floating point number),
as_tuple (to get the integer values for the number's signbit _s_, exponent _e_, and coeeficient _c_
such that the value of the number is (&minus;1)<sup>_s_</sup>&times;_c_&times;2<sup>_e_</sup>),
all comparison operations, float conversion, and various query functions.

That is not necessarily a problem: XDR quadruple-precision floating point representations
can be treated as opaque byte strings and copied at will from one XDR construct to another.
There is a potential problem though if the actual value of the quadruple-precision floating point
number is needed.
Converting the quadruple-precision number into a Python double will in practically all cases
lead to loss of precisions.
Even that does not have to be a problem as long as the value is not modified;
because the actual byte string of the representation is still available.
But as soon as the value is modified, or a new quadruple-precision value must
be written, there is a problem.

Another problem arises when e.g. a `decimal.Decimal` NaN value must be represented
as an XDR float.
The `struct` module can be used to pack `decimal.Decimal` values,
but the payload of the NaN value is lost with this operation.

And there are other, third-party libraries, that can be used to work with floating point
numbers.
The `xdrlib2` library should therefore not make any assumptions about how
the library's users will use XDR floating point values.

For that reason, the floating point types in the `xdrlib2` library
perform the packing and unpacking operations in an explict way,
with pluggable hooks to allow the use of third-party floating point libraries.


# Packing
To build a representation of an arbitray floating point number _v_,
we must determine the _signbit_, _exponent_ and the _fraction_ that together represent _v_.

## _signbit_
The _signbit_ is easy, but not trivial.
The complicating factor is that floating point representations have two ways to represent the value 0:
&minus;0.0 and 0.0.
Their internal representation is different,
but for normal comparisons, their value is identical.

Therefore we cannot determine the signbit by comparing _v_ with 0.0:
`v < 0.0` gives `False` if _v_ equals &minus;0.0.
To determine the _signbit_ for all situations, I use the function `math.copysign(a, b)`.
This returns the value of `a` with the sign of `b`:
`math.copysign(1, v)` gives &minus;1.0 when _v_ equals &minus;0.0 and 1.0 when _v_ equals 0.0.
This also gives the correct result when _v_ is a special floating point value, such as `nan` or `inf`.
And it works also when _v_ is of another numberical value type, such as `decimal.Decimal`.

## _fraction_ and _exponent_
Ignoring the _signbit_ and zero values from now on, so assuming that _v_&#8239;&gt;&#8239;0,
we now determine the values for _exponent_ and _fraction_.
To this end we write the value _v_ as
_v_&#8239;=&#8239;_c_&#8239;&times;&#8239;2<sup>_q_</sup>,
with _c_&#8239;=&#8239;_v_&times;2<sup>&minus;_q_</sup>.
The value _q_ must be chosen such that
1&#8239;&le;&#8239;_c_&#8239;&lt;2.
Multiplying this inequality by 2<sup>_q_</sup>, and taking the log<sub>2</sub>, we get
_q_&#8239;&le;&#8239;log<sub>2</sub>&#8239;_v_&#8239;&lt;_q_&plus;1.
Therefore _q_ is equal to the integer part of the base-2 logarithm of _v_:
_q_&#8239;=&#8239;&lfloor;_r_&rfloor;
with _r_&#8239;=&#8239;log<sub>2</sub>&#8239;_v_.
For value types that don't support the log<sub>2</sub> directly
(such as `decimal.Decimal`)
we can write this as
_r_&#8239;=&#8239;(log<sub>10</sub>&#8239;_v_)/(log<sub>10</sub>&#8239;2).

With this value of _q_, we can determine _e_ and _f_.

* If 1&minus;_b_&#8239;&le;_q_&#8239;&le;_b_ then we have a number
  that can be represented in the full precision that the format allows.
  In that case _e_&#8239;=&#8239;_q_&plus;_b_ and
  _f_&#8239;=&#8239;round(&#8239;(_c_&minus;1)&#8239;&times;&#8239;2<sup>_F_</sup>&#8239;).

* If _q_&#8239;&lt;&#8239;1&minus;_b_ then we have a subnominal number.
  In that case we have _e_&#8239;=&#8239;0 and
  _f_&#8239;=&#8239;round(&#8239;_c_&#8239;&times;&#8239;2<sup>_F_</sup>&#8239;).

* If _q_&#8239;&gt;&#8239;_b_ then we have a number that is too large to represent in this format.
  In that case we have _e_&#8239;=&#8239;2<sup>_E_</sup>&minus;1 and _f_&#8239;=&#8239;0.

If the original value _v_ is actually 0.0, then we do not need to calculate _q_.
Instead the values for _e_ and _f_ are set to 0 directly.
Similarly for the situation where _v_ is plus or minus infinity.
In those cases we get _e_&#8239;=&#8239;2<sup>_E_</sup>&minus;1 and _f_&#8239;=&#8239;0.

The situation where _v_ contains a NaN value is more difficult.
The standard Python libraries do not obtain a method to directly obtain the payload
in a NaN value.
For regular Python `float` NaN values, using `struct.pack` will deliver a byte string
containing the correct _signbit_ and the NaN payload bits in the _fraction_.
But for a `decimal.Decimal` NaN value, the only way to retrieve the payload for a NaN value
seems to be via the `.as_tuple()` method, which gives the payload in the `digits` tuple.

In code this looks like, with `get_payload_from_nan` and `get_truncated_log2`
functions that act upon the actual type of `v`:

    bias = (1 << (exponent_size - 1)) - 1
    emax = (1 << exponent_size) - 1
    signbit = 1 if math.copysign(1.0, v) < 0 else 0
    v = abs(v)
    if math.isinf(v):
        exponent = emax
        fraction = 0
    elif math.isnan(v):
        exponent = emax
        fraction = get_payload_from_nan(v)
    elif v == 0:
        exponent = 0
        fraction = 0
    else:
        q = get_truncated_log2(v)
        if q > bias:
            exponent = emax
            fraction = 0
        elif q < 1-bias:
            exponent = 0
            fraction = round(v * (1 << fraction_size))
        else:
            exponent = q + bias
            fraction = round((v - 1) * (1 << fraction_size))
    packed_number = (signbit << (exponent_size + fraction_size)) |\
                    (exponent << fraction_size) | fraction
    packed_bytes = packed_number.to_bytes(1 + exponent_size + fraction_size, 'big')
    

# Unpacking
To create a floating point number from a packed bytestring,
the individual components _signbit_, _exponent_, and _fraction_
must first be extracted from the bytestring.
In Python, the easiest way to do this is to create an integer
from the bytestring, and then extract the _signbit_, _exponent_, and _fraction_
using shift and mask operations.

    packed_number = int.from_bytes(1 + exponent_size + fraction_size, 'big')
    fraction = packed_number & ((1 << fraction_size) - 1)
    packed_number >>= fraction_size
    exponent = packed_number & ((1 << exponent_size) - 1)
    packed_number >>= exponent_size
    signbit = packed_number & 1

The (mathematical) value corresponding with these numbers are as follows, using again _s_, _e_, and _f_
for _signbit_, _exponent_, and _fraction_, and _b_&#8239;=&#8239;2<sup>_E_&minus;1</sup>&minus;1:
* If _e_&#8239;=&#8239;2<sup>_E_</sup>&minus;1 and _f_&#8239;=&#8239;0,
  then the value is &minus;infinity if _s_&#8239;=&#8239;1, and &plus;infinity otherwise.
* If _e_&#8239;=&#8239;2<sup>_E_</sup>&minus;1 and _f_&#8239;&ne;&#8239;0,
  then the value is a NaN-value with payload _fraction_ and signbit equal to _signbit_.
* If both _e_ and _f_ are 0, the value is &minus;0.0
  if _s_&#8239;=&#8239;1, and &plus;0.0 otherwise.
* If _e_&#8239;=&#8239;0 and _f_&#8239;&ne;&#8239;0,
  then the value is (-1)<sup>_s_</sup>&#8239;&times;&#8239;_f_&#8239;&times;&#8239;2<sup>1&minus;_b_&minus;_F_</sup>
* If 0&#8239;&lt;&#8239;_e_&#8239;&lt;2<sup>_E_</sup>&minus;1,
  then the value is (-1)<sup>_s_</sup>&#8239;&times;&#8239;(1&plus;_f_&times;2<sup>&minus;_F_</sup>)&times;2<sup>_e_&minus;_b_</sup>

Note that these are the mathematical values.
The actual value will depend on the Python type that is used to represent these values.

