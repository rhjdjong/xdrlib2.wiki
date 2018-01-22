# Introduction
Most PCs do not support quadruple-precisison floating points.
And the Python struct library does not have the capability to pack or unpack quadruple-precision floats.
Therefore the packing and unpacking of these types has to be done manually.

First some basics.
Floating points are represented as a packed triplet of integers
(_signbit_,&#8239;_exponent_,&#8239;_fraction_),
or (_s_,&nbsp;_e_,&nbsp;_f_) for short.
The _signbit_ is 0 (positive) or 1 (negative), so always one bit.
The size in bits of _exponent_ and _fraction_ are indicated with _E_ and _F_ respectively.
These sizes vary between different kinds of floating point types:

* floats: _E_&#8239;=&#8239;8 bits, _F_&#8239;=&#8239;23 bits
* doubles: _E_&#8239;=&#8239;11 bits, _F_&#8239;=&#8239;52 bits
* quadruples: _E_&#8239;=&#8239;15 bits, _F_&#8239;=&#8239;112 bits

However, the value of a floating point representation of a regular number is always
(&minus;1)<sup>_s_</sup>&#8239;&times;&#8239;_c_&#8239;&times;&#8239;2<sup>_q_</sup>,
with 1&#8239;&le;&#8239;_c_&#8239;&lt;&#8239;2.
Because _c_ is always between 1 and 2,
the leading 1&#8209;bit is not stored in the representation,
only the fraction is stored.
Therefore _c_&#8239;=&#8239;1&#8239;&plus;&#8239;_f_&#8239;&times;&#8239;2<sup>&#8209;_F_</sup>.
And to allow both negative and positive exponents (small and large numbers),
the _exponent_ is biased by a number _b_ such that it can represent (almost)
the same range of negative and positive exponents:
_q_&#8239;=&#8239;_e_&#8239;&minus;&#8239;_b_
with _b_&#8239;=&#8239;2<sup>_E_&#8239;&minus;1</sup>&#8239;&minus;&#8239;1.
The value of the number that is represented by (_s_,&#8239;_e_,&#8239;_f_) is therefore

> (&minus;1)<sup>_s_</sup>&#8239;&times;&#8239;(1&#8239;&plus;&#8239;_f_&#8239;&times;&#8239;2<sup>&minus;_F_</sup>)&#8239;&times;2<sup>_e_&#8239;&minus;&#8239;_b_</sup>

Special _exponent_ values of all zero and all ones (2<sup>_E_</sup>&#8239;&minus;&#8239;1) are
used to indicate various special values.

Normal numbers have a representation with 1&#8239;&le;&#8239;_e_&#8239;&lt;&#8239;2<sup>_E_</sup>&#8239;&minus;&#8239;1.
That means that the largest absolute value that can be represented has
_e_&#8239;=&#8239;2<sup>_E_</sup>&#8239;&minus;&#8239;2&#8239;=&#8239;2&#8239;&times;&#8239;_b_ and
_f_&#8239;=&#8239;2<sup>_F_</sup>&#8239;&minus;&#8239;1.
The corresponding value is
(&minus;1)<sup>_s_</sup>&#8239;&times;&#8239;(2&#8239;&minus;&#8239;2<sup>&minus;_F_</sup>)&#8239;&times;2<sup>_b_</sup>.
Larger values cannot be represented.
In Python the result is either _inf_ (if the value results from a calculation),
or an `OverflowError` (if the value results from a `float` conversion).

Similarly, the smallest absolute value that can be represented with full precision has
_e_&#8239;=&#8239;1 and
_f_&#8239;=&#8239;0.
The corresponding value is
(&minus;1)<sup>_s_</sup>&#8239;&times;&#8239;2<sup>1&#8239;&minus;&#8239;_b_</sup>.
Smaller values can still be represented though, only not with the full precision.
The representation of these _subnormal_ numbers has
_e_&#8239;=&#8239;0 and _f_&#8239;&ne;&#8239;0,
and the corresponding value is
(&minus;1)<sup>_s_</sup>&#8239;&times;&#8239;_f_&#8239;&times;&#8239;2<sup>1&#8239;&minus;&#8239;_b_&#8239;&minus;&#8239;_F_</sup>.
The absolute minimal absulute value larger than 0 is represented with _f_&#8239;=&#8239;1, and has the value
(&minus;1)<sup>_s_</sup>&#8239;&times;&#8239;2<sup>1&#8239;&minus;&#8239;_b_&#8239;&minus;&#8239;_F_</sup>.

# Packing
To build a representation of an arbitray floating point number _x_,
we must determine the _signbit_, _exponent_ and the _fraction_ that together represent _x_.

## Regular numbers
### _signbit_
The _signbit_ is easy, but not trivial.
The complicating factor is that floating point representations have two ways to represent the value 0:
&minus;0.0 and 0.0.
Their internal representation is different,
but for normal comparisons, their value is identical.

Therefore we cannot determine the signbit by comparing with 0.0:
`x < 0.0` gives `False` if _x_ equals &minus;0.0.
To determine the _signbit_ for all situations, I use the function `math.copysign(a, b)`.
This returns the value of `a` with the sign of `b`:
`math.copysign(1, x)` gives &minus;1.0 when _x_ equals &minus;0.0 and 1.0 when _x_ equals 0.0.
This also gives the correct result when _x_ is a special floating point value, such as `nan` or `inf`.

### _fraction_ and _exponent_
The numbers 0.0 and -0.0 are trivial to encode: the representation of _exponent_ and _fraction_ are all 0 bits.
For a non-zero number _x_, the following method is used to determine the value of _exponent_ and _fraction_.

First we must find the factor that will bring _x_ in the range between 1 and 2.
The `math` library has a function that almost does this:
`math.frexp(abs(x))` returns a tuple (_m_,&#8239;_p_) such that
_x_&#8239;=&#8239;_m_&#8239;&times;&#8239;2<sup>_p_</sup>,
and 0.5&#8239;&le;&#8239;_m_&#8239;&lt;&#8239;1.
When we move one factor 2 from the righthand side of the multiplication to the lefthand side,
we get the desired result:
_x_&#8239;=&#8239;(_m_&#8239;&times;&#8239;2)&#8239;&times;&#8239;2<sup>_p_&#8239;&minus;&#8239;1</sup>.
This can be written as: _x_&#8239;=&#8239;_c_&#8239;&times;&#8239;2<sup>_q_</sup> where
_c_&#8239;=2&#8239;&times;&#8239;_m_,
1&#8239;&le;&#8239;_c_&#8239;&lt;&#8239;2,
and _q_&#8239;=&#8239;_p_&#8239;&minus;&#8239;1.
Now that _c_ and _q_ have been determined, the integer representation of the _fraction_
and _exponent_ can be calculated.

For regular numbers, i.e. those with 1&#8239;&minus;&#8239;_b_&#8239;&le;&#8239;_q_&#8239;&le;&#8239;_b_,
this leads to the following expression for the _fraction_:
_f_&#8239;=&#8239;(_c_&#8239;&minus;&#8239;1)&#8239;&times;&#8239;2<sup>_F_</sup>&#8239; or
_f_&#8239;=&#8239;(2&#8239;&times;&#8239;_m_&#8239;&minus;&#8239;1)&#8239;&times;&#8239;2<sup>_F_</sup>.
And the integer representation of the _exponent_ can be calculated as
_e_&#8239;=_q_&#8239;+&#8239;_b_&#8239;=&#8239;_p_&#8239;&minus;&#8239;1&#8239;&plus;&#8239;(2<sup>_E_&#8239;&minus;&#8239;1</sup>&#8239;&minus;&#8239;1)&#8239;=&#8239;2<sup>_E_&#8239;&minus;&#8239;1</sup>&#8239;&plus;&#8239;_p_&#8239;&minus;&#8239;2.

For subnormal numbers, i.e. those with _q_&#8239;&lt;&#8239;1&#8239;&minus;&#8239;_b_,
the integer representation of the _exponent_ is 0 and
the integer representation of the _fraction_ is
_f_&#8239;=&#8239;_c_&#8239;&times;&#8239;2<sup>_q_&#8239;&minus;&#8239;_b_&#8239;&plus;&#8239;_F_</sup>.

And for overlarge numbers, i.e. those with _q_&#8239;&gt;&#8239;_b_,
the only sensible representation is an infinite number, i.e.
_e_&#8239;=&#8239;2<sup>_E_</sup>&#8239;&minus;&#8239;1 and
_f_&#8239;=&#8239;0.

### The code
The code to achieve this looks like:

    bias = 2**(exponent_size - 1) - 1
    signbit = 1 if math.copysign(1, x) < 0 else 0

    if math.isinf(x):
        exponent = 2**exponent_size - 1
        fraction = 0
    elif math.isnan(x):
        # handle NaN value
    elif x == 0.0:
        fraction, exponent = 0, 0
    else:
        m, p = math.frexp(abs(x))
        m *= 2
        p -= 1
        if p > bias:
            exponent = 2**exponent_size - 1
            fraction = 0
        elif p < 1 - bias:
            exponent = 0
            fraction = int(m * 2**(1 + p + fraction_size - bias))
        else:
            fraction = int((m-1) * 2**fraction_size)
            exponent = p + bias

    packed_number = (signbit << (fraction_size + exponent_size) |
                     exponent << fraction_size |
                     fraction)
    representation_size = (1 + fraction_size + exponent_size)//8
    representation = packed_number.to_bytes(representation_size, 'big')

To verify this, let's look at an example. The number 0.375 is represented in binary as <sub>2</sub>0.011,
or <sub>2</sub>1.1&#8239;&times;&#8239;2<sup>&minus;2</sup>.
For a float (4 bytes) representation of this number, we have:

* _E_&#8239;=&#8239;8, _F_&#8239;=&#8239;23, _b_&#8239;=&#8239;127, 
* _signbit_ for this number is 0,
* _exponent_ is &minus;2&#8239;&plus;127&#8239;=&#8239;125 or <sub>2</sub>0111&#8239;1101,
* _fraction_ is <sub>2</sub>10000000000000000000000.

The floating point representation for 0.375 is therefore <sub>2</sub>00111110&#8239;11000000&#8239;00000000&#8239;00000000
or <sub>16</sub>3e c0 00 00. This matches with the result of `struct.pack(">f", 0.375)`:

    >>> struct.pack('>f', 0.375).hex()
    '3ec00000'

And the code listed above gives the same result:

    >>> signbit = 1 if math.copysign(1, 0.375) < 0 else 0
    >>> m, p = math.frexp(0.375)
    >>> m = abs(m)
    >>> signbit, m, p
    (0, 0.75, -1)
    >>> fraction = int((2*m-1) * 2**23)
    >>> exponent = 2**7 + p - 2
    >>> fraction, exponent
    (4194304, 125)
    >>> number = (signbit << (23+8) | exponent << 23 | fraction)
    >>> number
    1052770304
    >>> number.to_bytes(4, 'big').hex()
    '3ec00000'

The code presented above can be used for all variants of the floating point type.
Of course, for _float_ and _double_ types the result is identical to what the built-in `struct` module gives.
But for _quadruple_ precision floats, this is the method I use to generate a representation.

### NaN values
NaN values are encoded with the maximum value for _exponent_,
and with a non-zero _fraction_.
The `math.copysign()` function works to extract the NaN's _signbit_,
but there appears to be no python function that reveals
internal bit values for the _fraction_ of a NaN value.
The only feasible approach seems to be to pack the NaN value
with the `struct` module, and parse the resulting `bytes` value
to get the _fraction_.
However, the `struct` module does not know how to pack quadruple
precision floats.
The approach taken for this situation is to encode the NaN value
as a double precision number, take the fraction from the resulting byte string,
and extend that with 60 zero bits to get the
correct _fraction_ length for a quadruple precision value.

    if math.isnan(x):
        packed_double = struct.pack('>d', x)
        fraction = packed_double & ((1<<52)-1)
        packed_quadruple = (signbit << 127 | 32767 << 112 | fraction << 112)

## Combining it all
With all the above, the complete code for packing a Python floating point value
into a quadruple precision representation looks as follows.

    signbit = 1 if math.copysign(1, x) < 0 else 0
    bias = 16383
    if math.isinf(x):
        exponent = 32767                        # 2**15 - 1
        fraction = 0
    elif math.isnan(x):
        exponent = 32767                        # 2**15 -1
        packed_double = struct.pack('>d', x)
        fraction = packed_double & ((1<<52)-1)  # last 52 bits
        fraction <<= 60
    elif x == 0.0:
        fraction, exponent = 0, 0
    else:
        m, p = math.frexp(abs(x))
        m *= 2
        p -= 1
        fraction = int((m-1) * 2**112
        exponent = p + bias

    packed_number = (signbit << 127 | exponent << 112 | fraction)
    packed_value_quadruple = packed_number.to_bytes(16, 'big')

Note that we don't need to take overlarge or subnormal numbers into account
when we encode a Python float value into a quadruple precision representation,
because it is simple not possible to have float values that correspond to
overlarge or subnormal quadruple precision values .

# Unpacking
Unpacking a quadruple precision floating point value is in principle the reverse operation of packing.
Since Python does not have native quadruple precision values,
the best we can do is to create the closest approximation with
a standard Python float.

## Normal numbers
When we have a quadruple precision packed value _qp_,
the values of _signbit_ (_s_), _exponent_ (_e_), and _fraction_ (_f_) can be
retrieved as follows:

    number = int.from_bytes(qp, 'big')
    fraction = number & ((1<<112) - 1)
    number >>= 112
    exponent = number & ((1<<15) - 1)
    number >>= 15
    signbit = number & 1

If _exponent_ and _fraction_ are both zero, the number is &plus;0.0 or &minus;0.0,
depending on the _signbit_.
Otherwise, _s_, _e_, and _f_ represent the value _x_ such that
_x_&#8239;=&#8239;(&minus;1)<sup>_s_</sup>&#8239;&times;&#8239;_c_&#8239;&times;&#8239;2<sup>_q_</sup>,
where _c_&#8239;=&#8239;1&#8239;&plus;_f_&#8239;&times;&#8239;2<sup>&minus;_F_</sup> and
_q_&#8239;=&#8239;_e_&#8239;&minus;&#8239;(2<sup>_E_&#8239;&minus;&#8239;1</sup>&#8239;&minus;&#8239;1).

Filling in the values for the number of bits in the
_exponent_ (_E_&#8239;=&#8239;15) and _fraction_ (_F_&#8239;=&#8239;112),
we get:

> _x_&#8239;=&#8239;(&minus;1)<sup>_s_</sup>&#8239;&times;&#8239;(1&#8239;&plus;&#8239;_f_&#8239;&times;&#8239;2<sup>&minus;112</sup>)&#8239;&times;&#8239;2<sup>_e_&#8239;&minus;&#8239;16383</sup>

### Overflow
The largest values that can be represented by Python floats have an _exponent_
equal to 2046, which corresponds to _q_ with a value of 2046&#8239;&minus;&#8239;1023&#8239;=&#8239;1023.
The corresponding _exponent_ value for a quadruple precision value is
1023&#8239;&plus;&#8239;16383&#8239;=&#8239;17406.
A quadruple precision value with a higher _exponent_ value
cannot be represented by a Python float.
For these cases the unpacked number becomes &plus;_inf_ or &minus;_inf_,
depending on the _signbit_.

### Subnormal numbers
The lowest absolute value for regular (full precision) Python floats
have an _exponent_ value equal to 1,
which corresponds to _q_ with a value of -1022.
Smaller values can still be represented, but only as sub-normal numbers.
These have less precision than the regular numbers.
The _exponent_ for subnormal numbers is 0,
and there is no implied 1 before the _fraction_.
The value of a subnormal number is given by
_x_&#8239;=&#8239;(&minus;1)<sup>_s_</sup>&#8239;&times;&#8239;_f_&#8239;&times;2<sup>&minus;52&#8239;&minus;&#8239;1022</sup>

A _q_ value of &minus;1022 corresponds to a quadruple precision _exponent_ value of 15361.
Quadruple precision numbers with a lower _exponent_ value will therefore
be represented as subnormal Python floats.

The absolute non-zero minumum that can be represented by a Python float
is 2<sup>&minus;52&#8239;&minus;&#8239;1022</sup>&#8239;=&#8239;2<sup>&minus;1074</sup>.
Due to rounding, 2<sup>&minus;1075</sup> results in the same value as 2<sup>&minus;1074</sup>.
Any lower values are converted to 0.0.

    if exponent > 17406:
        value = float('inf') if signbit == 0 else float('-inf')
    elif exponent < 15361:
        value = (1 - 2*signbit) * fraction * 2**(-1022-112)
    else:
        value = (1 - 2*signbit) * (1 + fraction * 2**-112) * 2**(exponent-16383)

## Infinity
Quadruple precision infinity values are simply converted into their Python float counterpars.

    if exponent == 32765 and fraction == 0:
        value = float('inf') if signbit == 0 else float('-inf')

## NaN values
Quadruple precision NaN values are converted into a Python float NaN value
by right-shifting the _fraction_ so that only the leftmost 52 bits remain.
This works, except if the quadruple precision NaN value only has a
non-zero bit in the trailing 60 bits of its _fraction_.
Since it is unlikely that this situation will happen in real life,
I choose a pragmatic solution here:
if this situation arises, the trailing bit of the standard Python float's NaN _fraction_ is set to 1.

    if exponent == 32765 and fraction != 0:
        float_exponent = 2047
        float_fraction = fraction >> 60
        if float_fraction == 0:
            float_fraction |= 1
        float_number = (signbit << 63) | (float_exponent << 52) | float_fraction
        packed_float = float_number.to_bytes(8, 'big')
        value = struct.unpack('>d', packed_float)[0]


# Final consideration
The quadruple floating point type can in principle contain numbers with a higher precision than standard doubles. But it is important to realize that using a quadruple floating point type on a machine that does not have that type natively does not really improve the precision. It merely takes the precision offered by a standard double, and encodes that in the interchange format that belongs to quadruple precision type. Or to put it in another way: this method uses only the standard precision (52 bits) of the double floating point types. The remaining 60 bits are zero in practically all cases.
