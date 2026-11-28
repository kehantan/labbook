propka structure 
====

* PDB2PQR server 
* CHARMM ff
* CHARMM naming will rename protonated residues, HSD, HIE, etc.
* Internal naming scheme will retain standard naming HIS, CYS, etc. 
* Problem arises when trying to parse these structure into GROMACS 
* **Crystal structure:** use :code:`-ignh` and :code:`pdb2gmx` will protonate everything. 
* **CHARMM naming:** can use :code:`-ignh`, because GMX will protonate according to the name, HID, HIE, HIP, etc. But need to rename H atoms
* **Internal naming: ** cannot use :code:`-ignh`, because GMX will protonate everything since GMX dont know which site to protonate, unless set interactively, defied the purpose of doing propka. 
* Therefore, depending situation, most of the time there is no point pairing propka structure with :code:`-ignh` 
* pqr downloaded from PDB2PQR does not have atom type, which will cause problems in some software if they need the information to determine the element of the atom. can convert to pdb using obabel

**Workflow** 

*PDB*

#. Remove water, ions, HETATM, and alt loc of residues in pymol 
#. save as 'pdb_clean.pdb' in pymol

*propka*

#. upload :code:`pdb_clean.pdb` to propka
#. charmmff + charmm naming scheme, retain/add chain id
#. set pH to 7.4. HIS51 protonation is different between pH 7.0 and 7.4
#. run  
#. download :code:`.pqr`
#. cp :code:`propka.pqr propka.pdb`
#. change :code:`TER` to corresponding residue name
#. change H <- Not sure if this is still needed. Not required if use charmm36-feb2026_cgenff-5.0.ff
#. :cdoe:`pdb2gmx -f propka.pdb` and proceed as usual 