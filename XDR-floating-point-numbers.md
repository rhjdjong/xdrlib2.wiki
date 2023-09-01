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

With the above considerations, it is not feasible to simply treat
XDR floating point numbers as a if they were Python's `float`s.

On the other hand, the XDR protocol is intended for data transfer,
not for high-precision calculations.
That means that, as far as the `xdrllib2` library is concerned,
only the creation, encoding, and decoding operations need to support
the precision required by XDR floating point types.
It is up to the user of the XDR protocol to provide any high-precision
numerical libraries (e.g. `gmpy`) if they require to do calculations
with instances of the XDR float types (in particular the quadruple-precision type).

Most use cases that involve XDR data involve generating data, transferring received data,
and interpreting received data.
Typical scenarios for interpreting received floating point data are: determining the sign,
comparing to a pre-defined threshold, comparing with an earlier received data value, and so on.

For the above reasons I have decided to make the XDR floating point number types
`float` subclasseses, with additional attributes and methods that
ensure that creating, comparing, encoding, and decoding these values works for all precisions.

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
Each interchange format uses a packed sequence of three positive integers
_signbit_, _exponent_, and _fraction_ (_s_,&nbsp;_e_,&nbsp;_f_)
to represent numbers.
A interchange format has a fixed number of bits,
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

In the interchange representations,
the minimum and maximum possible values of _e_ (0 and 2<sup>_E_</sup>&minus;1)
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
the most significant bit of _c_ (which is always 1) is not represented in the interchange format,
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

# Constructing an XDR floating point value

In the `xdrlib2` module, XDR floating points are a subclass of Python floats.
All Python float instantiation methods must therefore also apply to XDR floating point types.
That means they can be instantiated with either a number (integer or float) or a unicode or byte string
as argument.
The challenge is then to calculate the values of _s_, _e_, and _f_ without using floating point
calculations, because that would almost inevitably lead to rounding errors.

The key insight here is that the argument used to instantiate an XDR float type can always
be represented as the ratio of two integers _numerator_ (_n_) and _denominator_ (_d_):

* If the argument _a_ is an integer, then _n_&#8239;=&#8239;_a_ and _d_&#8239;=&#8239;1;
* If the argument _a_ is a float, then _n_ and _d_ are the result of `a.as_integer_ratio()`;
* If the argument _a_ is a string, then _a_ can be normalized by shifting the decimal point
  such that the exponent becomes 0 and the string becomes `<i>.<d>`.
  Then _n_&#8239;=&#8239;10<sup>D</sup>&#8239;&times;&#8239;_i_&#8239;&plus;&#8239;_d_,
  and _d_&#8239;=&#8239;10<sup>D</sup>,
  with _D_ equal to the number of digits in the decimal part _d_.

Assuming a positive value,
so positive integers _n_ and _d_,
we must now find values for _f_ and _q_ such that
(_n_/_d_)&#8239;=&#8239;(1&#8239;&plus;&#8239;_f_&#8239;&times;&#8239;2<sup>&minus;_F_</sup>)&#8239;&times;&#8239;2<sup>_q_</sup>,
with an integer value for _q_
and 1&#8239;&le;&#8239;(1&#8239;&plus;&#8239;_f_&#8239;&times;&#8239;2<sup>&minus;_F_</sup>)&#8239;&lt;&#8239;2.

The above inequality can be written as
1&#8239;&le;&#8239;(_n_/_d_)&#8239;&times;&#8239;2<sup>&minus;_q_</sup>&#8239;&lt;&#8239;2.
Taking the log<sub>2</sub> of both sides we get
0&#8239;&le;&#8239;log<sub>2</sub>_n_&#8239;&minus;&#8239;log<sub>2</sub>_d_&#8239;&minus;&#8239;_q_&#8239;&lt;1.
Pretending for now that we have an unlimited value range for _q_,
we can see that the integer value for _q_ is given by
_q_&#8239;=&#8239;int(log<sub>2</sub>_n_&#8239;&minus;&#8239;log<sub>2</sub>_d_).

