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
In order to check their species composition, we performed a metagenomic analysis on several datasets that had been generated from samples described as <em>Fraxinus excelsior</em>,<em>Chalara fraxinea</em> or as mixed infected material. We used MEGAN (v4, MEtaGenome Analyzer (    <a href="#_ENREF_3" title="Huson, 2011 #4">Huson, et al., 2011</a>)) and the assembled transcripts from <em>F. excelsior</em> and <em>C. fraxinea </em>to
    identify the taxonomic groups to which uninfected sample transcripts are allocated, to use as a reference database for binning. We identified many
    transcripts specific to the infected samples (not in uninfected <em>Fraxinus</em>) that fell outside of the <em>Chalara</em> and <em>Fraxinus</em> bins;
    these may indicate additional microbial species present during infection. These might include species acting synergistically with <em>C. fraxinea</em>
    during infection or opportunists present as a secondary consequence of infection. The uninfected <em>F. excelsior</em> sample identifies species that are
    part of the ‘normal’ or ‘healthy’ tree microbiota and could therefore be excluded from the list of infection-related species.
</p>
<h3>
    Material
</h3>
<p>
    <strong>Transcriptome assemblies:</strong>
</p>
<p>
    <em>F. excelsior:</em>
    <a href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/fraxinus_excelsior/Ashwellthorpe_ATU1/assemblies/ATU1_Trinity.fasta">
        ATU1
    </a>
</p>
<p>
    <em>C. fraxinea: </em>
    <a
        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/chalara_fraxinea/Kenninghall_wood_KW1/assemblies/RNAseq/KW1_mycelia_RNAseq_Trinity.fasta"
    >
        KW1
    </a>
</p>
<p>
    Mixed material:
    <a href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/mixed_material/ashwellthorpe_AT1/assemblies/AT1_Trinity-r2012-10-05.fasta">
        AT1
    </a>
    ,
    <a href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/mixed_material/ashwellthorpe_AT2/assemblies/AT2_trinity_version2.fasta">
        AT2
    </a>
    ,
    <a
        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/mixed_material/Upton_broad_and_Marshes_UB1/assemblies/assembly_upton_broad_and_marshes_ub1_trinity.fasta"
    >
        Upton
    </a>
    ,
    <a
        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/mixed_material/Holt_Country_Park_HP1/assemblies/assembly_holt_country_park_trinity.fasta"
    >
        Holt
    </a>
</p>
<p>
    <strong>BLASTX against GenBank:</strong>
</p>
<p>
    <em>F. excelsior:</em>
    <a href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/fraxinus_excelsior/Ashwellthorpe_ATU1/blasts/ATU1_blastx_genbank/blast.txt">
        ATU1
    </a>
</p>
<p>
    <em>C. fraxinea: </em>
    <a
        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/chalara_fraxinea/Kenninghall_wood_KW1/blasts/kw_blastx_genbank/blast.txt"
    >
        KW1
    </a>
</p>
<p>
Mixed material:
<a href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/mixed_material/ashwellthorpe_AT1/blast/AT1_blastx_genbank/blast.txt">
        AT1
    </a>
    ,
    <a href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/mixed_material/ashwellthorpe_AT2/blast/AT2_blastx_genbank/blast.txt">
        AT2
    </a>
    ,
    <a
        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/mixed_material/Upton_broad_and_Marshes_UB1/blast/upton_blastx_genbank/blast.txt"
    >
        Upton
    </a>
    ,
    <a
        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/mixed_material/Holt_Country_Park_HP1/blast/holt_blastx_genbank/blast.txt"
    >
        Holt
    </a>
</p>
<h3>
    Methods
