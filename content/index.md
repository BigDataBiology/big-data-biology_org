---
title: Big Data Biology Lab @ Queensland University of Technology
meta: Big Data Biology Lab @ Queensland University of Technology
---

<div style="float:left; padding-right: 2em">
<img src="/images/bdb-lab-logo.svg" alt="BDB-Lab Logo" style="max-height: 284px" />
</div>


This is the lab of [Luis Pedro Coelho](https://luispedro.org) at the [Centre for Microbiome Research](https://research.qut.edu.au/cmr/) at the [Queensland University of Technology](https://www.qut.edu.au/) (Brisbane, Australia).

We were previously at Fudan University in Shanghai at the [Institute of Science and Technology for Brain-Inspired Intelligence](https://istbi.fudan.edu.cn).

We are interested both in developing [novel computational methods](/software)
and in applying them to large scale problems. [Our](/people) focus is on the
_global microbiome_ and in exploiting publicly available data to gain
understanding into microbial ecosystems. Our major projects are the [Global
Microbial Gene Catalog (GMGC)](/project/gmgc), [small
proteins](/project/small_orfs), and [antimicrobial
resistance](/project/embark).

We have developed tools, like [NGLess](https://ngless.readthedocs.io/en/latest/),
[SemiBin](https://semibin.rtfd.io/), and [Macrel](/software/macrel).

**Important links**: [Team](/people/) | [Publications](/papers) | [Software](/software)


_Lab motto for 2021_: "Everyone is an expert and everyone is a novice"
\[[View past lab mottos](/mottos)\]

<div style="clear : both" />

## Forthcoming

<!--
_Legend_: <span title="paper">📄</span> paper / preprint &nbsp;·&nbsp; <span title="talk">🎤</span> talk / presentation &nbsp;·&nbsp; <span title="tool">🛠️</span> tool / software release &nbsp;·&nbsp; <span title="newsletter">📰</span> newsletter &nbsp;·&nbsp; <span title="lab member">👋</span> lab member
-->

<span title="talk">🎤</span> **Nov 28** [Luis](/person/luis_pedro_coelho) will present _"The small genes of the global microbiome"_ as an invited speaker at [Microbiology in Metro South 2026](https://www.trybooking.com/au/event/1665141), the ASM Queensland Branch's annual scientific meeting. The meeting runs from 9:00 am to 4:30 pm at the Auditorium, Translational Research Institute (TRI), 37 Kent Street, Woolloongabba, Brisbane (PA Hospital precinct). Registration is open; abstracts are due by close of business on **Nov 1** to [qldbranch@theasm.org.au](mailto:qldbranch@theasm.org.au).

_Feel free to get in touch if you will be at any of these events_ (actually, feel free to get in touch even if you will not).

---

## Recent News
See our [publications page](papers/) for recent publications.

### 2026

<span title="tool">🛠️</span> **Dec 8** [NGLess 1.6.2](/software/ngless) released! A performance release: with several threads (`ngless -j N`), `preprocess`, `select`, and `count` are much faster (preprocessing a paired-end sample with `-j8` went from 1m46s to 13s), with identical output at any thread count. Scripts do not need to be changed, see the [ChangeLog](https://ngless.readthedocs.io/en/latest/whatsnew.html#version-1-6-2).

<span title="tool">🛠️</span> **Dec 8** [SemiBin 2.6.2](/software/semibin) released! A bugfix release: `multi_easy_bin --no-recluster` no longer crashes at the very end of the run (when copying the final bins), rerunning `multi_easy_bin` into an existing output directory no longer leaves stale bins from the previous run in `bins/`, and `bin_long` now reuses cached marker gene results on reruns, see the [ChangeLog](https://semibin.readthedocs.io/en/latest/whatsnew/#version-262).

<span title="paper">📄</span> **Nov 25** Our paper on [a long-read metagenomic catalog of near-finished bacterial genomes from Shanghai pet dogs](/paper/2026_sh_dogs), led by [Anna Cuscó](/person/anna_cusco), has been published in [Genome Biology](https://doi.org/10.1186/s13059-026-04360-z).

<span title="tool">🛠️</span> **Nov 15** [SemiBin 2.6.1](/software/semibin) released! A bugfix release for long-read binning (`bin_long`): marker gene detection ran on a partially written FASTA file, which silently used an incomplete set of contigs on most filesystems and failed outright on GPFS-style HPC filesystems. Thanks to [Matthias Bernt](https://github.com/bernt-matthias) for the fix, see the [ChangeLog](https://semibin.readthedocs.io/en/latest/whatsnew/#version-261).

<span title="lab member">👋</span> **Nov 4** [Senmao Tian](/person/senmao_tian) joined the lab as a PhD student.

<span title="tool">🛠️</span> **Oct 14** [SemiBin 2.6.0](/software/semibin) released! It adds shell tab completion for `SemiBin2`, fixes several bugs that made SemiBin fail late with an obscure error instead of stopping early with a clear message, and fixes loading old-format models with PyTorch ≥2.6. It now requires Python ≥3.11, pandas ≥3, and PyTorch ≥2.4 (stay on 2.5.0 if you need Python 3.10 or pandas 2), see the [ChangeLog](https://semibin.readthedocs.io/en/latest/whatsnew/#version-260).

<span title="tool">🛠️</span> **Sep 22** [mahotas 1.4.19](/software/mahotas) released! The first release in about two years: it supports Python 3.10–3.14 and NumPy 2.x, builds with meson-python, and fixes several correctness bugs (in color conversions, `gbernsen()`, `dog()`, `find()`, and interpolation on non-contiguous arrays), some of which change numerical results, see the [ChangeLog](https://github.com/luispedro/mahotas/blob/main/ChangeLog).

<span title="tool">🛠️</span> **Sep 20** [Jug 2.6.0](/software/jug) released! A correctness and robustness release: task hashing is now stable across Python versions (the pickle protocol is pinned to 4, so Python 3.14/3.15 no longer hash differently) and lambdas are hashed by their constants, names, closure, and defaults rather than bytecode alone, see the [ChangeLog](https://jug.readthedocs.io/en/latest/history.html).

<span title="tool">🛠️</span> **Sep 15** [SemiBin v2.5.0](https://semibin.readthedocs.io/en/latest/whatsnew/#version-250) released! `utils.concatenate_fasta()` gains a `keep_full_header` option: when set, the full FASTA header is preserved on the renamed, sample-prefixed header instead of being dropped, see the [ChangeLog](https://semibin.readthedocs.io/en/latest/whatsnew/#version-250).

<span title="talk">🎤</span> **Aug 26** [Luis](/person/luis_pedro_coelho) spoke at the [AusBiotech QLD BioBriefing on _"AI and Quantum Technologies in Biotech Discovery and Translation"_](https://www.ausbiotech.org/ABT/iCore/Events/Event_display.aspx?EventKey=2608QLDBB), hosted by the QUT School of Biomedical Sciences at the Kelvin Grove Campus in Brisbane, Australia.

<span title="paper">📄</span> **Aug 24** Our perspective on [micropollutants and the restructuring of microbial resilience in the Anthropocene](/paper/2026_micropollutants), including [Luis](/person/luis_pedro_coelho) and collaborators, has been published in [Global Change Biology](https://doi.org/10.1111/gcb.71073).

<span title="talk">🎤</span> **Aug 16-21** Several lab members were at the [ISME20 Conference](https://isme-microbes.org/isme-symposia/isme20/) in Auckland, New Zealand. [Luis](/person/luis_pedro_coelho) attended and co-convened the [_"AI-based tools to predict key microbiome traits"_ session](https://isme-microbes.org/isme20-session-ai-based-tools-key-microbiome-traits/). [Alexandre](/person/Alexandre_Areias_Castro) presented _"Microbial functional role prediction: an activity-based, context-aware mechanistic approach to microbial characterisation"_ in the Computational approaches in microbial ecology session, [Catarina](/person/Catarina_Loureiro) presented a poster in the same session, and [Anil](/person/Anil_Pokhrel) presented a poster.

<span title="tool">🛠️</span> **Aug 4** [NGLess 1.6.0](/software/ngless) released! NGLess is now written in Rust (versions up to 1.5 were Haskell), which simplifies building, installing, and contributing, while remaining a compatible replacement for 1.5. The HTML run report is now a single self-contained file that works offline, see the [ChangeLog](https://ngless.readthedocs.io/en/latest/whatsnew.html#version-1-6-0).

<span title="tool">🛠️</span> **Aug 4** [SemiBin v2.4.1](https://semibin.readthedocs.io/en/latest/whatsnew/#version-241) released! A small bugfix release: single-sample runs now check upfront whether any input contig is long enough to be usable and abort with a clear message instead of failing later with an obscure error, see the [ChangeLog](https://semibin.readthedocs.io/en/latest/whatsnew/#version-241).

<span title="paper">📄</span> **Aug 4** Our collaborative paper on [milk osteopontin altering the infant microbiome to drive dendritic cell hematopoiesis and disease tolerance](/paper/2026_milk_osteopontin), with [Luis](/person/luis_pedro_coelho) as a co-author, has been published in [Cell](https://doi.org/10.1016/j.cell.2026.07.022).

<span title="talk">🎤</span> **Aug 2-7** [Faith](/person/Faith_Adegoke), [Luis](/person/luis_pedro_coelho), and [Juan](/person/Juan_Inda) attended the [Environmental Dimensions of Antimicrobial Resistance (EDAR8 2026)](https://www.crcsaafe.com.au/environmental-dimensions-of-amr-conference/) conference in Brisbane, Australia, where Luis and Juan hosted a [workshop on the pitfalls and directions in interpreting the output of current antibiotic resistance gene annotation tools](https://www.crcsaafe.com.au/edar8-workshop-pitfalls-and-directions-interpreting-the-output-of-current-antibiotic-resistance-gene-annotation-tools).

<span title="tool">🛠️</span> **Jul 18** [SemiBin v2.4.0](https://semibin.readthedocs.io/en/latest/whatsnew/#version-240) released! Adds an `install-skills` subcommand for AI assistants, see the [ChangeLog](https://semibin.readthedocs.io/en/latest/whatsnew/#version-240).

<span title="tool">🛠️</span> **Jul 18** [Macrel v1.6.1](https://macrel.readthedocs.io/en/latest/whatsnew/#version-161) released! Includes many doc fixes and better error handling, see the [ChangeLog](https://macrel.readthedocs.io/en/latest/whatsnew/#version-161).

<span title="tool">🛠️</span> **Jul 4** [NGLess 1.6.0-beta2](https://ngless.readthedocs.io/en/latest/whatsnew.html#version-1-6-0) released, the second beta of the upcoming 1.6.0 series.

<span title="tool">🛠️</span> **Jul 1** [NGLess 1.6.0-beta1](https://ngless.readthedocs.io/en/latest/whatsnew.html#version-1-6-0) released, the first beta of the upcoming 1.6.0 series.

<span title="newsletter">📰</span> **Jun 23** [BDB-Lab June 2026 newsletter](https://bigdatabiology.substack.com/p/updates-for-june-2026) posted. Our newsletters are published quarterly (never more, never less).

<span title="talk">🎤</span> **Jun 15-18** [Anil](/person/Anil_Pokhrel) gave a talk at the [Australian Society for Microbiology Annual National Meeting](https://www.theasmmeeting.org.au/) at the Melbourne Convention & Exhibition Centre.

<span title="tool">🛠️</span> **May 26** [SemiBin 2.3.0](https://semibin.rtfd.io/) released! SemiBin1 is removed and there are several bug fixes and improvements, see the [ChangeLog](https://semibin.readthedocs.io/en/latest/whatsnew/#version-230).

<span title="talk">🎤</span> **May 16-19** [Luis](/person/luis_pedro_coelho) presented _"Big data and small genes. The small proteins of the global microbiome"_ at the 55th Annual Meeting of SBBq in Águas de Lindóia, São Paulo, Brazil.

<span title="paper">📄</span> **May 12** New preprint comparing ARG detection pipelines is online: [The elusive resistome: a global comparison reveals large discrepancies among detection pipelines](/paper/2026_elusive_resistome).

<span title="talk">🎤</span> **May 6–8** [Kruthi](/person/M_Nithya_Kruthi) presented a poster on Small proteins at the [CIPPS Annual Retreat 2026](https://cipps.org.au/archives/rushmore_event/cipps-annual-retreat) in the Blue Mountains, Australia.

<span title="talk">🎤</span> **May 6-7** [Anil](/person/Anil_Pokhrel) presented at the [AIFST 2026 Food Microbiology Conference](https://www.aifst.asn.au/2026-Food-Micro-Conference) in the NextGen Microbiologists session (10 min talk on Day 1, May 6).

**Apr 24** [Luis](/person/luis_pedro_coelho) was selected as a 2026 [TRI](https://www.tri.edu.au/) Translation Fellow.

<span title="paper">📄</span> **Apr 5** Our paper on [storage and soil depth governing microbiota and antibiotic resistance during reclaimed water irrigation](/paper/2026_water), with [Yiqian](/person/Yiqian_Duan) and [Luis](/person/luis_pedro_coelho) as co-authors, has been published in [Water Research](https://doi.org/10.1016/j.watres.2026.125889).

<span title="paper">📄</span> **Apr 3** Our paper on [unbinned contigs expanding known diversity in the global microbiome](/paper/2026_census) has been published in [Nature Microbiology](https://doi.org/10.1038/s41564-026-02314-6).

<span title="paper">📄</span> **Mar 31** Our paper on [persistence of high-risk AMR genes in extracellular DNA along an urban wastewater-river continuum](/paper/2026_extracellular_amr) has been published in [Cell Reports](https://doi.org/10.1016/j.celrep.2026.117128).

<span title="newsletter">📰</span> **Mar 25** [BDB-Lab March 2026 newsletter](https://bigdatabiology.substack.com/p/bdb-lab-march-2026-updates) posted. Our newsletters are published quarterly (never more, never less).

<span title="paper">📄</span> **Mar 23** New preprint on long-read metagenomics of urban soil microbiomes is online: [Long-read metagenomic sequencing reveals novel lineages and functional diversity in urban soil microbiome](/paper/2026_urban_soil_longread).

<span title="tool">🛠️</span> **Mar 20** [GMSC-mapper v0.2.0](https://github.com/BigDataBiology/GMSC-mapper) released with smaller database downloads, bug fixes, and a new citation subcommand.

<span title="tool">🛠️</span> **Mar 12** [Jug 2.5.0](https://jug.readthedocs.io/en/latest/history.html) released with AI assistant skills, polars support, and local config files.

<span title="paper">📄</span> **Mar 5** Our collaborative paper on [a gut microbiome-kidney-heart axis predictive of future cardiovascular diseases](/paper/2026_microbiome_kidney_heart), with [Luis](/person/luis_pedro_coelho) as a co-author, has been published in [Nature Communications](https://doi.org/10.1038/s41467-026-69405-0).

<span title="talk">🎤</span> **Feb 25** [Luis](/person/luis_pedro_coelho) presented _"AI and big data in microbiology: the hype, the promise, and the disappointments"_ at [BRISJAMS](https://jams.org.au/index.php/jams-brisbane/) in Brisbane.

<span title="paper">📄</span> **Jan 23** [Juan](/person/Juan_Inda)'s paper on [confidence-based prediction of antibiotic resistance at the patient level](/paper/2026_confidence-based_AMR_prediction) has been published in [mBio](https://doi.org/10.1128/mbio.03431-25).

### 2025

**Dec 15-18** [Luis](/person/luis_pedro_coelho) was at the [19th International Conference on Data and Text Mining in Biomedical Informatics (DTMBIO 2025)](https://dtmbio.net/) in Muju, Republic of Korea.

<span title="paper">📄</span> **Dec 9** Our paper on [marine-inspired antimicrobial peptides disrupting gene expression at the DNA level](/paper/2025_marine-inspired_amr_peptides), with [Juan](/person/Juan_Inda) as a co-author, has been published in [ACS Infectious Diseases](https://doi.org/10.1021/acsinfecdis.5c01000).

<span title="lab member">👋</span> **Dec 1** [Catarina Loureiro](https://www.big-data-biology.org/person/Catarina_Loureiro) joined the lab as a Postdoc.

<span title="tool">🛠️</span> **Nov 24** [Macrel v1.6.0](/software/macrel) released! Uses a better method to store the models, increasing compatibility across systems, see the [ChangeLog](https://macrel.readthedocs.io/en/latest/whatsnew/).

<span title="paper">📄</span> **Nov 20** [proGenomes4](/paper/2025_progenomes4), providing 2 million accurately and consistently annotated high-quality prokaryotic genomes, was published in [Nucleic Acids Research](https://doi.org/10.1093/nar/gkaf1208), with [Alexandre](/person/Alexandre_Areias_Castro) and [Luis](/person/luis_pedro_coelho) as co-authors.

**Oct 23-24** [Luis](/person/luis_pedro_coelho) was at the [Queensland Immunology Networking Symposium](https://www.qirc.com.au/qins25)

**Oct 13-15** [Luis](/person/luis_pedro_coelho) was in Houston for the [SMBE Satellite Meeting: Evolutionary Biochemistry of Insect Antimicrobial Peptides](https://uh.edu/nsm/biology-biochemistry/news-events/smbe-meeting/).

<span title="newsletter">📰</span> **Sep 24** [BDB-Lab September 2025 newsletter](https://bigdatabiology.substack.com/p/bdb-lab-september-2025-updates) posted. Our newsletters are published quarterly (never more, never less).

<span title="paper">📄</span> **Sep 17** New preprint on pet dog gut microbiomes is online: [Capturing global pet dog gut microbial diversity and hundreds of near-finished bacterial genomes by using long-read metagenomics in a Shanghai cohort](/paper/2026_sh_dogs).

**Sep 16-19** [Luis](/person/luis_pedro_coelho) was at the [EMBL Human Microbiome Symposium](https://www.embl.org/about/info/course-and-conference-office/events/ees25-08/).

<span title="talk">🎤</span> **Aug 17-22** [Luis](/person/luis_pedro_coelho) was a speaker at the [Decoding Microproteins Across Evolution and Disease GRC](https://www.grc.org/decoding-microproteins-across-evolution-and-disease-conference/2025/).

<span title="paper">📄</span> **August 1** [AEMB preprint posted](https://doi.org/10.1101/2025.07.30.667338)

<span title="lab member">👋</span> **July 28** Faith Adegoke joined the lab as a PhD student.

**July 20-24** [Luis](/person/luis_pedro_coelho) was at the [ISMB/ECCB 2025 – Intelligent Systems for Molecular Biology & European Conference on Computational Biology](https://www.iscb.org/ismbeccb2025).

<span title="paper">📄</span> **July 9** New preprint on antimicrobial resistance in wastewater is online: [Persistence of High-Risk Antimicrobial Resistance Genes in Extracellular DNA Along an Urban Wastewater-River Continuum](/paper/2026_extracellular_amr).

<span title="paper">📄</span> **Jun 27** [Microbial census preprint](https://doi.org/10.1101/2025.06.26.661807) posted.

<span title="newsletter">📰</span> **Jun 24** [BDB-Lab June 2025 newsletter](https://bigdatabiology.substack.com/p/bdb-lab-updates-june-2025) posted.

<span title="lab member">👋</span> **Jun 20** Yiqian Duan graduated with her PhD! Congratulations, Dr. Duan!

<span title="paper">📄</span> **Jun 3** Our review on [AI-driven antimicrobial peptide discovery: mining and generation](/paper/2025_amp), with [Yiqian](/person/Yiqian_Duan) and [Luis](/person/luis_pedro_coelho) as co-authors, was published in [Accounts of Chemical Research](https://doi.org/10.1021/acs.accounts.0c00594).

<span title="paper">📄</span> **Apr 16** [ArgNorm manuscript](https://doi.org/10.1093/bioinformatics/btaf173) published in Bioinformatics! We updated the tool to [version 1.0](https://argnorm.readthedocs.io/en/latest/whatsnew/#version-100-released-on-19-april-2025)

<span title="tool">🛠️</span> **Apr 12** [argNorm 0.8.0](https://argnorm.readthedocs.io/en/latest/whatsnew/#version-080-released-on-12-april-2025) released! Adds columns to output with English names for AROs, drugs, and drug classes.

<span title="tool">🛠️</span> **Mar 21** [SemiBin 2.2.0](https://semibin.readthedocs.io/en/latest/whatsnew/#version-220) released! This is a minor release with bugfixes and many small improvements. Upgrading is recommended, but not urgent.

<span title="tool">🛠️</span> **Mar 05** [ArgNorm v0.7.0](https://argnorm.readthedocs.io/en/latest/whatsnew/#version-070-5-march-2025) released

<span title="newsletter">📰</span> **Jan 14** [Updates for January 2025](https://bigdatabiology.substack.com/p/bdb-lab-january-2025-updates)

### 2024

**Dec 10 & 12**: Open office hours.

<span title="talk">🎤</span> **Dec 3-5** [Vedanth](/person/vedanth_ramji) presented [argNorm](/software/argnorm) at the [Microbiome Virtual International Forum](https://cassyni.com/events/MLr6G8HRrW7Y8uCKBv3SDb?utm_medium=social&utm_campaign=email-event-share&cb=kjxx) along with [Svetlana](/person/svetlana_ugarcina_perovic).

**Nov 11-15** [Luis](/person/luis_pedro_coelho) co-taught a 1 week course on state-of-the-art bioinformatic approaches to analyze metagenomic data. Click [here](https://www.physalia-courses.org/courses-workshops/environmental-metagenomics/) to learn more and register.

**Nov 7 - Dec 15** [Yiqian](/person/Yiqian_Duan) visited Brisbane.

<span title="talk">🎤</span> **Nov  3-6** [Luis](/person/luis_pedro_coelho) visited Sydney. On the 4th, he presented at the [Symposium on Bioinformatics Excellence and Innovation](https://www.abacbs.org/conference2024/home) which is part of the ABACBS conference.

**Oct 14-24** [Luis](/person/luis_pedro_coelho) visited _Fudan University_ in Shanghai.

<span title="paper">📄</span> **Oct 10**: A manuscript detailing [argNorm](/software/argnorm) has been made available as a preprint at QUT ePrints. You can find the preprint [here](https://eprints.qut.edu.au/252448/)

<span title="talk">🎤</span> **Sep 24** [Luis](/person/luis_pedro_coelho) presented online at [APBioNet](https://www.apbionet.org/news/finding-antimicrobial-peptides-in-the-global-microbiome-using-machine-learning/) on using machine learning to find antimicrobial peptides in the global microbiome. The talk was on September 24, 2024 at 5am UTC (1pm SGT).


<span title="paper">📄</span> **Aug 31** [Yiqian](/person/Yiqian_Duan)'s manuscript on the GMSC was published in [Nature Communications](https://doi.org/10.1038/s41467-024-51894-6).

**Aug 18-23** [Anna](/person/anna_cusco) and [Luis](/person/luis_pedro_coelho) were at the [ISME19](https://isme19.isme-microbes.org/) in Cape Town, South Africa.

<span title="lab member">👋</span> **July 31**: Farewell to [Shaojun](/person/shaojun_pan) who recently graduated with his PhD. He will be missed!

<span title="tool">🛠️</span> **July 26**: [argNorm](/software/argnorm) now included in [nf-core/funcscan](https://github.com/nf-core/funcscan/) (part of the git version, will be included in next release)

<span title="talk">🎤</span> **July 12-17**: [Luis](/person/luis_pedro_coelho) was at [ISMB2024, followed by the Quest for Orthologs meeting](https://www.iscb.org/ismb2024/) in Montreal, Canada. His BOSC talk is available on [YouTube](https://youtu.be/yCgvvVQJE9I)

<span title="talk">🎤</span> **July 4** [Luis](/person/luis_pedro_coelho) presented at the [Australian Society for Microbiology](https://asmicro-2024.p.asnevents.com.au/days/2024-07-04) on the [AMPSphere](https://doi.org/10.1016/j.cell.2024.05.013)

<span title="talk">🎤</span> **July 1** [Anna](/person/anna_cusco) gave a talk at the [Applied Hologenomics conference](https://www.appliedhologenomicsconference.eu/) in Copenhagen. You can find it on YouTube [here](https://youtu.be/2ga8XeEhLOU?si=iFj6UEY-tTu4ItC_)

<span title="tool">🛠️</span> **Jun 28**  We updated the [webserver](/software/macrel) to report AMPSphere matches.

<span title="tool">🛠️</span> **Jun 27** [Macrel v1.4.0](/software/macrel) released which includes a new subcommand for `query-ampsphere` to match against the [AMPSphere](https://ampsphere.big-data-biology.org/) database.

<span title="talk">🎤</span> **Jun 14** [Anna](/person/anna_cusco) presented at the Oxford Nanopore event within ASM Microbe in Atlanta. You can watch it on YouTube [here](https://youtu.be/AlczmUugGMM?si=Aw7Z32kRREWcbxno&t=1928)

<span title="newsletter">📰</span> **Jun 12** [Updates for June 2024](https://bigdatabiology.substack.com/p/updates-for-june-2024)

**Jun 11** The [AMPSphere manuscript](https://doi.org/10.1016/j.cell.2024.05.013) was featured in several news outlets, including the BBC ([*Science in Action*](https://www.bbc.co.uk/sounds/play/w3ct5vct)), [*Deutsche Welle*](https://www.dw.com/en/are-scientists-finally-beating-antimicrobial-resistance/a-69275675), [*Guardian*](https://www.theguardian.com/society/article/2024/jun/05/ai-antibiotic-resistance), [*El País*](https://elpais.com/ciencia/2024-06-05/desvelado-el-mayor-catalogo-de-nuevas-moleculas-antibioticas-casi-un-millon-de-compuestos-desconocidos.html), [*Folha de São Paulo*](https://www1.folha.uol.com.br/equilibrioesaude/2024/06/estudo-identifica-quase-1-milhao-de-substancias-potenciais-contra-bacterias-resistentes.shtml) as well as mentions as a [Nature Research Highlight](https://www.nature.com/articles/d41586-024-01654-9) and in the [Science Adviser](https://www.science.org/content/article/scienceadviser-kicking-trump-twitter-helped-reduce-fake-news).

<span title="tool">🛠️</span> **Jun 10** ArgNorm [v0.4.0 released](https://argnorm.readthedocs.io/en/latest/whatsnew/) with improved mappings for MegaRes

<span title="paper">📄</span> **Jun 5** AMPSphere manuscript [published in Cell](https://doi.org/10.1016/j.cell.2024.05.013)

**May 14** New Season of [Extremely Open Science](/extremely-open-science/). See [episode 1](https://youtu.be/N-O3n63-fcY?si=LgNx5cabFEots3jA) and the [sardyne github repository](https://github.com/BigDataBiology/sardyne)

<span title="tool">🛠️</span> **Apr 27** [argNorm](https://github.com/BigDataBiology/argNorm) v0.3.0 has been released

**Apr 19** [Luis](/person/luis_pedro_coelho) posted a [SemiBin2 tutorial](https://youtu.be/CTt3Er37rWg)

<span title="talk">🎤</span> **Apr 17** [Yiqian](/person/Yiqian_Duan) presented at [mVIF](https://www.youtube.com/watch?v=gpcT1_ewerU&ab_channel=MicrobiomeVirtualInternationalForum), describing the [GMSC](https://www.biorxiv.org/content/10.1101/2023.12.27.573469v1) and [AMPSphere](https://www.biorxiv.org/content/10.1101/2023.08.31.555663v2) projects.

**Mar 29** [Luis](/person/luis_pedro_coelho) will hold two Zoom open office hour sessions on [April 24](https://qut.zoom.us/meeting/register/tZcsfuCopjwoHdBhmkJQY9mzd0Zu_LYCxrcv#/registration) and [May 9](https://qut.zoom.us/meeting/register/tZEtcO6vrjsqGt2BWCdrmOvWAWTCR0UDggZo#/registration).

<span title="paper">📄</span> **Mar 15** [Luis](/person/luis_pedro_coelho) published a perspective piece on maintaining open source research software at [PLoS Computational Biology](https://doi.org/10.1371/journal.pcbi.1011920)

<span title="paper">📄</span> **Mar 8** [Luis](/person/luis_pedro_coelho), [Célio](/person/celio_dias_santos_junior), and César de la Fuente published a [review paper on mining bioactive peptides](https://doi.org/10.1002/pmic.202300105) in Proteomics.

<span title="paper">📄</span> **Mar 5** [Marija](/person/marija_dmitrijeva)'s paper on HGT was published at [Nature Ecology & Evolution](https://doi.org/10.1038/s41559-024-02357-0).

**Jan 29** Start of [Extremely Open Science 2024](/extremely-open-science)

**Jan 23-25** Luis will be in Berlin for the [SEARCHER](/project/searcher) kickoff meeting.


**Jan 14**: [Extremely open science project for 2024 announced](/extremely-open-science/)

### 2023

<span title="paper">📄</span> **Dec 18**: New collaborative paper out! [_del Río et al._](https://www.big-data-biology.org/paper/2023_novel_families) describes finding novel families from the global microbiome! We were happy to play a role.

<span title="talk">🎤</span> **Dec 4-8**: [ABACBS 2023](https://2023.abacbs.org/) in Brisbane. Luis presented a poster on [SemiBin](https://semibin.rtfd.io/)

<span title="talk">🎤</span> **Nov 12-15**: [incob23](https://incob.apbionet.org/incob23/). Luis presented on [SemiBin](https://semibin.rtfd.io/)

**Nov 6**: [Jug tutorial](https://www.big-data-biology.org/tutorials/2023-11-06-jug/).

<span title="tool">🛠️</span> **Nov 5**: [Jug 2.3.1](https://jug.readthedocs.io/en/latest/history.html#version-2-3-1) adds support for _Python 3.12_

<span title="paper">📄</span> **Oct 29**: [SPIRE manuscript](https://doi.org/10.1093/nar/gkad943) out!

<span title="talk">🎤</span> **Oct 15-20**: [International Peptide Symposium 2023](https://www.peptides2023.org/) in Brisbane [Luis](/person/luis_pedro_coelho/) will present the talk _A survey of antimicrobial peptides from the global microbiome_.

**Oct 23**: [SemiBin tutorial](https://www.big-data-biology.org/tutorials/2023-10-23-semibin/). Signup _free_, but [required](https://bit.ly/2023-10-23_SemiBin_Tutorial)


<span title="tool">🛠️</span> **Oct 20** [SemiBin 2.0.0](https://semibin.rtfd.io/) released

<span title="paper">📄</span> **Aug 31** [AMPSphere preprint posted](https://www.biorxiv.org/content/10.1101/2023.08.31.555663v2).

**Aug 21-24**: [Luis](/person/luis_pedro_coelho/) visited the [Quadram Institute](https://quadram.ac.uk/) in Norwich (UK).

**12 Aug** We are [looking for PhD students](/blog/2023/08/12/PhD_studentships)!

<span title="talk">🎤</span> **23-27 Jul** [Luis](/person/luis_pedro_coelho/) was at [ISMB/ECCB 2023](https://www.iscb.org/ismbeccb2023) in Lyon. On the 25th, he presented [SemiBin2](https://academic.oup.com/bioinformatics/article/39/Supplement_1/i21/7210480) [[talk slides](https://2023-07-25-talk-semibin.big-data-biology.org)] and [[YouTube re-recording of the presentation](https://youtu.be/RVKutBqEn_c)].

**9-13 Jul** [Anna](person/anna_cusco/) was at [#FEMS2023](https://www.fems2023.org/) in Hamburg.

<span title="paper">📄</span> **30 Jun**. The [SemiBin2](https://doi.org/10.1093/bioinformatics/btad209) manuscript is online!

**26 Jun**. New logo (see above)!

<span title="paper">📄</span> **23 May** The [ResFinderFG2 manuscript](https://academic.oup.com/nar/advance-article/doi/10.1093/nar/gkad384/7173762) is published in NAR WebServer Issue.

<span title="paper">📄</span> **12 Apr**. The [SemiBin2 manuscript](https://doi.org/10.1101/2023.01.09.523201) has been accepted at ISMB Proceeding (_Bioinformatics_). See you in Lyon!

**18/20 Jan**. We published a couple of tutorials on how to use [NGLess](https://ngless.readthedocs.io/en/latest/) and [SemiBin](https://semibin.rtfd.io/) to build MAGs from a metagenome on our [YouTube channel](https://youtube.com/@BigDataBiology) (available in English, Portuguese, French, and German).

<span title="paper">📄</span> **9 Jan**. Preprint describing improvements to SemiBin is published: [SemiBin2: self-supervised contrastive learning leads to better MAGs for short- and long-read sequencing](https://doi.org/10.1101/2023.01.09.523201)

**1 Jan**. Accepting intern applications for [Spring 2023](/positions/remote-internships). Deadline: _5 Feb 2023_.

### 2022

<span title="tool">🛠️</span> **15 Dec**. [SemiBin v1.4.0 released](https://semibin.readthedocs.io/en/latest/whatsnew/#version-140). This includes support for binning long-read contigs.

<span title="tool">🛠️</span> **4 Nov**. [SemiBin v1.3.0 released](https://semibin.readthedocs.io/en/latest/whatsnew/#version-130)

<span title="talk">🎤</span> **2 Nov**. Svetlana will give a seminar _Challenges in metagenomic annotation of antibiotic resistome_ invited by [Serbian Society of Bioinformatics and Computational Biology](http://bioinfo.matf.bg.ac.rs/home/).

**27 Oct @ 11AM UTC**. [Luis online office hours](https://bit.ly/2022-10-27-lpc-office-hours) — open, but registration required ([check your local time](https://everytimezone.com/s/b89229d1))

<span title="tool">🛠️</span> **20 Oct**. [SemiBin v1.2.0 released](https://semibin.readthedocs.io/en/latest/whatsnew/#version-120)

**22-27 Sep**. Svetlana and Luis attended in September the [EDAR6 conference](https://www.gu.se/en/care/edar6-gothenburg-2022) and annual [EMBARK ](https://antimicrobialresistance.eu/)meeting in Gothenburg (Sweden).

<span title="talk">🎤</span> **17-21 Sep**. Luis was at [ECCB 2022](https://eccb2022.org/), presenting  in the [Quest for Orthologs](https://eccb2022.org/ntb-w11/) workshop (Spain).

<span title="talk">🎤</span> **13-15 Sep**. Anna gave a talk _Exploring the pet gut microbiome within a large-scale investigation of animal gut metagenomes_ at the [Applied Hologenomics conference](https://appliedhologenomicsconference.eu/) in Bilbao (Spain).

<span title="talk">🎤</span> **14-19 Aug**. Marija presented the poster _A global survey of the contribution of ecological factors to rates of horizontal gene transfer_ at the [ISME18](https://isme18.isme-microbes.org/) in Lausanne (Switzerland).

<span title="talk">🎤</span> **30 June**. Svetlana gave a talk on _challenges in the metagenomic annotation of antibiotic resistome_ at the main session Antimicrobial Resistance - Challenges and Perspectives of the [#FCOM22](https://www.femsbelgrade2022.org/session-3)

<span title="newsletter">📰</span> **28 June** [Summer 2022 update](https://bigdatabiology.substack.com/p/bdb-lab-summer-2022-update)

**14 June @ Noon UTC** [SemiBin tutorial](/tutorials/2022-06-14_SemiBin) ([sign
up](https://bit.ly/2022-06-14_semibin-tutorial) required)

<span title="talk">🎤</span> **9 June** Luis presented in Copenhagen at [NNF Prize
Symposium](https://www.tilmeld.dk/novozymesprize/conference)

**2 June @ Noon UTC** Open Office Hours ([registration
required](https://us02web.zoom.us/meeting/register/tZIlc-qpqzMiG9RNqWXchILK34JSfqwKUDKA))

<span title="tool">🛠️</span> **9 May** [macrel v1.2.0](https://macrel.readthedocs.io/en/latest/whatsnew/)
released

<span title="tool">🛠️</span> **9 May** [SemiBin v1.0.1](https://semibin.readthedocs.io/en/latest/whatsnew/)
released

<span title="paper">📄</span> **28 April** [SemiBin
manuscript](https://www.nature.com/articles/s41467-022-29843-y) published

<span title="newsletter">📰</span> **22 March** [BDB-Lab Spring 2022
Update](https://bigdatabiology.substack.com/p/bdb-lab-spring-2022-update)

<span title="tool">🛠️</span> **3 March** [SemiBin](https://semibin.rtfd.io/) [version
0.7](https://github.com/BigDataBiology/SemiBin/releases/tag/v0.7.0) released
with better support for Mac OS X.

**28 February** [Deadline for remote internship
applications](/positions/remote-internships).

**13 January** [Online office
hours](https://us02web.zoom.us/meeting/register/tZEqf-qsqjIsHNJlxpdyzjPPy5s42_D2l9PQ)


### 2021

<span title="paper">📄</span> **15 December** The paper [Towards the biogeography of prokaryotic
genes](https://www.nature.com/articles/s41586-021-04233-4) by
[LP. Coelho](/person/luis_pedro_coelho) _et al_. was published in Nature.

<span title="talk">🎤</span> **15 December (1pm UTC)** [Svetlana](/person/svetlana_ugarcina_perovic)
presented at the [EMBARK
Webinar](https://gu-se.zoom.us/webinar/register/WN_b9HLaCKSQRG163vgRGYbKg)

<span title="paper">📄</span> **14 December** The [preprint on EXPERT](https://doi.org/10.1101/2021.01.29.428751) by [Hui Chong](/person/hui_chong) et al. was posted

<span title="tool">🛠️</span> **14 December** First online release of the [AMPSphere website](https://ampsphere.big-data-biology.org/) (still a _WIP_).

<span title="paper">📄</span> **10 December** We posted a preprint with a proposal on how to solve collective action problems in academia: [conditional pledges](/paper/2021_open_code_pledge)

<span title="paper">📄</span> **8 December** A collaborative manuscript on how [drugs and the human gut microbiome interact](/paper/2021_metacardis) was published in Nature

**2 November (Noon UTC)** [SemiBin tutorial](/tutorials/2021-11-02_SemiBin/) ([SIGN UP LINK](https://forms.gle/7Bvya97wiFpfa5927))

<span title="newsletter">📰</span> **21 September** Our [Autumn 2021
update](https://bigdatabiology.substack.com/p/autumn-2021-update)

<span title="paper">📄</span> **August 16** [SemiBin manuscript is online](https://www.biorxiv.org/content/10.1101/2021.08.16.456517v1)

<span title="newsletter">📰</span> **21 June** Our [Summer 2021
update](https://bigdatabiology.substack.com/p/summer-2021-update)

**25 June &amp; 5 July 2021 (Noon UTC)**: [Two hour tutorial on
NGLess](tutorials/2021-06-25-ngless/). [Registration is
required](https://forms.gle/LVHmaVBA145XRVbc8)


<span title="tool">🛠️</span> **27 May 2021** [SemiBin](https://github.com/BigDataBiology/SemiBin/)
[v0.2](https://pypi.org/project/SemiBin) released (used to be called
_S3N2Bin_).

<span title="tool">🛠️</span> **20 March 2021** First release of
[SemiBin](https://github.com/BigDataBiology/SemiBin/), our new genome binning
tool (releases on [pyPI](https://pypi.org/project/SemiBin). Also, see the
[introductory blogpost](https://big-data-biology.org/blog/2021/03/24/S3N2Bin/).

<span title="newsletter">📰</span> **14 March 2021** We started a [quarterly
newsletter](https://bigdatabiology.substack.com/). If the [blog](/blog/) is too
high-frequency for you, the newsletter will come out (exactly) four times a
year. The first edition will come later this month, but you can [subscribe
now](https://bigdatabiology.substack.com/).

<span title="tool">🛠️</span> **6 March 2021** [AMPSphere (AMP catalog)
posted](https://10.5281/zenodo.4574468)

**26 February 2021** New [call for remote interns
posted](/positions/remote-internships) posted!

### 2020

<span title="paper">📄</span> **20 December 2020** The macrel paper is [published at
PeerJ](https://peerj.com/articles/10555/). We also released [Macrel
1.0](https://github.com/BigDataBiology/macrel/releases/tag/v1.0.0) to coincide
with the publication.

<span title="paper">📄</span> **17 December 2020** [GUNC preprint
available](https://doi.org/10.1101/2020.12.16.422776)

**21 August 2020** We are looking for a [remote
intern](/positions/remote-internships/).

<span title="talk">🎤</span> **15 July 2020** We present two abstracts at the [ISMB 2020 Microbiome
Track](https://www.iscb.org/cms_addon/conferences/ismb2020/tracks/microbiomecosi):
one on [macrel](https://big-data-biology.org/software/macrel) and another on a
project on smORFs (small ORFs).

<span title="paper">📄</span> **26 April 2020**: We updated the [Macrel
preprint](https://www.biorxiv.org/content/10.1101/2019.12.17.880385v3).

<span title="tool">🛠️</span> **14 April 2020**: [NGLess
1.1.1](https://ngless.readthedocs.io/en/latest/whatsnew.html#version-1-1-1) released

<span title="tool">🛠️</span> **23 March 2020**: [Macrel 0.4.0](https://big-data-biology.org/software/macrel)
available online

<span title="tool">🛠️</span> **24 February 2020**: [NGLess
1.1](https://ngless.readthedocs.io/en/latest/whatsnew.html#version-1-1-0) released

**21 February 2020**: We are looking for students who want to [participate in
the Google Summer of Code or Tweag Fellowship](positions/gsoc-tweag/).

**14 February 2020**: We published our [commitments for software
tools](software/commitments/).

**January 2020** We are looking for a [postdoc who is interested in
antimicrobial resistance](positions/pd-embark/).

### 2019

<span title="paper">📄</span> **December 2019** Our newest preprint is online: [FACS: antimicrobial peptide
screening in genomes and
metagenomes](https://doi.org/10.1101/2019.12.17.880385) by Dias Santos-Júnior
et al.

<span title="paper">📄</span> **November 2019** Two Tara papers published (featured on the cover of the
journal Cell): [Longitudinal diversity gradients across the whole spectrum of
life](https://doi.org/10.1016/j.cell.2019.10.008) and [Gene Expression Changes
and Community Turnover Differentially Shape the Global Ocean
Metatranscriptome](https://doi.org/10.1016/j.cell.2019.10.014)

<span title="lab member">👋</span> **September 2019** [Amy Houseman](https://twitter.com/amyhouseman__) joined our
group!

<span title="talk">🎤</span> **July 2019**: [NGLess](https://ngless.readthedocs.io/en/latest/) was presented at [BOSC
2019](https://www.open-bio.org/events/bosc/), part of [ISMB/ECCB
2019](https://www.iscb.org/ismbeccb2019).

<span title="lab member">👋</span> **June 2019**: Célio Dias Santos Júnior joined our group!

<span title="paper">📄</span> **June 2019**: [NGLess](https://ngless.readthedocs.io/en/latest/) manuscript published:
[NG-meta-profiler: fast processing of metagenomes using NGLess, a
domain-specific
language](https://microbiomejournal.biomedcentral.com/articles/10.1186/s40168-019-0684-8)
in Microbiome

<span title="talk">🎤</span> **March 2019**: Our [dog microbiome
work](https://doi.org/10.1186/s40168-018-0450-3) was presented at the
[International Conference on One Health Antimicrobial Resistance
(ICOHAR)](http://www.icohar2019.org/icohar2019.html) conference in Utrecht.

