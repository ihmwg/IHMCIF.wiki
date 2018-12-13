### IHM Meeting Summary Dec 6, 2018

Attended by Ben Webb, Tom Goddard, and Brinda Vallat

1. Update on [issue 76](https://github.com/ihmwg/IHM-dictionary/issues/76): 
   The [PDBx/mmCIF dictionary](http://mmcif.wwpdb.org/dictionaries/mmcif_pdbx_v50.dic/Index/) 
   and each extension dictionary (e.g.: [IHM-dictionary](https://github.com/ihmwg/IHM-dictionary), 
   [FLR-dictionary](https://github.com/ihmwg/FLR-dictionary)) will be maintained separately and 
   have their own version history. A consolidated dictionary for representing structures in 
   PDB-Dev will be created and maintained separately (location to be determined). This 
   consolidated dictionary will be assembled from different component dictionaries and will 
   carry information regarding the names, locations and versions of individual dictionaries that 
   were used to create the consolidated dictionary. In PDB-Dev data files, 
   [`audit_conform`](http://mmcif.wwpdb.org/dictionaries/mmcif_pdbx_v50.dic/Categories/audit_conform.html) 
   will carry the name, location and version information of this consolidated dictionary. 

   The [DDL dictionary](http://mmcif.wwpdb.org/dictionaries/mmcif_ddl.dic/Index/) has been extended 
   to describe the components of the assembled dictionary 
   ([`pdbx_dictionary_component`](http://mmcif.wwpdb.org/dictionaries/mmcif_ddl.dic/Categories/pdbx_dictionary_component.html), 
   [`pdbx_dictionary_component_history`](http://mmcif.wwpdb.org/dictionaries/mmcif_ddl.dic/Categories/pdbx_dictionary_component_history.html), 
   [`pdbx_include_dictionary`](http://mmcif.wwpdb.org/dictionaries/mmcif_ddl.dic/Categories/pdbx_include_dictionary.html), 
   [`pdbx_include_category`](http://mmcif.wwpdb.org/dictionaries/mmcif_ddl.dic/Categories/pdbx_include_category.html), 
   [`pdbx_include_item`](http://mmcif.wwpdb.org/dictionaries/mmcif_ddl.dic/Categories/pdbx_include_item.html)). 
   Work is in progress to develop software that supports the updated DDL. 

2. [Issue 38](https://github.com/ihmwg/IHM-dictionary/issues/38): This issue is dependent on 
   [issue 76](https://github.com/ihmwg/IHM-dictionary/issues/76) because several data files in 
   PDB-Dev will not be conformant to the updated representation of crosslinkers and will need
   to be remediated to include the details of chemical descriptors (SMILE strings, INCHI keys, etc.)
   of the crosslinking agents. In the meantime, it is important to include
   [`audit_conform`](http://mmcif.wwpdb.org/dictionaries/mmcif_pdbx_v50.dic/Categories/audit_conform.html) 
   information in exisiting data files, so that we can keep track of which dictionary version the data
   files are compliant with. 

3. As pointed out in the discussion in [issue 3](https://github.com/ihmwg/IHM-dictionary/issues/3),
   internal audit records that identify the content specifications of the data file are required.

4. Next meeting is on Thursday, December 20th, at 9AM PT / 12PM ET / 6PM CEST.