</h3>
<p>
    We identified sequence similarity between assembled transcripts and GenBank protein sequences using BLASTX; we used as queries the transcripts from
    uninfected <em>F. excelsior</em> (ATU1), a <em>C. fraxinea </em>isolate (KW1) and four mixed material samples (AT1, AT2, Upton and Holt). We loaded the
    output from BLASTX into MEGAN and performed taxonomic binning using a minimum support value of 35, a minimum BLAST score of 50 and only retaining hits whose
    bit scores lie within 10% of the best score. The analyses were normalised, compared and rendered within MEGAN.
</p>
<h3>
    Results
</h3>
<p>
    For each of the six samples, we identified the numbers of transcripts assigned to Helotiales (the order in which <em>C. fraxinea</em> is classified) and to
    Viridiplantae (green plants). The results are summarised in Table 1. Transcripts from the (nominally) <em>C. fraxinea</em> isolate KW1, binned into the
    classes of Dothideomycetes, Eurotiomycetes, Leotiomycetes and Sordariomycetes, which all reside within the subphylum of Pezizomycotina. This result is
    consistent with the sequenced sample being pure <em>Chalara</em>. As expected, all of the bin-able transcripts from the <em>F. excelsior</em> ATU1
    transcripts fell within the Viridiplantae kingdom, specifically within the group of flowering plants (Magnoliophyta).
