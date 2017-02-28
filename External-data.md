Data used for the modeling (generally, experimental data) should not be stored directly in the mmCIF files, but instead should be deposited in a suitable repository and linked to, for several reasons:

 - *size*: some experimental datasets are extremely large, so it's not efficient to store them in a text-based format like mmCIF.
 - *existing standards*: little point in developing a new format to store something when an existing format has wide adoption (e.g. MRC format for EM maps).
 - *duplication*: little point in duplicating data that's already available elsewhere.
 - *domain expertise*: experts in each experimental field are better qualified to determine the file formats, database structure, etc.

Where an existing repository isn't available, it is possible to deposit files somewhere and obtain a DOI (for example, [Zenodo](https://zenodo.org/)), but this should be considered a temporary measure until a database is established.

Modeling generally uses processed data (for example, an EM map). Where possible, both the processed data and the original raw data (for example, a set of EM micrographs) should be deposited somewhere.

The state of each experimental field is summarized below.

## EM

*File formats*: MRC

*Data linked from mmCIF*: raw micrographs, 2D class averages, 3D maps

*Repositories*:
 - 3D maps: [EMDB](https://www.ebi.ac.uk/pdbe/emdb/)
 - Micrographs: [EMPIAR](https://www.ebi.ac.uk/pdbe/emdb/empiar/)
 - Class averages: *none* (?)

## NMR

*File formats*: [NEF](http://mmcif.wwpdb.org/dictionaries/mmcif_nef.dic/Index/), [NMR-STAR](http://www.bmrb.wisc.edu/formats.html)

*Data linked from mmCIF*:

*Repositories*: [BMRB](http://www.bmrb.wisc.edu)

## SAS

*File formats*: SAS profiles, [SASCIF](http://mmcif.wwpdb.org/dictionaries/mmcif_sas.dic/Index/)

*Data linked from mmCIF*: SAXS profile, *ab initio* shape

*Repositories*: [SASBDB](https://www.sasbdb.org/)

## XL-MS

*File formats*: simple tabulated data, [mzIdentML](http://www.psidev.info/mzidentml) version 2.0 (in preparation, [draft format](https://github.com/HUPO-PSI/mzIdentML/tree/master/specification_document/specdoc1_2))

*Data linked from mmCIF*: tabulated sets of proximate residues (e.g. [for the yeast Nup84 complex](https://github.com/integrativemodeling/nup84/blob/master/data/EDC_XL_122013.new.dat)), spectra/peaklists (e.g. [for the yeast Mediator complex](http://massive.ucsd.edu/ProteoSAFe/dataset.jsp?task=9e98a8d3fd404615bdd064d75463f3c3))

*Repositories*:
 - Sets of proximate residues: *none* (?)
 - Peaklists: [ProteomeXchange](http://www.proteomexchange.org/), [MASSIVE](https://massive.ucsd.edu/), [PRIDE](https://www.ebi.ac.uk/pride/archive/)

## FRET

*File formats*: [Photon-HDF5](https://photon-hdf5.github.io/) (see also the [FRETBursts software](https://github.com/tritemio/FRETBursts))

*Data linked from mmCIF*: pairs of interaction sites?

*Repositories*: *none* (?)
