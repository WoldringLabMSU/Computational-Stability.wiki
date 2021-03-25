The initial file preparation for ddg_monomer requires "cleaning" and "renumbering" a PDB file. Using the python cleaning script and corresponding command provided, the user produces a fasta file and a cleaned PDB file, indicated by the addition of the Chain ID. In the provided example the files are 1H0T_WT_A.fasta and 1H0T_WT_A.pdb. Although both output files are created after running the command, only the PDB file will be necessary for downstream steps. Check out the exemplar PDB by using this link:

https://github.com/WoldringLabMSU/Computational-Stability/blob/65a6c0c8a65a32a0fd0479003e70b172d248830e/1H0T_WT_A.pdb

Following cleaning, the user must renumber the PDB in the case that positions do not begin with 1 (6th column). It is evident whether this is the case or not when seeing the cleaned file, but some other useful information is retained (12th column) after running the python renumber script and corresponding command provided:

https://github.com/WoldringLabMSU/Computational-Stability/blob/65a6c0c8a65a32a0fd0479003e70b172d248830e/1H0T_WT_Renum.pdb

Once the output file from renumbering is created, and you have recorded the changes to position numbering, you are ready to optimize your resfile/mutfile and begin the steps for high or low resolution ddg_monomer.

