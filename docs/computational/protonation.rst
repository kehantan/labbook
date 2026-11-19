Arginine protonation of ligand
----

* 3u1i ligand contains mixture of ATOM and HETATM, some standard amino acid residue (ariginie, lysine) and some non-standard amino acid residue (modified leucine). Protonation will become an issue when try to identify hbond.  
* Based on visualisation in pymol 

#. obabel cannot to protonate arginie correctly. Should be NH2-C(=NH2)-NH-C-, but get NH2-C(-NH2)=N-C or some weird proton and double bond arrangement. Lysine only get 2 proton. None of the method below can give correct protonation

    * obabel -h 
    * renumber atom -> obabel -h 
    * obabel -p 7.4 
    * renumber atom -> obabel -p 7.4
    * or other combination of sequence of renumber atom, made residue names the same across molecule, protonate with pH in obabel

Current stable and working method:

#. open PDB in pymol. It somehow have to be PDB, if CIF, element column for ARG and LYS won't show up as charged 
#. save ligand structure from pymol in .pdb. If add H now some H will be added and some will not be added, since it is a mixture of ATOM and HETATM.
#. :code:`grep -v ANISOU`
#. :code:`sed -i -e 's/ATOM  /HETATM/g'`
#. renumber all the atoms using pdbtools. If add H after this step backbone double bond will be wrong 
#. protonate in pymol. save as PDB with default settings. 

    * obabel cannot be used to protonate in this step. The atoms will be wrongly placed

#. use obabel only to convert protonated structure to sdf

* Protonate or deprotonate in pymol 
* Only use obabel to convert from pdb to sdf 
* Use this step even just for drawing structure in rdkit. Incorrect structure (like placement of double bond) when viewed in pymol will reflect in rdkit. 

Method 2:

#. wget pdb 
#. grep ' F ' > grep -v ANISOU 
#. Remove unwanted parts like HELIX, REMARKS, etc., leave only ATOM and HETATM
#. obabel -i pdb lig.pdb -o pdbqt -O lig.pdbqt -p 7.4 

* I think the issue is between using CIF and PDB. PDB gives correct protonation state
* obabel will turn non std res into UNK in pdbqt. Just need some effort to map back the atoms
* if use the same method, but obabel -i pdb lig.pdb -o sdf -O lig.sdf -p 7.4 will give correct protonation but wrong double bond on guanidinyl group

Ligand 
----

* Redocked ligand only contains polar H, for consistency, crystal structure hydrogen bond was analysed with the ligand polar H added 
* ODDT can add polar H, but not sure if the protonation state is correct, better protonate and check in pymol before analysed with oddt 
* There are no efficient way of remove polar H, the easiest way is to convert it into pdbqt then convert back to sdf like what was done with the redocked ligand 
* Adding polar H from ligand with no polar H using obabel will result in wrong protonation 

#. wget pdb 
#. grep ' F ' >> ligand.pdb
#. grep -v ANISOU ligand.pdb >> clean.pdb 
#. Remove unwanted parts like HELIX, REMARKS, etc., leave only ATOM and HETATM
#. sed -i -e 's/ATOM  /HETATM/g' clean.pdb
#. obabel -i pdb clean.pdb -o pdb -O clean_H.pdb

* Double bond will be wrong, but since for hydrogen bond analysis only should be ok 