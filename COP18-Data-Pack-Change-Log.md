## Issues and Fixes to the Data Pack
updated: Jan 17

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