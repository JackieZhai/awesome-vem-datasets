# Awesome vEM Datasets

[![Awesome](https://awesome.re/badge.svg)](https://github.com/topics/awesome)
[![Commit](https://img.shields.io/github/last-commit/JackieZhai/awesome-vem-datasets)](https://github.com/JackieZhai/awesome-vem-datasets/commits)
[![RepoSize](https://img.shields.io/github/repo-size/JackieZhai/awesome-vem-datasets)](https://github.com/JackieZhai/awesome-vem-datasets/archive/refs/heads/master.zip)

A curated list of **volume electron microscopy (vEM)** datasets, from benchmark cubes to whole-brain and petascale connectomes, with the ground truth, portals, tools and literature needed to use them.

> vEM images a resin-embedded, heavy-metal-stained specimen as a stack of thousands of serial electron micrographs, either by repeatedly imaging and shaving the block face (SBEM, FIB-SEM) or by imaging ultrathin serial sections (ssTEM, ATUM-SEM, multibeam SEM, GridTape TEM). The result is a 3D image with nanometre voxels (typically 3&ndash;20 nm in-plane and 4&ndash;50 nm between slices) in which every membrane, organelle and chemical synapse is visible, which makes vEM the reference method for **synaptic-resolution connectomics** and a key tool for cell biology. *Nature* listed it among its [technologies to watch in 2023](https://doi.org/10.1038/d41586-023-00178-y), and *Nature Methods* named [EM-based connectomics its Method of the Year 2025](https://doi.org/10.1038/s41592-025-02988-6). Datasets now range from ~10 μm cubes to the whole adult *Drosophila* central nervous system, whole larval zebrafish brains and cubic millimetres of mouse and human cortex (> 1 PB each); reconstruction rather than imaging is the bottleneck, which is why the ground truth collected here matters. Two articles to start with: the *Nature Reviews Methods Primers* article [Volume Electron Microscopy](https://doi.org/10.1038/s43586-022-00131-9) (Peddie *et al.* 2022) for the techniques, and Moritz Helmstaedter's *Nature Reviews Neuroscience* review [Synaptic-resolution Connectomics: Towards Large Brains and Connectomic Screening](https://doi.org/10.1038/s41583-025-00998-z) (2025) for the connectomes. This list's own [background page](BACKGROUND.md) summarises sample preparation, the reconstruction pipeline and data infrastructure.


## Contents

* [Reviews](#reviews)
* [Landmark Connectomes](#landmark-connectomes)
* [Petascale Volumes](#petascale-volumes)
* [Benchmarks and Challenges](#benchmarks-and-challenges)
* [From Volume to Benchmark to Connectome](#from-volume-to-benchmark-to-connectome)
* [Accessible Ground Truth](#accessible-ground-truth)
* [Pre-training Corpora](#pre-training-corpora)
* [Data Portals and Tools](#data-portals-and-tools)
* [Related Lists and Surveys](#related-lists-and-surveys)
* [Related Code](#related-code)
* [Contribution](#contribution)

| **Page** | **What is inside** |
|:--|:--|
| [Background](BACKGROUND.md) | primer on vEM: techniques, sample preparation, from images to connectomes, data scale, programs, figures |
| [Museum of Datasets](DATASET.md) | every dataset by organism (benchmark cubes, nematodes, insects, other invertebrates, fish, birds, rodents, primates, cell biology) with species, sample, microscopy, size, resolution and links |
| [Reference](REFERENCE.md) | the papers behind the datasets, by year, with figures |
| [Research Group](GROUP.md) | labs and companies that produce vEM datasets and tools |
| [Contributing](CONTRIBUTING.md) | how to add or correct an entry |


## Reviews

*Reviews, perspectives and reports on volume EM and synaptic-resolution connectomics; by theme and year, newest first.* Two recent collections: the *Science Advances* special issue [Connectomics turns 20](https://doi.org/10.1126/sciadv.aeo3006) (December 2026; the reviews listed here are those that deal with EM) and the *Nature Methods* [Method of the Year 2025](https://www.nature.com/collections/aegegbhcdh).

### 2025 and 2026

**Connectomics: overviews and perspectives**

* Dorkenwald <i>et al.</i> [Dense Synapse-resolution Connectomes: From Fruit Fly to Zebrafish and Mouse](https://doi.org/10.1126/sciadv.aeg8814). 2026 &nbsp;<sup><i>Science Advances</i></sup>
* da Costa <i>et al.</i> [Multiscale and Multimodal Connectomes of the Mouse Brain](https://doi.org/10.1126/sciadv.aej6508). 2026 &nbsp;<sup><i>Science Advances</i></sup>
* Kyllmann <i>and</i> Keesey. [Connectomes: A Re-emerging Hub Dataset for Neuroscience](https://doi.org/10.3389/fnins.2026.1911198). 2026 &nbsp;<sup><i>Frontiers in Neuroscience</i></sup>
* *Nature Methods* editorial. [Method of the Year 2025: Electron Microscopy-based Connectomics](https://doi.org/10.1038/s41592-025-02988-6). 2025 &nbsp;<sup>[collection](https://www.nature.com/collections/aegegbhcdh)</sup>
* Helmstaedter. [Synaptic-resolution Connectomics: Towards Large Brains and Connectomic Screening](https://doi.org/10.1038/s41583-025-00998-z). 2025 &nbsp;<sup><i>Nature Reviews Neuroscience</i></sup>
* Bock. [Synaptic Connectomics: Status and Prospects](https://doi.org/10.1038/s41583-025-00957-8). 2025 &nbsp;<sup><i>Nature Reviews Neuroscience</i></sup>
* Marx. [Method of the Year: EM Connectomics](https://doi.org/10.1038/s41592-025-02906-w). 2025 &nbsp;<sup><i>Nature Methods</i>; feature</sup>
* Reid. [The Past and Future of Functional Connectomics](https://doi.org/10.1038/s41592-025-02971-1). 2025 &nbsp;<sup><i>Nature Methods</i>; comment</sup>
* Costa. [Using Comparative Connectomics to Understand Variability and Evolution in Neural Circuits](https://doi.org/10.1038/s41592-025-02946-2). 2025 &nbsp;<sup><i>Nature Methods</i>; comment</sup>
* Helmstaedter. [Optimism for Abundant Whole-brain Connectomes and Connectomic Screening](https://doi.org/10.1038/s41592-025-02941-7). 2025 &nbsp;<sup><i>Nature Methods</i>; comment</sup>
* Zanichelli <i>et al.</i> [State of Brain Emulation Report 2025](https://doi.org/10.48550/arXiv.2510.15745). 2025 &nbsp;<sup>arXiv preprint; report</sup>

**Organisms and circuits**

* Venkatachalam <i>and</i> Leifer. [The C. elegans Connectome at 40: Where Now?](https://doi.org/10.1126/sciadv.aei4901). 2026 &nbsp;<sup><i>Science Advances</i></sup>
* Kim <i>and</i> Dacey. [Synaptic Organization of the Primate Retina: Toward a Human Foveal Connectome](https://doi.org/10.1146/annurev-vision-110323-104530). 2026 &nbsp;<sup><i>Annual Review of Vision Science</i></sup>
* Lin <i>and</i> Murthy. [Linking Structure and Function: Biological Insights from Fly Connectomes](https://doi.org/10.1038/s41592-025-02949-z). 2025 &nbsp;<sup><i>Nature Methods</i>; comment</sup>

**Volume EM and other imaging methods**

* Loomba <i>et al.</i> [Volume Electron Microscopy at an Inflection Point: Challenges and Opportunities Ahead](https://doi.org/10.1515/mim-2026-0011). 2026 &nbsp;<sup><i>Methods in Microscopy</i></sup>
* Hua <i>et al.</i> [Preparing Large Biological Specimens for High-throughput Volume Electron Microscopy](https://doi.org/10.1515/mim-2026-0015). 2026 &nbsp;<sup><i>Methods in Microscopy</i></sup>
* Collins <i>et al.</i> [Comparative Prospects of Imaging Methods for Whole-brain Mammalian Connectomics](https://doi.org/10.1016/j.crmeth.2025.100988). 2025 &nbsp;<sup><i>Cell Reports Methods</i></sup>
* Khajeh <i>and</i> Lee. [Connectomics Beyond Electron Microscopy](https://doi.org/10.1038/s41592-025-02943-5). 2025 &nbsp;<sup><i>Nature Methods</i>; comment</sup>
* Kubota <i>et al.</i> [A Wide Variety of Techniques for a Volume Electron Microscopy](https://doi.org/10.1093/jmicro/dfaf011). 2025 &nbsp;<sup><i>Microscopy</i></sup>
* Suga <i>and</i> Hirabayashi. [Physical Basics of Scanning Electron Microscopy in Volume Electron Microscopy](https://doi.org/10.1093/jmicro/dfaf016). 2025 &nbsp;<sup><i>Microscopy</i></sup>
* Shi <i>and</i> Zhu. [Volume Electron Microscopy: Imaging Principles, Computational Advances and Applications in Multi-Scale Biological System](https://doi.org/10.3390/cryst16010014). 2025 &nbsp;<sup><i>Crystals</i></sup>

**AI and network analysis**

* Wang <i>et al.</i> [Network Approaches to Community Detection in Nanoscale Connectomics](https://doi.org/10.1038/s41583-026-01094-6). 2026 &nbsp;<sup><i>Nature Reviews Neuroscience</i></sup>
* Funke. [Uncertainty Quantification for Connectomics](https://doi.org/10.1038/s41592-025-02945-3). 2025 &nbsp;<sup><i>Nature Methods</i>; comment</sup>
* Shah <i>et al.</i> [Deep Learning for Brain Electron Microscopy Segmentation: Advances, Challenges, and Future Directions in Connectomics and Ultrastructure Analysis](https://doi.org/10.1016/j.cag.2025.104391). 2025 &nbsp;<sup><i>Computers & Graphics</i></sup>
* Urakubo. [A Guide to CNN-based Dense Segmentation of Neuronal EM Images](https://doi.org/10.1093/jmicro/dfaf002). 2025 &nbsp;<sup><i>Microscopy</i></sup>
* Betzel <i>et al.</i> [Rethinking Scale in Network Neuroscience: Contributions and Opportunities at the Nanoscale](https://doi.org/10.48550/arXiv.2508.16760). 2025 &nbsp;<sup>arXiv preprint</sup>

**Data sharing**

* Dorkenwald <i>and</i> Murthy. [Science in the Open: Lessons from the FlyWire Connectome](https://doi.org/10.1038/s41593-026-02541-4). 2026 &nbsp;<sup><i>Nature Neuroscience</i>; comment</sup>

**Cell biology and tissue**

* Mirvis <i>et al.</i> [A Scoping Study of the Whole-cell Imaging Literature as a Foundation for the Emerging Field of Cell Anatomy](https://doi.org/10.1186/s12915-026-02556-0). 2026 &nbsp;<sup><i>BMC Biology</i>; scoping study</sup>
* Saito. [Diverse Applications of Volume CLEM Analysis in Cell Biology: Brief Overview, Unique Techniques and Recent Notable Works](https://doi.org/10.1093/jmicro/dfag009). 2026 &nbsp;<sup><i>Microscopy</i>; mini review</sup>
* Tamada. [Volume Electron Microscopy in Axon Regeneration Research: Insights into Mitochondria, Endoplasmic Reticulum, and Membrane Contacts](https://doi.org/10.3389/fncir.2026.1870424). 2026 &nbsp;<sup><i>Frontiers in Neural Circuits</i>; mini review</sup>
* Chiappini <i>et al.</i> [Ultrastructure of Astrocytes Using Volume Electron Microscopy: A Scoping Review](https://doi.org/10.1113/jp287455). 2025 &nbsp;<sup><i>The Journal of Physiology</i>; scoping review</sup>

<details>
<summary><b>Earlier reviews, 2011 to 2024</b> (31)</summary>

**Connectomics**

* Jefferis <i>et al.</i> [Scaling up Connectomics: The Road to a Whole Mouse Brain Connectome](https://wellcome.org/insights/reports/scaling-connectomics). 2023 &nbsp;<sup>report for Wellcome</sup>
* Galili <i>et al.</i> [Connectomics and the Neural Basis of Behaviour](https://doi.org/10.1016/j.cois.2022.100968). 2022 &nbsp;<sup><i>Current Opinion in Insect Science</i></sup>
* Abbott <i>et al.</i> [The Mind of a Mouse](https://doi.org/10.1016/j.cell.2020.08.010). 2020 &nbsp;<sup><i>Cell</i></sup>
* Schröter <i>et al.</i> [Micro-connectomics: Probing the Organization of Neuronal Networks at the Cellular Scale](https://doi.org/10.1038/nrn.2016.182). 2017 &nbsp;<sup><i>Nature Reviews Neuroscience</i></sup>
* Lichtman <i>et al.</i> [The Big Data Challenges of Connectomics](https://doi.org/10.1038/nn.3837). 2014 &nbsp;<sup><i>Nature Neuroscience</i></sup>
* Helmstaedter. [Cellular-resolution Connectomics: Challenges of Dense Neural Circuit Reconstruction](https://doi.org/10.1038/nmeth.2476). 2013 &nbsp;<sup><i>Nature Methods</i></sup>
* Briggman <i>and</i> Bock. [Volume Electron Microscopy for Neuronal Circuit Reconstruction](https://doi.org/10.1016/j.conb.2011.10.022). 2012 &nbsp;<sup><i>Current Opinion in Neurobiology</i></sup>
* Lichtman <i>and</i> Denk. [The Big and the Small: Challenges of Imaging the Brain's Circuits](https://doi.org/10.1126/science.1209168). 2011 &nbsp;<sup><i>Science</i></sup>

**Organisms and circuits**

* Sigulinsky <i>et al.</i> [Retinal Connectomics: A Review](https://doi.org/10.1146/annurev-vision-102122-110414). 2024 &nbsp;<sup><i>Annual Review of Vision Science</i></sup>
* Sawant <i>et al.</i> [New Insights into Retinal Circuits Through EM Connectomics: What We Have Learnt and What Remains to Be Learned](https://doi.org/10.3389/fopht.2023.1168548). 2023 &nbsp;<sup><i>Frontiers in Ophthalmology</i>; mini review</sup>
* Markert. [Studying Zebrafish Nervous System Structure and Function in Health and Disease with Electron Microscopy](https://doi.org/10.1111/dgd.12890). 2023 &nbsp;<sup><i>Development, Growth & Differentiation</i></sup>

**Volume EM methods**

* Micheva <i>et al.</i> [Array Tomography: Trails to Discovery](https://doi.org/10.1515/mim-2024-0001). 2024 &nbsp;<sup><i>Methods in Microscopy</i></sup>
* Ohno <i>et al.</i> [Volume Electron Microscopy for Genetically and Molecularly Defined Neural Circuits](https://doi.org/10.1016/j.neures.2024.06.002). 2024 &nbsp;<sup><i>Neuroscience Research</i></sup>
* Hayashi <i>et al.</i> [Correlative Light and Volume Electron Microscopy to Study Brain Development](https://doi.org/10.1093/jmicro/dfad002). 2023 &nbsp;<sup><i>Microscopy</i>; mini review</sup>
* Marshall <i>et al.</i> [Serial Block Face-Scanning Electron Microscopy as a Burgeoning Technology](https://doi.org/10.1002/adbi.202300139). 2023 &nbsp;<sup><i>Advanced Biology</i></sup>
* Collinson <i>et al.</i> [Volume EM: A Quiet Revolution Takes Shape](https://doi.org/10.1038/s41592-023-01861-8). 2023 &nbsp;<sup><i>Nature Methods</i></sup>
* Eisenstein. [Seven Technologies to Watch in 2023](https://doi.org/10.1038/d41586-023-00178-y). 2023 &nbsp;<sup><i>Nature</i>; volume EM is one of them</sup>
* Peddie <i>et al.</i> [Volume Electron Microscopy](https://doi.org/10.1038/s43586-022-00131-9). 2022 &nbsp;<sup><i>Nature Reviews Methods Primers</i></sup>
* Kievits <i>et al.</i> [How Innovations in Methodology Offer New Prospects for Volume Electron Microscopy](https://doi.org/10.1111/jmi.13134). 2022 &nbsp;<sup><i>Journal of Microscopy</i></sup>
* Kornfeld <i>and</i> Denk. [Progress and Remaining Challenges in High-throughput Volume Electron Microscopy](https://doi.org/10.1016/j.conb.2018.04.030). 2018 &nbsp;<sup><i>Current Opinion in Neurobiology</i></sup>
* Titze <i>and</i> Genoud. [Volume Scanning Electron Microscopy for Imaging Biological Ultrastructure](https://doi.org/10.1111/boc.201600024). 2016 &nbsp;<sup><i>Biology of the Cell</i></sup>

**AI, visualization and network analysis**

* Januszewski <i>and</i> Jain. [Next-generation AI for Connectomics](https://doi.org/10.1038/s41592-024-02336-0). 2024 &nbsp;<sup><i>Nature Methods</i></sup>
* Aswath <i>et al.</i> [Segmentation in Large-scale Cellular Electron Microscopy with Deep Learning: A Literature Survey](https://doi.org/10.1016/j.media.2023.102920). 2023 &nbsp;<sup><i>Medical Image Analysis</i></sup>
* Borst <i>and</i> Leibold. [Connecting Connectomes to Physiology](https://doi.org/10.1523/jneurosci.2208-22.2023). 2023 &nbsp;<sup><i>The Journal of Neuroscience</i></sup>
* Beyer <i>et al.</i> [A Survey of Visualization and Analysis in High-Resolution Connectomics](https://doi.org/10.1111/cgf.14574). 2022 &nbsp;<sup><i>Computer Graphics Forum</i></sup>
* Motta <i>et al.</i> [Big Data in Nanoscale Connectomics, and the Greed for Training Labels](https://doi.org/10.1016/j.conb.2019.03.012). 2019 &nbsp;<sup><i>Current Opinion in Neurobiology</i></sup>

**Data sharing**

* Czymmek <i>et al.</i> [Accelerating Data Sharing and Reuse in Volume Electron Microscopy](https://doi.org/10.1038/s41556-024-01381-3). 2024 &nbsp;<sup><i>Nature Cell Biology</i></sup>

**Cell biology and tissue**

* McCafferty <i>et al.</i> [Integrating Cellular Electron Microscopy with Multimodal Data to Explore Biology across Space and Time](https://doi.org/10.1016/j.cell.2024.01.005). 2024 &nbsp;<sup><i>Cell</i></sup>
* Abe <i>and</i> Ohno. [Recent Advancement and Human Tissue Applications of Volume Electron Microscopy](https://doi.org/10.1093/jmicro/dfae047). 2024 &nbsp;<sup><i>Microscopy</i></sup>
* Schadt <i>et al.</i> [Wrapped Up: Advancements in Volume Electron Microscopy and Application in Myelin Research](https://doi.org/10.1515/mim-2024-0013). 2024 &nbsp;<sup><i>Methods in Microscopy</i></sup>
* Maiellano <i>et al.</i> [Exploiting Volume Electron Microscopy to Investigate Structural Plasticity and Stability of the Postsynaptic Compartment of Central Synapses](https://doi.org/10.3389/fncel.2023.1153593). 2023 &nbsp;<sup><i>Frontiers in Cellular Neuroscience</i>; mini review</sup>

</details>


## Landmark Connectomes

*Complete nervous systems (or brains) and the largest mammalian volumes reconstructed at synaptic resolution; newest first. Details and many more datasets are in the [museum](DATASET.md).*

| **Year** | **Organism** | **Dataset** | **Microscopy** | **Scale** | **Data** |
|:--------:|:-------------|:------------|:---------------|:----------|:---------|
| 2026 | *Drosophila*, adult male CNS (brain + VNC) | [Male CNS](DATASET.md#insects) | FIB-SEM | ~166,700 neurons, 11,710 cell types | [male-cns](https://male-cns.janelia.org/) |
| 2026 | *Drosophila*, adult female brain + VNC | [BANC](DATASET.md#insects) | ssTEM (GridTape) | 155,916 neurons, ~218 M synaptic links | [codex](https://codex.flywire.ai/banc) |
| 2025 | Mouse, visual cortex (~1 mm<sup>3</sup>) | [MICrONS](DATASET.md#mouse-and-other-rodents) | autoTEM | ~200,000 cells, 524 M synapses | [microns-explorer](https://www.microns-explorer.org/cortical-mm3) |
| 2025 | *Platynereis* larva, whole body | [Platynereis](DATASET.md#other-invertebrates-and-chordates) | ssTEM | 9,162 cells, 966 neurons, 32,381 synapses | [catmaid](https://catmaid.jekelylab.ex.ac.uk) |
| 2025 | Zebrafish larva, brain + anterior spinal cord | [Fish1](DATASET.md#fish) | ATUM-mSEM | ~187,000 cells, ~39 M synapses (preprint) | [fish1](https://fish1-release.storage.googleapis.com/index.html) |
| 2025 | Zebrafish larva, brain + anterior spinal cord + retina | [Fish-X](DATASET.md#fish) | ATUM-SEM | ~177,000 cells without the retina, ~25 M postsynaptic densities (preprint) | [neuroglancer](https://ng.zebrafish.digital-brain.cn/Fish-X/Brain_EM_images) |
| 2025 | *Drosophila*, adult optic lobe | [Optic Lobe](DATASET.md#insects) | FIB-SEM | ~53,000 neurons, 732 cell types | [neuprint](https://neuprint.janelia.org/) |
| 2024 | *Drosophila*, adult female brain | [FAFB / FlyWire](DATASET.md#insects) | ssTEM (TEMCA2) | 139,255 neurons, 54.5 M synapses | [codex](https://codex.flywire.ai/) |
| 2024 | *Drosophila*, adult male VNC | [MANC](DATASET.md#insects) | FIB-SEM | ~23,000 neurons, ~10 M presynaptic sites | [neuprint](https://neuprint.janelia.org/) |
| 2024 | *Drosophila*, adult female VNC | [FANC](DATASET.md#insects) | ssTEM (GridTape) | ~14,600 neuronal cell bodies, ~45 M synapses | [bossdb](https://bossdb.org/project/phelps_hildebrand_graham2021) |
| 2024 | Human temporal cortex (~1 mm<sup>3</sup>) | [H01](DATASET.md#primates-and-human) | ATUM-mSEM | ~57,000 cells, ~150 M synapses, 104 proofread neurons | [h01-release](https://h01-release.storage.googleapis.com/landing.html) |
| 2023 | *Drosophila* larva, brain | [L1EM](DATASET.md#insects) | ssTEM | 3,016 neurons, 548,000 synapses | [catmaid](https://l1em.catmaid.virtualflybrain.org/) |
| 2021 | *C. elegans*, birth to adulthood | [Witvliet2020](DATASET.md#nematodes) | ATUM-SEM + ssTEM | 8 brains, 187&ndash;224 cells each | [nemanode](https://nemanode.org/) |
| 2020 | *Drosophila*, adult central brain | [Hemi-brain](DATASET.md#insects) | FIB-SEM | ~25,000 neurons, ~20 M synapses | [neuprint](https://neuprint.janelia.org/) |
| 2019 | *C. elegans*, both sexes | [WormWiring](DATASET.md#nematodes) | ssTEM | 302 / 385 neurons | [wormwiring](https://wormwiring.org/) |
| 2016 | *Ciona* larva, CNS | [Ciona Larva](DATASET.md#other-invertebrates-and-chordates) | ssTEM | 177 neurons, 6,618 synapses | [cionectome](https://morphonet.org/2Tn9x6ZF) |
| 1986 | *C. elegans* hermaphrodite | [MoW](DATASET.md#nematodes) | ssTEM | 302 neurons, ~5,000 chemical synapses | [wormatlas](https://www.wormatlas.org) |

*In progress:* the BRAIN CONNECTS mouse hippocampal formation (~10 mm<sup>3</sup>, multibeam SEM) and [Fish Fire&Wire](https://www.janelia.org/fish-firewire) (whole-brain activity + EM of the same larval zebrafish); see [Programs and Initiatives](BACKGROUND.md#programs-and-initiatives).


## Petascale Volumes

| **Year** | **Name** | **Sample** | **Microscopy** | **Voxel (nm)** | **Raw data** | **Producer** | **Link** |
|:--------:|:---------|:-----------|:---------------|:---------------|:-------------|:-------------|:---------|
| 2026 | MEC (Shi *et al.*, preprint) | mouse medial entorhinal cortex (1.04&times;0.92&times;0.59 mm) | ATUM-mSEM | 4&times;4&times;35 | ~1.2 PB | Hefei Comprehensive National Science Center, USTC, Fudan | no public data yet |
| 2025 | CA1 (Corteze *et al.*, preprint) | mouse hippocampal CA1 (1.10&times;0.92&times;0.14 mm) | ATUM-mSEM | 4&times;4&times;35 | ~0.5 PB | MPI for Brain Research | https://wklink.org/7023 |
| 2024 | Barrel column (Sievers *et al.*, preprint) | mouse S1, one barrel column (1.3&times;1.3&times;0.25 mm) | ATUM-mSEM | 4&times;4&times;35 | ~1.1 PB | MPI for Brain Research | https://wklink.org/7122 (sample of 150&times;150&times;150 μm) |
| 2021 | H01 | human temporal cortex (~1 mm<sup>3</sup>) | ATUM-mSEM | 4&times;4&times;33 | ~1.8 PB (1.4 PB aligned) | Harvard, Google | https://h01-release.storage.googleapis.com/data.html |
| 2021 | MICrONS (mm<sup>3</sup>) | mouse visual cortex (~1 mm<sup>3</sup>) | autoTEM | 4&times;4&times;40 | ~2 PB | Princeton, Allen, Baylor | https://microns-explorer.org/ |

*Rule of thumb:* 1 mm<sup>3</sup> at 4&times;4&times;40 nm is ~1.6&times;10<sup>15</sup> voxels, i.e. ~1.6 PB of 8-bit raw data.


## Benchmarks and Challenges

| **Year** | **Name** | **Task** | **Data** | **Venue** | **Link** |
|:--------:|:---------|:---------|:---------|:---------:|:---------|
| 2026 | vEM-Bench | end-to-end analysis by AI agents: segmentation, measurement and conclusions | 235 tasks from 16 public vEM sources in 7 species (100 public) | arXiv preprint | https://github.com/fenglingbai/vEM-Bench |
| 2026 | BrainEM | neuron instance segmentation across datasets | 53 volumes from 16 datasets in 5 species | NeurIPS 2026 | https://github.com/kwinderic/BrainEM |
| 2026 | ConnectomeBench2 | split and merge decisions for automated proofreading | mouse, human, zebrafish and fly connectomes | NeurIPS 2026 | https://github.com/timfarkas/ConnectomeBench2 |
| 2026 | SynEM-Bench | synapse and synaptic partner detection across species | 56 blocks from 9 datasets | Zenodo | https://zenodo.org/records/24526059 |
| 2026 | MitoEM 2.0 | mitochondria instance segmentation of hard cases | 8 subsets, FIB-SEM, ssSEM and SBEM | *Scientific Data* | https://github.com/pliu-ai/MitoEM2.0 |
| 2025 | CellMap | 3D semantic + instance segmentation of 48 organelle classes | FIB-SEM of cells and tissues imaged at 2&ndash;8 nm (labels at 2&ndash;64 nm); submissions closed in December 2025 | Janelia | https://cellmapchallenge.janelia.org/ |
| 2025 | ConnectomeBench | proofreading with (multimodal) LLMs | MICrONS, FlyWire | NeurIPS 2025 | https://github.com/jffbrwn2/ConnectomeBench |
| 2024 | NISB | neuron instance segmentation | synthetic volumes, mostly modeled on J0126: 158 cubes of 27 μm per side in 9 settings, 9&times;9&times;20 nm (the LICONN setting is 9&times;9&times;12 nm) | Connectomics Conf | https://structuralneurobiologylab.github.io/nisb/# |
| 2023 | WASPSYN | domain-adaptive synapse detection | micro-wasp FIB-SEM, 8 nm | ISBI 2023 | https://codalab.lisn.upsaclay.fr/competitions/9169 |
| 2023 | XPRESS <sup>X-ray, not EM</sup> | myelinated-axon segmentation | mouse white matter, XNH 100 nm | ISBI 2023 | https://xpress.grand-challenge.org/ |
| 2021 | MitoEM | mitochondria instance segmentation | rat + human cortex, mSEM | ISBI 2021 | https://mitoem.grand-challenge.org/ |
| 2021 | AxonEM | axon instance segmentation | mouse cortex (ssTEM) + human cortex (ATUM-mSEM) | MICCAI 2021 | https://axonem.grand-challenge.org/ |
| 2021 | NucMM | nucleus instance segmentation | zebrafish (vEM) + mouse (micro-CT) | MICCAI 2021 | https://nucmm.grand-challenge.org/ |
| 2018 | STAR | generalization of neuron segmentation to an unseen volume | mouse retina SBEM (384<sup>3</sup> voxels), labels withheld; submissions closed | &ndash; | https://doi.org/10.5281/zenodo.1490123 |
| 2016 | CREMI | neurons, synaptic clefts, synaptic partners | FAFB ssTEM | MICCAI 2016 | https://cremi.org/ |
| 2013 | SNEMI3D | 3D neurite segmentation | Kasthuri15 ATUM-SEM | ISBI 2013 | https://snemi3d.grand-challenge.org/ |
| 2012 | ISBI | 2D membrane segmentation | *Drosophila* VNC ssTEM | ISBI 2012 | https://imagej.net/events/isbi-2012-segmentation-challenge |


## From Volume to Benchmark to Connectome

*Many benchmark subsets were cut from larger volumes that were later reconstructed as connectomes. Use this table to find the parent data and to avoid train/test leakage.*

| **Full set** | **Subset** | **Connectome** | **Link** |
|:------------:|:----------:|:--------------:|:--------:|
| FAFB | CREMI-A/B/C; neurotransmitter labels; ConnectomeBench; ConnectomeBench2; SynEM-Bench (part) | FlyWire | https://codex.flywire.ai/ |
| Kasthuri15 | SNEMI3D/AC3/AC4 | saturated reconstruction (two cylinders) | https://lichtman.rc.fas.harvard.edu/vast/ |
| Hemi-brain | Hemi-brain training set (LSD); SynEM-Bench (part) | Hemi-brain v1.2.3 | https://neuprint.janelia.org/ |
| FIB-25 | FIB-25 training set (FFN, LSD) | seven-column medulla | https://www.janelia.org/tools-and-data-release |
| J0126 | J0126 training set (FFN, LSD &ldquo;Zebrafinch&rdquo;); NISB (style of the synthetic volumes) | | https://syconn.esc.mpcdf.mpg.de/ |
| MICrONS Layer 2/3 (Pinky) | Pinky training stacks; AxonEM (mouse) | layer 2/3 connectome (450 neurons) | https://www.microns-explorer.org/phase1 |
| MICrONS (mm<sup>3</sup>) | minnie training stacks; BvEM (mouse); ConnectomeBench; ConnectomeBench2 | MICrONS functional connectome | https://www.microns-explorer.org/cortical-mm3 |
| H01 | AxonEM (human); BvEM (human); ConnectomeBench2; SynEM-Bench (part) | 104 proofread neurons + automated reconstruction | https://h01-release.storage.googleapis.com/landing.html |
| Megaphragma whole-brain FIB-SEM | WASPSYN; SynEM-Bench (part) | | https://codalab.lisn.upsaclay.fr/competitions/9169 |
| L1EM (larval CNS) | | larval Drosophila whole-brain connectome | https://l1em.catmaid.virtualflybrain.org/ |
| Male CNS | | male Drosophila CNS connectome (same sample as the optic-lobe dataset) | https://male-cns.janelia.org/ |
| BANC | | brain-and-nerve-cord connectome | https://bossdb.org/project/bates_phelps_kim_yang2025 |
| ek563 (Briggman 2011 retina) | SegEM retina training set | | https://webknossos.org/publications/5c5ab41196ec36b84da1fd0f |
| e2198 | EyeWire cubes; STAR test volume | retinal direction-selectivity circuit + ganglion-cell museum | https://museum.eyewire.org/ |
| e2006 | e2006 training cubes | inner plexiform layer dense connectome (950 neurons) | https://webknossos.org/publications/5c5ab4d696ec36b84da1fd10 |
| S1 SBEM (2012-09-28_ex145) | SegEM cortex training set | L4dense connectome | https://webknossos.org/publications/5db1ddabdf0a57ec5ce52e0f |
| S1 mSEM (Sievers) | | first complete cortical column connectome | https://wklink.org/7122 |
| MEC SBEM (Schmidt) | | axonal synapse sorting in rat medial entorhinal cortex | https://webknossos.org/publications/5c5ab59796ec36b84da1fd12 |
| Bock2011 | | V1 functional network | https://bossdb.org/project/bock2011 |
| Lee2016 | | V1 excitatory network (function + structure) | https://bossdb.org/project/lee2016 |
| dLGN | | visual thalamus network | https://bossdb.org/project/morgan2020 |
| Cerebellum (Nguyen) | | cerebellar pattern-separation circuit | https://bossdb.org/project/nguyen_thomas2022 |
| Svara2022 (mapzebrain) | | whole-brain larval zebrafish reconstruction (~121,000 cell nuclei) | https://mapzebrain.org |
| Fish1 | ConnectomeBench2 | whole-brain 7-dpf larval zebrafish community connectome | https://fish1-release.storage.googleapis.com/index.html |


## Accessible Ground Truth

*Labeled data for training and evaluating segmentation, detection and proofreading models, grouped by task and listed newest first.* The *Ground truth* column says how much is labeled and publicly available, in the unit that fits the task (voxels, instances, neurons, image pairs). *Resolution* is the voxel size at which the sample was imaged; a second line (<i>labels:</i>) gives the voxel size of the labels only where it differs, for example because they were drawn on downsampled images. Labels that are withheld for a challenge or that are only automated predictions are named in the note. &ldquo;Fly&rdquo; is <i>Drosophila melanogaster</i>; 520<sup>3</sup> stands for 520x520x520 voxels.

<table>
    <tr>
        <th>Name<br><i>year</i></th>
        <th>Sample<br><i>microscopy</i></th>
        <th>Resolution<br><i>nm<sup>3</sup></i></th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ground&nbsp;truth&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Link</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Note&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
    </tr>
    <tr>
        <td colspan="6"><b>Neurons: dense voxel labels</b></td>
    </tr>
    <tr>
        <td>Octo evaluation set<br><i>2026</i></td>
        <td>fly larval central nervous system<br><i>FIB-SEM</i></td>
        <td>8x8x8</td>
        <td>27 neuron cutouts (256x256 voxels in plane, 256 to 8,448 sections, ~6 billion voxels)<br>1 region of 1,572x1,269x202 voxels with mitochondria and glia<br>3 synapse cubes (~5.4 μm per side)</td>
        <td><a href="https://zenodo.org/records/22832866">zenodo</a></td>
        <td>automatic labels that were then proofread automatically or by hand (Mohinta <i>et al.</i> 2026, preprint); the synapse cubes are also in SynEM-Bench</td>
    </tr>
    <tr>
        <td>Wafer (MEC)<br><i>2025</i></td>
        <td>mouse medial entorhinal cortex<br><i>mSEM</i></td>
        <td>4x4x35<br><i>labels: 8x8x35</i></td>
        <td>6 blocks of 1250x1250x125 voxels<br>(10x10x4.4 μm each, 1.17 billion voxels)</td>
        <td><a href="https://huggingface.co/datasets/cyd0806/wafer_EM">huggingface</a></td>
        <td>TokenUnify (ICCV 2025); 4 training, 1 validation and 1 test block; needs a Hugging Face login and a form that is approved automatically</td>
    </tr>
    <tr>
        <td>DenSpineEM<br><i>2025</i></td>
        <td>mouse somatosensory cortex (Kasthuri15); mouse visual and human temporal cortex (AxonEM volumes)<br><i>ATUM-SEM, ssTEM, ATUM-mSEM</i></td>
        <td>3x3x30<br>3.58x3.58x40<br>4x4x33<br><i>labels: 6x6x30, 7x7x40, 8x8x33</i></td>
        <td>4,476 dendritic spines on 70 dendrites (3,827 on 50 / 335 on 10 / 314 on 10)</td>
        <td><a href="https://huggingface.co/datasets/pytc/DenSpineEM">huggingface</a></td>
        <td>dendrite and spine instance labels with point clouds, without the EM images (Gu <i>et al.</i> 2025)</td>
    </tr>
    <tr>
        <td>LSD benchmark volumes<br><i>2023</i></td>
        <td>fly central brain (hemibrain); also J0126 and FIB-25<br><i>FIB-SEM, SBEM</i></td>
        <td>8x8x8<br>9x9x20<br>10x10x10</td>
        <td>hemibrain: 6 blocks of 520<sup>3</sup> + 2 of 256<sup>3</sup> voxels (449 μm<sup>3</sup>) and 3 sparsely labeled test regions with proofread neurons (12&ndash;22 μm per side)</td>
        <td><a href="https://github.com/funkelab/lsd">github</a><br><a href="https://open-neurodata.s3.amazonaws.com/funke/structure.md">aws (file tree)</a></td>
        <td>training and evaluation data of Local Shape Descriptors (Sheridan <i>et al.</i> 2023) at s3://open-neurodata/funke/; the Zebrafinch and FIB-25 parts are the same labels as the J0126 and FIB-25 rows</td>
    </tr>
    <tr>
        <td>AxonEM<br><i>2021</i></td>
        <td>mouse visual cortex (MICrONS Pinky); human temporal cortex (H01)<br><i>ssTEM, ATUM-mSEM</i></td>
        <td>3.58x3.58x40<br>4x4x33<br><i>labels: 7x7x40, 8x8x33</i></td>
        <td>18 blocks of 512x512x50 voxels: 9 mouse (3.7x3.7x2 μm) + 9 human (4.1x4.1x1.7 μm)</td>
        <td><a href="https://axonem.grand-challenge.org/">grand-challenge</a><br><a href="https://huggingface.co/datasets/pytc/AxonEM">huggingface</a></td>
        <td>test labels (~18,000 axons in two 30x30x30 μm volumes) are withheld and scored by the challenge server; the paper writes 8x8x30 for the human labels</td>
    </tr>
    <tr>
        <td>MICrONS Pinky (training)<br><i>2021</i></td>
        <td>mouse visual cortex, layer 2/3<br><i>ssTEM</i></td>
        <td>3.58x3.58x40</td>
        <td>12 stacks, 512x512x100 to 2048x2048x256 voxels<br>(up to 7.3x7.3x10.2 μm)</td>
        <td><a href="https://zenodo.org/records/5760218">zenodo</a><br><a href="https://bossdb.org/project/microns_pinky2021">bossdb</a></td>
        <td>HDF5 with neuron, mitochondria and synapse (PSD) labels; some stacks are only partly labeled; the same record holds training stacks of the MICrONS mm<sup>3</sup> (minnie) and basil volumes</td>
    </tr>
    <tr>
        <td>J0126 (training)<br><i>2018</i></td>
        <td>zebra finch area X<br><i>SBEM</i></td>
        <td>9x9x20</td>
        <td>33 blocks of 150<sup>3</sup> or 256x256x128 voxels (131 million voxels, ~200 μm<sup>3</sup>)<br>12 validation + 50 test skeletons (13.5 and 97 mm)</td>
        <td><a href="https://storage.googleapis.com/j0126-nature-methods-data/GgwKmcKgrcoNxJccKuGIzRnQqfit9hnfK1ctZzNbnuU/README.txt">bucket (file list)</a></td>
        <td>FFN training and evaluation data; the labels are aligned to <code>rawdata</code>, not to <code>rawdata_realigned</code></td>
    </tr>
    <tr>
        <td>CREMI A/B/C<br><i>2016</i></td>
        <td>fly adult brain (FAFB)<br><i>ssTEM</i></td>
        <td>4x4x40</td>
        <td>3 blocks of 1250x1250x125 voxels (5x5x5 μm each)<br>1,965 synaptic partner pairs</td>
        <td><a href="https://cremi.org/data/">cremi</a></td>
        <td>neuron, synaptic cleft and partner labels; labels of the test blocks A+/B+/C+ are withheld; realigned and partly re-annotated copies are in the <a href="https://zenodo.org/records/5748891">FlyWire training data</a></td>
    </tr>
    <tr>
        <td>FIB-25 (training)<br><i>2015</i></td>
        <td>fly optic medulla<br><i>FIB-SEM</i></td>
        <td>10x10x10</td>
        <td>2 blocks of 520<sup>3</sup> + 2 of 250<sup>3</sup> voxels<br>(5.2 and 2.5 μm per side, 312 million voxels in total)</td>
        <td><a href="https://github.com/google/ffn#sample-data">ffn-sample</a><br><a href="https://github.com/janelia-flyem/neuroproof_examples">neuroproof</a></td>
        <td>dense neuron labels; the neuroproof repository has labels for 2 of the 4 blocks, the FFN sample bucket for 3 and the LSD bucket for all 4 (its copies are labeled 8 nm)</td>
    </tr>
    <tr>
        <td>Harris2015<br><i>2015</i></td>
        <td>rat hippocampal CA1 neuropil<br><i>ssTEM</i></td>
        <td>~2.2x2.2x59<br>~2.2x2.2x49</td>
        <td>3 volumes, 231 μm<sup>3</sup> in total (9.8 + 43.2 + 178.2)<br>683 synapses</td>
        <td><a href="https://bossdb.org/project/harris2015">bossdb</a><br><a href="https://huggingface.co/datasets/SynapseWeb/kh2015">huggingface</a></td>
        <td>every dendrite, axon, glial process and synapse traced within each volume</td>
    </tr>
    <tr>
        <td>SNEMI3D (AC3/AC4)<br><i>2013</i></td>
        <td>mouse somatosensory cortex (Kasthuri15)<br><i>ATUM-SEM</i></td>
        <td>3x3x30<br><i>labels: 6x6x30</i></td>
        <td>AC4 (train): 1024x1024x100 voxels (6.1x6.1x3 μm)<br>AC3: 1024x1024x256 voxels (6.1x6.1x7.7 μm)</td>
        <td><a href="https://snemi3d.grand-challenge.org/">grand-challenge</a><br><a href="https://zenodo.org/records/7142003">zenodo</a><br><a href="https://lichtman.rc.fas.harvard.edu/vast/AC3AC4Package.zip">AC3/AC4 (zip)</a></td>
        <td>dense neurites; the challenge test set is the first 100 sections of AC3, whose labels are public in the AC3/AC4 package and in EMNeuron, so check for leakage (the package numbers its EM images in the opposite order to its labels)</td>
    </tr>
    <tr>
        <td>ISBI 2012<br><i>2012</i></td>
        <td>fly ventral nerve cord (first instar larva)<br><i>ssTEM</i></td>
        <td>4x4x50</td>
        <td>2 stacks of 512x512x30 voxels (2x2x1.5 μm each)</td>
        <td><a href="https://imagej.net/events/isbi-2012-segmentation-challenge">imagej</a><br><a href="https://downloads.imagej.net/ISBI-2012-challenge.zip">zip</a></td>
        <td>2D membrane labels for the training and, since the challenge closed, the test stack</td>
    </tr>
    <tr>
        <td colspan="6"><b>Neurons: proofread reconstructions, skeletons and connectivity tables</b></td>
    </tr>
    <tr>
        <td>FlyWire v783<br><i>2024</i></td>
        <td>fly adult female brain (FAFB)<br><i>ssTEM (TEMCA2)</i></td>
        <td>4x4x40</td>
        <td>139,255 neurons<br>54.5 million synapses (16.8 million table rows, one per neuron pair and neuropil)</td>
        <td><a href="https://zenodo.org/records/10676866">zenodo</a><br><a href="https://codex.flywire.ai/">codex</a><br><a href="https://github.com/flyconnectome/flywire_annotations">annotations</a></td>
        <td>proofread whole-brain connectome as synapse table and edge list, with cell-type annotations</td>
    </tr>
    <tr>
        <td>L1EM adjacency<br><i>2023</i></td>
        <td>fly larval brain (first instar)<br><i>ssTEM</i></td>
        <td>3.8x3.8x50</td>
        <td>2,952 neurons<br>110,677 connections (352,611 synapses)</td>
        <td><a href="https://github.com/brain-networks/larval-drosophila-connectome">github</a></td>
        <td>connectivity matrices from the supplement of Winding <i>et al.</i> 2023; the paper reports 3,016 neurons and 548,000 synapses in total</td>
    </tr>
    <tr>
        <td>H01<br><i>2021</i></td>
        <td>human temporal cortex<br><i>ATUM-mSEM</i></td>
        <td>4x4x33<br><i>labels: 8x8x33</i></td>
        <td>104 proofread neurons</td>
        <td><a href="https://h01-release.storage.googleapis.com/landing.html">google</a><br><a href="https://storage.googleapis.com/h01-release/data/20210601/proofread_104/skeletons/104_proofread_neurons_swc.zip">swc-zip</a></td>
        <td>proofread cells as segmentation, meshes and SWC skeletons with subcellular annotations; the ~150 million synapses of the release are automated predictions</td>
    </tr>
    <tr>
        <td>Witvliet connectomes<br><i>2021</i></td>
        <td><i>C. elegans</i> brain, birth to adulthood<br><i>ATUM-SEM, ssTEM</i></td>
        <td>0.64&ndash;2 in-plane, 30&ndash;50 axial</td>
        <td>8 connectomes (187&ndash;224 cells and 1,296&ndash;7,970 chemical synapses each)</td>
        <td><a href="https://github.com/zhenlab-ltri/NemaNode/tree/master/src/server/populate-db/raw-data">nemanode (tables)</a><br><a href="https://nemanode.org/">nemanode</a><br><a href="https://zenodo.org/records/5637219">zenodo (3D models)</a></td>
        <td>developmental connectivity tables of Witvliet <i>et al.</i> 2021</td>
    </tr>
    <tr>
        <td>Hemi-brain v1.2<br><i>2020</i></td>
        <td>fly adult central brain<br><i>FIB-SEM</i></td>
        <td>8x8x8</td>
        <td>~25,000 neurons<br>~20 million synapses</td>
        <td><a href="https://www.janelia.org/project-team/flyem/hemibrain">janelia</a><br><a href="https://neuprint.janelia.org/">neuprint</a></td>
        <td>proofread segmentation of a 275x316x331 μm bounding box at gs://neuroglancer-janelia-flyem-hemibrain; synapses are machine-detected, as are the ~6 million mitochondria of the release</td>
    </tr>
    <tr>
        <td>L4dense<br><i>2019</i></td>
        <td>mouse barrel cortex, layer 4<br><i>SBEM</i></td>
        <td>11.24x11.24x28</td>
        <td>89 neurons, 34,221 axons and ~400,000 synapses reconstructed<br>training data, offline: 7 cubes with synapse, vesicle and mitochondria labels (6 of 3.4x3.4x3.4 μm, 1 of 5.8x5.8x7.2 μm) and 3 densely traced (5 μm)<sup>3</sup> volumes</td>
        <td><a href="https://webknossos.org/publications/5db1ddabdf0a57ec5ce52e0f">webknossos</a><br><a href="https://gitlab.mpcdf.mpg.de/connectomics/L4dense">code</a></td>
        <td>Motta <i>et al.</i> 2019; the original download server is offline (December 2026), so only the image volume and the reconstruction can be browsed; the <a href="https://web.archive.org/web/20230928232638/http://l4dense2019.brain.mpg.de/">archived page</a> lists the training files</td>
    </tr>
    <tr>
        <td>HVC skeletons<br><i>2017</i></td>
        <td>zebra finch HVC<br><i>SBEM</i></td>
        <td>11x11x29</td>
        <td>9 axons with 528 classified postsynaptic dendrites<br>12 HVC(RA) neurons</td>
        <td><a href="https://github.com/jmrk84/HVC_paper/releases/download/publication/data.zip">github (zip)</a><br><a href="https://webknossos.org/publications/5c5ae90396ec36b84da1fd16">webknossos</a></td>
        <td>KNOSSOS skeletons of Kornfeld <i>et al.</i> 2017</td>
    </tr>
    <tr>
        <td>e2006<br><i>2013</i></td>
        <td>mouse retina, inner plexiform layer<br><i>SBEM</i></td>
        <td>16.5x16.5x25</td>
        <td>950 neurons (0.64 m of neurite, traced redundantly as 2.6 m of skeletons)<br>offline: 12 training cubes of 128<sup>3</sup> to 240<sup>3</sup> voxels</td>
        <td><a href="https://webknossos.org/publications/5c5ab4d696ec36b84da1fd10">webknossos</a><br><a href="https://bossdb.org/project/helmstaedter2013">bossdb</a></td>
        <td>Helmstaedter <i>et al.</i> 2013; image and segmentation online; the original server with skeletons, contact matrices and training cubes is offline (December 2026)</td>
    </tr>
    <tr>
        <td colspan="6"><b>Synapses, vesicles and neurotransmitters</b></td>
    </tr>
    <tr>
        <td>SynEM-Bench<br><i>2026</i></td>
        <td>adult and larval fly, micro-wasp, army ant, sweat bee and human (9 datasets of brain and nerve cord)<br><i>FIB-SEM, SBEM, ssTEM, ATUM-mSEM</i></td>
        <td>8x8x8<br>8x8x50, 10x10x50, 4x4x40, 4x4x33</td>
        <td>56 blocks (42 training, 14 test)<br>12,606 pre- and 24,704 postsynaptic points, 24,727 partner pairs</td>
        <td><a href="https://zenodo.org/records/24526059">zenodo</a></td>
        <td>annotations are not exhaustive in some ant and FAFB blocks; includes CREMI and WASPSYN, so check for leakage</td>
    </tr>
    <tr>
        <td>Male CNS synapses<br><i>2026</i></td>
        <td>fly adult male central nervous system<br><i>FIB-SEM</i></td>
        <td>8x8x8</td>
        <td>162 boxes, mostly 300<sup>3</sup> voxels (2.4 μm per side)<br>3,490 presynaptic points, 19,783 connections</td>
        <td><a href="https://storage.googleapis.com/flyem-male-cns/v1.0/synapse-ground-truth/malecns-v1.0-synapse-ground-truth-boxes.csv">boxes (csv)</a><br><a href="https://storage.googleapis.com/flyem-male-cns/v1.0/synapse-ground-truth/malecns-v1.0-synapse-ground-truth-presyn-points.csv">presynapses (csv)</a><br><a href="https://storage.googleapis.com/flyem-male-cns/v1.0/synapse-ground-truth/malecns-v1.0-synapse-ground-truth-pre-post-connections.csv">connections (csv)</a></td>
        <td>dense annotations used to evaluate synapse detection (Berg <i>et al.</i> 2026)</td>
    </tr>
    <tr>
        <td>Dense core vesicles<br><i>2026</i></td>
        <td>fly brain (FAFB); fly brain and nerve cord (BANC)<br><i>ssTEM, ssTEM (GridTape)</i></td>
        <td>4x4x40<br>4x4x45<br><i>labels: 8x8x40, 8x8x45</i></td>
        <td>104 hand-labeled cutouts (FAFB: 46 cell body, 8 whole cell; BANC: 46 cell body, 4 whole cell)</td>
        <td><a href="https://doi.org/10.7910/DVN/AJTJKJ">dataverse</a><br><a href="https://github.com/htem/drosophila_dense_core_vesicles">github</a></td>
        <td>binary masks of vesicles (Azatian <i>et al.</i> 2026, preprint); ~437 million further vesicles are automatic detections</td>
    </tr>
    <tr>
        <td>SynapseNet<br><i>2025</i></td>
        <td>mouse hippocampal synapses<br><i>electron tomography</i></td>
        <td>1.55 isotropic</td>
        <td>175 tomograms with vesicle and 176 with active-zone labels</td>
        <td><a href="https://doi.org/10.5281/zenodo.14330011">zenodo</a></td>
        <td>public part of 117,112 vesicles in 337 tomograms (Muth <i>et al.</i> 2025); electron tomography rather than serial-section vEM</td>
    </tr>
    <tr>
        <td>Neurotransmitter labels<br><i>2024</i></td>
        <td>fly adult brain (FAFB and hemibrain)<br><i>ssTEM, FIB-SEM</i></td>
        <td>4x4x40<br>8x8x8</td>
        <td>211,564 presynapses of 906 neurons (FAFB)<br>840,535 presynapses of 3,923 neurons (hemibrain)</td>
        <td><a href="https://zenodo.org/records/10593546">zenodo</a></td>
        <td>transmitter (ACh, Glu, GABA, DA, 5-HT, octopamine) taken from the literature per cell type (Eckstein <i>et al.</i> 2024); a <a href="https://zenodo.org/records/20818142">curated table</a> covers 5,680 cell-type names</td>
    </tr>
    <tr>
        <td>WASPSYN<br><i>2023</i></td>
        <td>micro-wasp brain (3 animals)<br><i>FIB-SEM</i></td>
        <td>8x8x8</td>
        <td>5 blocks (4 of 416<sup>3</sup>, 1 of 400<sup>3</sup> voxels; ~3.3 μm per side)<br>983 pre- and 4,252 postsynaptic points</td>
        <td><a href="https://codalab.lisn.upsaclay.fr/competitions/9169">codalab</a></td>
        <td>domain adaptation across 3 brains; labels of the 9 test blocks are withheld</td>
    </tr>
    <tr>
        <td>FAFB Synapses (synful)<br><i>2021</i></td>
        <td>fly adult brain (FAFB)<br><i>ssTEM (TEMCA2)</i></td>
        <td>4x4x40</td>
        <td>146,643 connections in 4 brain regions</td>
        <td><a href="https://zenodo.org/records/4633135">zenodo</a><br><a href="https://cremi.org/static/data/20191211_fafbv14_buhmann2019_li20190805.db">whole brain (14.9 GB)</a></td>
        <td>evaluation ground truth of Buhmann <i>et al.</i> 2021; the whole-brain file holds 244 million predicted partner pairs</td>
    </tr>
    <tr>
        <td>Synapse178<br><i>2018</i></td>
        <td>mouse cortex<br><i>ATUM-SEM</i></td>
        <td>2x2x50<br><i>labels: 4x4x50</i></td>
        <td>1 stack of 3808x4288x178 voxels (~15.2x17.2x8.9 μm)<br>1,230 synapses</td>
        <td><a href="https://huggingface.co/datasets/JinyueGuo1998/Synapse178">huggingface</a></td>
        <td>synaptic junctions outlined by three annotators (Li <i>et al.</i> 2018); the hosted copy has half the published in-plane size</td>
    </tr>
    <tr>
        <td colspan="6"><b>Organelles, nuclei and blood vessels</b></td>
    </tr>
    <tr>
        <td>MitoEM 2.0<br><i>2026</i></td>
        <td>pancreas, brain, kidney, cell lines, fly spermatocytes and others (8 subsets)<br><i>FIB-SEM, ssSEM, SBEM</i></td>
        <td>3&ndash;8 in-plane, 3.4&ndash;15 axial (FIB-SEM)<br>4&ndash;15 in-plane, 30&ndash;40 axial (others)<br><i>labels: 16x16x16, 8x8x30, 15x15x40</i></td>
        <td>49 volumes, 24.5 billion voxels, 13,032 mitochondria (November 2026 version)<br>45 volumes, 21.7 billion voxels (version used in the paper, whose table counts 8,114 mitochondria)</td>
        <td><a href="https://doi.org/10.5281/zenodo.17613832">zenodo</a><br><a href="https://doi.org/10.6019/S-BIAD2808">bioimage-archive</a><br><a href="https://github.com/pliu-ai/MitoEM2.0">github</a></td>
        <td>hard cases (dense, hyperfused and thin mitochondria) with official splits (Liu <i>et al.</i> 2026); the link opens the newest version, the paper uses <a href="https://doi.org/10.5281/zenodo.20417683">zenodo.20417683</a>; the Stem subset is labeled 8x8x30 in its files, but its source volume is 15x15x40</td>
    </tr>
    <tr>
        <td>MitoVerse<br><i>2026</i></td>
        <td>mouse, human, rat, monkey, zebrafish, fly and <i>C. elegans</i> (13 source sets)<br><i>FIB-SEM, ssSEM, ssTEM, SBEM</i></td>
        <td>varies by source: 2&ndash;15 in-plane, 2&ndash;50 axial<br><i>labels: 8&ndash;24 isotropic; 8&ndash;15 in-plane, 24&ndash;50 axial</i></td>
        <td>212 volumes, ~38.6 billion voxels, 29,833 mitochondria</td>
        <td><a href="https://huggingface.co/datasets/pytc/MitoVerse">huggingface</a></td>
        <td>collected from public sets including MitoEM and CellMap, some converted from binary masks or proofread again; no paper</td>
    </tr>
    <tr>
        <td>H01 microvasculature<br><i>2026</i></td>
        <td>human temporal cortex (H01)<br><i>ATUM-mSEM</i></td>
        <td>4x4x33</td>
        <td>3 capillaries (96 μm in length), 2,950 label sections, 4.73 billion labeled voxels</td>
        <td><a href="https://www.ebi.ac.uk/biostudies/BioImages/studies/S-BIAD3187">bioimage-archive</a></td>
        <td>endothelial cells, pericytes, basement membrane, organelles and junctions; semi-automatic with manual correction; the images are in H01 (Vanderleest <i>and</i> Arboleda-Velasquez 2026)</td>
    </tr>
    <tr>
        <td>NucleoNet nuclei<br><i>2026</i></td>
        <td>human and mouse cancer cells, mouse lung tumor<br><i>array tomography, FIB-SEM</i></td>
        <td>5x5x100, 10x10 (single sections)<br>18x18x18 (FIB-SEM, as released)</td>
        <td>1,236 nuclei in 10 single 2D images<br>2 FIB-SEM volumes with 1 nucleus each</td>
        <td><a href="https://www.ebi.ac.uk/biostudies/BioImages/studies/S-BIAD2822">bioimage-archive</a></td>
        <td>model predictions fully proofread by experts (Bhardwaj <i>et al.</i> 2026, preprint)</td>
    </tr>
    <tr>
        <td>Diatom organelles<br><i>2026</i></td>
        <td>diatoms (<i>Phaeodactylum tricornutum</i>, <i>Thalassiosira pseudonana</i>)<br><i>FIB-SEM</i></td>
        <td>8x8x8<br><i>labels: coarser, voxel size not given</i></td>
        <td>43 labeled single-cell stacks, ~1.04 billion voxels<br>(31 with chloroplasts, 15 of them also with vacuoles; 12 with chloroplasts and mitochondria)</td>
        <td><a href="https://www.ebi.ac.uk/biostudies/bioimages/studies/S-BIAD2407">bioimage-archive</a></td>
        <td>manually curated masks with pretrained models (Uwizeye <i>et al.</i> 2026)</td>
    </tr>
    <tr>
        <td>BvEM<br><i>2025</i></td>
        <td>mouse, human and macaque cortex<br><i>autoTEM, mSEM, SBEM</i></td>
        <td>4x4x40<br>4x4x33<br>11.24x11.24x30<br><i>labels: 256x256x1280, 256x256x1056, 176x176x240</i></td>
        <td>3 volumes, 29.4 billion labeled voxels<br>(1,317x914x799, 3,456x1,985x175 and 175x224x108 μm)</td>
        <td><a href="https://jia-wan.github.io/bvem">project</a><br><a href="https://huggingface.co/datasets/pytc/BvEM">huggingface</a><br><a href="https://bossdb.org/project/wan2024">bossdb</a></td>
        <td>cortical blood vessels in MICrONS, H01 and a macaque volume (TriSAM); mouse and human labeled on every fourth slice</td>
    </tr>
    <tr>
        <td>CellMap<br><i>2024</i></td>
        <td>cultured cells, and tissues of mouse, human, fly and zebrafish (22 datasets)<br><i>FIB-SEM</i></td>
        <td>2x2x2, 4x4x3.2&ndash;5.2, 8x8x8<br><i>labels: 2&ndash;4 (236 crops), 8&ndash;64 (53 crops)</i></td>
        <td>289 crops, 42.3 billion voxels, 48 organelle classes<br>(most often 200<sup>3</sup> or 400<sup>3</sup> voxels)</td>
        <td><a href="https://cellmapchallenge.janelia.org/">challenge</a><br><a href="https://doi.org/10.25378/janelia.c.7456966">data</a><br><a href="https://github.com/janelia-cellmap/cellmap-segmentation-challenge">github</a></td>
        <td>CellMap Segmentation Challenge; labels of 13 of the 16 test crops are withheld (the 3 mouse kidney ones have been public since August 2026)</td>
    </tr>
    <tr>
        <td>CEM-MitoLab / MitoNet benchmarks<br><i>2023</i></td>
        <td>many tissues and cell lines<br><i>FIB-SEM (volumes), mixed EM (patches)</i></td>
        <td>4x4x4, 5x5x5, 6x6x6 (3 of 6 volumes)<br>unknown (other 3, patches)<br><i>labels: 5&ndash;24 isotropic (volumes)</i></td>
        <td>21,860 patches with 135,285 mitochondria (2D)<br>6 volumes, 1.90 billion voxels (3D)</td>
        <td><a href="https://www.ebi.ac.uk/empiar/EMPIAR-11037/">EMPIAR-11037</a><br><a href="https://www.ebi.ac.uk/empiar/EMPIAR-10982/">EMPIAR-10982</a></td>
        <td>2D training set and six 3D benchmark volumes (<i>C. elegans</i>, fly brain, HeLa, muscle, salivary gland, Lucchi++) of Conrad <i>and</i> Narayan 2023</td>
    </tr>
    <tr>
        <td>EMADS<br><i>2023</i></td>
        <td>fly adult brain (FAFB), neuronal cell bodies<br><i>ssTEM</i></td>
        <td>4x4x40<br><i>labels: 16x16x40</i></td>
        <td>10 training blocks of 1836x1836x186 voxels (29.4x29.4x7.4 μm) with 204 labeled somas<br>2 fully labeled test blocks (~50 somas each)</td>
        <td><a href="https://github.com/liuxy1103/EMADS">github</a><br><a href="https://drive.google.com/drive/folders/1WLVaU3sGd8RQfwsBIBomZyNwl4m2D8pc">google-drive</a></td>
        <td>soma instances (Liu <i>et al.</i> 2023); ~20 somas are labeled per training block, the others are left unlabeled</td>
    </tr>
    <tr>
        <td>ASEM<br><i>2023</i></td>
        <td>cultured human and monkey cells<br><i>FIB-SEM</i></td>
        <td>5x5x5<br>4x4x4</td>
        <td>7 cells: ~176 μm<sup>3</sup> labeled for mitochondria, ~166 μm<sup>3</sup> for Golgi, ~92 μm<sup>3</sup> for ER; 20 clathrin-coated pits, 10 nuclear pores</td>
        <td><a href="https://registry.opendata.aws/asem-project/">aws</a><br><a href="https://github.com/kirchhausenlab/incasem">github</a></td>
        <td>semi-automatic annotation with manual correction, coated pits and nuclear pores drawn by hand (Gallusser <i>et al.</i> 2023); the bucket also holds whole-cell images and predictions</td>
    </tr>
    <tr>
        <td>NucMM<br><i>2021</i></td>
        <td>zebrafish whole brain (vEM); mouse cortex (micro-CT)<br><i>ssSEM, micro-CT <sup>not EM</sup></i></td>
        <td>4x4x30<br>720x720x720 (micro-CT)<br><i>labels: 512x512x480, 720x720x720</i></td>
        <td>54 blocks of 64<sup>3</sup> voxels (33 μm per side, zebrafish)<br>8 blocks of 192<sup>3</sup> voxels (138 μm per side, mouse)</td>
        <td><a href="https://nucmm.grand-challenge.org/">grand-challenge</a><br><a href="https://huggingface.co/datasets/pytc/NucMM">huggingface</a></td>
        <td>nucleus instances; labels of the full volumes (~170,000 and ~7,000 nuclei) are withheld for testing</td>
    </tr>
    <tr>
        <td>Platelets (dense-cell)<br><i>2021</i></td>
        <td>human blood platelets (2 donors)<br><i>SBEM</i></td>
        <td>10x10x50</td>
        <td>2 fully labeled blocks of 800x800x50 and 800x800x24 voxels (8x8x2.5 and 8x8x1.2 μm)<br>1 cell labeled in a block of 400x609x121 voxels (4x6.1x6.1 μm)</td>
        <td><a href="https://leapmanlab.github.io/dense-cell/">project</a></td>
        <td>6 classes: cell, mitochondrion, canalicular channel, alpha granule, dense granule and granule core (Guay <i>et al.</i> 2021)</td>
    </tr>
    <tr>
        <td>MitoEM<br><i>2020</i></td>
        <td>rat and human cortex<br><i>mSEM</i></td>
        <td>8x8x30</td>
        <td>2 blocks of 4096x4096x500 voxels (33x33x15 μm each)<br>15,998 mitochondria</td>
        <td><a href="https://mitoem.grand-challenge.org/">grand-challenge</a><br><a href="https://huggingface.co/datasets/pytc/MitoEM">huggingface</a></td>
        <td>labels of the second half of each 30 μm cube are withheld for testing</td>
    </tr>
    <tr>
        <td>Lucchi++ / Kasthuri++<br><i>2020</i></td>
        <td>mouse hippocampal CA1; mouse somatosensory cortex<br><i>FIB-SEM, ATUM-SEM</i></td>
        <td>5x5x5<br>3x3x30<br><i>labels: 5x5x5, 6x6x30</i></td>
        <td>2 blocks of 1024x768x165 voxels (Lucchi++)<br>1463x1613x85 and 1334x1553x75 voxels (Kasthuri++)</td>
        <td><a href="https://www.ebi.ac.uk/empiar/EMPIAR-10982/">EMPIAR-10982 (Lucchi++ test)</a><br><a href="https://huggingface.co/datasets/pytc/MitoVerse">huggingface (half resolution)</a><br><a href="https://sites.google.com/view/connectomics">project</a></td>
        <td>re-annotated mitochondria benchmarks; the 6x6x30 of the Kasthuri++ labels is inferred from the image size and the half-resolution copy (12x12x30), the paper gives only 3x3x30; the original download host is offline (December 2026)</td>
    </tr>
    <tr>
        <td>UroCell<br><i>2020</i></td>
        <td>mouse urinary bladder (umbrella cells)<br><i>FIB-SEM</i></td>
        <td>5.5x5.5x15<br><i>labels: 16x16x15</i></td>
        <td>5 blocks of 256<sup>3</sup> voxels (4.1x4.1x3.8 μm) with 287 mitochondria and with endolysosomes<br>4 blocks with 1,582 fusiform vesicles</td>
        <td><a href="https://github.com/MancaZerovnikMekuc/UroCell">github</a></td>
        <td>instance labels for mitochondria and vesicles, semantic labels for the others; Golgi labels are approximate, with precise versions for 2 blocks (&#381;erovnik Meku&#269; <i>et al.</i> 2020)</td>
    </tr>
    <tr>
        <td>HeLa pellet (Crick)<br><i>2020</i></td>
        <td>HeLa cell pellet<br><i>SBEM</i></td>
        <td>10x10x50</td>
        <td>1 block of 2000x2000x300 voxels (20x20x15 μm), every slice labeled in 4 or 5 classes</td>
        <td><a href="https://www.ebi.ac.uk/empiar/EMPIAR-10478/">EMPIAR-10478 (images)</a><br><a href="https://doi.org/10.5281/zenodo.4590903">zenodo (5 classes)</a><br><a href="https://doi.org/10.5281/zenodo.3834608">zenodo (4 classes)</a></td>
        <td>nuclear envelope and nucleus of the central cell only, cell and background; the 5-class version separates the central cell from the other cells (Karaba&#287; <i>et al.</i> 2020); the labels belong to ROI_1656-6756-329, one of the 18 crops in EMPIAR-10478</td>
    </tr>
    <tr>
        <td>Lucchi (EPFL Hippocampus)<br><i>2013</i></td>
        <td>mouse hippocampal CA1<br><i>FIB-SEM</i></td>
        <td>5x5x5</td>
        <td>2 blocks of 1024x768x165 voxels (5.1x3.8x0.8 μm each)</td>
        <td><a href="https://www.epfl.ch/labs/cvlab/data/data-em/">epfl</a></td>
        <td>mitochondria benchmark, one training and one test block</td>
    </tr>
    <tr>
        <td colspan="6"><b>Proofreading and image restoration</b></td>
    </tr>
    <tr>
        <td>ConnectomeBench2<br><i>2026</i></td>
        <td>mouse, human, zebrafish and fly connectomes<br><i>mixed</i></td>
        <td>4x4x40 (mouse, fly)<br>4x4x33 (human)<br>4x4x30 (zebrafish)</td>
        <td>716,485 decisions (284,416 proofreading edits + 432,069 generated controls)</td>
        <td><a href="https://huggingface.co/datasets/jeffbbrown2/ConnectomeBench2">huggingface</a><br><a href="https://github.com/timfarkas/ConnectomeBench2">github</a><br><a href="https://arxiv.org/abs/2606.21116">arxiv</a></td>
        <td>split and merge decisions with mesh and EM views (&gt;4.5 million images); NeurIPS 2026</td>
    </tr>
    <tr>
        <td>BRAVE-ASR<br><i>2026</i></td>
        <td>mouse brain<br><i>FIB-SEM</i></td>
        <td>5x5x5<br>5x5x10, 5x5x20, 5x5x40</td>
        <td>4 image volumes: 2000x2000x800 voxels at 5 nm steps, 2000x2000x256 voxels each at 10, 20 and 40 nm</td>
        <td><a href="https://zenodo.org/records/18920195">zenodo</a></td>
        <td>acquired at four section thicknesses to test axial super-resolution (Chen <i>et al.</i> 2026, SkelEM); images only, no structure labels</td>
    </tr>
    <tr>
        <td>vEM denoising pairs<br><i>2026</i></td>
        <td>mouse brain<br><i>FIB-SEM, SBEM</i></td>
        <td>5x5x5<br>15x15x50</td>
        <td>6 FIB-SEM volumes of 2048x2048x332 voxels at dwell times of 0.25&ndash;2 μs<br>1 fast/slow SBEM pair of 4000x4000x365 voxels</td>
        <td><a href="https://zenodo.org/records/20139642">zenodo</a><br><a href="https://github.com/hmzawz2/OptimizedAcquisition4vEM">github</a></td>
        <td>the same regions at fast and slow scan speeds, plus manual mitochondria and synapse labels on 1300x1300x181 voxels (Chen <i>et al.</i> 2026)</td>
    </tr>
    <tr>
        <td>ConnectomeBench<br><i>2025</i></td>
        <td>mouse visual cortex (MICrONS); fly brain (FlyWire)<br><i>autoTEM, ssTEM</i></td>
        <td>4x4x40</td>
        <td>1,827 items (751 segment typing, 792 split and 284 merge errors)</td>
        <td><a href="https://huggingface.co/datasets/jeffbbrown2/ConnectomeBench">huggingface</a><br><a href="https://github.com/jffbrwn2/ConnectomeBench">github</a></td>
        <td>questions for (multimodal) LLMs with mesh renderings; NeurIPS 2025</td>
    </tr>
    <tr>
        <td>EMDiffuse<br><i>2024</i></td>
        <td>mouse cortex; also liver, heart, bone marrow and HeLa cells<br><i>SEM (2D)</i></td>
        <td>3.3x3.3, 6.6x6.6 (cortex)<br>4.4x4.4 (liver, heart, bone marrow)<br>2.1x2.1 (HeLa)</td>
        <td>355 denoising + 213 super-resolution image pairs (cortex)<br>118 denoising pairs (other samples)</td>
        <td><a href="https://zenodo.org/records/10205819">zenodo</a><br><a href="https://github.com/Luchixiang/EMDiffuse">github</a></td>
        <td>the same 2D fields at several dwell times and pixel sizes with a slow clean reference (Lu <i>et al.</i> 2024)</td>
    </tr>
    <tr>
        <td colspan="6"><b>Multi-dataset collections</b></td>
    </tr>
    <tr>
        <td>BrainEM<br><i>2026</i></td>
        <td>mouse, human, rat, fly, zebrafish (16 datasets)<br><i>mixed</i></td>
        <td>2&ndash;10 in-plane, 8&ndash;50 axial<br>new set MC93: 4x4x50<br><i>labels: 4&ndash;10 in-plane, 8&ndash;50 axial</i></td>
        <td>53 image and label volumes, the largest 4000x4000x400 voxels<br>new set MC93: 3990x3960x20 voxels of mouse V1</td>
        <td><a href="https://huggingface.co/datasets/kwinderic/BrainEM">huggingface</a><br><a href="https://github.com/kwinderic/BrainEM">github</a></td>
        <td>NeurIPS 2026; mostly repackages CREMI, SNEMI3D, AxonEM, FIB-25 and other sets above, so check for leakage</td>
    </tr>
    <tr>
        <td>vEM-Bench<br><i>2026</i></td>
        <td>7 species (16 public sources)<br><i>mixed</i></td>
        <td>2&ndash;10 in-plane, 5&ndash;50 axial<br><i>labels: 4&ndash;512 in-plane, 5&ndash;480 axial</i></td>
        <td>235 tasks in the paper, 100 of them public (~29.7 GB)</td>
        <td><a href="https://huggingface.co/datasets/JinyueGuo1998/vEM-Bench">huggingface</a><br><a href="https://github.com/fenglingbai/vEM-Bench">github</a></td>
        <td>segmentation and analysis tasks built from existing labeled sets such as CREMI, AxonEM, MitoEM and WASPSYN (Guo <i>et al.</i> 2026, preprint)</td>
    </tr>
    <tr>
        <td>EMNeuron<br><i>2024</i></td>
        <td>zebra finch, zebrafish, mouse, rat, human, fly (16 sub-datasets)<br><i>mixed</i></td>
        <td>2&ndash;10 in-plane, 8&ndash;50 axial<br><i>labels: 6&ndash;10 in-plane, 8&ndash;50 axial</i></td>
        <td>84 blocks, 3.06 billion labeled voxels</td>
        <td><a href="https://huggingface.co/datasets/yanchaoz/EMNeuron">huggingface</a></td>
        <td>SegNeuron (MICCAI 2024); repackages J0126, AxonEM, CREMI, FIB-25, SNEMI3D and other sets above, with AC3 in its training part, so check for leakage</td>
    </tr>
</table>

*for pre-training at scale (unlabeled), see [Pre-training Corpora](#pre-training-corpora)*


## Pre-training Corpora

*Large unlabeled (or weakly labeled) image collections for self-supervised and foundation-model training.*

* [IsoOrg-1K](https://github.com/yanchaoz/OrgMIM) <sup>OrgMIM</sup> &ndash; 928 organelle-centered 3D volumes (>120 billion voxels) cut from 40 OpenOrganelle FIB-SEM datasets (Zhang <i>et al.</i> 2026)
* [EMCFD](https://doi.org/10.57760/sciencedb.32271) <sup>ScienceDB</sup> &ndash; 4,002,802 2D EM images from 14 techniques including FIB-SEM and cryo-ET, 593 GB (Yu <i>et al.</i> 2025, preprint; [plugin](https://napari-hub.org/plugins/emcfsys.html))
* [CEM500K](https://www.ebi.ac.uk/empiar/EMPIAR-10592/) <sup>EMPIAR</sup> &ndash; ~500,000 curated 2D cellular EM patches (Conrad <i>and</i> Narayan 2021)
* [CEM1.5M](https://www.ebi.ac.uk/empiar/EMPIAR-11035/) <sup>EMPIAR</sup> &ndash; 1,592,753 unlabeled 2D patches behind MitoNet ([code](https://github.com/volume-em/cem-dataset))
* [EM_pretrain_data](https://huggingface.co/datasets/cyd0806/EM_pretrain_data) <sup>TokenUnify</sup> &ndash; unlabeled neuron EM data used for TokenUnify pre-training; needs a Hugging Face login and a form that is approved automatically


## Data Portals and Tools

**Repositories and portals**

* [BossDB](https://bossdb.org/projects) <sup>cloud repository for petascale EM and X-ray volumes (MICrONS, FANC, BANC, many published connectomes)</sup>
* [EMPIAR](https://www.ebi.ac.uk/empiar/) <sup>EMBL-EBI archive for raw EM data, including many vEM entries</sup>
* [BioImage Archive](https://www.ebi.ac.uk/bioimage-archive/) <sup>EMBL-EBI archive for biological images, including vEM annotation sets such as MitoEM 2.0</sup>
* [OpenOrganelle](https://openorganelle.janelia.org/) <sup>Janelia FIB-SEM volumes of cells and tissues with organelle segmentations</sup>
* [neuPrint](https://neuprint.janelia.org/) <sup>connectome database and analysis service for the Janelia FlyEM datasets (hemibrain, MANC, optic lobe, male CNS); free Google login</sup>
* [FlyWire Codex](https://codex.flywire.ai/) <sup>browser for the FlyWire whole-brain connectome, BANC, male CNS, MANC and the optic lobe; free sign-in</sup>
* [MICrONS Explorer](https://www.microns-explorer.org/) <sup>MICrONS data releases and [tutorials](https://tutorial.microns-explorer.org/)</sup>
* [webKnossos](https://webknossos.org/publications) <sup>browser-based viewing and annotation; hosts many published datasets</sup>
* [Open Connectome Project](https://neurodata.io/project/ocp/) <sup>NeuroData's open EM connectomics archive</sup>
* [EBRAINS Knowledge Graph](https://search.kg.ebrains.eu/) <sup>European research infrastructure; human FIB-SEM synapse datasets</sup>
* [Virtual Fly Brain](https://www.virtualflybrain.org/docs/data/download-connectomes/) <sup>guide to the current versions and bulk downloads of eight fly connectomes</sup>
* [NeuroSC](https://neurosc.net/) and the [C. elegans Connectome Toolbox](https://openworm.org/ConnectomeToolbox/) <sup>neurite contacts, synapses and connectomes of <i>C. elegans</i> across published volumes</sup>
* [NeuroMaps](https://neuromaps.app/datasets) <sup>commercial browser with a free tier for 8 connectomes: six fly, human fovea, adult zebrafish olfactory bulb</sup>
* [Zenodo](https://zenodo.org/) and [Hugging Face Datasets](https://huggingface.co/datasets) <sup>paper-level releases of annotations and benchmarks</sup>

**Viewing, proofreading and analysis**

* [Neuroglancer](https://github.com/google/neuroglancer) <sup>WebGL viewer for petascale volumes (precomputed, N5, Zarr)</sup>
* [CAVE](https://github.com/CAVEconnectome) <sup>Connectome Annotation Versioning Engine behind FlyWire, MICrONS, FANC and BANC</sup>
* [CATMAID](https://github.com/catmaid/CATMAID) <sup>collaborative skeleton tracing and connectivity annotation</sup>
* [VAST](https://lichtman.rc.fas.harvard.edu/vast/) <sup>volume annotation and segmentation tool</sup>
* [PyReconstruct](https://github.com/SynapseWeb/PyReconstruct) <sup>annotation, alignment and curation of serial-section EM; successor of Reconstruct</sup>
* [Paintera](https://github.com/saalfeldlab/paintera) <sup>dense label proofreading on N5/Zarr</sup>
* [MoBIE](https://mobie.github.io/) <sup>Fiji plugin for viewing and sharing cloud-hosted EM, light microscopy, segmentations and tables</sup>
* [SynAnno](https://github.com/PytorchConnectomics/SynAnno) <sup>guided proofreading of synapse annotations</sup>
* [CloudVolume](https://github.com/seung-lab/cloud-volume) and [Igneous](https://github.com/seung-lab/igneous) <sup>read, write and downsample precomputed volumes</sup>
* [neuprint-python](https://github.com/connectome-neuprint/neuprint-python), [CAVEclient](https://github.com/CAVEconnectome/CAVEclient), [navis](https://github.com/navis-org/navis), [natverse](https://natverse.org/) <sup>programmatic access and neuron analysis</sup>


## Related Lists and Surveys

* [connectomics-vis-survey.github.io](https://connectomics-vis-survey.github.io/)
* [braincircuits.io/resources](https://braincircuits.io/resources)
* [tianyan.gitlab.io/braindata/connectomics-survey](https://tianyan.gitlab.io/braindata/connectomics-survey/)
* [github.com/subeeshvasu/Awesome-Neuron-Segmentation-in-EM-Images](https://github.com/subeeshvasu/Awesome-Neuron-Segmentation-in-EM-Images)
* [github.com/Levishery/connectomic-paper-datasets](https://github.com/Levishery/connectomic-paper-datasets)
* [volumeem.org: IntrovEM papers](https://www.volumeem.org/introvem-papers.html) <sup>reading list of the vEM community</sup>
* [QuantEM dataset directory](https://arrojodrigolab.github.io/QuantEM/dataset_directory/) <sup>657 rows of 2D and 3D EM datasets with source links; the project also releases organelle models</sup>
* [HHMI microscopy dataset catalogue](https://ai-hhmi.github.io/mia-agentic-search/) <sup>compiled by AI agents; ~230 vEM records with license and link, check before use</sup>
* [The Adult Drosophila Connectome Ecosystem](https://flyconnecto.me/2026/09/04/the-adult-drosophila-connectome-ecosystem/) <sup>how to access and cite the six adult fly connectomes (2026)</sup>
* [github.com/sjcabs/fly_connectome_data_tutorial](https://github.com/sjcabs/fly_connectome_data_tutorial) <sup>tutorial for the main fly connectomes</sup>


## Related Code

* [Flood-Filling Networks](https://github.com/google/ffn) <sup>FFN segmentation (J0126, H01, mapzebrain, electrosensory lobe)</sup>
* [SOFIMA](https://github.com/google-research/sofima) <sup>scalable optical-flow alignment of EM sections</sup>
* [Local Shape Descriptors](https://github.com/funkelab/lsd)
* [SegCLR](https://github.com/google-research/connectomics/wiki/SegCLR) <sup>self-supervised cell representations, with embeddings for H01 and MICrONS</sup>
* [NEURD](https://github.com/reimerlab/NEURD) <sup>automated proofreading, cell typing and spine detection on neuron meshes</sup>
* [Catena](https://github.com/Mohinta2892/catena) <sup>containerized modules for neuron, organelle, synapse and neurotransmitter prediction</sup>
* [PyTorch Connectomics](https://connectomics.readthedocs.io/en/latest/)
* [empanada / MitoNet](https://github.com/volume-em/empanada-napari) <sup>generalist mitochondria (MitoNet), nucleus (NucleoNet) and lipid droplet (DropNet) segmentation in napari</sup>
* [CellMap models](https://github.com/janelia-cellmap/cellmap-models) <sup>pretrained FIB-SEM organelle models of the CellMap/COSEM team</sup>
* [micro-sam](https://github.com/computational-cell-analytics/micro-sam) <sup>Segment Anything for microscopy in napari, with EM organelle models</sup>
* [SynapseNet](https://computational-cell-analytics.github.io/synapse-net/) <sup>vesicle and synapse segmentation</sup>
* [VesiclePy](https://github.com/PytorchConnectomics/VesiclePy) <sup>vesicle segmentation, classification and proofreading</sup>
* [EMDiffuse](https://github.com/Luchixiang/EMDiffuse) <sup>diffusion-based EM restoration and isotropic reconstruction</sup>
* [EM-DINO / OmniEM](https://github.com/pku-maleilab/EM-SSL-project) <sup>EM foundation model for restoration and segmentation; weights are public, the EM-5M corpus is not yet</sup>
* [SegNeuron](https://github.com/yanchaoz/SegNeuron) <sup>generalist model + EMNeuron database</sup>
* [TokenUnify](https://github.com/ydchen0806/TokenUnify) <sup>autoregressive pre-training + Wafer (MEC) data</sup>


## Contribution

(including the private communication)
* [Hao Zhai](https://github.com/JackieZhai)
* [Liuyun Jiang](https://github.com/HeadLiuYun)
* Xinghui Zhao
* [Yanchao Zhang](https://github.com/Cristand)
* [Jinyue Guo](https://github.com/fenglingbai)

Please [**contribute**](CONTRIBUTING.md) <sup>[Pull Request](https://github.com/JackieZhai/awesome-vem-datasets/pulls) & [Issue](https://github.com/JackieZhai/awesome-vem-datasets/issues)</sup> if you think a new dataset or a relevant paper is missing.

Let's enjoy the beauty of EM data and the awesome micro-connectomes!
