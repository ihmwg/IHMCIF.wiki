### IHM Meeting Summary Jun 28, 2018

Attended by Ben Webb, Tom Goddard and Brinda Vallat

1. The discussion was focused on visualization of I/H structures. 
    - Need to revisit [issue 3](https://github.com/ihmwg/IHM-dictionary/issues/3) 
      so that other software developers, including Chimera/ChimeraX developers,
      can support the IHM-dictionary. 
    - Usability issues on Chimera will not be addressed at present (see related
   [ticket](http://plato.cgl.ucsf.edu/trac/chimera/ticket/16277#comment:2))
    - One solution is to use the extension .ihm.cif for the IHM data files. This allows for packages 
      such as ChimeraX to recognize the IHM data files based purely on the 
      file extension, while at the same time allowing non-IHM software (such as legacy Chimera) 
      to visualize at least the atomic information in the file.
    - Next steps may require active discussions with [VMD](http://www.ks.uiuc.edu/Research/vmd/)
   and/or [PYMOL](https://pymol.org/2/) developers.

2. Next meeting is on Thursday, July 5th, at 9:00 AM PDT / 12:00 PM EDT / 6:00 PM CEST. 