</p>
<table border="1" cellpadding="0" cellspacing="0">
    <tbody>
        <tr>
            <td rowspan="2" width="88">
                <p align="center">
                    <strong>Sample</strong>
                </p>
            </td>
            <td rowspan="2" width="108">
                <p align="center">
                    <strong>Sample Type</strong>
                </p>
            </td>
            <td colspan="2" width="170">
                <p align="center">
                    <strong>Helotiales</strong>
                </p>
            </td>
            <td colspan="2" width="175">
                <p align="center">
                    <strong>Viridiplantae</strong>
                </p>
            </td>
            <td rowspan="2" width="75">
                <p align="center">
                    <strong>Non H/V Percent</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="85">
                <p align="center">
                    <strong>Normalised transcripts</strong>
                </p>
            </td>
            <td width="85">
                <p align="center">
                    <strong>Percent</strong>
                </p>
            </td>
            <td width="91">
                <p align="center">
                    <strong>Normalised transcripts</strong>
                </p>
            </td>
            <td width="84">
                <p align="center">
                    <strong>Percent</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="88">
                <p align="center">
                    <a name="_Hlk367703473"></a>
                    <a
                        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/fraxinus_excelsior/Ashwellthorpe_ATU1/assemblies/ATU1_Trinity.fasta"
                    >
                        ATU1
                    </a>
                </p>
            </td>
            <td width="108">
                <p align="center">
                    <em>F. excelsior</em>
                </p>
            </td>
            <td width="85">
                <p align="center">
                    0
                </p>
            </td>
            <td width="85">
                <p align="center">
                    0%
                </p>
            </td>
            <td width="91">
                <p align="center">
                    79,438
                </p>
            </td>
            <td width="84">
                <p align="center">
                    79%
                </p>
            </td>
            <td width="75">
                <p align="center">
                    21%
                </p>
            </td>
        </tr>
        <tr>
            <td width="88">
                <p align="center">
                    <a
                        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/chalara_fraxinea/Kenninghall_wood_KW1/assemblies/RNAseq/KW1_mycelia_RNAseq_Trinity.fasta"
                    >
                        KW1
                    </a>
                </p>
            </td>
            <td width="108">
                <p align="center">
                    <em>C. fraxinea</em>
                </p>
            </td>
            <td width="85">
                <p align="center">
                    32,350
                </p>
            </td>
            <td width="85">
                <p align="center">
                    32%
                </p>
            </td>
            <td width="91">
                <p align="center">
                    0
                </p>
            </td>
            <td width="84">
                <p align="center">
                    0%
                </p>
            </td>
            <td width="75">
                <p align="center">
                    68%
                </p>
            </td>
        </tr>
        <tr>
            <td width="88">
                <p align="center">
                    <a
                        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/mixed_material/ashwellthorpe_AT1/assemblies/AT1_Trinity-r2012-10-05.fasta"
                    >
                        AT1
                    </a>
                </p>
            </td>
            <td width="108">
                <p align="center">
                    Mixed material
                </p>
            </td>
            <td width="85">
                <p align="center">
                    15,853
                </p>
            </td>
            <td width="85">
                <p align="center">
                    16%
                </p>
            </td>
            <td width="91">
                <p align="center">
                    47,202
                </p>
            </td>
            <td width="84">
                <p align="center">
                    47%
                </p>
            </td>
            <td width="75">
                <p align="center">
                    37%
                </p>
            </td>
        </tr>
        <tr>
            <td width="88">
                <p align="center">
                    <a
                        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/mixed_material/ashwellthorpe_AT2/assemblies/AT2_trinity_version2.fasta"
                    >
                        AT2
                    </a>
                </p>
            </td>
            <td width="108">
                <p align="center">
                    Mixed material
                </p>
            </td>
            <td width="85">
                <p align="center">
                    8,889
                </p>
            </td>
            <td width="85">
                <p align="center">
                    8.9%
                </p>
            </td>
            <td width="91">
                <p align="center">
                    54,434
                </p>
            </td>
            <td width="84">
                <p align="center">
                    54%
                </p>
            </td>
            <td width="75">
                <p align="center">
                    37%
                </p>
            </td>
        </tr>
        <tr>
            <td width="88">
                <p align="center">
                    <a
                        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/mixed_material/Upton_broad_and_Marshes_UB1/assemblies/assembly_upton_broad_and_marshes_ub1_trinity.fasta"
                    >
                        Upton
                    </a>
                </p>
            </td>
            <td width="108">
                <p align="center">
                    Mixed material
                </p>
            </td>
            <td width="85">
                <p align="center">
                    12,619
                </p>
            </td>
            <td width="85">
                <p align="center">
                    13%
                </p>
            </td>
            <td width="91">
                <p align="center">
                    12,798
                </p>
            </td>
            <td width="84">
                <p align="center">
                    13%
                </p>
            </td>
            <td width="75">
                <p align="center">
                    74%
                </p>
            </td>
        </tr>
        <tr>
            <td width="88">
                <p align="center">
                    <a
                        href="https://github.com/ash-dieback-crowdsource/data/blob/master/ash_dieback/mixed_material/Holt_Country_Park_HP1/assemblies/assembly_holt_country_park_trinity.fasta"
                    >
                        Holt
                    </a>
                </p>
            </td>
            <td width="108">
                <p align="center">
                    Mixed material
                </p>
            </td>
            <td width="85">
                <p align="center">
                    6,588
                </p>
            </td>
            <td width="85">
                <p align="center">
                    6.6%
                </p>
            </td>
            <td width="91">
                <p align="center">
                    31,741
                </p>
            </td>
            <td width="84">
                <p align="center">
                    32%
                </p>
            </td>
            <td width="75">
                <p align="center">
                    61%
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    Table 1: Transcripts binned to Helotiales and Viridiplantae in normalised comparison for each sample.
</p>
<p>
In the data from <strong>Upton</strong> mixed material, 74% of the transcripts were not binned within the Helotiales or Viridiplantae, which is where    <em>C. fraxinea </em>and <em>F. excelsior</em> transcripts are expected to fall, based on the results from pure isolate of <em>C. fraxinea </em>and the
uninfected <em>F. excelsior</em>. In the Upton data, 34% of the total number of transcripts was assigned to Oomycetes; specifically 33% to    <em>Phytophthora</em> spp.. Additionally, 13% are not assigned to any taxon and a further 11% had no significant similarity to proteins in the GenBank database,
    detectable by BLAST. The presence of <em>Phytophthora</em> spp. might be attributed to cross-lane contamination during sequencing, since the Norwich
    laboratory handling the Upton data also work with <em>Phytophthora infestans</em>. A similar contamination had also been reported for Fera samples with
    Maize Chlorotic Mottle Virus (MCMV) and Sugarcane Mosaic Virus (SMV) sequences being present. This is a common problem in Illumina sequencing which has led
    to the incorporation of a taxonomic binning step into sequencing pipelines including at our own sequencing facility at the University of Exeter. These
    contamination issues highlight the importance of confirming the taxonomic distribution of sequence data in addition to quality checks before performing any
    downstream analyses. Once identified, the contaminant reads can be removed from the dataset.
