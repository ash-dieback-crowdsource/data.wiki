<h3>
    Contributors
</h3>
<p>
    Christine Sambles and David Studholme. University of Exeter, Devon.
</p>
<h3>
    Introduction
</h3>
<p>
    To identify the extent of genetic variation in the sequenced samples, we undertook variant analysis from seven isolates (KW1, FERA 105, FERA 232, FERA 233,
    FERA 88, FERA 93 &amp; FERA 94), two fruiting body samples (MFB1 &amp; PFB1) and four mixed material samples (HP1, UB1, AT1 and AT2).
</p>
<h3>
</h3>
<h3>
    Materials
</h3>
<p>
    <strong>Raw reads:</strong>
</p>
<p>
    <em>C. fraxinea</em>
    :<em> </em>
    <a href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/chalara_fraxinea/Kenninghall_wood_KW1/reads/RNAseq/read_set_1/reads.txt">
        KW1
    </a>
</p>
<p>
    Fruiting bodies:
    <a href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/h_pseudoalbidus/Mature_fruiting_body/reads/RNAseq/read_set_1/reads.txt">
        MFB1
    </a>
    ,
    <a
        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/h_pseudoalbidus/Primordial_fruiting_body/reads/RNAseq/read_set_1/reads.txt"
    >
        PFB1
    </a>
</p>
<p>
Mixed material:<a href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/mixed_material/ashwellthorpe_AT1/reads/RNA_seq/reads">AT1</a>,    <a href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/mixed_material/ashwellthorpe_AT2/reads/RNA_seq/reads">AT2</a>,
    <a
        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/mixed_material/Upton_broad_and_Marshes_UB1/reads/RNAseq/read_set_1/reads.txt"
    >
        Upton
    </a>
    ,
    <a href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/mixed_material/Holt_Country_Park_HP1/reads/RNAseq/read_set_1/reads.txt">
        Holt
    </a>
</p>
<p>
    <strong>Genome assembly</strong>
</p>
<p>
    <em>C. fraxinea</em>
    scaffolds:<em> </em>
    <a
        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/chalara_fraxinea/Kenninghall_wood_KW1/assemblies/gDNA/KW1_assembly_version1/Chalara_fraxinea_TGAC_s1v1_scaffolds.fa"
    >
        KW1
    </a>
</p>
<h3>
</h3>
<h3>
    Methods
</h3>
<p>
    Qualities of raw reads from the thirteen samples were assessed with <a href="http://www.bioinformatics.babraham.ac.uk/projects/fastqc/">FASTQC</a>.
    Adapter- and quality- trimming was performed with <a href="http://www.bioinformatics.babraham.ac.uk/projects/trim_galore/">Trim galore</a>, a wrapper
    script using FASTQC and cutadapt (phred cutoff:20, error rate:0.1, adapter overlap: 1bp, min. length: 20bp, paired read length cut-off: 35bp). FASTQC was
    automatically run on all trimmed files to confirm trimmed read quality. Raw and trimmed metrics and GC content of raw reads can be seen in Table 1.
</p>
<p>
    Trimmed reads were aligned to the
    <a
        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/chalara_fraxinea/Kenninghall_wood_KW1/assemblies/gDNA/KW1_assembly_version1/Chalara_fraxinea_TGAC_s1v1_scaffolds.fa"
    >
        pre-assembled KW1 genome from OADB
    </a>
    using the splice-aware aligner Tophat (<a href="#_ENREF_5" title="Trapnell, 2009 #6">Trapnell, et al., 2009</a>). The resulting assembly BAM file was used
    to create a pileup file using MPILEUP from <a href="http://samtools.sourceforge.net/mpileup.shtml">Samtools</a>.
</p>
<p>
    The variant detection software, VarScan2 pileup2snp (or mpileup2snp) was used ( --p-value 0.05 --min-coverage 10 --output-vcf -min-var-freq 0.95) to call
    SNPs (<a href="#_ENREF_2" title="Koboldt, 2012 #7">Koboldt, et al., 2012</a>). The numbers of SNPs were normalised to the number of bases with &gt;=10X
    coverage to take into account the different depths of sequencing.
