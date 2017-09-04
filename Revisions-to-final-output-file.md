An initial run showed there were several lines in HITRAN which appeared unmatched, this page contains information on how these lines were handled. 

## Hyperfine 
Three lines in HITRAN came from hyperfine structure:
 

    231    2.956392 3.458E-22 2.418E-05.14770.573    0.00000.780.000000        0 0 0 0        0 0 0 0              1     R  0     1685550 6 1 2 1 1 0     6.0    6.0

    231    2.956440 5.750E-22 2.412E-05.14770.573    0.00000.780.000000        0 0 0 0        0 0 0 0              2     R  0     1685550 6 1 2 1 1 0    10.0    6.0

    231    2.956510 1.152E-22 2.416E-05.14770.573    0.00000.780.000000        0 0 0 0        0 0 0 0              0     R  0     1685550 6 1 2 1 1 0     2.0    6.0



These were added to the final file manually<sup>*</sup>

## Rigorous quantum number J" = 0

Three lines had J"=0 


    231    2.971603 3.472E-25 7.758E-06.14770.573 1411.41340.780.000000        0 2 0 0        0 2 0 0                    R  0e     675550 8 3 2 1 1 0    18.0    6.0
    
    231    2.971652 5.772E-25 1.290E-05.14770.573 1411.41340.780.000000        0 2 0 0        0 2 0 0                    R  0e     675550 8 3 2 1 1 0    18.0    6.0
    
    231    2.971726 1.156E-25 2.583E-06.14770.573 1411.41340.780.000000        0 2 0 0        0 2 0 0                    R  0e     675550 8 3 2 1 1 0    18.0    6.0

These were added to the final file manually<sup>*</sup>

## Parity 

There were lines in HITRAN which had did not have a defined parity of the lower state. In all cases these lines had l<sub>z</sub> = 0, therefore had a lower parity 'e'. Lines were then given a lower parity of e and subsequently matched . 

## Other manual additions 
### Intensity 

Seven lines in HITRAN have intensity which were below the cutoff (intensity cutoff applied to ExoMol lines). These can be found below and occurred for lines of high J". 
    
    231   18.539642 5.767E-31 6.823E-06.05190.150 4461.94930.790.000000        0 1 1 0        0 1 1 0                    Q 50e     561220 7 3 2 1 1 0   606.0  606.0

    231  513.902025 7.018E-32 2.285E-03.05190.150 5206.95300.790.000000        0 3 1 0        0 2 2 0                    P 50e     431220 3 2 2 1 1 0   594.0  606.0

    231  518.089554 1.642E-31 2.700E-03.05190.150 5059.26510.790.000000        0 3 1 0        0 2 2 0                    P 49e     431220 3 2 2 1 1 0   582.0  594.0

    231  522.248204 3.790E-31 3.193E-03.05190.150 4914.47500.790.000000        0 3 1 0        0 2 2 0                    P 48e     431220 3 2 2 1 1 0   570.0  582.0

    231  806.379964 7.122E-31 1.290E-02.05190.150 4914.47500.790.000000        0 3 1 0        0 2 2 0                    R 48e     431220 3 2 2 1 1 0   594.0  582.0

    231  807.955624 3.155E-31 1.136E-02.05190.150 5059.26510.790.000000        0 3 1 0        0 2 2 0                    R 49e     431220 3 2 2 1 1 0   606.0  594.0

    231  809.495484 1.379E-31 1.002E-02.05190.150 5206.95300.790.000000        0 3 1 0        0 2 2 0                    R 50e     431220 3 2 2 1 1 0   618.0  606.0

These lines were added to the final file manually 

### Low frequency

Three lines had a frequency which was below the lowest frequency considered for ExoMol

    231    0.014975 1.211E-27 4.585E-12.14770.573  714.93560.780.000000        0 1 1 0        0 1 1 0                    Q  1e     685550 7 3 2 1 1 0    18.0   18.0

    231    0.044923 5.881E-27 4.125E-11.13960.724  720.84770.760.000000        0 1 1 0        0 1 1 0                    Q  2e     685550 7 3 2 1 1 0    30.0   30.0

    231    0.089840 1.577E-26 1.650E-10.13260.855  729.71560.750.000000        0 1 1 0        0 1 1 0                    Q  3e     685550 7 3 2 1 1 0    42.0   42.0

These lines were added to the final file manually 

#### Notes
<sup>*</sup> Some lines of hyperfine and J"=0 were matched using the programme. Unmatched lines were added manually.