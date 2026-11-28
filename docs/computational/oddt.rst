ODDT
====

* ODDT does not have option to display chain, so have to rely on atom id. Atom ID starts from 0 and unlike residue identifier, would not repeat. It has nothing to do with file format, even input PDB file, there is still no way to obtain the chain ID in ODDT. 
* In PyMOL, atom identifier 'Rank' corresponds to ODDT's atom ID, which starts from 0.
* For hbond, generally rdkit backend is better than ob (which is the default)