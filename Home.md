Welcome to the TOPAS wiki!

# VCF Processing Modules
## GenConS
GenConS reads a FASTA reference and a
corresponding GATK Unified Genotyper VCF file **(one sample!)** of which a consensus sequence is created. Before calling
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
#### Usage
    java -jar TOPAS.jar GenConS
Does invoke the **GenConS** module. It prints:

    TOPAS - TOolkit for Processing and Annotation of Sequence data
    No input SNP vcf file specified. Use '-snps snps.vcf'.
    Please specify the output file using '-o output.fna'.
    Please specify the reference fasta file using '-ref ref.fasta'.
These are all the required parameters. For an overview of all possible parameters enter

    java -jar TOPAS.jar GenConS -?
Overview:

    -snps                   <snp.vcf>           [REQUIRED] input snps.vcf file
    -o                      <output file>       [REQUIRED] the output path of the consensus fasta file
    -ref                    <ref.fasta>         [REQUIRED] the reference fasta file
    -indels                 <indels.vcf>        [OPTIONAL] input indels.vcf file
    -fai                    <reference.fna.fai> [OPTIONAL] The path to the fasta index of the reference genome.
    -consensus_ratio        <double>            [OPTIONAL] The minimum percentage of reads of a base in relation to all other bases, so that this base is called for the consensus sequence. DEFAULT: 0.75.
    -major_allele_coverage  <integer>           [OPTIONAL] The minimum number of reads that are required declaring a base as a part of the consensus sequence. DEFAULT: 5.
    -total_coverage         <integer>           [OPTIONAL] The minimum total number of reads that are required making a consensus call of bases in the vcf file. DEFAULT: Not Set.
    -punishment_ratio       <double>            [OPTIONAL] The ratio which the coverage of a base exchange from C/G to T/A is multiplied with. DEFAULT: 0.8.
    -name                   <string>            [OPTIONAL] A name (e.g. of sample) appearing in all FASTA headers.
    -suppress_warn                              [OPTIONAL] If this option is set, all warnings are suppressed.
    -vcf_out                <out.vcf>           [OPTIONAL] Additional output in vcf format.

#### Example
    java -jar TOPAS.jar GenConS -snps mummy_300BC_8239_mt_snps.vcf -ref mt_human.fa -consensus_ratio 0.66 -punishment_ratio 0.75

Here want to generate a consensus sequence from a mummy mitochondrion using SNPs only. We also enter the corresponding reference FASTA file. Furthermore, we enter a consensus ratio of 0.66. This means that the major allele is called if its coverage fraction reaches at least 66% of the total coverage observed at the current position. Furthermore, we punish positions' coverages having the classical punishment pattern with a value of 0.75.