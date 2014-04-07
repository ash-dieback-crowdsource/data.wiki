<h2>
    Contributors
</h2>
<p>
    Christine Sambles and David Studholme. University of Exeter, Devon.
</p>
<h3>
</h3>
<h2>
    Introduction
</h2>
<p>
    In order to identify fungal protein-coding genes associated with <em>Fraxinus</em>:<em>Hymenoschyphus</em> <em>in planta</em> interactions, we took an
    orthologue clustering approach. By identifying fungal transcripts that are present in four samples taken from infected ash and removing transcripts that
    are also present in the KW1 isolate could reveal some infection-related transcripts from <em>H. pseudoalbidus</em>. Additionally<em>, F. excelsior</em>
    transcripts present in the infected material and absent from<em> F. excelsior</em> with no signs of infection could identify transcripts involved in the
    plants response to infection by <em>H. pseudoalbidus</em>.
</p>
<h2>
    Material
</h2>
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
    <strong>Output from BLASTX searches against GenBank:</strong>
</p>
<p>
    <em>F. excelsior: </em>
    <a>ATU1</a>
</p>
<p>
    <em>C. fraxinea: </em>
    <a>KW1</a>
</p>
<p>
    Mixed material: <a>AT1</a>, <a>AT2</a>, <a>Upton</a>, <a>Holt</a>
</p>
<h2>
    Methods &amp; Results
