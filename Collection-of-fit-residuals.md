### Cummulative residuals for stair versus linear fitting for different known true encapsulations

    #   Residuals:     Residuals:        Technology/Encapsulation (estimated overhead)
        stair-fit:     linear fit:   
    1       5.4774         29.7366       ATM/AAL5: PPPoA/VCmux (10) (Thanks https://github.com/hoverdead)
    2       2.0882          5.1218       ATM/AAL5: PPPoE/LLC-SNAP (40)
    3       5.4456         20.1161       ATM/AAL5: ??? (36)
    4     181.1578        182.78         DOCSIS: (18)
    5      47.4706         60.5689       ATM/AAL5: PPPoE/LLC-SNAP (40), with competing traffic
    6      13.6802         40.5428       ATM/AAL5: PPPoE/LLC-SNAP (40), 5 and 6 are from the same link, with quiet network
    7       2.1958         11.8965       ATM/AAL5: PPPoA, VC/Mux RFC-2364 (10)
    8       7.9245         26.8822       ATM/AAL5: Bridged, LLC/SNAP RFC-1483/2684 (32) (Thanks https://github.com/Strasedon)
    9       8.8542          9.4665       PTM/VDSL2: PPPoE VLAN PTM (34); false positive