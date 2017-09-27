Welcome to Laura's Wiki for ExoMol to HITRAN project (Summer 2017)

This wiki contains:

* Project Log (including selection criteria)
* How to convert ExoCross to HITRAN format 
* Input file to ExoCross
* Revisions to final file 

Input files can be found here
* [ExoMol](summerproject17/new_exomol.txt)
* [HITRAN](summerproject17/new_HITRAN.txt)

Final output file can be found [here](summerproject17/Final_Output/final_HCN_231.txt)

**Useful programmes:**

The following programme contains code that matches HITRAN lines to an ExoMol line list

Outputs:
* Complete line list with HITRAN and ExoMol lines 
* List of unmatched HITRAN lines
* Files of matched HITRAN lines and ExoMol lines

[exomol_to_hitran_final.py](summerproject17/exomol_to_hitran_final.py)

The following programmed checks the intensity and lower state energy E" of the matched HITRAN and ExoMol lines

Outputs:
* Number of instances when there is a significant difference

[check_matched_list.py](summerproject17/check_matched_line.py)