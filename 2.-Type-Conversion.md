## Numeric primitive casting
  * **Implicit Casting** -  Implicit casting happens when the source type has smaller range than
the target type.

```java
byte byteVar = 42;
short shortVar = byteVar;
int intVar = shortVar;
long longVar = intvar;
float floatVar = longVar;
double doubleVar = floatVar;
```
  * **Explicit Casting** - Explicit casting has to be done when the source type has larger range than the target type.

```java
double doubleVar = 42.0d;
float floatVar = (float) doubleVar;
long longVar = (long) floatVar;
int intVar = (int) longVar;
short shortVar = (short) intVar;
byte byteVar = (byte) shortVar;
```

## Basic Numeric Promotion

```java
static void testNumericPromotion() {
 char char1 = 1, char2 = 2;
 short short1 = 1, short2 = 2;
 int int1 = 1, int2 = 2;
 float float1 = 1.0f, float2 = 2.0f;
 // char1 = char1 + char2; // Error: Cannot convert from int to char;
 // short1 = short1 + short2; // Error: Cannot convert from int to short;
 int1 = char1 + char2; // char is promoted to int.
 int1 = short1 + short2; // short is promoted to int.
 int1 = char1 + short2; // both char and short promoted to int.
 float1 = short1 + float2; // short is promoted to float.
 int1 = int1 + int2; // int is unchanged.
}
```

##  Non-numeric primitive casting
  * `boolean` type cannot be cast to/from any other primitive type.
  * `char` can be cast to/from any numeric type.

```java
int badInt = (int) true; // Compiler error: incompatible types
char char1 = (char) 65; // A
byte byte1 = (byte) 'A'; // 65
short short1 = (short) 'A'; // 65
int int1 = (int) 'A'; // 65
char char2 = (char) 8253; // ‽
byte byte2 = (byte) '‽'; // 61 (truncated code-point into the ASCII range)
short short2 = (short) '‽'; // 8253
int int2 = (int) '‽'; // 8253
```

## Object casting

  * **Implicit Casting** - happens when the source type extends or implements the target type (casting to a superclass or interface).
  * **Explicit Casting** - has to be done when the source type is extended or implemented by the target type (casting to a subtype). This can produce a runtime exception (ClassCastException) when the object being cast is not of the target type (or the target's subtype).
```java
Float floatVar = new Float(42.0f);
Number n = floatVar; //Implicit (Float implements Number)
Float floatVar2 = (Float) n; //Explicit
Double doubleVar = (Double) n; //Throws exception (the object is not Double)
```