Since we don't want to use floating point calculations, we approximate the log<sub>2</sub>
values by taking the `bit_length()` of the values.
The `bit_length()` is the smallest integer strictly greater than the log<sub>2</sub> value,
and the log<sub>2</sub> value is greater than or equal to `bit_length() - 1` (because the value must begin with a 1-bit). In other words (writing bits&#8239;_v_ for `v.bit_length()`), bits&#8239;_v_&nbsp;&minus;&nbsp;1&nbsp;&le;&nbsp;log<sub>2</sub>&#8239;_v_&nbsp;&lt;&nbsp;bits&#8239;_v_.

Taking _q_ outside the inequalities, we get:
* _q_&nbsp;&le;&nbsp;log<sub>2</sub>&#8239;_n_&nbsp;&minus;&nbsp;log<sub>2</sub>&#8239;_d_&nbsp;&lt;bits&#8239;_n_&nbsp;&minus;bits&#8239;_d_&nbsp;&plus;&nbsp;1
* _q_&nbsp;&gt;&nbsp;log<sub>2</sub>&#8239;_n_&nbsp;&minus;&nbsp;log<sub>2</sub>&#8239;_d_&nbsp;&minus;&nbsp;1&nbsp;&ge;&nbsp;bits&#8239;_n_&nbsp;&minus;bits&#8239;_d_&nbsp;&minus;&nbsp;1 

Writing _b_ for bits&#8239;_n_&nbsp;&minus;&nbsp;bits&#8239;_d_, we get that either _q_&nbsp;&equals;&nbsp;_b_ or _q_&nbsp;&equals;&nbsp;_b_&minus;1.
It is now simply a matter of programmatically checking for which value the original condition is true.

Having the value of _q_ available allows us to calculate _f_.
But due to the fact that we only have _F_ bits available for the integer _f_,
there will in general not be an exact solution for this.
Instead we will calculate the real value _g_ that is exact solution for this equation,
and then calculate the proper value for _f_ that best approximates  this solution.

Starting from (_n_/_d_)&#8239;=&#8239;(1&#8239;&plus;&#8239;_g_&#8239;&times;&#8239;2<sup>&minus;_F_</sup>)&#8239;&times;&#8239;2<sup>_q_</sup>,
we can see that
_g_&#8239;=&#8239;(_n_&#8239;&times;&#8239;2<sup>_F_&#8239;&minus;&#8239;_q_</sup>&#8239;&minus;&#8239;_d_&#8239;&times;&#8239;2<sup>_F_</sup>)&#8239;/&#8239;_d_.
This is fine for the case where _q_&#8239;&le;&#8239;_F_.
But since we want to avoid floating point operations, for the case where _q_&#8239;&gt;&#8239;_F_
we write this as:
_g_&#8239;=&#8239;(_n_&#8239;&minus;&#8239;_d_&#8239;&times;&#8239;2<sup>_q_</sup>)&#8239;/&#8239;(_d_&#8239;&times;&#8239;2<sup>_q_&#8239;&minus;&#8239;_F_</sup>).
In either case we can express _g_ as the ratio of two integer values _m_ and _p_,
and the desired integer _f_ is the rounded value of _g_, i.e.
_m_&#8239;//&#8239;_p_ if the remainder is less than half _p_,
and (_m_&#8239;//&#8239;_p_)&#8239;&plus;&#8239;1 otherwise.
Since rounding the value up can cause _f_ to overflow, we must in
that case divide _f_ again by two and increase _q_ by 1.

Now we must face the fact that _q_ is not really unlimited in range.

* If &minus;2<sup>_E_&#8239;&minus;&#8239;1</sup>&#8239;&le;&#8239;_q_&#8239;&lt;&#8239;2<sup>_E_&#8239;&minus;&#8239;1</sup>,
  we have a normal situation.
  In that case we have _f_ with the value calculated above,
  and _e_&#8239;=&#8239;_q_&#8239;&plus;&#8239;_b_ with
  _b_&#8239;=&#8239;2<sup>_E_&#8239;&minus;&#8239;1</sup>&#8239;&minus;&#8239;1.

* If _q_&#8239;&ge;&#8239;2<sup>_E_&#8239;&minus;&#8239;1</sup>, we have an overflow situation.
  In that case we must use the representation for an infinite number,
  i.e. _e_&#8239;=&#8239;2<sup>_E_</sup>&#8239;&minus;&#8239;1 and _f_&#8239;=&#8239;0.

* If _q_&#8239;&lt;&#8239;&minus;2<sup>_E_&#8239;&minus;&#8239;1</sup>, we have an underflow situation.
  In that case we must rewrite the number as
  (_n_/_d_)&#8239;=&#8239;_g_&#8239;&times;&#8239;2<sup>1&#8239;&minus;_b_&#8239;&minus;_F_</sup>,
  with _b_&#8239;=&#8239;2<sup>_E_&#8239;&minus;&#8239;1</sup>&#8239;&minus;&#8239;1,
  or _g_&#8239;=&#8239;(_n_&#8239;&times;&#8239;2<sup>_F_&#8239;&plus;&#8239;_b_&#8239;&minus;&#8239;1</sup>)&#8239;/&#8239;_d_.
  The exponent _e_ is 0 in this case, and we calculate _f_ from these two integer values as before.
  If _f_ overflows due to rounding up, we must in this case set _e_ to 1 and _f_ to 0,
  because of the implied leading 1-bit for nominal values.
