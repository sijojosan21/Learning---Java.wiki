## **byte**
  * 8 bit signed
  * -128 to 127 (inclusive)
  * -2<sup>7</sup> to 2<sup>7</sup> - 1
  * Default value is 0

## **short**
  * 16 bit signed
  * -32,768 to 32,767 (inclusive)
  * -2<sup>15</sup> to 2<sup>15</sup> - 1
  * Default value is 0

## **int** ##
  * 32 bit signed
  * -2,147,483,648 to 2,147,483,647 (inclusive)
  * -2<sup>31</sup> to 2<sup>31</sup> - 1
  * Default value is 0

## **long**
  * 64 bit signed
  * -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 (inclusive)
  * -2<sup>63</sup> to 2<sup>63</sup> -1 
  * Default value is 0L

## **float** ##
  * 32 bit [single-precision](#single-precision)
  * Default value is 0.0F

## **double**
  * 64 bit [double-precision](#double-precision)
  * Default value is 0.0d

## **boolean**
  * 1 bit
  * Default value is false

## **char**
  * 16-bit Unicode character
  * '\u0000' (or 0) to '\uffff' (or 65,535 inclusive)

## **Single Precision**

The IEEE single precision floating point standard representation requires a 32 bit word, which may be represented as numbered from 0 to 31, left to right.

  * The first bit is the sign bit, S.
  * The next eight bits are the exponent bits, 'E'.
  * The final 23 bits are the fraction 'F'.

`S EEEEEEEE FFFFFFFFFFFFFFFFFFFFFFF`


## **Double Precision**

The IEEE double precision floating point standard representation requires a 64 bit word, which may be represented as numbered from 0 to 63, left to right.

  * The first bit is the sign bit, S.
  * The next eleven bits are the exponent bits, 'E'.
  * The final 52 bits are the fraction 'F'.

`S EEEEEEEEEEE FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF`