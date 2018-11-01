### IHM Meeting Summary Nov 1, 2018

Attended by Ben Webb and Brinda Vallat

1. Python-IHM [Issue 25](https://github.com/ihmwg/python-ihm/issues/25): Add support for
   [`audit_conform`](http://mmcif.wwpdb.org/dictionaries/mmcif_pdbx_v50.dic/Categories/audit_conform.html) 
    category. 

2. [Issue 38](https://github.com/ihmwg/IHM-dictionary/issues/38): Instead, of defining the 
   chemical moiety in the [chemical component dictionary](https://www.wwpdb.org/data/ccd), 
   we could define a cateogory that allows depositors to provide the details of the 
   chemical descriptors (SMILE strings, INCHI keys etc.), chemical names and common names
   of the crosslinking agents used in the experiment. This allows for users to include
   chemical components that are not already defined in the chemical component dictionary. 
   A similar approach was used to describe fluorescent probes in the 
   [FLR-dictionary](https://github.com/ihmwg/FLR-dictionary). 

3. Categories pertaining to crosslinking restraints do not allow for non-polymeric entities. 
   Distance restraints with non-polymeric entities can however be addressed using 
   [`ihm_derived_distance_restraint`](http://mmcif.wwpdb.org/dictionaries/mmcif_ihm.dic/Categories/ihm_derived_distance_restraint.html) 
   category. 

4. No meeting on November 8th. Next meeting is on Thursday, November 15th at 9AM PT / 12PM ET / 6PM CEST. 

