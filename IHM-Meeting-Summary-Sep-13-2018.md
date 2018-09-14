### Integrative/Hybrid (I/H) methods meeting, Thursday Sep 13th, 2018

We organized a "large" I/H methods virtual meeting with representatives from the I/H methods task force members and the wwPDB partners. Nine participants from various groups attended the meeting. Meeting invites were sent to representatives from the following groups and the meeting time was decided based on a Doodle poll. 

*wwPDB I/H methods task force members*

    Andrej Sali (UCSF, USA)             
    Torsten Schwede (SIB, Switzerland) 
    Gerhard Hummer (MPI, Germany)      
    Jens Meiler (Vanderbilt, USA)     
    Frank DiMaio (U. Washington, USA) 
    Emad Tajkhorshid (UIUC, USA)      
    Alexandre Bonvin (Utrecht U, Netherlands) 

*ChimeraX developers*

   [RBVI](http://rbvi.ucsf.edu) (UCSF, USA)

*wwPDB partners*

   [RCSB PDB](http://www.rcsb.org/) (Rutgers, USA) 

   [PDBe](https://www.ebi.ac.uk/pdbe/) (EBI, UK) 

   [PDBj](https://pdbj.org/) (Osaka U, Japan) 

   [BMRB](http://www.bmrb.wisc.edu/) (U. Wisconsin) 

*Research groups working on I/H modeling*

    Marc Marti-Renom (CNAG, Spain)           

**Meeting Attendees (representatives from the above groups)**
 
    Ben Webb (UCSF, USA)                    
    Tom Goddard (RBVI, UCSF, USA)
    John Westbrook (RCSB PDB, USA)          
    Brinda Vallat (RCSB, USA)               
    Aleksandras Gutmanas (PDBe, UK)         
    John Berrisford (PDBe, UK)           
    Kumaran Baskaran (BMRB, USA)            
    Juergen Haas (SIB, Switzerland)         
    Mikael Trellet (Utrecht U, Netherlands) 
    Brian Jimenez (Utrecht U, Netherlands)

**Meeting Agenda**

1. Update on current structures in [PDB-Dev](https://pdb-dev.wwpdb.org)
2. Update on the [IHM-dictionary](https://github.com/ihmwg/IHM-dictionary), 
   [MA-dictionary](https://github.com/ihmwg/MA-dictionary) and the 
   [FLR-dictionary](https://github.com/ihmwg/FLR-dictionary)
3. Update on the [Python-IHM](https://github.com/ihmwg/python-ihm) library
4. Support for the [IHM-dictionary](https://github.com/ihmwg/IHM-dictionary) 
   in [HADDOCK](https://haddock.science.uu.nl/)
5. Open discussion

**Meeting Summary**

1.  Brinda Vallat provided an update on the structure in [PDB-Dev](https://pdb-dev.wwpdb.org) and other data dictionaries. 
    - Basic statistics about the different kinds of I/H structures in PDB-Dev and the types of 
      experimental restraints and modeling software used 
    - [IHM-dictionary](https://github.com/ihmwg/IHM-dictionary) contains distance restraints to geometric features
    - [FLR-dictionary](https://github.com/ihmwg/FLR-dictionary) to represent Fluorescent experiments
    - [MA-dictionary](https://github.com/ihmwg/MA-dictionary) to describe computational models
    - Incorrect depositions on [PDB-Dev](https://pdb-dev.wwpdb.org) (about 70 X-ray/EM structures, 5 theoretical models)
    - Emails have been sent to the depositors about redepositing their structures in the correct place
    - Integrative structure determination federation (iSDF) workshop to be organized in the spring of 2019.
      May be held as a satellite meeting at the 2019 Biophysical society meeting
    - For more details, download the [presentation](IHM_meeting_Sep-13-2018_BV.pdf) 

2.  Ben Webb provided an update of the new [Python-IHM](https://github.com/ihmwg/python-ihm) library.
    - Full read/write support for [IHM-dictionary](https://github.com/ihmwg/IHM-dictionary) (C accelerated)
    - Full read/write support for [BinaryCIF](https://github.com/dsehnal/BinaryCIF)
    - Open source at [GitHub](https://github.com/ihmwg/python-ihm) or install via pip
    - For more details, download the [presentation](IHM_meeting_Sep-13-2018_BW.pdf) 

3. Mikael Trellet provided an overview for developing support for the 
   [IHM-dictionary](https://github.com/ihmwg/IHM-dictionary) within [HADDOCK](https://haddock.science.uu.nl/)
    - Current support for reading/writing coordinates
    - Work is in progress to provide support for other metadata including experimental restraints
    - Yet to evaluate the feasibility of using [PDBx/mmCIF](http://mmcif.wwpdb.org) as internal format
    - Current support is based on the [Python-IHM](https://github.com/ihmwg/python-ihm) library
    - For more details, download the [presentation](IHM_meeting_Sep-13-2018_MT.pdf)

4.  Open discussion focused on the following: 
    - Policy regarding which structures belong to PDB-Dev; how much experimental data is required so that a structure can
      be archived in PDB-Dev? These issues will need to be addressed by the community, perhaps in the upcoming iSDF workshop. 
    - How to handle incorrect depositions? Provide clear information on the PDB-Dev deposition page regarding which structures
      belong to which repository

