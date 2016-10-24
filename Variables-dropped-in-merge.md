## Identifying Variables Dropped in the Collapse Process 
The goal of the `03_highlander_choice` do file is to create a list indicating the Highlander selection at the lowest level of analysis, i.e. by:
* operating unit 
* PSNU
* mechanism
* site
* indicator
* indicator type
* period

The `collapse` command <sup>1</sup> (at the start of `03_highlander_choice`) eliminates most of the variables/columns in the dataset and is the first step in getting to to the lowest level of analysis. Below is the list of variables that are included (**bolded variable name**) and dropped ("X") in the merge. 

Note 
- The unique ids (UIDs) for facility and community are dropped, but they are contained in the fcm_uid variable at the end, which also adds a UID for military, using just the mechanism UID.
- `fy2016_targets` and `fy2015apr` variables are dropped. The APR variable is recreated later on using the Highlander Script selection values. At this time, targets have not been included.

| Variable                  | Dropped |
|---------------------------|:-------:|
| region                    |    X    |
| regionuid                 |    X    |
| **operatingunit**         |         |
| operatingunituid          |    X    |
| countryname               |    X    |
| snu1                      |    X    |
| **psnu**                  |         |
| **psnuuid**               |         |
| **snuprioritization**     |         |
| typemilitary              |    X    |
| mechanismuid              |    X    |
| primepartner              |    X    |
| fundingagency             |    X    |
| **mechanismid**           |         |
| implementingmechanismname |    X    |
| communityuid              |    X    |
| communityprioritization   |    X    |
| typecommunity             |    X    |
| facilityuid               |    X    |
| facilityprioritization    |    X    |
| typefacility              |    X    |
| **indicator**             |         |
| numeratordenom            |    X    |
| **indicatortype**         |         |
| disaggregate              |    X    |
| categoryoptioncomboname   |    X    |
| age                       |    X    |
| sex                       |    X    |
| resultstatus              |    X    |
| otherdisaggregate         |    X    |
| coarsedisaggregate        |    X    |
| status                    |    X    |
| **fy2015q2**              |         |
| **fy2015q3**              |         |
| **fy2015q4**              |         |
| **fy2015apr**             |         |
| fy2016_targets            |    X    |
| **fy2016q1**              |         |
| **fy2016q2**              |         |
| **fy2016q3**              |         |
| hs_agegp                  |    X    |
| **hs_type**               |         |
| **fcm_uid**               |         |


<sup>1</sup> In the code, the`collapse` command aggregates (sums) the values up to to the level of analysis. For example, the original dataset contains disaggregate information like `age` (01-04, <15, etc). Since we only need to know whether it's a coarse or finer disaggregate, which is captured in `hs_type`, we can remove this variable and aggregate up to the coarse v finer distinction. 