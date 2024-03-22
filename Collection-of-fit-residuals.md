### Cummulative residuals for stair versus linear fitting for different known true encapsulations

### real ATM links

    #   Residuals:     Residuals:        Ratio         Technology/Encapsulation (estimated overhead)
        stair-fit:     linear fit:       linear/stair  
    1       5.4774         29.7366       1 : 5.43      ATM/AAL5: PPPoA/VCmux (10) (Thanks https://github.com/hoverdead)
    2       2.0882          5.1218       1 : 2.45      ATM/AAL5: PPPoE/LLC-SNAP (40)
    3       5.4456         20.1161       1 : 3.69      ATM/AAL5: ??? (36)
    4      47.4706         60.5689       1 : 1.28      ATM/AAL5: PPPoE/LLC-SNAP (40), with competing traffic
    5      13.6802         40.5428       1 : 2.96      ATM/AAL5: PPPoE/LLC-SNAP (40), 4 and 5 are from the same link, with quiet network
    6       2.1958         11.8965       1 : 5.42      ATM/AAL5: PPPoA, VC/Mux RFC-2364 (10)
    7       7.9245         26.8822       1 : 3.39      ATM/AAL5: Bridged, LLC/SNAP RFC-1483/2684 (32) (Thanks https://github.com/Strasedon)
    8       3.2921         18.8933       1 : 5.74      ATM/AAL5: PPPoE/LLC/SNAP (40) (Thanks https://github.com/FuzzyQuills)
    9       2.4513         16.0693       1 : 6.56      ATM/AAL5: PPPoE/LLC/SNAP (40) (Thanks https://github.com/aversario)
    10      9.1704         13.9577       1 : 1.52      ATM/AAL5: IPoA, VC/Mux RFC-2684 (8) 1st hop (Thanks https://github.com/kaxapo)
    11     13.1624         17.4524       1 : 1.33      ATM/AAL5: IPoA, VC/Mux RFC-2684 (8) 2nd hop (Thanks https://github.com/kaxapo)


### non-ATM links

    #   Residuals:     Residuals:        Ratio         Technology/Encapsulation (estimated overhead)
        stair-fit:     linear fit:   
    1     181.1578        182.78         1 : 1.01      DOCSIS: (18); false positive
    2       8.8542          9.4665       1 : 1.07      PTM/VDSL2: PPPoE VLAN PTM (34); false positive
    3       2.6952          2.7314       1 : 1.01      PTM/VDSL2: PPPoE PTM (30?)
    4      11.3854         11.513        1 : 1.01      PTM/VDSL2: PPPoE PTM (30?) (Thanks https://github.com/hoverdead)
    5       3.1606          3.2555       1 : 1.03      FTTH: unknown technology (likely GPON) and encapsulation
