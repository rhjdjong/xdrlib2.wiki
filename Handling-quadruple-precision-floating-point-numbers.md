Most PCs do not support quadruple-precisison floating points.
And the Python struct library does not have the capability to pack or unpack quadruple-precision floats.
Therefore the packing and unpacking of these types has to be done manually.

First some basics.
Floating points are represented as a packet triplet of integers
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
the same number of negative and positive exponents:
_q_&#8239;=&#8239;_e_&#8239;&minus;&#8239;_b_
with _b_&#8239;=&#8239;2<sup>_E_&#8239;&minus;1</sup>&#8239;&minus;&#8239;1.

To build a representation of an arbitray floating point number _x_,
we must determine the _signbit_, _exponent_ and the _fraction_ that together represent _x_.

The _signbit_ is easy, but not trivial.
The complicating factor is that floating point representations have two ways to represent the value 0:
&minus;0.0 and 0.0.
For normal comparisons, their value is identical.
But their internal representation is different.
Therefore we cannot determine the signbit by comparing with 0.0:
`x < 0.0` gives `False` if _x_ equals &minus;0.0.
To determine the _signbit_ for all situations, I use the function `math.copysign(a, b)`.
This returns the value of `a` with the sign of `b`:
`math.copysign(1, x)` gives &minus;1.0 when _x_ equals &minus;0.0 and 1.0 when _x_ equals 0.0.
This also gives the correct result when _x_ is a special floating point value, such as `nan` or `inf`.

To determine the _fraction_ and _exponent_,
we must find the factor that will bring _x_ in the range between 1 and 2.
The `math` library has a function that almost does this.
`math.frexp(x)` returns a tuple (_m_,&#8239;_p_) such that
_x_&#8239;=&#8239;_m_&#8239;&times;&#8239;2<sup>_p_</sup>,
and 0.5&#8239;&le;&#8239;|&#8239;_m_&#8239;|&#8239;&lt;&#8239;1 (for non-zero numbers).
When we move one factor 2 from the righthand side of the multiplication to the lefthand side,
we get the desired result:
_x_&#8239;=&#8239;(_m_&#8239;&times;&#8239;2)&#8239;&times;&#8239;2<sup>_p_&#8239;&minus;&#8239;1</sup>.
This can be written as: _x_&#8239;=&#8239;_c_&#8239;&times;&#8239;2<sup>_q_</sup> where
_c_&#8239;=2&#8239;&times;&#8239;_m_,
1&#8239;&le;&#8239;|&#8239;_c_&#8239;|&#8239;&lt;&#8239;2,
and _q_&#8239;=&#8239;_p_&#8239;&minus;&#8239;1.
Now that _c_ and _q_ have been determined, the integer representation of the _fraction_
can be calculated as
_f_&#8239;=&#8239;(c&#8239;&minus;&#8239;1)&#8239;&times;&#8239;2<sup>_F_</sup>&#8239; or
_f_&#8239;=&#8239;(2&#8239;&times;&#8239;m&#8239;&minus;&#8239;1)&#8239;&times;&#8239;2<sup>_F_</sup>.
And the integer representation of the _exponent_ can be calculated as
_e_&#8239;=_q_&#8239;+&#8239;_b_&#8239;=&#8239;_p_&#8239;&minus;&#8239;1&#8239;&plus;&#8239;(2<sup>_E_&#8239;&minus;&#8239;1</sup>&#8239;&minus;&#8239;1)&#8239;=&#8239;_p_&#8239;&plus;&#8239;2<sup>_E_&#8239;&minus;&#8239;1</sup>&#8239;&minus;&#8239;2.

The code to achieve this looks like:

    signbit = 1 if math.copysign(1, x) < 0 else 0
    m, p = math.frexp(x)
    m = abs(m)
    fraction = int((2*m-1) * 2**fraction_size)
    exponent = 2**(exponent_size - 1) + p - 2
    number = (signbit << (fraction_size + exponent_size) |
              exponent << fraction_size |
              fraction)
    representation_size = (1 + fraction_size + exponent_size)//8
    representation = number.to_bytes(representation_size, 'big')

To verify this, let's look at an example. The number 0.375 is represented in binary as <sub>2</sub>0.011,
or <sub>2</sub>1.1&#8239;&times;&#8239;2<sup>&minus;2</sup>.
For a float (4 bytes) representation of this number, we have:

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

The quadruple floating point type can in principle contain numbers with a higher precision than standard doubles. But it is important to realize that using a quadruple floating point type on a machine that does not have that type natively does not really improve the precision. It merely takes the precision offered by a standard double, and encodes that in the interchange format that belongs to quadruple precision type. Or to put it in another way: this method uses only the standard precision (52 bits) of the double floating point types. The remaining 60 bits are zero in practically all cases.
