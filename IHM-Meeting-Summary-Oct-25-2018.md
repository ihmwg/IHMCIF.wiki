### IHM Meeting Summary Oct 25, 2018

Attended by Ben Webb, Tom Goddard, Mikael Trellet and Brinda Vallat

1. Rename `IHM_NON_POLY_ATOM_FEATURE` to `IHM_NON_POLY_FEATURE` so that it is applicable
   to non-polymeric entities at both the instance level and at the atomic level (done).

2. Python-IHM [Issue 23](https://github.com/ihmwg/python-ihm/issues/23): Examples required
   for defining modified / non-standard amino acid residues

3. [Issue 74](https://github.com/ihmwg/IHM-dictionary/issues/74): In addition to allowing for
   depositors to provide visualization scripts, it may be useful to define optional data 
   categories that allow depositors to add representation, color and orientation information 
   to enable better visualization. Visualization software may be used to both generate and
   consume this data. 

4. [Issue 73](https://github.com/ihmwg/IHM-dictionary/issues/73): This issue can be addressed 
   by creating a new category that references the features in `IHM_FEATURE_LIST` and provides 
   coordinates for pseudo atoms corresponding to the particular feature. The related restraints 
   are already described in `IHM_DERIVED_DISTANCE_RESTRAINT` category with a pointer to the
   dataset `_ihm_derived_distance_restraint.dataset_list_id` based on which the restraint is
   derived. 

5. The [python-ihm](https://github.com/ihmwg/python-ihm) library can now parse the 
   [IHM-dictionary](https://github.com/ihmwg/IHM-dictionary). 

6. Pol II(G) and Ecm29 have been released. BV is working on releasing two more structures. 
   Workshop planning (BPS 2019 satellite meeting) is in progress. BW is working on the 
   spindle pole body structure.   

7. Next meeting is on Thursday, November 1st at 9AM PT / 12PM ET / 6PM CEST. No meeting on 
   November 8th. 

