### IHM Meeting Summary Dec 6, 2018

Attended by Ben Webb, Mikael Trellet, Tom Goddard, John Westbrook and Brinda Vallat

1. Work is in progress to support grouping of derived distance restraints in
   [HADDOCK](http://milou.science.uu.nl/services/HADDOCK2.2/haddock.php) using the
   [recent support for this](https://github.com/ihmwg/python-ihm/issues/26)
   in [python-ihm](https://github.com/ihmwg/python-ihm).

2. Discussion on the outcome of a recent workshop in Stockholm by the simulation community.
   They intend to develop an mmCIF-based format for archival, dissemination, and reproduction
   of trajectories and other results from molecular dynamics and other simulations. This may
   be informed by the previously-developed mdb extension, and this IHM work. A white paper
   is currently being worked on.

3. Discussion on whether a model's representation had to be a strict subset of the model's assembly
   ([issue 77](https://github.com/ihmwg/IHM-dictionary/issues/77)). It was felt that representation
   and assembly are independent, and the representation need not be a strict subset. The checks in
   the [python-ihm](https://github.com/ihmwg/python-ihm) library that currently enforce the strict
   subset [will be relaxed](https://github.com/ihmwg/python-ihm/issues/27).

4. Update on [issue 76](https://github.com/ihmwg/IHM-dictionary/issues/76): work is under way to 
   include multiple extension dictionaries in the 
   [`audit_conform`](http://mmcif.wwpdb.org/dictionaries/mmcif_pdbx_v50.dic/Categories/audit_conform.html) 
   category.