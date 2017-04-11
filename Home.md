Sizes Of DataTypes in CS 2nd Ed: 

INT: 4 BYTES or 32 bits.
LONG INT: 8 BYTES or 64 bits.
SHORT: 2 BYTES
CHAR: 1 BYTE or 8 BITS.

HEX DIGIT = 4 bits since a Hex is base 16 and since 16 UNIQUE values can be represented by 1111 !
One byte holds 2 Hex digs. 2 bytes hold 4. nBytes hold 2 * n hex values.

HEX TO DECIMAL CONVERSION: 
HEX is base 16. The greatest value is F.
HEX DIGIT DOMAIN: 0 1 2 3 4 5 6 7 8 9 A B C D E F

HEX FORMATTING: 0x126AF. The capacity of a hex value is determined by the underlying data type.
HEX VALUE < 10 = DECIMAL VALUE. 1 = 1, 5=5, 9=9, 0 = 0
HEX VALUE > 10 =  10 = A, 11 = B, 12 = C, 13 = D, 14 = E, 15 = F

TWO'S COMPLEMENT EASY WAY: Flip the bits and add one. 
Example: What is 2C of 8. Assume 4 bit size.
8 = 1000 -> 2c(8) = flipBits(1000) + 0001
                  = 0111 + 0001
                  = 1000
CHECK by interpreting 1000 as a signed 4 bit int:
                  = 1000 == -2^3 + 0(2^3 + 2^2 + 2^1 + 1)
                  = -8 !!

**U2T:**
Unsigned To 2C formula in the context of INTS and the C language:  

U = unsigned Int and T = Signed INT
U values and T values have IDENTICAL bit representations if and ONLY if {U | U < 2^(w-1) and }

Why 2^(w-1)? Because the final bit in a T value is the sign bit!

What if U >= 2(w)?? In that case, U2T = U - 2^W. This will NOT yield an identical unsigned value.

Example: If U = 1111 then 2CU(1111) = 0000 + 0001 = T2D(0001) = 1. Therefore 1111 , from U to T == -1 !
Can also do: -2^3 + 2^2 + 2^1 + 1 = - 8 + 4 + 2 + 1 = -1 !!

**T2U**

Unsigned To 2C formula in the context of INTS and the C language:  

T == U, if T >= 0. This is because all POSITIVE T values have identical representation to those in the bit 
domain of U!!

What if T < 0?? Get ABS VAL in binary! 

Ex: Convert -7 to 7 (U).

(T)-7 = 1001
(U) 1001 = 9. ABS_V(9) != ABS_V(-7)

Solution? Use 2C again: 2c(1001) = 0110 + 0001 = 0111 = 4 + 2 + 1 = 7 !!! 

Converting Straight Across when given a decimal value. 
I.E, how is the bit representation unsigned int myInt = -12345 interpreted in U format??
 Since T < 0, T != U use formula T2U(T) = 2^w + T

sizeOfMyInt = 4bytes == 32 bits == w
T2U(-12345) = 2^32 + (-12345)
            = 4294954961

Ex2: signed int myInt = -2, convert to unsigned

-2 = 1110

Since -2 < 0, use formula: 2^w + T. w = 4 for this example.

2^4 -2 = 14 = 1110. Same bit reps but different nums. Exactly as expected.



