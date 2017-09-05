This page holds details on the sources of data and a record of the project.

The aim of this project is to compile a HCN line list of HITRAN and ExoMol data. The output file should 
* Have all HITRAN lines 
* Replace ExoMol lines with HITRAN line when available

## Molecule
H<sup>12</sup>C<sup>14</sup>N 

Abundance: 0.9851

Isomer 0 (H-C-N)

## Data source
Accessed w/b 03/07/17

[HITRAN](http://hitran.org/results/59ad163d.par)

[ExoMol](http://exomol.com/data/molecules/HCN/1H-12C-14N/Harris/)

## Parameters 
* Intensity cut off at 10<sup>-31</sup>cm<sup>-1</sup>/(molec·cm<sup>-2</sup>)
* Frequency: 0-4001 cm<sup>-1</sup>
* Error Codes: 2,5,0,0,0,0
* References: 10,4,0,0,0,0 
* Line mixing flag: left blank
* Partition Function 2011 value: 895.293 


These were applied to the ExoMol lines either in the input file or using code in the repo

## Methodology 

1. Use ExoCross to convert ExoMol data into a useable line list similar to that of HITRAN (see [ExoCross](https://github.com/lhargreaves95/ExoMol/wiki/ExoCross))for input file)
2. Match lines if following parameters matched:
   - Rigorous quantum numbers J' and J"
   - Parity of lower state (e/f)
   - Frequency to 2.d.p
   - Non-rigorous quantum numbers (v<sub>1</sub>,v<sub>2</sub>,l<sub>z</sub>,v<sub>3</sub>)
3. Check how many lines in HITRAN are un-matched when the above criteria fails 
4. Revise selection criteria 
5. Check if matched lines intensity and lower energy level