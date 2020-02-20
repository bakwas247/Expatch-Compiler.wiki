# Usage
## Basic Write

write8bit(A,V)          0AAAAAAA 000000VV -> Writes value V into address A (8-bit Write)
_______________________________________________________________________________________________________
write16bit(A,V)         1AAAAAAA 0000VVVV -> Writes value V into address A (16-bit Write)
_______________________________________________________________________________________________________
write32bit(A,V)         2AAAAAAA VVVVVVVV -> Writes value V into address A (32-bit Write)
_______________________________________________________________________________________________________
## Increment and Decrement Address

change8bit(A,V)         300000VV 0AAAAAAA -> Increases the value of address A by the value V (8-bit)

V can be negative

                        301000VV 0AAAAAAA -> Decreases the value of address A by the value V (8-bit)
_______________________________________________________________________________________________________
change16bit(A,V)        3020VVVV 0AAAAAAA -> Increases the value of address A by the value V (16-bit)

V can be negative

                        3030VVVV 0AAAAAAA -> Decreases the value of address A by the value V (16-bit)
_______________________________________________________________________________________________________
change32bit(A,V)        30400000 0AAAAAAA |-> Increases the value of address A by the value V (32-bit)
                        VVVVVVVV 00000000 |

V can be negative

                        30500000 0AAAAAAA |-> Decreases the value of address A by the value V (32-bit)
                        VVVVVVVV 00000000 | 
_______________________________________________________________________________________________________
## Copy Functions

copynbyte(F,N,T)        5FFFFFFF NNNNNNNN |-> Copies the N amount of bytes from address F to address T
                        0TTTTTTT 00000000 |
_______________________________________________________________________________________________________
copyfrompoint(A,O,T)    8AAAAAAA OOOOOOOO |-> Copies the value at the pointed address of A + O into
                        0TTTTTTT 00000000 |  address T
_______________________________________________________________________________________________________
copyadrr2addr(A,T)      9AAAAAAA 0TTTTTTT -> Copies the value stored at address A to address T
_______________________________________________________________________________________________________
copytopoint(D,P,I)      ADDDDDDD 00000000 |-> Copies the value stored at address D to the pointed
                        0PPPPPPP 0IIIIIII |  address of P + I 
_______________________________________________________________________________________________________
## If Functions

ifaddr(A,Z,Y,T) {           CAAAAAAA 00000000 |-> Compares the value at address A with the value at
      code              0TTTTTTT YZXXXXXX |  address T. If true, activates X amount of lines.
}

Value Type (Y): 32 = 32-Bit, 16 = 16-Bit, 8 = 8-Bit
Operations (Z): == = Equal, != = Not Equal, < = Lesser, > = Greater
_______________________________________________________________________________________________________
if1(A,X,V)              DAAAAAAA 00XXVVVV -> Checks the value at address A and compares it to value V. If the
                        condition is true, it activates 1 line of code.

Operations (X): == = Equal, != = Not Equal, < = Lesser, > = Greater
_______________________________________________________________________________________________________
if(A,X,Z,V)             EZNNVVVV XAAAAAAA -> Checks the value at address A and compares it to value V. If the
                        condition is true, it activates N amount of lines.

Value Type (Z): 16 = 16-Bit, 8 = 8-Bit
Operations (X): == = Equal, != = Not Equal, < = Lesser, > = Greater
_______________________________________________________________________________________________________
## Miscellaneous Operations

timer(S){               BXXSSSSS 00000000 -> Activates X amount of lines every S milliseconds.
   code
}
_______________________________________________________________________________________________________
loopwrite(A,T,B,V)      4AAAAAAA TTTTBBBB |-> Writes value V into address A + (B * (4 * T))
                        VVVVVVVV 00000000 | in a loop T times.
_______________________________________________________________________________________________________
writetopoint(A,O,X,V)   6AAAAAAA VVVVVVVV |-> Writes value V into the pointed address of A + O, X
                        000X0000 OOOOOOOO | determines data depth (0 = 8-bit, 1 = 16-bit 2 = 32-bit)
_______________________________________________________________________________________________________
writelogic(A,X,V)       7AAAAAAA 000XVVVV -> Performs a bitwise operation with the value stored at address
                        A and value V, and writes it back to address A.

Operations (X): 8OR = 8-Bit OR, 16OR = 16-Bit OR, 8AND = 8-Bit AND, 16AND = 16-Bit AND, 8XOR = 8-Bit XOR
16XOR = 16-Bit XOR