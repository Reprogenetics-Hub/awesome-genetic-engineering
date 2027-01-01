# Awesome Genetic Engineering [![Awesome](https://awesome.re/badge-flat.svg)](https://awesome.re)

A curated[^curation_details] list of awesome resources on genetic engineering[^definition_genetic_engineering].

![](./assets/genetic_engineering.jpg) [^image_attribution]

[^definition_genetic_engineering]: (from Wikipedia, see citation at the bottom) **Genetic engineering**, also called **genetic modification** or **genetic manipulation**, is the modification and manipulation of an organism's [genes](https://en.wikipedia.org/wiki/Gene 'Gene') using [technology](https://en.wikipedia.org/wiki/Technology 'Technology'). It is a set of [technologies](https://en.wikipedia.org/wiki/Genetic_engineering_techniques 'Genetic engineering techniques') used to change the genetic makeup of cells, including the transfer of genes within and across species boundaries to produce improved or novel [organisms](https://en.wikipedia.org/wiki/Organisms 'Organisms'). New [DNA](https://en.wikipedia.org/wiki/DNA 'DNA') is obtained by either isolating and copying the genetic material of interest using [recombinant DNA](https://en.wikipedia.org/wiki/Recombinant_DNA 'Recombinant DNA') methods or by [artificially synthesising](https://en.wikipedia.org/wiki/Artificial_gene_synthesis 'Artificial gene synthesis') the DNA. A construct is usually created and used to insert this DNA into the host organism. The first recombinant DNA molecule was made by [Paul Berg](https://en.wikipedia.org/wiki/Paul_Berg 'Paul Berg') in 1972 by combining DNA from the monkey virus [SV40](https://en.wikipedia.org/wiki/SV40 'SV40') with the [lambda virus](https://en.wikipedia.org/wiki/Lambda_phage 'Lambda phage'). As well as inserting genes, the process can be used to remove, or "[knock out](https://en.wikipedia.org/wiki/Gene_knockout 'Gene knockout')", genes. The new DNA can either be inserted randomly or [targeted](https://en.wikipedia.org/wiki/Gene_targeting 'Gene targeting') to a specific part of the [genome](https://en.wikipedia.org/wiki/Genome 'Genome'). [\[1\]](https://en.wikipedia.org/wiki/Genetic_engineering#cite_note-1) CITATION: Wikipedia contributors. "Genetic engineering." Wikipedia. Last modified September 30, 2025. Accessed October 24, 2025. <https://en.wikipedia.org/wiki/Genetic_engineering>.

[^curation_details]: This list follows specific scoping guidelines. **CRISPR Tools & Databases** covers CRISPR array databases, guide RNA design tools, and anti-CRISPR resources. **Design & Analysis Software** features open-source platforms and computational prediction tools. **Methods** includes comprehensive protocol collections and key editing methods. **Synthetic Biology Resources** covers plasmid repositories, courses, journals, and communities. **Organizations & Networks** lists research institutes and biotech companies. **Education** includes books and video lectures. **Commercial Suppliers** covers CRISPR reagents and synthetic DNA providers. **Regulatory & Ethics** features governance guidelines and ethical frameworks. Entries marked :octocat: have their source on GitHub.

