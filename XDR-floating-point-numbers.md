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

With the above considerations, it is not feasible to reliably represent
XDR floating point numbers as a subclass of Python's `float`.

On the other hand, the XDR protocol is intended for data transfer,
not for high-precision calculations.
It is up to the user of the XDR protocol to provide any high-precision
numerical libraries (e.g. `gmpy`) if they require to do calculations
with instances of the XDR float types (in particular the quadruple-precision type).

For that reason I have decided to make the XDR floating point number types
`float` subclasseses, with additional attributes and methods that
ensure that packing and unpacking of these values work for all precisions.
The problem of quadruple-precision values is then reduced to generating
these attributes of a quadruple-precision instanceprogrammatically,
and to reconstruct such values from their packed format.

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

It is obvious that using a Python `float` value to construct a
quadruple-precision value will only allow the creation of a very small subset
of all possible quadruple-precision values.
To allow the full range of values, a quadruple-precision value most be
constructed from a string.
Note that the `decimal.Decimal` class uses a similar approach.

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

## Formal method to create a binary representation
To create a binary representation of this number, we must convert both
_norm_int_str_ and _norm_dec_str_ into their equivalen bit-strings.

The procedure for the integer part is well known:
start with an empty string, and then
repeatedly divide the integer part by 2,
and add the remainder of that division
to the left of the string.
Repeat until the integer part equals 0.
This process continually decreases the value of the integer part,
so it is guaranteed to terminate.

The procedure for the decimal part is more or less the reverse:
again start with an empty string, and then
repeatedly multiply the decimal part by 2.
If the result is less than 1, add a 0-bit to the right of the string,
otherwise add a 1-bit and substract 1 from the decimal part.
This procedure is not guaranteed to terminate, so care
must be taken for correct rounding when the desired precision has been reached.

After having applied these procedures, we have get the following
binary notation for this number:

<table>
  <tr>
    <td>1</td>
    <td>b<sub><i>n</i>&minus;1</sub></td>
    <td>...</td>
    <td>b<sub>1</sub></td>
    <td>b<sub>0</sbu></td>
    <td>.</td>
    <td>b<sub>&minus;1</sub></td>
    <td>b<sub>&minus;2</sub></td>
    <td>...</td>
    <td>b<sub>&minus;<i>m</i></sub></td>
  </tr>
  <tr>
    <td colspan="5" align="center">Integer part</td>
    <td></td>
    <td colspan="4" align="center">Fractional part</td>
  </tr>
</table>

To transform this into the form 1._f_&#8239;&times;&#8239;2<sup>_q_</sup>,
we shift the decimal (binary?) point _n_ places to the left:

<table>
  <tr>
    <td align="center">1</td>
    <td align="center">.</td>
    <td>b<sub><i>n</i>&minus;1</sub></td>
    <td>...</td>
    <td>b<sub>1</sub></td>
    <td>b<sub>0</sbu></td>
    <td>b<sub>&minus;1</sub></td>
    <td>b<sub>&minus;2</sub></td>
    <td>...</td>
    <td>b<sub>&minus;<i>m</i></sub></td>
    <td>&times;</td>
    <td>2<sup><i>n</i></sup></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td colspan="8" align="center">Fractional part</td>
  </tr>
</table>

We can see that the _n_ most significant binary digits of the fraction
are the trailing _n_ bits of the integer part,
and the remaining digits come from the fractional part.

Of course it can also be that the integer part is zero,
and that the fractional part starts with a sequence of zero bits:

<table>
  <tr>
    <td align="center">0</td>
    <td align="center">.</td>
    <td>0</td>
    <td>0</td>
    <td>...</td>
    <td>0</td>
    <td>1</td>
    <td>b<sub>&minus;<i>k</i>&minus;1</sub></td>
    <td>b<sub>&minus;<i>k</i>&minus;2</sub></td>
    <td>...</td>
    <td>b<sub>&minus;<i>k</i>&minus;<i>m</i></sub></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td colspan="4" align="center"><i>k</i>&minus;1 leading zeroes</td>
    <td colspan="5" align="center">Significant digits</td>
  </tr>
</table>

In that case we must shift the decimal point _k_ positions to the right to again get
the 1._f_&#8239;&times;&#8239;2<sup>_q_</sup> form:

<table>
  <tr>
    <td align="center">1</td>
    <td align="center">.</td>
    <td>b<sub>&minus;<i>k</i>&minus;1</sub></td>
    <td>b<sub>&minus;<i>k</i>&minus;2</sub></td>
    <td>...</td>
    <td>b<sub>&minus;<i>k</i>&minus;<i>m</i></sub></td>
    <td>&times;</td>
    <td>2<sup>&minus;<i>k</i></sup></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td colspan="4" align="center">Fraction</td>
  </tr>
</table>

## Practical method of creating a binary representation

In practice, we don't need to shift individual bits out of the numbers to get the binary representation.
Integers are already stored as binary numbers inside the computer,
so we can manipulate these representations directly:

### Integer part
If the decimal integer part is 1, then the integer part does not contribute
to the fractional part.
If the integer part is greater than 1, we can find the leading fractional binary digits
by simply chopping of the leading 1 of the integer number.
The number of bits that remain is one less than the number of bits in the integer part.
Note though these fractional digits may start with one or more 0-bits.
In fact, the entire fractional part may consist of 0-bits.
We must therefore also determine the power-of-2 _q_ with which we
must multiply this fraction:

    c = int(norm_int_str)
    q = c.bit_length() - 1
    fraction = c & ((1 << q) - 1)

### Fractional part
Contrary to the decimal integer part,
the integer representation _d_ of the decimal fractional part cannot be
used directly to obtain the binary fractional part.
The reason for that is that the decimal integer part does not represent
an integer.
Instead it represents a fraction, with numerator equal to _d_
and denominator equal to 10<sup>_D_</sup>,
with _D_ equal to the number of digits in the decimal fraction.
To represent a binary float, we must find the power-of-two _q_ with which the
integer representation of the decimal fraction must be multiplied.

#### Non-zero integer part

We saw above that the leading
binary digits are in fact the digits following the most significant 1-bit of the integer part.
The exponent _q_ contains the number of fraction bits already having the correct value.
If the exponent _q_ is less than the number of bits available for the fraction,
we must add binary digits that come from the decimal fraction.
Rounding-to-even can cause the fraction to overflow.
In that case we must divide the fraction by 2, and add 1 to the exponent _q_.

    fraction <<= F - q
    f, rest = divmod(d * 2**(F-q), 10**D)
    if rest > 10**D / 2:
        f += 1
    if rest == 10**D / 2:
        f += f % 2
    fraction += f
    if fraction >= 2**F:
        fraction >> 1
        q += 1

If the exponent _q_ is greater than the number of bits available for the fraction,
then the fraction calculated from the integer part must be shortened:

    fraction, rest = divmod(fraction, 2**F)
    if rest > 2**F / 2:
        fraction += 1
    if rest == 2**F / 2:
        fraction += fraction % 2
    if fraction >= 2**F:
        fraction >> 1
        q += 1

### Integer part zero

When the integer part is zero, we must determine the exponent _q_ such that
1&#8239;&le;&#8239;_d_&#8239;&times;&#8239;10<sup>&minus;_D_</sup>&#8239;&times;&#8239;2<sup>_q_</sup>&#8239;&lt;&#8239;2.
Taking the log<sub>2</sub> on both sides, we get:
0&#8239;&le;&#8239;log<sub>2</sub>_d_ &#8239;&minus;&#8239;log<sub>2</sub>10<sup>_D_</sup>&#8239;&plus;&#8239;_q_&#8239;&lt;1, or
log<sub>2</sub>10<sup>_D_</sup>&#8239;&minus;&#8239;log<sub>2</sub>_d_&#8239;&le;&#8239;_q_&#8239;&lt;&#8239;log<sub>2</sub>10<sup>_D_</sup>&#8239;&minus;&#8239;log<sub>2</sub>_d_&#8239;&plus;&#8239;1.

We want to avoid using floating point operations, because these could, because of rounding errors,
give incorrect results.
Instead we notice that the base-2 logarithm can be approximated by the bit-length of a number.
In particular, using bl(_n_) to indicate the bit-length of _n_, the following inequalities hold:

> bl(10<sup>_D_</sup>)&#8239;&minus;1&#8239;&lt;&#8239;log<sub>2</sub>&#8239;10<sup>_D_</sup>&#8239;&lt;&#8239;bl(10<sup>_D_</sup>),
>
> bl(_d_)&#8239;&minus;&#8239;1&#8239;&le;&#8239;log<sub>2</sub>&#8239;_d_&#8239;&lt;&#8239;bl(_d_),

Using these, and taking into account that _q_ and the bit-lengths are integers,
we can see that
bl(10<sup>_D_</sup>)&#8239;&minus;&#8239;bl(_d_)&#8239;&le;_q_&#8239;&lt;&#8239;bl(10<sup>_D_</sup>)&#8239;&minus;&#8239;bl(_d_)&#8239;&plus;2.

So, to determine the value of _q_, we start by setting _q_ to the value bl(10<sup>_D_</sup>)&#8239;&minus;&#8239;bl(_d_).
Then we check if _d_&#8239;&times;&#8239;2<sup>_q_</sup> >= 10<sup>_D_</sup>.
If not we add 1 to _q_ and check again.
As we can see above, we need to do this at most one time.

    q = d.bit_length() - (10**D).bit_length()
    d <<= -q
    while d < 10**D:
        q -= 1
        d <<= 1
    d -= 10**D

We now have essentially the same situation as for an integer value of 1.
Only now we have a negative exponent &minus;_q_ instead of 0.
The fraction is calculated similarly.

    fraction <<= F
    fraction, rest = divmod(fraction, 2**F)
    if rest > 2**F / 2:
        fraction += 1
    elif rest == 2**F / 2:
        fraction += fraction % 2
    if fraction >= 2**F:
        fraction >>= 1
        q += 1