</p>
<h3>
</h3>
<h3>
    Results
</h3>
<p>
    The Fera samples contain fewer sequencing reads compared to the fruiting body samples, mixed material samples and KW1 (Table 1). Sample KW1 covers 32% of
    the genome positions with a coverage of &gt;=10X compared to between 0.17-0.27% for the Fera samples. The remaining samples range from 13% (AT1) to 32%
    (Upton) (Table 1). This suggests that limited SNP calling is possible in the Fera samples. The KW1 genome assembly has a size of 65Mb and
    <a
        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/chalara_fraxinea/Kenninghall_wood_KW1/assemblies/RNAseq/KW1_mycelia_RNAseq_Trinity.fasta"
    >
        transcriptome assembly
    </a>
    has a size of ~35Mb suggesting that spliced transcripts represent 55% of the genome size.
</p>
<table border="1" cellpadding="0" cellspacing="0" width="616">
    <tbody>
        <tr>
            <td width="205">
                <p align="center">
                    <strong>Sample</strong>
                </p>
            </td>
            <td width="102">
                <p align="center">
                    <strong>Sample type</strong>
                </p>
            </td>
            <td width="90">
                <p align="center">
                    <strong>Raw reads x2</strong>
                </p>
            </td>
            <td width="47">
                <p align="center">
                    <strong>GC%</strong>
                </p>
            </td>
            <td width="81">
                <p align="center">
                    <strong>Filtered x2</strong>
                </p>
            </td>
            <td width="90">
                <p align="center">
                    <strong>% 10X KW1 genome positions covered</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td valign="top" width="205">
                <p>
                    <strong>KW1</strong>
                </p>
            </td>
            <td valign="top" width="102">
                <p align="center">
                    <em>C. fraxinea</em>
                </p>
            </td>
            <td valign="top" width="90">
                <p align="right">
                    41,036,951
                </p>
            </td>
            <td valign="top" width="47">
                <p align="center">
                    49
                </p>
            </td>
            <td valign="top" width="81">
                <p align="right">
                    38,594,279
                </p>
            </td>
            <td valign="top" width="90">
                <p align="center">
                    32%
                </p>
            </td>
        </tr>
        <tr>
            <td valign="top" width="205">
                <p>
                    <strong>FERA 105</strong>
                </p>
            </td>
            <td valign="top" width="102">
                <p align="center">
                    <em>C. fraxinea</em>
                </p>
            </td>
            <td valign="top" width="90">
                <p align="right">
                    1,442,015
                </p>
            </td>
            <td valign="top" width="47">
                <p align="center">
                    48
                </p>
            </td>
            <td valign="top" width="81">
                <p align="right">
                    1,440,015
                </p>
            </td>
            <td valign="top" width="90">
                <p align="center">
                    0.26%
                </p>
            </td>
        </tr>
        <tr>
            <td valign="top" width="205">
                <p>
                    <strong>FERA 88</strong>
                </p>
            </td>
            <td valign="top" width="102">
                <p align="center">
                    <em>C. fraxinea</em>
                </p>
            </td>
            <td valign="top" width="90">
                <p align="right">
                    1,731,461
                </p>
            </td>
            <td valign="top" width="47">
                <p align="center">
                    47
                </p>
            </td>
            <td valign="top" width="81">
                <p align="right">
                    1,729,869
                </p>
            </td>
            <td valign="top" width="90">
                <p align="center">
                    0.20%
                </p>
            </td>
        </tr>
        <tr>
            <td valign="top" width="205">
                <p>
                    <strong>FERA 93</strong>
                </p>
            </td>
            <td valign="top" width="102">
                <p align="center">
                    <em>C. fraxinea</em>
                </p>
            </td>
            <td valign="top" width="90">
                <p align="right">
                    1,355,421
                </p>
            </td>
            <td valign="top" width="47">
                <p align="center">
                    47
                </p>
            </td>
            <td valign="top" width="81">
                <p align="right">
                    1,353,849
                </p>
            </td>
            <td valign="top" width="90">
                <p align="center">
                    0.24%
                </p>
            </td>
        </tr>
        <tr>
            <td valign="top" width="205">
                <p>
                    <strong>FERA 94</strong>
                </p>
            </td>
            <td valign="top" width="102">
                <p align="center">
                    <em>C. fraxinea</em>
                </p>
            </td>
            <td valign="top" width="90">
                <p align="right">
                    1,642,453
                </p>
            </td>
            <td valign="top" width="47">
                <p align="center">
                    47
                </p>
            </td>
            <td valign="top" width="81">
                <p align="right">
                    1,639,096
                </p>
            </td>
            <td valign="top" width="90">
                <p align="center">
                    0.17%
                </p>
            </td>
        </tr>
        <tr>
            <td valign="top" width="205">
                <p>
                    <strong>FERA 232</strong>
                </p>
            </td>
            <td valign="top" width="102">
                <p align="center">
                    <em>C. fraxinea</em>
                </p>
            </td>
            <td valign="top" width="90">
                <p align="right">
                    1,919,713
                </p>
            </td>
            <td valign="top" width="47">
                <p align="center">
                    48
                </p>
            </td>
            <td valign="top" width="81">
                <p align="right">
                    1,918,416
                </p>
            </td>
            <td valign="top" width="90">
                <p align="center">
                    0.27%
                </p>
            </td>
        </tr>
        <tr>
            <td valign="top" width="205">
                <p>
                    <strong>FERA 233</strong>
                </p>
            </td>
            <td valign="top" width="102">
                <p align="center">
                    <em>C. fraxinea</em>
                </p>
            </td>
            <td valign="top" width="90">
                <p align="right">
                    1,838,409
                </p>
            </td>
            <td valign="top" width="47">
                <p align="center">
                    47
                </p>
            </td>
            <td valign="top" width="81">
                <p align="right">
                    1,837,097
                </p>
            </td>
            <td valign="top" width="90">
                <p align="center">
                    0.26%
                </p>
            </td>
        </tr>
        <tr>
            <td valign="top" width="205">
                <p>
                    <strong>Mature fruiting body (MFB1)</strong>
                </p>
            </td>
            <td valign="top" width="102">
                <p align="center">
                    <em>C. fraxinea</em>
                </p>
            </td>
            <td valign="top" width="90">
                <p align="right">
                    15,033,876
                </p>
            </td>
            <td valign="top" width="47">
                <p align="center">
                    49
                </p>
            </td>
            <td valign="top" width="81">
                <p align="right">
                    14,524,487
                </p>
            </td>
            <td valign="top" width="90">
                <p align="center">
                    27%
                </p>
            </td>
        </tr>
        <tr>
            <td valign="top" width="205">
                <p>
                    <strong>Primordial fruiting body (PFB1)</strong>
                </p>
            </td>
            <td valign="top" width="102">
                <p align="center">
                    <em>C. fraxinea</em>
                </p>
            </td>
            <td valign="top" width="90">
                <p align="right">
                    7,298,316
                </p>
            </td>
            <td valign="top" width="47">
                <p align="center">
                    49
                </p>
            </td>
            <td valign="top" width="81">
                <p align="right">
                    7,187,891
                </p>
            </td>
            <td valign="top" width="90">
                <p align="center">
                    16%
                </p>
            </td>
        </tr>
        <tr>
            <td valign="top" width="205">
                <p>
                    <strong>AT1</strong>
                </p>
            </td>
            <td valign="top" width="102">
                <p align="center">
                    Mixed material
                </p>
            </td>
            <td valign="top" width="90">
                <p align="right">
                    31,059,879
                </p>
            </td>
            <td valign="top" width="47">
                <p align="center">
                    48
                </p>
            </td>
            <td valign="bottom" width="81">
                <p align="right">
                    30,388,033
                </p>
            </td>
            <td valign="top" width="90">
                <p align="center">
                    29%
                </p>
            </td>
        </tr>
        <tr>
            <td valign="top" width="205">
                <p>
                    <strong>AT2</strong>
                </p>
            </td>
            <td valign="top" width="102">
                <p align="center">
                    Mixed material
                </p>
            </td>
            <td valign="top" width="90">
                <p align="right">
                    23,096,021
                </p>
            </td>
            <td valign="top" width="47">
                <p align="center">
                    44
                </p>
            </td>
            <td valign="top" width="81">
                <p align="right">
                    21,924,824
                </p>
            </td>
            <td valign="top" width="90">
                <p align="center">
                    13%
                </p>
            </td>
        </tr>
        <tr>
            <td valign="top" width="205">
                <p>
                    <strong>Holt</strong>
                </p>
            </td>
            <td valign="top" width="102">
                <p align="center">
                    Mixed material
                </p>
            </td>
            <td valign="top" width="90">
                <p align="right">
                    36,960,651
                </p>
            </td>
            <td valign="top" width="47">
                <p align="center">
                    49
                </p>
            </td>
            <td valign="top" width="81">
                <p align="right">
                    36.231.834
                </p>
            </td>
            <td valign="top" width="90">
                <p align="center">
                    21%
                </p>
            </td>
        </tr>
        <tr>
            <td valign="top" width="205">
                <p>
                    <strong>Upton</strong>
                </p>
            </td>
            <td valign="top" width="102">
                <p align="center">
                    Mixed material
                </p>
            </td>
            <td valign="top" width="90">
                <p align="right">
                    43,099,662
                </p>
            </td>
            <td valign="top" width="47">
                <p align="center">
                    48
                </p>
            </td>
            <td valign="top" width="81">
                <p align="right">
                    41,367,071
                </p>
            </td>
            <td valign="top" width="90">
                <p align="center">
                    32%
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    Table 1: Read number pre- and post-filtering, G+C content of raw data and percentage of KW1 genome positions covered at a depth of &gt;=10X.
</p>
<p>
    SNP calling using VarScan revealed a high level of genetic variation between the samples (Table 2). The mature fruiting body (MFB1) and primordial fruiting
    body (PFB1) samples showed a high level of variation (~16,000 SNPs) when aligned to the KW1 genome. Samples AT1 (~6,000), AT2 (~3,000), Holt (~14,000) and
    Upton (~12,000) also suggested a high level of genetic variation although this could be due to the alignment of non-<em>Chalara</em> reads present in the
    mixed sample, which have a high degree of similarity to regions of the <em>C. fraxinea</em> genome. This highlights the importance of the availability of multiple genomes due to such high levels of genetic variation.
