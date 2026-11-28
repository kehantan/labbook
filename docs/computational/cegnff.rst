CGENFF
====

* v5.0 error, cannot convert to GROMACS format. Use v4.5
* Penalty is lower if use v5.0

Alternative
----

* Download :code:`.str` from CGenFF -> :code:`cgenff_charmm2pdb.py`
* Steps are not strict necessary or correct, all is suggestion from Gemini. 

#. :code:`obabel -i pdbqt lig.pdbqt -o mol2 -O tmp.mol2 -d` 

    Have to strip polar H first, if not :code:`obabel -h` wont do anything.

#. :code:`obabel -i mol2 tmp.mol2 -o mol2 -O lig.mol2`
#. Change header to :code:`LIG`
#. :code:`sed -i -e 's/UNL1/LIG /g' lig.mol2` 
#. renumber atom using python script from Gemini (Not strictly needed)
#. :code:`perl sort_mol2_bonds.pl lig.mol2 lig_sorted.mol2`
#. Upload to CGenFF
#. run
#. Download :code:`.str` from CGenFF
#. Add :code:`* For use with CGenFF version 5.0` on top of :code:`.str`
#. :code:`python3 cgenff_charmm2gmx_py3_nx2.py LIG ligand_sorted.mol2 ligand_sorted.str charmm36-feb2026_cgenff-5.0.ff`