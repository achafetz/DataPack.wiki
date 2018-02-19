## Issues and Fixes to Both Disaggregation Tools
- updated: Feb 16
- current version in circulation: v2018.02.11

Below is a running list of issues that affect either of the Disaggregation Tools for SI advisors to be aware of. To note any additional issues please alert SGAC_SI [at] state.gov

### Initial Release - v2018.02.11

1. Mixed up HTS_TST Neg <15 & POS/NEG 15+ Target formulas [Feb 16]
    - Issue: In the HTS Disagg Tool, the formulas for targets POS/NEG 15+ got placed in the opposite cells and target Neg <15 is missing an IFERROR in the formula
    - Affected Disagg Tool: HTS
    - Affected Tabs: ALL Modalities, expect Pediatics, Malnutrition, and KeyPop
    - Fix:
      1. Navigate to the IndexMod tab.
      2. In replace the formulas in DP Targets section for <15 Neg (AZ), 15+ Pos (BB), 15+ Neg (BC).
          * AZ7 =IFERROR(AX7 - AY7, 0)
          * BB7 =IFERROR(INDEX(targets[#Data],MATCH([@[psnu_type]]&" "&[@mechid],targets[psnu_type_mechid],0),MATCH(BB$6,targets[#Headers],0)),0) 
          * BC7 = IFERROR(BA7 - BB7, 0)
      3. Copy this cells down to the rest of the columns in the row.
      4. Repeat this process for MobileMod - VCT and OtherPITC
      5. The process is slightly different for TBClinic, VMMC and PMTCT.
      6. For TBClinic, just add the IFERROR to the formula New Negative in the DP Targets section
          * AX7 = IFERROR(AV7 - AW7, 0)
      7. Copy this down to all the rows in the column.
      8. For VMMC and PMTCTANC, repeat the same process as with TBClinic, just in column AH, Newly Identified Negative.
          * AH7 = IFERROR(AF7 - AG7, 0)
      9. Copy this formula down to all the rows in the column.
      10. Save the workbook.
2. Adding IFERROR to DP Target Calculations [Feb 19]
    - Issue - On a few of the Disagg Tool indicator tabs, a pseudo-numerator needs to be created to calculate disagg targets off of. When there is no Total Numerator or <15 data, the 15+/18+/<15 & 30+ pseudo-numerator can result in a formula error.
    - Affected Disagg Tool: Normal
    - Affected Tabs: OVC_SERV, TX_CURR, TX_NEW, TX_RET, VMMC_CIRC
    - Fix:
      1. Open up the Disagg Tool and navigate to the OVC_SERV tab.
      2. In the DP Target section, modify the following cells in each of the below indicator tabs to add in the IFERROR statement for OVC_SERV 18+. TX_CURR 15+, TX_NEW 15+, TX_RET_D 15+, TX_RET 15+, VMMC_CIRC <15 & 30+.
          * OVC_SERV - CA7 =IFERROR(BY7 - BZ7, 0)
          * TX_CURR - AF7 =IFERROR(AD7 - AE7, 0)
          * TX_NEW - AO7 =IFERROR(AM7 - AN7, 0)
          * TX_RET - AD7 =IFERROR(AB7 - AC7, 0)
          * TX_RET - AG =IFERROR(AE7 - AF7, 0)
          * VMMC_CIRC - AA7 = =IFERROR(Y7 - Z7, 0)
      3. Save the workbook. 