</p>
<div align="center">
    <table border="1" cellpadding="0" cellspacing="0" width="439">
        <tbody>
            <tr>
                <td width="90">
                    <p>
                        <strong>Sample</strong>
                    </p>
                </td>
                <td valign="top" width="80">
                    <p>
                        <strong>Sample type</strong>
                    </p>
                </td>
                <td width="122">
                    <p>
                        <strong># Unambiguous bases</strong>
                    </p>
                </td>
                <td width="73">
                    <p>
                        <strong># SNPs</strong>
                    </p>
                </td>
                <td width="75">
                    <p>
                        <strong>VarScan Total</strong>
                    </p>
                </td>
            </tr>
            <tr>
                <td valign="top" width="90">
                    <p align="center">
                        <strong>KW1<sup>1</sup></strong>
                    </p>
                </td>
                <td valign="top" width="80">
                    <p align="center">
                        <em>C. fraxinea</em>
                    </p>
                </td>
                <td valign="top" width="122">
                    <p align="center">
                        <strong>19,974,663</strong>
                    </p>
                </td>
                <td width="73">
                    <p align="center">
                        <strong>59</strong>
                    </p>
                </td>
                <td valign="top" width="75">
                    <p align="center">
                        <strong>NA</strong>
                    </p>
                </td>
            </tr>
            <tr>
                <td valign="top" width="90">
                    <p align="center">
                        <strong>FERA 88</strong>
                    </p>
                </td>
                <td valign="top" width="80">
                    <p align="center">
                        <em>C. fraxinea</em>
                    </p>
                </td>
                <td valign="top" width="122">
                    <p align="center">
                        167,378
                    </p>
                </td>
                <td width="73">
                    <p align="center">
                        40
                    </p>
                </td>
                <td rowspan="6" width="75">
                    <p align="center">
                        <strong>204</strong>
                    </p>
                </td>
            </tr>
            <tr>
                <td valign="top" width="90">
                    <p align="center">
                        <strong>FERA 93</strong>
                    </p>
                </td>
                <td valign="top" width="80">
                    <p align="center">
                        <em>C. fraxinea</em>
                    </p>
                </td>
                <td valign="top" width="122">
                    <p align="center">
                        127,827
                    </p>
                </td>
                <td width="73">
                    <p align="center">
                        20
                    </p>
                </td>
            </tr>
            <tr>
                <td valign="top" width="90">
                    <p align="center">
                        <strong>FERA 94</strong>
                    </p>
                </td>
                <td valign="top" width="80">
                    <p align="center">
                        <em>C. fraxinea</em>
                    </p>
                </td>
                <td valign="top" width="122">
                    <p align="center">
                        150,981
                    </p>
                </td>
                <td width="73">
                    <p align="center">
                        47
                    </p>
                </td>
            </tr>
            <tr>
                <td valign="top" width="90">
                    <p align="center">
                        <strong>FERA 105</strong>
                    </p>
                </td>
                <td valign="top" width="80">
                    <p align="center">
                        <em>C. fraxinea</em>
                    </p>
                </td>
                <td valign="top" width="122">
                    <p align="center">
                        104,667
                    </p>
                </td>
                <td width="73">
                    <p align="center">
                        22
                    </p>
                </td>
            </tr>
            <tr>
                <td valign="top" width="90">
                    <p align="center">
                        <strong>FERA 232</strong>
                    </p>
                </td>
                <td valign="top" width="80">
                    <p align="center">
                        <em>C. fraxinea</em>
                    </p>
                </td>
                <td valign="top" width="122">
                    <p align="center">
                        169,295
                    </p>
                </td>
                <td width="73">
                    <p align="center">
                        53
                    </p>
                </td>
            </tr>
            <tr>
                <td valign="top" width="90">
                    <p align="center">
                        <strong>FERA 233</strong>
                    </p>
                </td>
                <td valign="top" width="80">
                    <p align="center">
                        <em>C. fraxinea</em>
                    </p>
                </td>
                <td valign="top" width="122">
                    <p align="center">
                        165,989
                    </p>
                </td>
                <td width="73">
                    <p align="center">
                        35
                    </p>
                </td>
            </tr>
            <tr>
                <td valign="top" width="90">
                    <p align="center">
                        <strong>MFB1</strong>
                    </p>
                </td>
                <td valign="top" width="80">
                    <p align="center">
                        <em>C. fraxinea</em>
                    </p>
                </td>
                <td valign="top" width="122">
                    <p align="center">
                        16,519,209
                    </p>
                </td>
                <td valign="top" width="73">
                    <p align="center">
                        11,852
                    </p>
                </td>
                <td rowspan="2" width="75">
                    <p align="center">
                        <strong>16,396</strong>
                    </p>
                </td>
            </tr>
            <tr>
                <td valign="top" width="90">
                    <p align="center">
                        <strong>PFB1</strong>
                    </p>
                </td>
                <td valign="top" width="80">
                    <p align="center">
                        <em>C. fraxinea</em>
                    </p>
                </td>
                <td valign="top" width="122">
                    <p align="center">
                        9,869,668
                    </p>
                </td>
                <td valign="top" width="73">
                    <p align="center">
                        9,545
                    </p>
                </td>
            </tr>
            <tr>
                <td valign="top" width="90">
                    <p align="center">
                        <strong>AT1<sup>2</sup></strong>
                    </p>
                </td>
                <td valign="top" width="80">
                    <p align="center">
                        Mixed material
                    </p>
                </td>
                <td valign="top" width="122">
                    <p align="center">
                        18,108,777
                    </p>
                </td>
                <td valign="top" width="73">
                    <p align="center">
                        6,029
                    </p>
                </td>
                <td rowspan="4" width="75">
                    <p align="center">
                        NA
                    </p>
                </td>
            </tr>
            <tr>
                <td valign="top" width="90">
                    <p align="center">
                        <strong>AT2<sup>2</sup></strong>
                    </p>
                </td>
                <td valign="top" width="80">
                    <p align="center">
                        Mixed material
                    </p>
                </td>
                <td valign="top" width="122">
                    <p align="center">
                        8,016,701
                    </p>
                </td>
                <td valign="top" width="73">
                    <p align="center">
                        3,138
                    </p>
                </td>
            </tr>
            <tr>
                <td valign="top" width="90">
                    <p align="center">
                        <strong>Holt</strong>
                    </p>
                </td>
                <td valign="top" width="80">
                    <p align="center">
                        Mixed material
                    </p>
                </td>
                <td valign="top" width="122">
                    <p align="center">
                        12,975,549
                    </p>
                </td>
                <td valign="top" width="73">
                    <p align="center">
                        13,654
                    </p>
                </td>
            </tr>
            <tr>
                <td valign="top" width="90">
                    <p align="center">
                        <strong>Upton</strong>
                    </p>
                </td>
                <td valign="top" width="80">
                    <p align="center">
                        Mixed material
                    </p>
                </td>
                <td valign="top" width="122">
                    <p align="center">
                        19,789,944
                    </p>
                </td>
                <td valign="top" width="73">
                    <p align="center">
                        12,259
                    </p>
                </td>
            </tr>
        </tbody>
    </table>
