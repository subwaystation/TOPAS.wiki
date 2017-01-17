Welcome to the TOPAS wiki!

# VCF Processing Modules
## GenConS
GenConS reads a FASTA reference and a
corresponding GATK Unified Genotyper VCF file of which a consensus sequence is created. Before calling
a consensus base it is analysed whether the position has a C at the reference and a T as a variant or a G at the
reference and an A as a variant determining if an aDNA miscoding pattern is present, or not. In the first case,
the coverage of the miscoding base (T or A) is multiplied by a punishment ratio of default value 0.8 in order
to account for possible aDNA damage. In the latter case, the number of reads of each base are left as given.
As a result, the consensus base is the base with the highest coverage at the current position fulfilling the
following (default) criteria: a) At least five reads are covered by the base, and b) the fraction of the reads
containing the base is at least 75%. If any of these requirements are not satisfied, an N is added to the
consensus sequence. All declared ratios and filters are the current standard values implemented in the tool
and can be configured by the user. If available, an additional VCF containing INDELs can be included into
the call evaluation process. The incorporation of INDELs into the consensus sequence as occurs as follows:
An insertion is treated like a non-damaged SNP and extends the consensus sequence. However, when a
6position with a deletion call occurs, the information of the deletion itself (originating from the INDELs file)
and the information of the (possible) SNPs that are within the deletion are taken into account. The coverage
from the reads containing the deletion (unpunished) is then weighed up against the coverage of the
corresponding SNPs. If the SNP win, each SNP position is evaluated as mentioned before. If the deletion
wins, the consensus sequence is shortened according to the deletion. Having no winner at all, all deletion
spanning positions become ‘N’.
The resulting consensus sequence is written in FASTA format.
Furthermore, the tool produces a consensus call file (CCF) giving detailed information of each consensus
call.
#### Example Usage
