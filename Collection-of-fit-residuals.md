### Cummulative residuals for stair versus linear fitting for different known true encapsulations

### real ATM links

    #   Residuals:     Residuals:        Technology/Encapsulation (estimated overhead)
        stair-fit:     linear fit:   
    1       5.4774         29.7366       ATM/AAL5: PPPoA/VCmux (10) (Thanks https://github.com/hoverdead)
    2       2.0882          5.1218       ATM/AAL5: PPPoE/LLC-SNAP (40)
    3       5.4456         20.1161       ATM/AAL5: ??? (36)
    4      47.4706         60.5689       ATM/AAL5: PPPoE/LLC-SNAP (40), with competing traffic
    5      13.6802         40.5428       ATM/AAL5: PPPoE/LLC-SNAP (40), 4 and 5 are from the same link, with quiet network
    6       2.1958         11.8965       ATM/AAL5: PPPoA, VC/Mux RFC-2364 (10)
    7       7.9245         26.8822       ATM/AAL5: Bridged, LLC/SNAP RFC-1483/2684 (32) (Thanks https://github.com/Strasedon)

### non-ATM links

    #   Residuals:     Residuals:        Technology/Encapsulation (estimated overhead)
        stair-fit:     linear fit:   
    1     181.1578        182.78         DOCSIS: (18); false positive
    2       8.8542          9.4665       PTM/VDSL2: PPPoE VLAN PTM (34); false positive
    3       2.6952          2.7314       PTM/VDSL2: PPPoE PTM (30?)
    4      11.3854         11.513        PTM/VDSL2: PPPoE PTM (30?) (Thanks https://github.com/hoverdead)