</div>
<p>
Table 2: VarScan SNP calling of <em>C. fraxinea</em> isolates, fruiting body and mixed material samples. <sup>1</sup>MAT1-1 mating type; <sup>2</sup>MAT1-2 mating type; UAP: unambiguous positions.
</p>
<p>
    We identified respectively 40, 20, 47, 22, 53, 35 single-nucleotide differences (10X coverage, 95% consensus) for samples FERA88, FERA93, FERA94, FERA105,
    FERA232, FERA233 when compared to the KW1 genome. In total, 204 unique SNPs were identified in the FERA samples when multi-sample calling was used.
    P-values were calculated using a Fisher's Exact Test on the read counts supporting reference and variant alleles. Of the 204 SNPs, 165 were located within
    an annotated gene, 155 of these within annotated exons. These 155 SNPs were distributed across 70 genes which are we are currently annotating (BLAST &amp;
    PFAM).
</p>
<p>
One of these genes (CHAFR746836.1.1_0031990) has a sequence that is similar (62% identity) to cerato-platanin from the basidiomycete    <em>Trametes versicolor</em> (GenBank: EIW62259.1) and was first identified in the ascomycete, <em>Ceratocystis fimbriata</em>, the causal agent of “canker
stain disease” in <em>Platanus x acerifolia</em> in Europe (<a href="#_ENREF_3" title="Pazzagli, 1999 #70">Pazzagli, et al., 1999</a>;    <a href="#_ENREF_4" title="Pazzagli, 2006 #69">Pazzagli, et al., 2006</a>). It belongs to a family of cerato-platanin phytotoxic proteins which are found
in the cell wall of the fungus (<a href="#_ENREF_1" title="Boddi, 2004 #71">Boddi, et al., 2004</a>) and are involved in the host-pathogen interaction (    <a href="#_ENREF_3" title="Pazzagli, 1999 #70">Pazzagli, et al., 1999</a>). Six SNPs were identified in this protein. All the FERA samples except FERA88
    and FERA105 differ from KW1 at all six SNPs; FERA 88 and FERA105 are identical to KW1 at all six SNPs (Fig 1). At these six SNPs, the primordial fruiting
    body sample resembles FERA 105 and FERA 88 and differs from FERA 90, FERA 232, FERA233, FERA 94 and the mature fruiting body sample. These two fruiting
    body samples originate from different sources. In the mature fruiting body sample, which is likely to contain both dikaryotic hyphae and haploid
    ascospores, all 6 SNPs appear to be heterokaryotic. In all other samples the SNPs are homokaryotic/homozygous.