[^image_attribution]: This file is licensed under the [Creative Commons](https://en.wikipedia.org/wiki/en:Creative_Commons 'w:en:Creative Commons') [Attribution-Share Alike 3.0 Unported](https://creativecommons.org/licenses/by-sa/3.0/deed.en 'creativecommons:by-sa/3.0/deed.en') license. Image Changed Made: None. Image Link: <https://commons.wikimedia.org/wiki/File:Rat_hippocampus_stained_with_antibody_to_NeuN_(green),_myelin_basic_protein_(red)_and_DNA_(blue).jpg>. Image Description: "This is a section of adult rat hippocampus stained with antibody to the neuronal nucleus and perikaryal antibody [NeuN](https://en.wikipedia.org/wiki/NeuN 'en:NeuN') (a.k.a. Fox3) in green and antibody to myelin basic protein (MBP) in red. The MBP reveals neuronal axons while the NeuN antibody reveals neurons but not non neuronal cells. The fluorescent blue DNA stain [DAPI](https://en.wikipedia.org/wiki/DAPI 'en:DAPI') was used to stain nuclei on neurons and non-neuronal cells. Antibodies and imaging courtesy of [EnCor Biotechnology Inc](https://en.wikipedia.org/wiki/EnCor_Biotechnology 'en:EnCor Biotechnology').".

## Contents

- [CRISPR Tools & Databases](#crispr-tools--databases)
- [Synthetic Biology Resources](#synthetic-biology-resources)
- [Software](#software)
- [Methods](#methods)
- [Companies](#companies)
- [Organizations](#organizations)
- [Ethics & Policy](#ethics--policy)
- [Education](#education)
- [People](#people)
- [Related Awesome Lists](#related-awesome-lists)
- [Code of Conduct](#code-of-conduct)

## CRISPR Tools & Databases

### CRISPR Array & Cas Gene Databases

- [CRISPRCasdb](https://crisprcas.i2bc.paris-saclay.fr) - 36,605 full prokaryote genomes with CRISPR and Cas gene data.
- :octocat: [CRISPRdetect](https://github.com/davidchyou/CRISPRDetect_2.4) - Web tool for automatic CRISPR array detection and prediction.
- :octocat: [CRISPRidentify](https://github.com/BackofenLab/CRISPRidentify) - Machine learning tool to distinguish genuine CRISPR arrays from false positives.
- :octocat: [CRISPRloci](https://github.com/BackofenLab/CRISPRloci) - Comprehensive CRISPR-Cas locus characterization (array orientation, leader detection, cas annotation, subtype classification).

### Guide RNA Design Tools

- [CRISPOR](http://crispor.tefor.net)[^genetic_engineering-crispor] - Versatile platform for guide RNA design with off-target scoring and locus visualization (multiple species).
- [CHOPCHOP](https://chopchop.cbu.uib.no) - Web tool for guide RNA design across genome-editing nucleases.
- [Benchling CRISPR Tool](https://www.benchling.com/crispr) - Cloud-based guide RNA design with collaboration features.
- [Cas-Designer](http://www.rgenome.net/cas-designer/) - gRNA design for Cas9, Cas12a, and base editors.
- [IDT CRISPR Design Tool](https://www.idtdna.com/site/order/designtool/index/CRISPR_SEQUENCE) - Free design tool from Integrated DNA Technologies.
- [Cas-OFFinder](http://www.rgenome.net/cas-offinder/) - Algorithm for genome-wide search of potential off-target sites for any PAM and nuclease.
- [CRISPick (Broad GPP)](https://portals.broadinstitute.org/gppx/crispick/public) - On-target sgRNA design and ranking for knockout, CRISPRi, and CRISPRa.

### Anti-CRISPR Resources

- [CRISPRimmunity](http://www.microbiome-bigdata.com/CRISPRimmunity/) - Web server for predicting anti-CRISPR proteins, self-targeting spacers, and novel CRISPR-Cas loci.
- [AcrDB](https://pro.unl.edu/AcrDB/) - 39,799 Acr-Aca operons across 7,000+ RefSeq genomes.
- [CASANOVA](https://www.nature.com/articles/s41592-018-0178-9) - Optogenetic control of CRISPR editing using anti-CRISPR proteins.

## Synthetic Biology Resources

### Plasmid Repositories

- [Addgene Synthetic Biology Collection](https://www.addgene.org/synthetic-biology/) - 10,000+ plasmids for cloning, genetic circuits, metabolic engineering.
- [Registry of Standard Biological Parts (BioBricks)](https://registry.igem.org/) - 20,000+ standardized biological parts (iGEM Foundation).
- [JBEI Public Registry](https://public-registry.jbei.org) - Joint BioEnergy Institute part registry.

### Online Courses & Education

- [MIT OpenCourseWare Systems Biology (8.591J)](https://ocw.mit.edu/courses/8-591j-systems-biology-fall-2014/) - Free MIT course emphasizing synthetic biology, genetic circuits, and network modeling.
- [OpenWetWare](https://openwetware.org) - Collaborative wiki for protocols and educational resources.

### Journals

- [ACS Synthetic Biology](https://pubs.acs.org/journal/asbcd6) - American Chemical Society journal.
- [Synthetic Biology (Oxford)](https://academic.oup.com/synbio) - Open access journal.

### Communities

- [iGEM (International Genetically Engineered Machine)](https://igem.org) - Annual synthetic biology competition for students.
- [SynBioBeta](https://synbiobeta.com) - Synthetic biology industry network.

## Software

### Open Source Platforms

- [Addgene CRISPR Resources](https://www.addgene.org/guides/crispr/) - Comprehensive guide with plasmid repositories and protocols.
- [Synthego ICE Analysis](https://ice.synthego.com) - Free CRISPR analysis tool for Sanger sequencing data.
- :octocat: [CRISPResso2](https://github.com/pinellolab/CRISPResso2)[^genetic_engineering-crispresso2] - Analysis of genome editing outcomes from sequencing data.

### Computational Prediction

- :octocat: [Elevation](https://github.com/microsoft/Elevation) - Machine learning prediction of CRISPR/Cas9 activity.
- :octocat: [DeepCRISPR](https://github.com/bm2-lab/DeepCRISPR) - Deep learning for gRNA efficacy prediction.
- :octocat: [CRISPRme](https://github.com/pinellolab/CRISPRme) - Variant- and haplotype-aware off-target assessment accounting for individual and population genetic variation.

### CRISPR Screen Analysis

- [MAGeCK](https://sourceforge.net/projects/mageck/)[^genetic_engineering-mageck] - Model-based analysis of genome-wide CRISPR/Cas9 knockout screens.
- [MAGeCK-VISPR](https://bitbucket.org/liulab/mageck-vispr/) - Quality control, analysis, and visualization workflow for CRISPR screens.

## Methods

### Comprehensive Protocol Collections

- [Ran et al. — Genome Engineering Using the CRISPR-Cas9 System (Nature Protocols)](https://www.nature.com/articles/nprot.2013.143) - Detailed wet-lab protocol for designing, delivering, and validating Cas9 edits in mammalian cells.
- [IDT Alt-R CRISPR Protocols](https://www.idtdna.com/protocols) - Lipofection and electroporation protocols for mammalian cells, user methods for model organisms (zebrafish, C. elegans, mice, iPSCs).
- [NEB CRISPR Protocol Library](https://www.neb.com/tools-and-resources/feature-articles/crispr-cas9-and-targeted-genome-editing-a-new-era-in-molecular-biology) - Protocols for Cas9 nucleases and NHEJ/HDR pathways.
- [Nature Protocols — CRISPR-Cas Systems](https://www.nature.com/subjects/crispr-cas-systems/nprot) - Peer-reviewed protocols for CRISPR-Cas editing, screening, and delivery.

### Model Organism-Specific

- [Human iPSC CRISPR Protocol](https://currentprotocols.onlinelibrary.wiley.com/doi/10.1002/cpcb.8) - Optimized for pluripotent stem cells.

## Companies

### CRISPR Reagents

- [Synthego](https://www.synthego.com) - Synthetic guide RNAs and Cas9 proteins.
- [IDT (Integrated DNA Technologies)](https://www.idtdna.com/pages/products/crispr-genome-editing) - Alt-R CRISPR System (gRNAs, Cas9, transfection).
- [Addgene](https://www.addgene.org)[^genetic_engineering-addgene] - Non-profit plasmid repository (deposited by researchers).
- [Thermo Fisher Scientific](https://www.thermofisher.com/us/en/home/life-science/genome-editing.html) - TrueCut Cas9 and GeneArt CRISPR systems.
- [GenScript](https://www.genscript.com/en-US/services/crispr) - Custom CRISPR services and reagents.

### Synthetic DNA & Gene Synthesis

- [Twist Bioscience](https://www.twistbioscience.com) - High-throughput DNA synthesis.
- [IDT gBlocks](https://www.idtdna.com/pages/products/genes-and-gene-fragments/double-stranded-dna-fragments/gblocks-gene-fragments) - Synthetic dsDNA fragments (125-3,000 bp).
- [GenScript Gene Synthesis](https://www.genscript.com/gene_synthesis.html) - Custom gene and plasmid construction.

## Organizations

- [The CRISPR/Cas9 Consortium](https://www.broadinstitute.org/research-highlights-crispr) - Broad Institute research collaborative.
- [Innovative Genomics Institute (IGI)](https://innovativegenomics.org) - UC Berkeley/UCSF center for genome engineering.
- [Arc Institute](https://arcinstitute.org) - Independent research institute behind bridge recombinases and the Evo genomic AI models.
- [CRISPR Therapeutics](https://crisprtx.com) - Clinical-stage biotech; co-developer of Casgevy, the first approved CRISPR therapy.
- [Caribou Biosciences](https://cariboubio.com) - CRISPR therapeutic platform company.
- [Editas Medicine](https://www.editasmedicine.com) - Clinical-stage CRISPR genome-editing medicines company.
- [Intellia Therapeutics](https://www.intelliatx.com) - In vivo and ex vivo CRISPR therapeutics developer.
- [Beam Therapeutics](https://beamtx.com) - Base-editing therapeutics company.
- [Prime Medicine](https://primemedicine.com) - Prime-editing therapeutics company.

## Ethics & Policy

- [NIH Guidelines for Research Involving Recombinant DNA](https://osp.od.nih.gov/biotechnology/nih-guidelines/) - U.S. federal regulations.
- [FDA Cellular & Gene Therapy Guidance](https://www.fda.gov/vaccines-blood-biologics/cellular-gene-therapy-products) - Clinical translation pathways.
- [WHO Human Genome Editing Governance](https://www.who.int/groups/expert-advisory-committee-on-developing-global-standards-for-governance-and-oversight-of-human-genome-editing) - International governance framework.

## Education

### Books

- [A Crack in Creation](https://www.amazon.com/Crack-Creation-Editing-Unthinkable-Evolution/dp/0544716949) - Jennifer Doudna and Samuel Sternberg on the CRISPR discovery story.
- [Editing Humanity](https://www.amazon.com/Editing-Humanity-Kevin-Davies/dp/1639362975) - Kevin Davies on the ethics and future of gene editing.
- [Synthetic Biology: A Primer (Revised Edition)](https://www.amazon.com/Synthetic-Biology-Primer-Revised/dp/1783268794) - Academic introduction to synthetic biology.

### Video Lectures

- [iBiology CRISPR Lectures](https://www.ibiology.org/genetics-and-gene-regulation/crispr/) - Free lecture series featuring Jennifer Doudna, Feng Zhang.
- [Broad Institute CRISPR Videos](https://www.youtube.com/user/BroadInstitute) - Educational videos on genome editing.

## People

- [Jennifer Doudna](https://github.com/Doudna-lab) - UC Berkeley / Innovative Genomics Institute. Co-inventor of CRISPR-Cas9 gene editing. 2020 Nobel Prize in Chemistry.
- [Feng Zhang](https://github.com/fengzhanglab) - Broad Institute of MIT and Harvard. First to demonstrate CRISPR-Cas9 editing in mammalian cells (2013).
- [Neville Sanjana](https://github.com/sanjanalab) - New York Genome Center / NYU. Developed genome-scale CRISPR screening approaches and pooled library design tools.
- [Patrick Hsu](https://github.com/hsulab-arc) - Arc Institute / UC Berkeley. Discovered programmable recombinases (bridge RNAs) and led development of Evo genomic AI models.
- [Le Cong](https://github.com/cong-lab) - Stanford University. Co-first author on one of the first CRISPR-Cas9 human cell editing papers. Developed CRISPR-GPT.
- [John Doench](https://github.com/gpp-rnd) - Broad Institute. Created CRISPick sgRNA design portal and genome-wide CRISPR screening libraries.

## Related Awesome Lists

- [Awesome Bioinformatics](https://github.com/danielecook/Awesome-Bioinformatics) - Bioinformatics libraries and software.
- [Awesome CRISPR](https://github.com/davidliwei/awesome-CRISPR) - Software, websites, and databases for genome engineering.
- [Awesome Synthetic Biology](https://github.com/websemantics/awesome-synthetic-biology) - Synthetic biology and genetic engineering projects and resources.
- [Awesome Computational Biology](https://github.com/inoue0426/awesome-computational-biology) - Computational biology resources.
- [Awesome Deep Learning in Biology](https://github.com/gokceneraslan/awesome-deepbio) - Deep learning applications in computational biology.
- [Awesome Human Germline Editing](https://github.com/O957/awesome-human-germline-editing) - Heritable human genome editing science and governance.
- [Awesome Reprogenetics](https://github.com/O957/awesome-reprogenetics) - Reproductive applications of genetic technology.
- [Awesome Bioethics](https://github.com/O957/awesome-bioethics) - Ethics and governance frameworks for genetic engineering.
- [Awesome Preimplantation Genetic Diagnosis](https://github.com/O957/awesome-preimplantation-genetic-diagnosis) - Genetic testing and diagnosis of embryos.
- [Awesome Genome-Wide Association Studies](https://github.com/O957/awesome-genome-wide-association-studies) - GWAS databases, methods, and tools for complex-trait genetics.
- [Awesome In Vitro Gametogenesis](https://github.com/O957/awesome-in-vitro-gametogenesis) - Deriving eggs and sperm from stem cells (IVG).
- [Awesome Lifespan Extension](https://github.com/O957/awesome-lifespan-extension) - Aging biology, longevity interventions, and geroscience.
- [Awesome AI-Based Protein Design](https://github.com/opendilab/awesome-AI-based-protein-design) - Research papers on machine-learning methods for designing proteins and enzymes.

## Contributing

Notice anything missing that would be a good fit? If interested in contributing, please see the [contributing file](./CONTRIBUTING.md) for further direction.

If you find this list useful, please consider starring the repository.

## Code of Conduct

Please see the [code of conduct](./CODE_OF_CONDUCT.md).

[^genetic_engineering-crispor]: Widely used first-stop guide RNA designer; method described in [Concordet & Haeussler 2018](https://doi.org/10.1093/nar/gky354) (Nucleic Acids Research).

[^genetic_engineering-crispresso2]: Standard tool for quantifying editing outcomes from deep sequencing; method in [Clement et al. 2019](https://doi.org/10.1038/s41587-019-0032-3) (Nature Biotechnology).

[^genetic_engineering-mageck]: Robust ranking aggregation for pooled CRISPR screens; method in [Li et al. 2014](https://doi.org/10.1186/s13059-014-0554-4) (Genome Biology).

[^genetic_engineering-addgene]: Nonprofit plasmid repository central to genetic-engineering reagent sharing; see [Wikipedia: Addgene](https://en.wikipedia.org/wiki/Addgene).
