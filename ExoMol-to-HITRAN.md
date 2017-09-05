This page contains information on how to convert lines from ExoMol to HITRAN format

1. Use ExoCross to obtain a line list 
2. Obtain them Fortran Format of the molecule in HITRAN (there are different formats depending on the molecule)
[The HITRAN 2004 molecular spectroscopic database](http://ac.els-cdn.com/S0022407305001081/1-s2.0-S0022407305001081-main.pdf?_tid=2f0e39fc-9180-11e7-8066-00000aab0f27&acdnat=1504536719_74696c6b1e1de3ad1ce311d36ae28bf6) *see tables 1 and 4*
3. Update function `default_hitran` accordingly

_See [exmol_to_hitran_final.py](summerproject17/exomol_to_hitran_final.py), **section 2**_ 