</p>

[Fig 1](http://figshare.com/articles/IGV_view_of_putative_cerato_platanin_gene_in_C_fraxinea_/807685): IGV view of putative cerato-platanin gene in <em>C. fraxinea</em>. The six SNPs called by VarScan are shown in the top track. The next four tracks
    show the homokaryotic/homozygous SNPs which are the same in FERA93, FERA232, FERA233 and FERA94, the sixth track shows possible heterokaryotic SNPs in the
    mature fruiting body (MFB1) and the last three tracks show that the homokaryotic/homozygous SNPs which resemble the KW1 genome sequence are also present in
    FERA88, FERA105 and the primordial fruiting body (PFB1).

<p>
    Normalisation of the identified SNPs shows that the highest variation occurs in fruiting body samples, Holt and Upton when compared to the KW1 genome (Fig
    1). Further analysis is required to understand the significance of this difference in variation and whether the Upton and Holt variation is due to the
    presence of other fungi, such as <em>Phytothphora</em> sp. and <em>Togninia</em> sp. in the mixed samples interfering with the SNP calling.
</p>

[Fig 2](http://figshare.com/articles/Normalised_number_of_SNPs_in_C_fraxinea_against_bases_with_10X_/807683): Normalised number of SNPs against bases with &gt;=10X .

<h3>
    References
</h3>
<p>
    <a name="_ENREF_1">
        Boddi, S.<em>, et al.</em> (2004) Cerato-platanin protein is located in the cell walls of ascospores, conidia and hyphae of Ceratocystis fimbriata f.
        sp. platani, <em>FEMS Microbiology Letters</em>, <strong>233</strong>, 341-346.
    </a>
</p>
<p>
    <a name="_ENREF_2">
Koboldt, D.C.<em>, et al.</em> (2012) VarScan 2: somatic mutation and copy number alteration discovery in cancer by exome sequencing.,        <em>Genome research</em>, <strong>22</strong>, 568-576.
    </a>
</p>
<p>
    <a name="_ENREF_3">
        Pazzagli, L.<em>, et al.</em> (1999) Purification, characterization, and amino acid sequence of cerato-platanin, a new phytotoxic protein from
        Ceratocystis fimbriata f. sp. platani., <em>The Journal of biological chemistry</em>, <strong>274</strong>, 24959-24964.
    </a>
</p>
<p>
    <a name="_ENREF_4">
Pazzagli, L.<em>, et al.</em> (2006) Cerato-platanin, the first member of a new fungal protein family: cloning, expression, and characterization.,        <em>Cell biochemistry and biophysics</em>, <strong>44</strong>, 512-521.
    </a>
</p>
<p>
    <a name="_ENREF_5">
Trapnell, C., Pachter, L. and Salzberg, S.L. (2009) TopHat: discovering splice junctions with RNA-Seq., <em>Bioinformatics (Oxford, England)</em>,        <strong>25</strong>, 1105-1111.
    </a>
</p>