</p>
<p>
    The <strong>Holt</strong> mixed material sample analysis showed 1.5% transcripts binned to <em>Togninia minima</em>, an ascomycete in the order
    Calosphaeriales. <em>T. minima</em> is a pathogen of grapevines and <em>Prunus</em> spp., however, the closely related <em>T. fraxinopennsylvanica</em>
    (anamorph: <em>Phaeoacremonium mortoniae</em>) has been observed in dead vascular tissue of declining ash tree branches (<em>Fraxinus latifolia</em>) in
California (<a href="#_ENREF_1" title="Eskalen, 2005a #67">Eskalen, et al., 2005a</a>;    <a href="#_ENREF_2" title="Eskalen, 2005b #68">Eskalen, et al., 2005b</a>). It may be that <em>T. fraxinopennsylvanica</em> is present in the Holt material
    and that the transcripts were assigned to the species <em>T. minima</em> because that is the most closely related species for which extensive sequence data
    is available. 
</p>
<p>
For the nominally pure sample of <em>C. fraxinea</em> isolate <strong>KW1,</strong> only 32% of transcripts were assigned to Helotiales. However,
    66% of transcripts were assigned to Fungi with 16% not assigned to a taxa and 17% had no significant similarity to proteins in the GenBank BLAST database. This is likely to be due to insufficient sequence data in the GenBank database from <em>Chalara</em> and closely related species.
</p>
[Fig 1](http://figshare.com/articles/Metagenomic_analysis_of_Fraxinus_excelsior_Chalara_fraxinea_and_four_infected_material_samples_AT1_AT2_Upton_and_Holt_/807684): Metagenomic analysis of <em>Fraxinus excelsior</em>, <em>Chalara fraxinea</em> and four infected material samples (AT1, AT2, Upton and Holt).

<p>
Further analysis using alignments to the <em>F. excelsior</em> and <em>C. fraxinea </em>genome will help interpret whether or not other taxa such as<em>Togninia</em> sp., indicated to be present by the MEGAN analysis, are present or whether they are mis-assigned transcripts due to the lack of    <em>Chalara</em>- and <em>Fraxinus</em>-related proteins in the database. <a name="_GoBack"></a>
</p>
<h3>
    References
</h3>
<p>
    <a name="_ENREF_1">
        Eskalen, A., Rooney-Latham, S. and Gubler, W.D. (2005a) First Report of Perithecia of Phaeoacremonium viticola on Grapevine ( Vitis vinifera ) and Ash
        Tree ( Fraxinus latifolia ) in California, <em>Plant Disease</em>, <strong>89</strong>, 686-686.
    </a>
</p>
<p>
    <a name="_ENREF_2">
        Eskalen, A., Rooney-Latham, S. and Gubler, W.D. (2005b) Occurrence of Togninia fraxinopennsylvanica on Esca-Diseased Grapevines ( Vitis vinifera ) and
        Declining Ash Trees ( Fraxinus latifolia ) in California, <em>Plant Disease</em>, <strong>89</strong>, 528-528.
    </a>
</p>
<p>
    <a name="_ENREF_3">
        Huson, D.H.<em>, et al.</em> (2011) Integrative analysis of environmental sequences using MEGAN4., <em>Genome research</em>, <strong>21</strong>,
        1552-1560.
    </a>
</p>
