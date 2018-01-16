## Issues and Fixes to the Data Pack
updated: Jan 16

Here is a running list of issues that affect the Data Pack for SI advisors to be aware of:

1. Incorrect calculation for Peds LTFU [Jan 16]
    - Issue: formula references the wrong column in the LTFU calculation
    - Affected Tab: Target Calulcation
    - Fix:
      1. Replace the first CS7 in the formula with CQ7 (in bold) 
         * CW7  =IFERROR(MAX(0,((1-**CQ7**)*CV7)+((1-CS7)*CL7)),0)
      2. Copy the new formula in CW7 down to all rows in that column