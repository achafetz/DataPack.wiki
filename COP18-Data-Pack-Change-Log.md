## Issues and Fixes to the Data Pack
updated: Jan 22

Here is a running list of issues that affect the Data Pack for SI advisors to be aware of:

1. Incorrect calculation for Peds LTFU [Jan 16]
    - Issue: formula references the wrong column in the LTFU calculation
    - Affected Tab: Target Calulcation
    - Fix:
      1. Replace the first CS7 in the formula with CQ7 (in bold) 
         * CW7  =IFERROR(MAX(0,((1-**CQ7**)*CV7)+((1-CS7)*CL7)),0)
      2. Copy the new formula in CW7 down to all rows in that column 
      3. Save the workbook
2. Highlighting not aligning to correct cells in the HTS tab [Jan 17]
   - Issue: conditional formatting references the wrong starting cell, throwing off the highlighting when a cell is changed
   - Affected Tab: HTS Target Calculation tab
   - Fix:
      1. Navigate to the HTS Target Calculation tab
      2. In the upper Home ribbon, select Conditional Formatting and choose Manage Rules at the bottom of the list
      3. On the top of the Conditional Formatting Rules Manager, change the top drop down from Current Selection to This Worksheet.
      4. Click on the first Rule with the gold highlighting and then Edit Rule.;
      5. In the formula, change the two instances of M5 to **P5** as seen in the formula below
         * =**P5**<>dupHTSTargetCalc!**P5**
      6. Click OK in each of the two open windows and save the workbook
3. Failure to remove EID from Adult HTS calculation [Jan 22]
   - Issue: EID should be excluded from the postives needed to identify. This is done for Peds but not for Adult HTS.
   - Fix:
      1. Navigate to the HTS Target Calculation tab
      2. Change the formula in **H7** to the one listed below, which removes EID from the total.
         * H7 =IFERROR(MAX(0,((INDEX(pos_ident,MATCH(snu_hts,snu,0))-**INDEX(eid_treat,MATCH(snu_hts,snu,0)**))/F7)-G7),0)
      3. Copy the new formula in H7 down to all rows in that column.
      4. Save the workbook
4. SNU Priortization Reference [Jan 22]
   - Issue: The reference to SNU prioritization on the HTS calculation tab pulls in SNU1 rather than prioritization.
   - Fix: 
      1. Navigate to the HTS Target Calculation tab
      2. Change the formula in **D7** to the one listed below.
         * D7 = INDEX(M_priority_snu,MATCH(snu,Msnulist,0)) 
      3. Copy the new formula in D7 down to all rows in that column.
      4. Save the workbook
5. HTS/HTS_POS Key Indicator Trends Missing components [Jan 22]
   - Issue: The FY19 HTS and HTS_POS targets on the Key Indicator trends tab do not include testing and testing positive from the other entry points.
   - Fix:
      1. Navigate to the Key Ind Trends tab. 
      2. Replace the formula in cell **I7** with the one below, which includes the additional entry points.
         * I7 = IFERROR(INDEX(hts_need,MATCH(snu_trend,snu_hts,0))**+INDEX(hts_tst_pmtctanc_fy19,MATCH(snu_trend,snu,0))+INDEX(hts_tst_tbclinic_fy19,MATCH(snu_trend,snu,0))+INDEX(hts_tst_vmmc_fy19,MATCH(snu_trend,snu,0))**,"") 
      3. Copy the new formula in I7 down to all rows in that column.
      4. Replace the formula in cell **Q7** with the one below.
         * Q7  = IFERROR(INDEX(hts_pos,MATCH(snu_trend,snu_hts,0))**+INDEX(hts_tst_pos_vmmc_fy19,MATCH(snu_trend,snu,0))+INDEX(tb_stat_newpos_fy19,MATCH(snu_trend,snu,0))+INDEX(pmtct_stat_newpos_fy19,MATCH(snu_trend,snu,0))**,"")
      5. Copy the new formula in Q7 down to all rows in that column.
      6. Save the workbook