</h2>
<p>
    We used MEGAN as previously described (http://oadb.tsl.ac.uk/?p=704), to assign transcripts to taxonomic bins. These transcripts came from four transcript
    assemblies:
</p>
<p>
* 1 <em>H. pseudoalbidus</em> isolate (KW1) and
</p>
<p>
* 4 mixed material (AT1, AT2, Holt &amp; Upton).
</p>
<p>
    This resulted in 36,945 transcripts being allocated to the bin for order<strong> Helotiales</strong>.
</p>
<p>
    The longest open reading frame for each Helotiales-binned transcript (Table 1) was translated into a predicted protein sequence. These protein sequences
    were clustered using OrthoMCL.
</p>
<p>
    Table 1: Numbers of transcripts and percentages of all transcripts for each sample or isolate that were binned to the order Helotiales using MEGAN.
</p>
<table cellpadding="0" cellspacing="0" border="1">
    <tbody>
        <tr>
            <td nowrap="" width="130">
            </td>
            <td nowrap="" width="73">
                <p>
                    <strong>AT1</strong>
                </p>
            </td>
            <td nowrap="" width="83">
                <p>
                    <strong>AT2</strong>
                </p>
            </td>
            <td nowrap="" width="83">
                <p>
                    <strong>Holt</strong>
                </p>
            </td>
            <td nowrap="" width="83">
                <p>
                    <strong>Upton</strong>
                </p>
            </td>
            <td nowrap="" width="83">
                <p>
                    <strong>KW1</strong>
                </p>
            </td>
            <td nowrap="" width="83">
                <p>
                    <strong>ATU1</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td nowrap="" valign="top" width="130">
                <p>
                    <strong>Helotiales</strong>
                </p>
            </td>
            <td nowrap="" valign="top" width="73">
                <p>
                    8,214
                </p>
            </td>
            <td nowrap="" valign="top" width="83">
                <p>
                    7,403
                </p>
            </td>
            <td nowrap="" valign="top" width="83">
                <p>
                    6,930
                </p>
            </td>
            <td nowrap="" valign="top" width="83">
                <p>
                    7,410
                </p>
            </td>
            <td nowrap="" valign="top" width="83">
                <p>
                    6,561
                </p>
            </td>
            <td nowrap="" valign="top" width="83">
                <p>
                    0
                </p>
            </td>
        </tr>
        <tr>
            <td nowrap="" valign="top" width="130">
                <p>
                    <strong>% all transcripts</strong>
                </p>
            </td>
            <td nowrap="" valign="top" width="73">
                <p>
                    15.61%
                </p>
            </td>
            <td nowrap="" valign="top" width="83">
                <p>
                    8.80%
                </p>
            </td>
            <td nowrap="" valign="top" width="83">
                <p>
                    6.44%
                </p>
            </td>
            <td nowrap="" valign="top" width="83">
                <p>
                    12.25%
                </p>
            </td>
            <td nowrap="" valign="top" width="83">
                <p>
                    31.75%
                </p>
            </td>
            <td nowrap="" valign="top" width="83">
                <p>
                    0.00%
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<h4>
    OrthoMCL analysis
</h4>
<p>
    Between 4,548 and 5,551 proteins were clustered from each sample; the number of protein clusters was 6,505 in total. A Venn diagram of the clustered
    proteins can be seen in Figure 1.
</p>

[Fig 1](http://figshare.com/articles/Venn_diagram_of_Helotiales_binned_proteins_from_a_H_pseudoalbidus_isolate_and_samples_from_H_pseudoalbidus_infected_F_excelsior/988716) : Venn diagram of Helotiales-binned proteins clustered with OrthoMCL for one <em>H. pseudoalbidus</em> isolate (KW1) and four mixed material samples
    from <em>H. pseudoalbidus</em> infected <em>F. excelsior</em> (AT1, AT2, Holt and Upton).

<p>
    There was a core set of 3,118 protein clusters from detectable transcripts. A set of 113 protein clusters was identified only in <em>H. pseudoalbidus</em>
    samples that were from infected <em>F. excelsior </em>(AT1, AT2, Holt &amp; Upton) and 33 only identified in KW1, a <em>H. pseudoalbidus</em> isolate.
    These will be referred to as the ‘<em>in planta</em>’ and ‘<em>ex planta</em>’ groups respectively.
</p>
<p>
    The 113 protein clusters found only in <em>H. pseudoalbidus</em> infected <em>F. excelsior</em> (<em>in planta</em>) contained a total of 565 transcripts
    (459 excluding isoforms). We annotated the transcript sequences based on results of BLASTX searches. Additionally the GO, EC, KEGG, PFAM and CAZy
    (Carbohydrate-Active enzymes) databases were used to annotate the full set of 565 transcripts.
</p>
<p>
    GO, EC and KEGG annotation were inferred using annot8r (<a href="#_ENREF_11" title="Schmid, 2008 #11">Schmid and Blaxter 2008</a>), PFAM domains were
identified with Pfam scan (a wrapper script around hmmpfam) and CAZy-family members were annotated using the CAZYmes Analysis Toolkit (CAT) (    <a href="#_ENREF_8" title="Park, 2010 #8">Park, Karpinets et al. 2010</a>).
</p>
<p>
    GO analysis revealed a reduction of growth-related and an increase of cell differentiation and proliferation proteins in infected material (Fig 2).
</p>
[Fig 2](http://figshare.com/articles/Gene_Ontology_GO_analysis_of_the_the_pan_proteome_KW1_AT1_AT2_Upton_Holt_compared_to_in_planta_proteins_/988717) : Gene Ontology (GO) analysis of the the pan-proteome (KW1, AT1, AT2, Upton, Holt) compared to <em>in planta</em> proteins. The <em>in planta</em>
proteins were translated from Helotiales-binned transcripts (MEGAN) and were identified only in <em>H. pseudoalbidus</em> samples that were from infected    <em>F. excelsior </em>(AT1, AT2, Holt &amp; Upton). The pan-proteome proteins were also translated from Helotiales-binned transcripts (MEGAN) and include
    the isolate, KW1.

<p>
    PFAM and CAZy analysis of the 565 transcripts of the pan-proteome resulted in 88 PFAM domains/families and the following CAZy families:
</p>
<p>
* Glycosyl hydrolases family 18 (Pfam: Glyco_hydro_18, PF00704)
</p>
<p>
* Alcohol dehydrogenase GroES-like domain (Pfam: ADH_N, PF08240) &amp; Zinc-binding dehydrogenase (Pfam: ADH_zinc_N, PF00107)
</p>
<p>
* alpha/beta hydrolase fold (Pfam: Abhydrolase_3, PF07859)
</p>
<p>
* Protein of unknown function, a putative transmembrane protein from bacteria. It is likely to be conserved between Mycobacterium species (Pfam: DUF2029,
    PF09594) &amp; PAP2 superfamily (Pfam: PAP2_3, PF14378)
</p>
<p>
* Regulator of chromosome condensation (RCC1) repeat (Pfam: RCC1, PF00415)
</p>
<p>
* Chalcone-flavanone isomerase (Pfam: Chalcone, PF02431)
</p>
<p>
* Myosin head (motor domain) (Pfam: Myosin_head, PF00063) &amp; Chitin synthase (Pfam: Chitin_synth_2, PF03142)RhgB_N|fn3_3|CBM-like.
</p>
<p>
BLASTX hits from the <em>in planta</em> transcripts included putative <strong>CFEM domain-containing protein</strong> (<em>Marssonina brunnea</em>) and    <strong>Galactose mutarotase-like protein</strong> (<em>Glarea lozoyensis</em>). The Galactose mutarotase-like protein is of interest as it is also similar
to rhamnogalacturonate lyase found in <em>Aspergillus</em> spp. and is known to degrade plant cell walls by cleaving the pectin backbone (    <a href="#_ENREF_4" title="de Vries, 2001 #4">de Vries and Visser 2001</a>). Some CFEM-containing proteins are proposed to have important roles in fungal
    pathogenesis (<a href="#_ENREF_6" title="Kulkarni, 2003 #6">Kulkarni, Kelkar et al. 2003</a>).
</p>
<h4>
    Comparisons of Pfam domain content among samples
</h4>
<p>
    PFAM domains and families in the ‘pan-proteome’ of KW1, AT1, AT2, Holt &amp; Upton were identified using the hmmpfam wrapper script, Pfam scan. These were
    compared to the PFAM annotation of the ‘<em>in planta</em>’ group to identify over-representation of specific domains within this group. The domains and
    families in which &gt;80% annotations were present in the ‘<em>in planta</em>’ group when compared to the ‘pan-proteome’ are shown in Table 1.
</p>
<p>
Table 1: Pfam domains and families in which &gt;80% ‘pan-proteome’ annotations were present in the ‘<em>in planta</em>’ group (    <a href="http://pfam.sanger.ac.uk/">http://pfam.sanger.ac.uk/</a>).
</p>
<table cellpadding="0" cellspacing="0" border="1">
    <tbody>
        <tr>
            <td width="133">
                <p>
                    Domain/Family
                </p>
            </td>
            <td width="347">
                <p>
                    Name
                </p>
            </td>
            <td width="113">
                <p>
                    Pfam accession
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>ATP12</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    ATP12 chaperone protein
                </p>
            </td>
            <td width="113">
                <p>
                    PF07542
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>BOP1NT</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    BOP1NT (NUC169) domain
                </p>
            </td>
            <td width="113">
                <p>
                    PF08145
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>iPGM_N</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    BPG-independent PGAM N-terminus
                </p>
            </td>
            <td width="113">
                <p>
                    PF06415
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>CDC37_M</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Cdc37 Hsp90 binding domain
                </p>
            </td>
            <td width="113">
                <p>
                    PF08565
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>CDC37_N</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Cdc37 N terminal kinase binding domain
                </p>
            </td>
            <td width="113">
                <p>
                    PF03234
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>CDC37_C</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Cdc37 C terminal domain
                </p>
            </td>
            <td width="113">
                <p>
                    PF08564
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>Chalcone</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Chalcone-flavanone isomerase
                </p>
            </td>
            <td width="113">
                <p>
                    PF02431
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>Copper-bind</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Copper binding proteins plastocyanin/azurin family
                </p>
            </td>
            <td width="113">
                <p>
                    PF00127
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>Sdh5</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Flavinator of succinate dehydrogenase
                </p>
            </td>
            <td width="113">
                <p>
                    PF03937
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>HD_3</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    HD domain
                </p>
            </td>
            <td width="113">
                <p>
                    PF13023
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>Hpt</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Hpt domain
                </p>
            </td>
            <td width="113">
                <p>
                    PF01627
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>Metalloenzyme</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Metalloenzyme superfamily
                </p>
            </td>
            <td width="113">
                <p>
                    PF01676
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>CENP-I</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Mis6
                </p>
            </td>
            <td width="113">
                <p>
                    PF07778
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>Myosin_tail_1</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Myosin tail
                </p>
            </td>
            <td width="113">
                <p>
                    PF01576
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>TRM</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    N2 N2-dimethylguanosine tRNA methyltransferase
                </p>
            </td>
            <td width="113">
                <p>
                    PF02005
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>Es2</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Nuclear protein Es2
                </p>
            </td>
            <td width="113">
                <p>
                    PF09751
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>Tom37</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Outer mitochondrial membrane transport complex protein
                </p>
            </td>
            <td width="113">
                <p>
                    PF10568
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>PAP2_3</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    PAP2 superfamily
                </p>
            </td>
            <td width="113">
                <p>
                    PF14378
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>PMC2NT</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    PMC2NT (NUC016) domain
                </p>
            </td>
            <td width="113">
                <p>
                    PF08066
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>Porphobil_deam</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Porphobilinogen deaminase dipyromethane cofactor binding domain
                </p>
            </td>
            <td width="113">
                <p>
                    PF01379
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>Porphobil_deam(C)</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Porphobilinogen deaminase C-terminal domain
                </p>
            </td>
            <td width="113">
                <p>
                    PF03900
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>DUF2012</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Protein of unknown function
                </p>
            </td>
            <td width="113">
                <p>
                    PF09430
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>DUF775</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Protein of unknown function
                </p>
            </td>
            <td width="113">
                <p>
                    PF05603
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>Prp31_C</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Prp31 C terminal domain
                </p>
            </td>
            <td width="113">
                <p>
                    PF09785
                </p>
            </td>
        </tr>
        <tr>
            <td width="133">
                <p>
                    <strong>Ribosomal_L32p</strong>
                </p>
            </td>
            <td width="347">
                <p>
                    Ribosomal L32p protein family
                </p>
            </td>
            <td width="113">
                <p>
                    PF01783
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
Several of the Pfam hits struck us as interesting; these are described below. The pairs of numbers in brackets are the number found within the    <em>in planta</em> group / number found in entire ‘pan-proteome’:
</p>
<p>
    <strong>Porphobil_deam</strong>
    and <strong>Porphobil_deamC</strong> (6/6) were found in two AT1 isoforms, AT2, two Holt isoforms and Upton. There were no peptides with this domain in the
Helotiales binned KW1 proteome. Heme-biosynthetic porphobilinogen deaminase protects <em>Aspergillus nidulans</em> from nitrosative stress. In    <em>A. nidulans</em>, a novel NO-tolerant (nitric oxide-tolerant) protein PBG-D (the heme biosynthesis enzyme porphobilinogen deaminase) modulates the
reduction of environmental NO and nitrite by flavohemoglobin (FHB, encoded by fhbA and fhbB)) and nitrite reductase (NiR, encoded by niiA) (    <a href="#_ENREF_13" title="Zhou, 2012 #13">Zhou, Narukami et al. 2012</a>). NO is part of the plant hypersensitive response, a localized programmed cell
    death and conﬁnes pathogen to site of attempted infection (<a href="#_ENREF_7" title="Mur, 2006 #7">Mur, Carver et al. 2006</a>).
</p>
<p>
    Proteins matching the ‘copper binding proteins, plastocyanin/azurin’ family (Pfam: <strong>Copper-bind, PF00127) </strong>(3/3) domain were found in AT1,
    Holt &amp; Upton. OrthoMCL clustered an AT2 protein with them, but the assembled transcript was incomplete at the 5’ end and the PF00127 was therefore not
    present. BLASTX searches indicated an amino acid sequence similarity to cupredoxin from <em>Glarea lozoyensis</em> and HHPred predicts similarity to
    cucumber stellacyanin. Due to the amino acid sequence similarity between the phytocyanins and fungal laccases, this may potentially be a laccase. White-rot
    fungi (e.g. <em>Trametes cinnabarina</em>, <em>Trametes versicolor</em> and <em>Phlebia radiata</em>) are reported to produce laccases which degrade lignin
    (<a href="#_ENREF_12" title="Tuor, 1995 #12">Tuor, Winterhalter et al. 1995</a>; <a href="#_ENREF_5" title="Eggert, 1997 #5">Eggert, Temp et al. 1997</a>)
and laccase-mediated detoxification of phytoalexins generated by the plant defence systems has been observed in <em>Botrytis cinerea</em> (<a href="#_ENREF_9" title="Pezet, 1991 #9">Pezet, Pont et al. 1991</a>; <a href="#_ENREF_10" title="Sbaghi, 1996 #10">Sbaghi, Jeandet et al. 1996</a>;    <a href="#_ENREF_1" title="Adrian, 1998 #1">Adrian, Rajaei et al. 1998</a>; <a href="#_ENREF_2" title="Breuil, 1999 #2">Breuil, Jeandet et al. 1999</a>).
</p>
<p>
    The <strong>Hpt</strong> domain (Pfam: Hpt, PF01627) (5/5) was identified in two AT1 isoforms, AT2, Upton &amp; Holt. The histidine-containing
    phosphotransfer (HPt) domain is a novel protein module with an active histidine residue that mediates phosphotransfer reactions in the two-component
    signalling systems (<a href="#_ENREF_3" title="Catlett, 2003 #3">Catlett, Yoder et al. 2003</a>).
</p>
<p>
    Although below the threshold of 80%, 35.71% (5/14) of the <strong>CFEM</strong> domains identified in the ‘pan-proteome’ of KW1, AT1, AT2, Holt &amp; Upton
    were present in the ‘<em>in planta</em>’ group and none were present in the ‘<em>ex planta</em>’ group. The CFEM domains were distributed across 4
    clusters, only one of which is not present in KW1:
</p>
<p>
    <u>ClusterID</u>
    : Clustered protein present in:
</p>
<p>
    <strong>HELO2454</strong>
    : AT1, AT2, HOLT, UPTON
</p>
<p>
    HELO4337: AT1, AT2, HOLT, UPTON, KW1
</p>
<p>
    HELO5213: AT1, HOLT, UPTON, KW1
</p>
<p>
    HELO5952: AT2, UPTON, KW1
</p>

[Fig 2](http://figshare.com/articles/Phylogenetic_tree_of_H_pseudoalbidus_sequences_from_four_OrthoMCL_clusters_where_at_least_one_sequence_in_the_cluster_contains_a_CFEM_domain_Pfam_PF05730_/988718): Phylogenetic tree of <em>H. pseudoalbidus</em> sequences from four OrthoMCL clusters where at least one sequence in the cluster contains a CFEM domain (Pfam: PF05730)). The names of full-length proteins are shown in black; in grey are names of shorter length proteins from incomplete transcript assembly that lack a CFEM domain but that cluster with CFEM domain sequences due to sequence similarity and inferred orthology. Orthologue clustering was
performed on all translated transcripts binned to the Helotiales using MEGAN from the one <em>H. pseudoalbidus</em> isolate (KW1) and all four    <em>H. pseudoalbidus</em> samples that were from infected <em>F. excelsior </em>(AT1, AT2, Holt &amp; Upton).

<p>
    The 33 clusters (representing 72 peptides) in the <em>ex planta</em> group which were only identified in the isolate KW1 were annotated with PFAM as
    previously described. This resulted in identification of 17 Pfam domains/families (Table 2).
</p>
<p>
    Table 2: Pfam domains/families identified in the <em>ex planta</em> group
</p>
<table cellpadding="0" cellspacing="0" border="1">
    <tbody>
        <tr>
            <td width="140">
                <p>
                    Domain/Family
                </p>
            </td>
            <td width="359">
                <p>
                    Name
                </p>
            </td>
            <td width="118">
                <p>
                    Pfam accession
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>COX1</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    Cytochrome C and Quinol oxidase polypeptide I
                </p>
            </td>
            <td width="118">
                <p>
                    PF00115
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>DASH_Spc34</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    DASH complex subunit Spc34
                </p>
            </td>
            <td width="118">
                <p>
                    PF08657
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>Pentapeptide_4</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    Pentapeptide repeats
                </p>
            </td>
            <td width="118">
                <p>
                    PF13599
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>Vac7</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    Vacuolar segregation subunit 7 P
                </p>
            </td>
            <td width="118">
                <p>
                    PF12751
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>DHQ_synthase</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    3-dehydroquinate synthase
                </p>
            </td>
            <td width="118">
                <p>
                    PF01761
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>LtrA</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    Bacterial low temperature requirement A protein
                </p>
            </td>
            <td width="118">
                <p>
                    PF06772
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>FSH1</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    Serine hydrolase
                </p>
            </td>
            <td width="118">
                <p>
                    PF03959
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>Tyrosinase</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    Common central domain of tyrosinase
                </p>
            </td>
            <td width="118">
                <p>
                    PF00264
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>Glyco_hydro_47</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    Glycosyl hydrolase family 47
                </p>
            </td>
            <td width="118">
                <p>
                    PF01532
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>DUF202</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    Domain of unknown function
                </p>
            </td>
            <td width="118">
                <p>
                    PF02656
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>SET</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    SET domain
                </p>
            </td>
            <td width="118">
                <p>
                    PF00856
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>Abhydrolase_1</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    alpha/beta hydrolase fold
                </p>
            </td>
            <td width="118">
                <p>
                    PF00561
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>adh_short_C2</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    Enoyl-(Acyl carrier protein) reductase
                </p>
            </td>
            <td width="118">
                <p>
                    PF13561
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>Glyco_hydro_3</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    Glycosyl hydrolase family 3 N terminal domain
                </p>
            </td>
            <td width="118">
                <p>
                    PF00933
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>ADH_zinc_N</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    Zinc-binding dehydrogenase
                </p>
            </td>
            <td width="118">
                <p>
                    PF00107
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>AAA</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    ATPase family associated with various cellular activities
                </p>
            </td>
            <td width="118">
                <p>
                    PF00004
                </p>
            </td>
        </tr>
        <tr>
            <td width="140">
                <p>
                    <strong>adh_short</strong>
                </p>
            </td>
            <td width="359">
                <p>
                    short chain dehydrogenase
                </p>
            </td>
            <td width="118">
                <p>
                    PF00106
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    This low number of peptides not identified in any of the <em>H. pseudoalbidus</em> infected ash samples limits the ability to perform any comparative
    analysis.
</p>
<h2>
    Conclusions
</h2>
<p>
    Proteins putatively involved in plant-pathogen interactions have been identified from groups of translated transcripts exclusively found <em>in planta</em>
    and were not identified in isolate KW1. They included a copper binding protein within the plastocyanin/azurin family, porphobilinogen deaminase, a CFEM
    domain-containing protein and a Galactose mutarotase-like protein.
</p>
<h3>
    References
</h3>
<p>
    <a name="_ENREF_1">
        Adrian, M., H. Rajaei, et al. (1998). "Resveratrol Oxidation in <em>Botrytis cinerea</em> Conidia." <u>Phytopathology</u> <strong>88</strong>: 472-476.
    </a>
</p>
<p>
    <a name="_ENREF_2">
Breuil, A. C., P. Jeandet, et al. (1999). "Characterization of a Pterostilbene Dehydrodimer Produced by Laccase of <em>Botrytis cinerea</em>."        <u>Phytopathology</u> <strong>89</strong>: 298-302.
    </a>
</p>
<p>
    <a name="_ENREF_3">
Catlett, N. L., O. C. Yoder, et al. (2003). "Whole-genome analysis of two-component signal transduction genes in fungal pathogens."        <u>Eukaryotic cell</u> <strong>2</strong>: 1151-1161.
    </a>
</p>
<p>
    <a name="_ENREF_4">
de Vries, R. P. and J. Visser (2001). "Aspergillus Enzymes Involved in Degradation of Plant Cell Wall Polysaccharides."        <u>Microbiology and Molecular Biology Reviews</u> <strong>65</strong>: 497-522.
    </a>
</p>
<p>
    <a name="_ENREF_5">
Eggert, C., U. Temp, et al. (1997). "Laccase is essential for lignin degradation by the white-rot fungus <em>Pycnoporus cinnabarinus</em>."        <u>FEBS Letters</u> <strong>407</strong>: 89-92.
    </a>
</p>
<p>
    <a name="_ENREF_6">
Kulkarni, R. D., H. S. Kelkar, et al. (2003). An eight-cysteine-containing CFEM domain unique to a group of fungal membrane proteins.        <u>Trends in Biochemical Sciences</u>. <strong>28: </strong>118-121.
    </a>
</p>
<p>
    <a name="_ENREF_7">
Mur, L. A. J., T. L. W. Carver, et al. (2006). "NO way to live; the various roles of nitric oxide in plant-pathogen interactions."        <u>Journal of experimental botany</u> <strong>57</strong>: 489-505.
    </a>
</p>
<p>
    <a name="_ENREF_8">
        Park, B. H., T. V. Karpinets, et al. (2010). "CAZymes Analysis Toolkit (CAT): web service for searching and analyzing carbohydrate-active enzymes in a
        newly sequenced organism using CAZy database." <u>Glycobiology</u> <strong>20</strong>: 1574-1584.
    </a>
</p>
<p>
    <a name="_ENREF_9">
Pezet, R., V. Pont, et al. (1991). "Evidence for oxidative detoxication of pterostilbene and resveratrol by a laccase-like stilbene oxidase produced by        <em>Botrytis cinerea</em>." <u>Physiological and Molecular Plant Pathology</u> <strong>39</strong>: 441-450.
    </a>
</p>
<p>
    <a name="_ENREF_10">
        Sbaghi, M., P. Jeandet, et al. (1996). "Degradation of stilbene‐type phytoalexins in relation to the pathogenicity of <em>Botrytis cinerea</em> to
        grapevines." <u>Plant Pathology</u>: 139-144.
    </a>
</p>
<p>
    <a name="_ENREF_11">
        Schmid, R. and M. L. Blaxter (2008). "annot8r: GO, EC and KEGG annotation of EST datasets." <u>BMC bioinformatics</u> <strong>9</strong>: 180.
    </a>
</p>
<p>
    <a name="_ENREF_12">
Tuor, U., K. Winterhalter, et al. (1995). Enzymes of white-rot fungi involved in lignin degradation and ecological determinants for wood decay.        <u>Journal of Biotechnology</u>. <strong>41: </strong>1-17.
    </a>
</p>
<p>
    <a name="_ENREF_13">
Zhou, S., T. Narukami, et al. (2012). Heme-Biosynthetic Porphobilinogen Deaminase Protects <em>Aspergillus nidulans</em> from Nitrosative Stress.        <u>Applied and Environmental Microbiology</u>. <strong>78: </strong>103-109.
    </a>
</p>
