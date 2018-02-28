## Issues and Fixes to Both Disaggregation Tools
- updated: Feb 28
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
          * VMMC_CIRC - AA7 =IFERROR(Y7 - Z7, 0)
      3. Save the workbook. 
3. Missing target lookup formula in the HTS_SELF tab [Feb 27]
    - Issue: The formula that looks up the target in the HTS_SELF tab is missing from the tool and needs to be added.
    - Affected Disagg Tool: Normal
    - Affected Tab: HTS_SELF
    - Fix:
        1. Open up the HTS_SELF tab of the Normal Disagg Tool and find the DP target section.
        2. In the first row of FY19 HTS_SELF, add the following formula:
            * BF7 =IFERROR(INDEX(targets[#Data],MATCH([@[psnu_type]]&" "&[@mechid],targets[psnu_type_mechid],0),MATCH(BF$6,targets[#Headers],0)),0)
        3. Copy the formula down to all the other rows in the column
        4. Save workbook
4. HTS_SELF Disagg Target formatting [Feb 27]
    - Issue: All the disagg targets for HTS_SELF are formatted as percentages rather than numbers.
    - Affected Disagg Tool: Normal
    - Affected Tab: HTS_SELF
    - Fix:
        1. Navigate to HTS_SELF tab.
        2. Select the whole range of data in the Disagg Targets section, from the first row down to the last between columns BG:DA.
        3. To get to the cell formating, hit Ctrl + 1 (or Navigate through the ribbon at the top: Home > Number > More Number Formats)
        4. Select the Custom format on the left and then in the type, change the formatting to the following: #,##0;-#,##0;;
        5. Hit okay and save the workbook.
5. Incorrect named ranges referenced [Feb 28]
    - Issue: The KP_PREV and OVC_HIVSTAT variables names listed in the Already Alloc Targets tab and as a result, the targets aren't being looked up.
    - Affected Disagg Tool: Normal
    - Affected tab: Already Alloc Targets
    - Fix:
        1. Navigate to the Already Alloc Targets Tab
        2. Replace the variables names for KP_PREV and OVC_HIVSTAT in J6:Q6 and T6, adding a "D_" prefix and "_fy19" suffix to each
            - J6 = **D_**kp_prev_f_pwid_**fy19
            - K6 = **D_**kp_prev_fsw**_fy19**
            - L6 = **D_**kp_prev_m_pwid_**fy19
            - M6 = **D_**kp_prev_msm_notsw**_fy19**
            - N6 = **D_**kp_prev_msm_sw**_fy19**
            - O6 = **D_**kp_prev_prison**_fy19**
            - P6 = **D_**kp_prev_tg_notsw**_fy19**
            - Q6 = **D_**kp_prev_tg_sw**_fy19**
            - T6 = **D_**ovc_hivstat**_fy19**
       3. Save workbook.
6. KP_MAT Male and Female [Feb 28]
    - Issue: KP_MAT Total Numerator is determined in the Data Pack and the Disagg Tool assumes Male and Female are already allocated
    - Affected Disagg Tool: Normal
    - Affected tab: Already Alloc Targets
    - Fix:
        1. Copy the Already Alloc Targets tab, creating a new sheet.
        2. Rename the sheet KP_MAT
        3. Rename the column J, KP_MAT
        4. Change the text in cell J6 to D_kp_mat_fy19
        5. Rename column K, % Male
        6. Change the cell format to %
        7. Delete columns L-Q
        8. In L7 and M8 add the following formulas and copy them down
             - L7 =IFERROR((1-[@[D_kp_prev_tg_sw_fy20]])*[@[D_kp_mat_fy19]],0)
             - M8 =IFERROR([@[D_kp_mat_fy19]]*[@[D_kp_prev_tg_sw_fy20]],0)
        9. Adjust the % in the % Male column to reflect the allocation of men to women.
        10. Go back to the original Already Alloc Targets tab and replace the formula in R & S and copy the formula down.
             - R7 = KP_MAT!L7
             - S7 = KP_MAT!M7
        11. Copy columns R and S. Copy and paste as values.
        12. Remove  the KP_MAT column
        13. Save workbook.
7. GEND_GBV  ViolenceServiceType sums [Feb 28]
    - Issue: The formula at the end of the GEND_GBV tab are just summing the first row due to a missing character (@) in the formula. Additionall, Physical and/or Emotional Violence is summing up based on column headers that have "Violence" (which is both types) and should instead use "Physical"
    - Affected Disagg Tool: Normal
    - Affected tab: GEND_GBV
    - Fix:
        1. Navigate to the end of the GEND_GBV tab
        2. Replace the "Violence" with "Physical" in the formula and add an "@"
            - CH7 =  =SUMIF($AW$4:$CF$4,"\*Physical\*",gend_gbv_T[**@**[gend_gbv_u10_f_pev]:[gend_gbv_o50_m_sv]])
        3. Add an "@" to the formula in Sexual Violence (Post-Rape Care)
            - CI7 =SUMIF($AW$4:$CF$4,"\*Care\*",gend_gbv_T[**@**[gend_gbv_u10_f_pev]:[gend_gbv_o50_m_sv]])
        3. Copy down both rows to the other rows in the columns.
        4. Save the workbook.