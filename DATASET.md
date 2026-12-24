# Museum of vEM Datasets

*Raw and reconstructed volume EM datasets, grouped by organism and listed newest first.* &nbsp;[&larr; back to the list](README.md) · [primer](BACKGROUND.md) · [references](REFERENCE.md)

**How to read the tables.** *Size* is the imaged volume in μm (x&times;y&times;z) unless stated otherwise; for released volumes it is often the bounding box of the aligned stack, which can include empty margins; *Resolution* is the voxel size in nm (x&times;y&times;z), which for some *Benchmark Cubes* is that of the released, downsampled images; *Number* says what was reconstructed or annotated; *Reference* points to the publication year in [REFERENCE.md](REFERENCE.md). Empty cells are unknown rather than zero. Microscopy abbreviations (SBEM, FIB-SEM, ATUM-SEM, mSEM, ssSEM, ssTEM, autoTEM, ssEM, CLEM) are explained in the [primer](BACKGROUND.md#imaging-techniques).

## Contents

* [Benchmark Cubes](#benchmark-cubes) <sup>11</sup>
* [Nematodes](#nematodes) <sup>12</sup>
* [Insects](#insects) <sup>29</sup>
* [Other Invertebrates and Chordates](#other-invertebrates-and-chordates) <sup>9</sup>
* [Fish](#fish) <sup>17</sup>
* [Birds](#birds) <sup>5</sup>
* [Mouse and Other Rodents](#mouse-and-other-rodents) <sup>46</sup>
* [Primates and Human](#primates-and-human) <sup>13</sup>
* [Cell Biology and Non-neural Tissue](#cell-biology-and-non-neural-tissue) <sup>16</sup>


## Benchmark Cubes

Small, densely labeled volumes (≲ 30 μm per side) that defined the segmentation and detection benchmarks; download details are in the [Accessible Ground Truth](README.md#accessible-ground-truth) table.

<table>
    <tr>
        <th>Name<br><i>for short</i></th>
        <th>Species</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sample&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;Microscopy&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Size<br><i>μm<sup>3</sup></i></th>
        <th>Resolution<br><i>nm<sup>3</sup></i></th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Number&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Link</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Reference&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Note&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
    </tr>
    <tr>
        <td>WASPSYN</td>
        <td>micro-wasp (<i>Megaphragma viggianii</i>)</td>
        <td>brain (14 volumes from 3 brains)</td>
        <td>FIB-SEM</td>
        <td>14 cubes, 3.2&ndash;4.8 per side</td>
        <td>8x8x8</td>
        <td>3,149 pre- and 24,289 postsynaptic points<br>(public training set: 983 / 4,252)</td>
        <td><a href="https://codalab.lisn.upsaclay.fr/competitions/9169">codalab</a></td>
        <td>Li <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>ISBI 2023 challenge on domain-adaptive synapse detection</td>
    </tr>
    <tr>
        <td rowspan="2">AxonEM</td>
        <td>mouse</td>
        <td>primary visual cortex, layer 2/3</td>
        <td>ssTEM</td>
        <td rowspan="2">30x30x30 each</td>
        <td>7x7x40</td>
        <td>~6,700 axons longer than 5 μm</td>
        <td rowspan="2"><a href="https://axonem.grand-challenge.org/">grand-challenge</a><br><a href="https://huggingface.co/datasets/pytc/AxonEM">huggingface</a></td>
        <td rowspan="2">Wei <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a></td>
        <td rowspan="2">subsets of MICrONS Layer 2/3 (Pinky) and H01; dense labels are public for 9 small blocks per species, the axon counts are the withheld test labels</td>
    </tr>
    <tr>
        <td>human</td>
        <td>temporal cortex, layer 2</td>
        <td>ATUM-mSEM</td>
        <td>8x8x30</td>
        <td>~11,300 axons longer than 5 μm</td>
    </tr>
    <tr>
        <td rowspan="2">MitoEM</td>
        <td>rat</td>
        <td>primary visual cortex, layer 2/3</td>
        <td>mSEM</td>
        <td rowspan="2">30x30x30 each</td>
        <td>8x8x30</td>
        <td>~14,400 mitochondria</td>
        <td rowspan="2"><a href="https://mitoem.grand-challenge.org/">grand-challenge</a><br><a href="https://huggingface.co/datasets/pytc/MitoEM">huggingface</a></td>
        <td rowspan="2">Wei <i>et al.</i>, <a href="REFERENCE.md#2020">2020</a></td>
        <td rowspan="2">mitochondria instance segmentation (ISBI 2021 challenge); labels are public for the first half of each cube; harder successor MitoEM 2.0 (Liu <i>et al.</i> 2026)</td>
    </tr>
    <tr>
        <td>human</td>
        <td>frontal cortex layer II</td>
        <td>ATUM-mSEM</td>
        <td>8x8x30</td>
        <td>~24,500 mitochondria</td>
    </tr>
    <tr>
        <td>CREMI A/B/C</td>
        <td>drosophila</td>
        <td>adult brain (from FAFB)</td>
        <td>ssTEM</td>
        <td>3x 5x5x5</td>
        <td>4x4x40</td>
        <td>1,965 synaptic partner pairs<br>(A 216, B 634, C 1,115)</td>
        <td><a href="https://cremi.org/data/">cremi</a></td>
        <td>Zheng <i>et al.</i>, <a href="REFERENCE.md#2018">2018</a></td>
        <td>MICCAI 2016 challenge: neurons, synaptic clefts and synaptic partners</td>
    </tr>
    <tr>
        <td>SegEM</td>
        <td>mouse</td>
        <td>somatosensory cortex (ex145) / retina (ek563)</td>
        <td>SBEM</td>
        <td>279 cubes, 1.1x1.1x2.8 each (cortex)<br>up to 6.1x6.1x6.4 each (retina)</td>
        <td>11.24x11.24x28 (cortex)<br>12x12x25 (retina)</td>
        <td>279 densely labeled volumes (cortex)<br>215 volumes partly labeled around ribbon synapses, ~500 million labeled voxels (retina)</td>
        <td><a href="https://github.com/mhlabCodingTeam/SegEM">github (code)</a></td>
        <td>Berning <i>et al.</i>, <a href="REFERENCE.md#2015">2015</a></td>
        <td>training data for SegEM segmentation; the original data hosts were offline in December 2026</td>
    </tr>
    <tr>
        <td>Images of mouse piriform cortex</td>
        <td>mouse</td>
        <td>piriform cortex</td>
        <td>ATUM-SEM</td>
        <td>2x 3.6x3.6x6.8<br>1.8x1.8x6.7<br>2.6x2.6x4.8</td>
        <td>7x7x40 (3 stacks)<br>10x10x40 (1 stack)</td>
        <td>4 densely labeled stacks</td>
        <td></td>
        <td>Kisuk Lee, <a href="REFERENCE.md#2015">2015</a></td>
        <td>2D-3D boundary detection (recursive training); no public download link found</td>
    </tr>
    <tr>
        <td>FIB-25 (training)</td>
        <td>drosophila</td>
        <td>optic medulla</td>
        <td>FIB-SEM</td>
        <td>2x 2.5x2.5x2.5<br>2x 5.2x5.2x5.2</td>
        <td>10x10x10</td>
        <td>4 densely labeled cubes (2 of 250<sup>3</sup>, 2 of 520<sup>3</sup> voxels)</td>
        <td><a href="https://github.com/janelia-flyem/neuroproof_examples">neuroproof (2 of 4)</a><br><a href="https://open-neurodata.s3.amazonaws.com/funke/structure.md">aws (all 4, file tree)</a></td>
        <td>Takemura <i>et al.</i>, <a href="REFERENCE.md#2015">2015</a></td>
        <td>dense GT; also the FIB-25 training data of FFN and LSD, whose copies are labeled 8 nm</td>
    </tr>
    <tr>
        <td>AC3/AC4</td>
        <td>mouse</td>
        <td>neocortex</td>
        <td>ATUM-SEM</td>
        <td>6.1x6.1x7.7 (AC3)<br>6.1x6.1x3 (AC4)</td>
        <td>6x6x30</td>
        <td>600 (AC3) and 400 (AC4) labeled objects</td>
        <td><a href="https://lichtman.rc.fas.harvard.edu/vast/AC3AC4Package.zip">lichtman-lab (zip)</a><br><a href="https://bossdb.org/project/kasthuri2015">bossdb (AC4)</a></td>
        <td>Kasthuri <i>et al.</i>, <a href="REFERENCE.md#2015">2015</a></td>
        <td>subsets of Kasthuri15; different membrane labeling at myelin</td>
    </tr>
    <tr>
        <td>SNEMI3D</td>
        <td>mouse</td>
        <td>neocortex</td>
        <td>ATUM-SEM</td>
        <td>2x 6.1x6.1x3 (train, test)</td>
        <td>6x6x30</td>
        <td>400 labeled neurites (train)</td>
        <td><a href="https://snemi3d.grand-challenge.org/">grand-challenge</a><br><a href="https://zenodo.org/records/7142003">zenodo</a></td>
        <td>Kasthuri <i>et al.</i>, <a href="REFERENCE.md#2015">2015</a></td>
        <td>3D segmentation of neurites (ISBI 2013); subset of Kasthuri15 (train = AC4, test = first 100 sections of AC3)</td>
    </tr>
    <tr>
        <td>VNC</td>
        <td>drosophila</td>
        <td>ventral nerve cord (third instar larva)</td>
        <td>ssTEM</td>
        <td>4.7x4.7x1</td>
        <td>4.6x4.6x45&ndash;50</td>
        <td>20 labeled sections (membranes, mitochondria, synapses)</td>
        <td><a href="https://github.com/unidesigner/groundtruth-drosophila-vnc">github</a></td>
        <td>Gerhard <i>et al.</i>, <a href="REFERENCE.md#2013">2013</a></td>
        <td>segmented anisotropic ssTEM stack</td>
    </tr>
    <tr>
        <td>ISBI 2012</td>
        <td>drosophila</td>
        <td>ventral nerve cord (first instar larva)</td>
        <td>ssTEM</td>
        <td>2x 2x2x1.5 (train, test)</td>
        <td>4x4x50</td>
        <td>60 labeled sections (30 train, 30 test)</td>
        <td><a href="https://imagej.net/events/isbi-2012-segmentation-challenge">imagej</a><br><a href="https://downloads.imagej.net/ISBI-2012-challenge.zip">zip</a></td>
        <td>Arganda-Carreras <i>et al.</i>, <a href="REFERENCE.md#2015">2015</a></td>
        <td>2D segmentation of neuronal structures (membranes)</td>
    </tr>
</table>


## Nematodes

<i>C. elegans</i> and its relatives: the first complete connectomes and the reference for comparative and developmental connectomics.

<table>
    <tr>
        <th>Name<br><i>for short</i></th>
        <th>Species</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sample&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;Microscopy&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Size<br><i>μm<sup>3</sup></i></th>
        <th>Resolution<br><i>nm<sup>3</sup></i></th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Number&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Link</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Reference&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Note&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
    </tr>
    <tr>
        <td>Heterodera Esophagus</td>
        <td><i>Heterodera glycines</i> (soybean cyst nematode)</td>
        <td>esophagus of infective juveniles (2 volumes)</td>
        <td>ssSEM</td>
        <td>31x45x124<br>33x36x113</td>
        <td>3.37x3.37x70</td>
        <td>20 esophageal neurons</td>
        <td><a href="https://bossdb.org/project/han2026">bossdb</a></td>
        <td>Han <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>segmentation and meshes for both volumes; esophageal connectome compared with <i>C. elegans</i> and <i>P. pacificus</i> (preprint)</td>
    </tr>
    <tr>
        <td>Pristionchus Heads</td>
        <td><i>P. pacificus</i></td>
        <td>head incl. nerve ring (2 adult hermaphrodites)</td>
        <td>ssTEM</td>
        <td></td>
        <td></td>
        <td></td>
        <td><a href="https://bossdb.org/project/bumbarger2013">bossdb</a><br><a href="https://github.com/stevenjcook/cook_et_al_2025_pristionchus">github</a></td>
        <td>Cook <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>all neurons from nose to retrovesicular ganglion; comparative connectomics against <i>C. elegans</i></td>
    </tr>
    <tr>
        <td>Dauer</td>
        <td>c. elegans</td>
        <td>nerve ring (dauer larva)</td>
        <td>ssTEM</td>
        <td>9.8x9.8x18.2 (364 sections)</td>
        <td>1x1x50</td>
        <td>181 neurons<br>6,371 synapses</td>
        <td><a href="https://bossdb.org/project/yim_choe_bae2024">bossdb</a><br><a href="http://openworm.org/ConnectomeToolbox/Yim_2024/">openworm</a></td>
        <td>Yim <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>connectome of the stress-resistant dauer stage; developmental plasticity</td>
    </tr>
    <tr>
        <td>L1&ndash;L2 Motor Circuit</td>
        <td>c. elegans</td>
        <td>whole body (L1: 1, 15 and 16 h) and anterior motor circuit (L2: 18 and 23 h)</td>
        <td>ATUM-SEM (4 volumes)<br>ssTEM (15 h)</td>
        <td>5 volumes, 21x23x36 to 244x74x32 (bounding boxes)</td>
        <td>1x1x30 (1 h)<br>1.4x1.4x70 (15 h)<br>2x2x30 (others)</td>
        <td>3 whole-body + 2 partial volumes</td>
        <td><a href="https://bossdb.org/project/mulcahy2022">bossdb</a></td>
        <td>Mulcahy <i>et al.</i>, <a href="REFERENCE.md#2022">2022</a></td>
        <td>rewiring of the motor circuit after hatching; raw EM only</td>
    </tr>
    <tr>
        <td>Embryo Series</td>
        <td>c. elegans</td>
        <td>4 whole embryos (bean, comma, 1.5-fold and 2-fold stage)</td>
        <td>FIB-SEM (bean, comma)<br>array tomography (1.5- and 2-fold)</td>
        <td>28&ndash;54x23&ndash;32x21&ndash;41 (bounding boxes)</td>
        <td>17&ndash;19.8 in-plane, 25&ndash;85 axial</td>
        <td>576&ndash;601 cells per embryo</td>
        <td><a href="https://webknossos.org/publications/62f0f9ed2b29ed655d89f05e">webknossos</a></td>
        <td>Santella <i>et al.</i>, <a href="REFERENCE.md#2022">2022</a></td>
        <td>nuclear positions and cell identities annotated; aligned to live lineage imaging</td>
    </tr>
    <tr>
        <td>Witvliet2020</td>
        <td>c. elegans</td>
        <td>brain (nerve ring), birth to adulthood</td>
        <td>ATUM-SEM (5 animals)<br>ssTEM (3 animals)</td>
        <td>8 series of 264&ndash;858 sections</td>
        <td>0.64&ndash;2 in-plane, 30&ndash;50 axial</td>
        <td>8 connectomes (187&ndash;224 cells each)<br>~1,300 (birth) to ~8,000 (adult) synapses</td>
        <td><a href="https://bossdb.org/project/witvliet2020">bossdb</a><br><a href="https://nemanode.org/">nemanode</a></td>
        <td>Witvliet <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a></td>
        <td>connectomes across development</td>
    </tr>
    <tr>
        <td>Nerve Ring Volumetric</td>
        <td>c. elegans</td>
        <td>nerve ring (L4 and adult, legacy MRC series)</td>
        <td>ssTEM</td>
        <td>~36 long (302 adult + 410 L4 sections)</td>
        <td>~5x5x70&ndash;90</td>
        <td>185 (adult) and 181 (L4) segmented cells</td>
        <td><a href="https://zenodo.org/records/4763083">zenodo</a><br><a href="https://github.com/cabrittin/elegansbrainmap">github</a></td>
        <td>Brittin <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a></td>
        <td>volumetric re-segmentation: contactome + chemical and gap-junction connectomes</td>
    </tr>
    <tr>
        <td>Pristionchus Amphid</td>
        <td><i>P. pacificus</i></td>
        <td>amphid sensory neurons and partners</td>
        <td>ssTEM</td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td>Hong <i>et al.</i>, <a href="REFERENCE.md#2019">2019</a></td>
        <td>sensory circuit evolution in two divergent nematodes; the webKnossos link given in the paper asks for a login</td>
    </tr>
    <tr>
        <td>WormWiring</td>
        <td>c. elegans</td>
        <td>whole animal, both sexes</td>
        <td>ssTEM</td>
        <td>1,515 sections (new male head series)</td>
        <td>70&ndash;90 axial (legacy series)<br>50 axial (new male head series)</td>
        <td>302 (hermaphrodite)<br>385 (male) neurons</td>
        <td><a href="https://wormwiring.org/">wormwiring</a></td>
        <td>Cook <i>et al.</i>, <a href="REFERENCE.md#2019">2019</a></td>
        <td>whole-animal connectomes of both sexes</td>
    </tr>
    <tr>
        <td>C. elegans Pharynx</td>
        <td>c. elegans</td>
        <td>anterior pharynx (adult hermaphrodite)</td>
        <td>ssTEM</td>
        <td>26x29x60 (bounding box)</td>
        <td>2x2x50</td>
        <td>1,199 sections</td>
        <td><a href="https://bossdb.org/project/bhatla2015">bossdb</a></td>
        <td>Bhatla <i>et al.</i>, <a href="REFERENCE.md#2015">2015</a></td>
        <td>neurons traced, synapses of the I2 neurons marked; one of three imaged worms is public</td>
    </tr>
    <tr>
        <td>Pristionchus Pharynx</td>
        <td><i>P. pacificus</i></td>
        <td>anterior body incl. whole pharynx (adult hermaphrodite)</td>
        <td>ssTEM</td>
        <td>2,762 sections</td>
        <td>3.9x3.9x50</td>
        <td>20 pharyngeal neurons</td>
        <td><a href="https://bossdb.org/project/bumbarger2013">bossdb</a><br><a href="https://webknossos.org/datasets/5ca4dd07010000a02931d708">webknossos</a></td>
        <td>Bumbarger <i>et al.</i>, <a href="REFERENCE.md#2013">2013</a></td>
        <td>pharyngeal connectome compared with <i>C. elegans</i>; source EM for Pristionchus Heads</td>
    </tr>
    <tr>
        <td>MoW (White1986)</td>
        <td>c. elegans</td>
        <td>whole nervous system</td>
        <td>ssTEM</td>
        <td>~8,000 prints from 5 overlapping series</td>
        <td>~50 axial (70&ndash;90 by a later estimate)</td>
        <td>302 neurons<br>~5,000 chemical synapses<br>~600 gap junctions</td>
        <td><a href="https://bossdb.org/project/white1986">bossdb</a><br><a href="https://www.wormatlas.org">wormatlas</a></td>
        <td>White <i>et al.</i>, <a href="REFERENCE.md#1986">1986</a></td>
        <td>the first complete connectome (&ldquo;Mind of a Worm&rdquo;)</td>
    </tr>
</table>


## Insects

<i>Drosophila</i> now has whole-brain, whole-nerve-cord and whole-CNS connectomes of several individuals; other insects are catching up.

<table>
    <tr>
        <th>Name<br><i>for short</i></th>
        <th>Species</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sample&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;Microscopy&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Size<br><i>μm<sup>3</sup></i></th>
        <th>Resolution<br><i>nm<sup>3</sup></i></th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Number&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Link</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Reference&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Note&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
    </tr>
    <tr>
        <td>Male CNS</td>
        <td>drosophila</td>
        <td>whole central nervous system (adult male, brain + VNC)</td>
        <td>FIB-SEM</td>
        <td>753x627x1,077</td>
        <td>8x8x8</td>
        <td>~166,700 neurons<br>11,710 cell types</td>
        <td><a href="https://male-cns.janelia.org/">male-cns</a><br><a href="https://neuprint.janelia.org/">neuprint</a></td>
        <td>Berg <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>first complete adult CNS connectome; sexual dimorphism; neuPrint <code>male-cns:v1.0</code> (June 2026); <i>Cell</i> 2026</td>
    </tr>
    <tr>
        <td>BANC</td>
        <td>drosophila</td>
        <td>brain-and-nerve-cord (adult female)</td>
        <td>ssTEM (GridTape)</td>
        <td>1,049x1,180x315 (bounding box)<br>7,010 sections</td>
        <td>4x4x45</td>
        <td>155,916 neurons<br>~218,000,000 synaptic links (v888)</td>
        <td><a href="https://bossdb.org/project/bates_phelps_kim_yang2025">bossdb</a><br><a href="https://codex.flywire.ai/">flywire-codex</a><br><a href="https://github.com/htem/BANC-project">github</a></td>
        <td>Bates <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>first connectome spanning brain and ventral nerve cord in one animal; <i>Nature</i> 2026; BossDB data DOI <a href="https://doi.org/10.60533/boss-2025-941r">10.60533/boss-2025-941r</a></td>
    </tr>
    <tr>
        <td>FAbG</td>
        <td>drosophila</td>
        <td>abdominal ganglion of the ventral nerve cord (adult female)</td>
        <td>FIB-SEM</td>
        <td>130x130x260</td>
        <td>8x8x8</td>
        <td>4,176 proofread neurons<br>2,058,658 synaptic connections</td>
        <td><a href="https://neuprint-fabg.janelia.org/?dataset=fabg&qt=findneurons">neuprint-fabg</a></td>
        <td>Zhang <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>female abdominal ganglion compared with male and female nerve cords; neuPrint <code>fabg:v0.9</code>, free login (preprint)</td>
    </tr>
    <tr>
        <td>Octo (larval CNS)</td>
        <td>drosophila</td>
        <td>whole central nervous system (first instar larva, female)</td>
        <td>FIB-SEM</td>
        <td>164x172x278</td>
        <td>8x8x8</td>
        <td>~3,500,000 putative synaptic pairs<br>24 proofread neurons</td>
        <td><a href="https://tinyurl.com/octo-seg">neuroglancer</a><br><a href="https://zenodo.org/records/22832866">zenodo (evaluation labels)</a></td>
        <td>Mohinta <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>automated neuron, mitochondria and glia segmentations of a second larval CNS; synapses on request (preprint)</td>
    </tr>
    <tr>
        <td>Larva1099 (activity + EM)</td>
        <td>drosophila</td>
        <td>whole central nervous system (first instar larva)</td>
        <td>FIB-SEM</td>
        <td>136x169x201</td>
        <td>12x12x12</td>
        <td>119 neurons responding to Basin activation</td>
        <td><a href="https://larva1099.catmaid.virtualflybrain.org/">catmaid</a><br><a href="https://virtualflybrain.org/hosted/larva1099-catmaid/">virtualflybrain</a></td>
        <td>Randel <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>brain-wide calcium imaging and EM of the same larva; resolution chosen for tracing main branches, not synapses</td>
    </tr>
    <tr>
        <td>Aedes Antennal Lobe</td>
        <td>mosquito (<i>Aedes aegypti</i>)</td>
        <td>posterior two-thirds of the antennal lobes (adult female)</td>
        <td>ssTEM (GridTape)</td>
        <td>705x451x70 (1,747 sections)</td>
        <td>4x4x40</td>
        <td>136 olfactory sensory neurons<br>(30 with all synapses annotated)</td>
        <td><a href="https://bossdb.org/project/bao_alford2025">bossdb</a><br><a href="https://github.com/htem/aedes_public">github</a></td>
        <td>Bao <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>first synapse-resolution circuit of a disease-vector mosquito; CO<sub>2</sub>-sensing olfactory neurons</td>
    </tr>
    <tr>
        <td>Comparative Central Complex</td>
        <td>6 insect species</td>
        <td>central complex (sweat bee, army ant, locust, mantis, cockroach, earwig)</td>
        <td>SBEM</td>
        <td>800x680x403 (locust)</td>
        <td>8&ndash;12 in-plane (synaptic tiles)<br>40&ndash;50 in-plane (overview)<br>50 axial</td>
        <td></td>
        <td></td>
        <td>Gillet <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>multi-resolution pipeline for comparative insect connectomics; head-direction circuits in six species (<i>eLife</i> reviewed preprint)</td>
    </tr>
    <tr>
        <td>Bee and Ant Head Direction</td>
        <td>sweat bee, honeybee, army ant, jack jumper ant</td>
        <td>central complex (foraging workers)</td>
        <td>SBEM</td>
        <td>20,976 sections in total</td>
        <td>8&ndash;11.5 in-plane (synaptic tiles)<br>40&ndash;50 in-plane (overview)<br>50 axial</td>
        <td></td>
        <td><a href="https://zenodo.org/records/24526059">zenodo (annotated cubes)</a></td>
        <td>Sayre <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>full volumes promised on publication; annotated sweat bee and army ant cubes are in SynEM-Bench (preprint)</td>
    </tr>
    <tr>
        <td>CRANTb</td>
        <td>clonal raider ant (<i>Ooceraea biroi</i>)</td>
        <td>brain of one worker</td>
        <td></td>
        <td>393x393x257 (bounding box)</td>
        <td>8x8x42</td>
        <td></td>
        <td><a href="https://social-evolution-and-behavior.github.io/crantpy/intro.html">crantpy</a><br><a href="https://flyconnectome.github.io/crantr/">crantr</a></td>
        <td></td>
        <td>whole-brain connectome being proofread (Kronauer, Lee and Haberkern Labs); access needs authorization; no paper yet</td>
    </tr>
    <tr>
        <td>Optic Lobe</td>
        <td>drosophila</td>
        <td>right optic lobe (adult male)</td>
        <td>FIB-SEM</td>
        <td>279x344x213</td>
        <td>8x8x8</td>
        <td>~53,000 neurons<br>732 cell types</td>
        <td><a href="https://www.janelia.org/project-team/flyem/optic-lobe">janelia</a><br><a href="https://neuprint.janelia.org/">neuprint</a><br><a href="https://github.com/reiserlab/male-drosophila-visual-system-connectome">cell-type-explorer</a></td>
        <td>Nern <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>complete, exhaustively cell-typed visual system; same sample as Male CNS, which neuPrint recommends for new analyses (<code>optic-lobe:v1.1</code>)</td>
    </tr>
    <tr>
        <td>Fly Antenna</td>
        <td>drosophila</td>
        <td>third antennal segment (adult female)</td>
        <td>SBEM</td>
        <td>95x103x110</td>
        <td>5x5x40</td>
        <td>39 ab1 sensilla</td>
        <td><a href="https://www.cellimagelibrary.org/images/57519">cell-image-library</a><br><a href="https://datadryad.org/dataset/doi:10.5061/dryad.dz08kpsd2">dryad</a></td>
        <td>Choy <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>holds ~70% of the olfactory sensilla of the antenna; CO<sub>2</sub>- and odor-sensing neurons</td>
    </tr>
    <tr>
        <td>Aedes Maxillary Palp</td>
        <td>mosquito (<i>Aedes aegypti</i>)</td>
        <td>maxillary palp (part, adult female)</td>
        <td>SBEM</td>
        <td>87x77x118</td>
        <td>5x5x40</td>
        <td>2,942 sections</td>
        <td><a href="https://www.cellimagelibrary.org/images/57520">cell-image-library</a><br><a href="https://datadryad.org/dataset/doi:10.5061/dryad.x0k6djj1d">dryad</a></td>
        <td>Charara <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>CO<sub>2</sub>-sensing neurons of capitate-peg sensilla</td>
    </tr>
    <tr>
        <td>Antennal Lobe Glomeruli (DA2, DL5)</td>
        <td>drosophila</td>
        <td>antennal lobe glomeruli DA2 and DL5 (female)</td>
        <td>FIB-SEM</td>
        <td>20x17x15 (DA2)<br>26x16x20 (DL5)</td>
        <td>4.9x4.9x20</td>
        <td>~14,000 (DA2) and ~17,000 (DL5) synaptic contacts</td>
        <td><a href="https://doi.org/10.17617/3.WL9UQN">edmond</a></td>
        <td>Gruber <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>narrowly tuned DA2 compared with broadly tuned DL5 in one fly</td>
    </tr>
    <tr>
        <td><i>D. erecta</i> Larval Brain</td>
        <td><i>Drosophila erecta</i></td>
        <td>whole brain and part of the nerve cord (first instar larva)</td>
        <td>FIB-SEM</td>
        <td>135x145x120</td>
        <td>8x8x8</td>
        <td></td>
        <td></td>
        <td>Roberts <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>antennal lobe connectome compared with <i>D. melanogaster</i>; no public data found, the repository named in the paper is missing (preprint)</td>
    </tr>
    <tr>
        <td>Megaphragma Eye + Lamina</td>
        <td>micro-wasp (<i>Megaphragma viggianii</i>)</td>
        <td>compound eye and lamina (adult)</td>
        <td>FIB-SEM</td>
        <td>64x96x99</td>
        <td>8x8x8</td>
        <td>29 ommatidia (478 eye cells)<br>6 lamina neuron types</td>
        <td><a href="https://waspem-lamina.flatironinstitute.org/">catmaid</a><br><a href="https://github.com/nicholasjchua/megaphragma-lamina">github</a></td>
        <td>Chua <i>et al.</i>, <a href="REFERENCE.md#2023">2023</a>; Makarova <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>complete early visual system of one of the smallest insects</td>
    </tr>
    <tr>
        <td>Whole L1 Larva (Igor)</td>
        <td>drosophila</td>
        <td>whole body (first instar larva)</td>
        <td>ssTEM</td>
        <td>499x158x169</td>
        <td>5x5x35</td>
        <td>4,816 sections</td>
        <td><a href="https://doi.org/10.25378/janelia.26426824">figshare</a><br><a href="https://openorganelle.janelia.org/datasets/jrc_fly-larva-1">openorganelle</a></td>
        <td>Peale <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>iTome sectioning, imaged by scanning transmission EM (preprint)</td>
    </tr>
    <tr>
        <td>MANC</td>
        <td>drosophila</td>
        <td>whole ventral nerve cord (adult male)</td>
        <td>FIB-SEM</td>
        <td>369x476x658</td>
        <td>8x8x8</td>
        <td>~23,000 neurons<br>~10,000,000 presynaptic sites<br>~74,000,000 postsynaptic densities</td>
        <td><a href="https://www.janelia.org/project-team/flyem/manc-connectome">janelia</a><br><a href="https://neuprint.janelia.org/">neuprint</a></td>
        <td>Takemura <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a>; Marin <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a>; Cheong <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>first complete adult nerve-cord connectome (neuPrint <code>manc:v1.2.3</code>)</td>
    </tr>
    <tr>
        <td>FANC</td>
        <td>drosophila</td>
        <td>whole ventral nerve cord (adult female)</td>
        <td>ssTEM (GridTape)</td>
        <td>361x957x198 (4,355 sections)</td>
        <td>4.3x4.3x45</td>
        <td>~14,600 neuronal cell bodies<br>~45,000,000 synapses</td>
        <td><a href="https://bossdb.org/project/phelps_hildebrand_graham2021">bossdb</a><br><a href="https://fanc.catmaid.virtualflybrain.org/">catmaid</a><br><a href="https://github.com/htem/FANC_auto_recon">github</a></td>
        <td>Phelps <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a>; Azevedo <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>motor control circuits; automated reconstruction + CAVE proofreading in Azevedo <i>et al.</i> 2024</td>
    </tr>
    <tr>
        <td>FAFB (FlyWire)</td>
        <td>drosophila</td>
        <td>whole adult female brain</td>
        <td>ssTEM (TEMCA2)</td>
        <td>~750x350x250</td>
        <td>4x4x40</td>
        <td>139,255 neurons<br>54,500,000 synapses</td>
        <td><a href="https://codex.flywire.ai/">flywire-codex</a><br><a href="https://zenodo.org/records/10676866">zenodo-v783</a><br><a href="https://fafb.catmaid.virtualflybrain.org/">catmaid</a><br><a href="https://bossdb.org/project/flywire2020">bossdb</a></td>
        <td>Zheng <i>et al.</i>, <a href="REFERENCE.md#2018">2018</a>; Dorkenwald <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>first complete adult brain volume; FlyWire = proofread whole-brain connectome (v783); cell types in Schlegel <i>et al.</i> 2024, optic lobe in Matsliah <i>et al.</i> 2024; neurotransmitter predictions in Eckstein <i>et al.</i> 2024</td>
    </tr>
    <tr>
        <td>L1EM (larval CNS)</td>
        <td>drosophila</td>
        <td>whole central nervous system (L1 larva)</td>
        <td>ssTEM</td>
        <td>107x121x242 (4,841 sections)</td>
        <td>3.8x3.8x50</td>
        <td>3,016 neurons<br>548,000 synapses</td>
        <td><a href="https://bossdb.org/project/ohyama2015">bossdb</a><br><a href="https://l1em.catmaid.virtualflybrain.org/">catmaid</a></td>
        <td>Ohyama <i>et al.</i>, <a href="REFERENCE.md#2015">2015</a>; Winding <i>et al.</i>, <a href="REFERENCE.md#2023">2023</a></td>
        <td>first whole-brain connectome of an insect; mushroom body in Eichler <i>et al.</i> 2017</td>
    </tr>
    <tr>
        <td>FIB-19</td>
        <td>drosophila</td>
        <td>optic lobe: parts of medulla, lobula and lobula plate (adult female)</td>
        <td>FIB-SEM</td>
        <td>153x85x180</td>
        <td>8x8x8</td>
        <td></td>
        <td><a href="https://neuprint.janelia.org/?dataset=fib19%3Av1.0&qt=findneurons">neuprint</a></td>
        <td>Shinomiya <i>et al.</i>, <a href="REFERENCE.md#2022">2022</a></td>
        <td>T4/T5 motion pathway; neuPrint <code>fib19:v1.0</code>, free login</td>
    </tr>
    <tr>
        <td>Larval VNC Partner Specificity</td>
        <td>drosophila</td>
        <td>1.5 abdominal nerve cord segments (first instar larvae)</td>
        <td>ssTEM</td>
        <td>80x52x33 (iav-robo)<br>90x57x24 (iav-tnt)<br>91x73x21 (abd1.5)</td>
        <td>3.8x3.8x40 (iav-robo, iav-tnt)<br>4x4x45 (abd1.5)</td>
        <td>3 larvae</td>
        <td><a href="https://iav-robo.catmaid.virtualflybrain.org/">catmaid (iav-robo)</a><br><a href="https://iav-tnt.catmaid.virtualflybrain.org/">catmaid (iav-tnt)</a><br><a href="https://abd1.5.catmaid.virtualflybrain.org/">catmaid (abd1.5)</a></td>
        <td>Valdes-Aleman <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a></td>
        <td>displaced (iav-robo) or silenced (iav-tnt) sensory axons against a wild-type control from Ohyama <i>et al.</i> 2015</td>
    </tr>
    <tr>
        <td>Bumblebee Central Complex</td>
        <td>bumblebee</td>
        <td>central complex</td>
        <td>SBEM</td>
        <td>400x400 in-plane (whole complex)<br>95x95 and 46x46 in-plane (noduli)</td>
        <td>126x126x100 (whole complex)<br>100x100x100 and 23.6x23.6x50 (noduli)</td>
        <td>&gt;1,300 neuron skeletons</td>
        <td><a href="https://www.insectbraindb.org/app/connectomics;experiment=61;handle=EIN-0000061.1">insectbraindb</a></td>
        <td>Sayre <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a></td>
        <td>first central-complex projectome outside <i>Drosophila</i></td>
    </tr>
    <tr>
        <td>Hemi-brain</td>
        <td>drosophila</td>
        <td>central brain (hemisphere)</td>
        <td>FIB-SEM</td>
        <td>275x316x331</td>
        <td>8x8x8</td>
        <td>~25,000 neurons<br>~20,000,000 synapses</td>
        <td><a href="https://neuprint.janelia.org/">neuprint</a></td>
        <td>Scheffer <i>et al.</i>, <a href="REFERENCE.md#2020">2020</a></td>
        <td>isotropic voxels; dense synapse prediction (neuPrint <code>hemibrain:v1.2.3</code>)</td>
    </tr>
    <tr>
        <td>Lobula Plate Tangential Cells</td>
        <td>drosophila</td>
        <td>lobula plate (adult)</td>
        <td>SBEM</td>
        <td>170x230x250 (tissue block)</td>
        <td>11x11x25</td>
        <td>14 tangential cells</td>
        <td><a href="https://webknossos.org/datasets/5beebf44010000f0fd74188d">webknossos</a><br><a href="https://github.com/KevinBoergens/drosophilaPaper">github</a></td>
        <td>Boergens <i>et al.</i>, <a href="REFERENCE.md#2018">2018</a></td>
        <td>skeletons of HS, CH, VS and VS-like cells; the staining does not resolve synapses</td>
    </tr>
    <tr>
        <td>Mushroom Body Alpha Lobe</td>
        <td>drosophila</td>
        <td>mushroom body alpha lobe (adult male)</td>
        <td>FIB-SEM</td>
        <td>~40x50x120</td>
        <td>8x8x8</td>
        <td>983 neurons<br>89,406 presynaptic and 224,697 postsynaptic sites</td>
        <td><a href="https://neuprint.janelia.org/?dataset=mushroombody&qt=findneurons">neuprint</a></td>
        <td>Takemura <i>et al.</i>, <a href="REFERENCE.md#2017">2017</a></td>
        <td>all neurons of the three alpha-lobe compartments; free login</td>
    </tr>
    <tr>
        <td>Larval VNC (L1 vs. L3)</td>
        <td>drosophila</td>
        <td>abdominal nerve cord segments (L1 and L3 larvae)</td>
        <td>ssTEM</td>
        <td>142x107x108 (L3, 2,156 sections)<br>107x121x242 (L1, same as L1EM)</td>
        <td>2.3x2.3x50 (L3)<br>3.8x3.8x50 (L1)</td>
        <td></td>
        <td><a href="https://bossdb.org/project/gerhard2017">bossdb (L3)</a><br><a href="https://l3vnc.catmaid.virtualflybrain.org/">catmaid (L3)</a></td>
        <td>Gerhard <i>et al.</i>, <a href="REFERENCE.md#2017">2017</a></td>
        <td>comparative connectomics across larval development</td>
    </tr>
    <tr>
        <td>FIB-25</td>
        <td>drosophila</td>
        <td>optic medulla (seven columns)</td>
        <td>FIB-SEM</td>
        <td>~40x40x80</td>
        <td>10x10x10</td>
        <td></td>
        <td><a href="https://www.janelia.org/tools-and-data-release">janelia (84.9 GB)</a><br><a href="https://webknossos.org/datasets/5bd881bc010000f22e3db5fb">webknossos</a></td>
        <td>Takemura <i>et al.</i>, <a href="REFERENCE.md#2015">2015</a></td>
        <td>seven-column medulla connectome; imaged at 10 nm, the Google precomputed copy is labeled 8 nm</td>
    </tr>
    <tr>
        <td>Medulla Column (Takemura 2013)</td>
        <td>drosophila</td>
        <td>optic medulla (female)</td>
        <td>ssTEM</td>
        <td>53x53x64 (public volume)</td>
        <td>4.4x4.4x44</td>
        <td>379 neurons<br>8,637 synaptic contacts</td>
        <td><a href="https://bossdb.org/project/takemura2013">bossdb</a></td>
        <td>Takemura <i>et al.</i>, <a href="REFERENCE.md#2013">2013</a></td>
        <td>motion-detection circuit; 1,460 of 1,769 sections are public</td>
    </tr>
</table>


## Other Invertebrates and Chordates

Whole-body and nerve-net reconstructions that anchor the evolution of nervous systems.

<table>
    <tr>
        <th>Name<br><i>for short</i></th>
        <th>Species</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sample&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;Microscopy&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Size<br><i>μm<sup>3</sup></i></th>
        <th>Resolution<br><i>nm<sup>3</sup></i></th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Number&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Link</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Reference&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Note&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
    </tr>
    <tr>
        <td>Ctenophore Aboral Organ</td>
        <td>comb jelly (<i>Mnemiopsis leidyi</i>)</td>
        <td>aboral organ (1-day larva)</td>
        <td>SBEM</td>
        <td>69x60x70 (one of 5 stacks)</td>
        <td>5x5x100<br>(one stack 3x3x100)</td>
        <td>~900 cells<br>17 morphotypes</td>
        <td><a href="https://doi.org/10.6084/m9.figshare.29314115.v1">figshare</a></td>
        <td>Ferraioli <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>5 SBEM datasets; nerve net condenses around an integrative centre</td>
    </tr>
    <tr>
        <td>Platynereis 2 dpf</td>
        <td>annelid (<i>Platynereis dumerilii</i>)</td>
        <td>whole body (2-day larva)</td>
        <td>array tomography</td>
        <td>213x135x192 (bounding box)</td>
        <td>3x3x30</td>
        <td>6,400 sections</td>
        <td><a href="https://www.ebi.ac.uk/empiar/EMPIAR-13714/">empiar</a></td>
        <td>Shahidi, <a href="REFERENCE.md#2026">2026</a></td>
        <td>37.1 TB with aligned tiles and some traced cells; sections collected on coated coverslips (EMPIAR labels it ATUM-SEM); no paper yet</td>
    </tr>
    <tr>
        <td>Ctenophore Statocyst</td>
        <td>comb jelly (<i>Mnemiopsis leidyi</i>)</td>
        <td>aboral organ (statocyst) + nerve net (5-day larva)</td>
        <td>ssSEM</td>
        <td>~60x40x30</td>
        <td>2.8x2.8x50</td>
        <td>1,011 cells</td>
        <td><a href="https://catmaid.jekelylab.ex.ac.uk">catmaid</a><br><a href="https://www.ebi.ac.uk/empiar/EMPIAR-13030/">empiar</a></td>
        <td>Jokura <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>first nerve-net connectome</td>
    </tr>
    <tr>
        <td>Hydra Nerve Net</td>
        <td><i>Hydra vulgaris</i></td>
        <td>endodermal nerve net</td>
        <td>ssSEM</td>
        <td>721x557x55 (bounding box)</td>
        <td>4x4x30</td>
        <td>20 complete neurons<br>53,851 vesicles</td>
        <td><a href="https://doi.org/10.60533/BOSS-2025-08G4">bossdb</a></td>
        <td>Zhang <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>neurons joined by interdigitating &ldquo;handshakes&rdquo;; vesicles segmented with <a href="https://github.com/PytorchConnectomics/VesiclePy">VesiclePy</a></td>
    </tr>
    <tr>
        <td>Platynereis Whole Body</td>
        <td>annelid (<i>Platynereis dumerilii</i>)</td>
        <td>whole body (72 hpf larva)</td>
        <td>ssTEM</td>
        <td>147x164x194 (4,846 sections)</td>
        <td>5.7x5.7x40<br>(finer in selected regions)</td>
        <td>9,162 cells<br>966 neurons in 202 cell types<br>32,381 synapses</td>
        <td><a href="https://catmaid.jekelylab.ex.ac.uk">catmaid</a></td>
        <td>Verasztó <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>whole-body connectome of a segmented larva</td>
    </tr>
    <tr>
        <td>Octopus Vertical Lobe</td>
        <td><i>Octopus vulgaris</i></td>
        <td>vertical lobe (memory centre)</td>
        <td>ATUM-SEM</td>
        <td>260x390x27</td>
        <td>4x4x30</td>
        <td>516 cell processes<br>13,434 postsynaptic sites</td>
        <td><a href="https://lichtman.rc.fas.harvard.edu/octopus_connectomes">lichtman-lab</a></td>
        <td>Bidel <i>et al.</i>, <a href="REFERENCE.md#2023">2023</a></td>
        <td>first cephalopod connectome; memory-acquisition network</td>
    </tr>
    <tr>
        <td>Ctenophore Nerve Net</td>
        <td>comb jelly (<i>Mnemiopsis leidyi</i>)</td>
        <td>subepithelial nerve net (hatchling)</td>
        <td>SBEM (HPF)</td>
        <td>186x164x54 (one stack)</td>
        <td>5x5x100</td>
        <td>5 nerve-net neurons<br>6 mesogleal neurons<br>22 putative sensory cells</td>
        <td><a href="https://zenodo.org/records/7278449">zenodo</a></td>
        <td>Burkhardt <i>et al.</i>, <a href="REFERENCE.md#2023">2023</a></td>
        <td>syncytial nerve net without synaptic gaps between its neurons</td>
    </tr>
    <tr>
        <td>Platynereis 6 dpf</td>
        <td>annelid (<i>Platynereis dumerilii</i>)</td>
        <td>whole body (6-day larva)</td>
        <td>SBEM</td>
        <td>275x259x285 (11,416 slices)</td>
        <td>10x10x25</td>
        <td>11,402 cells with nuclei</td>
        <td><a href="https://www.ebi.ac.uk/empiar/EMPIAR-10365/">empiar</a></td>
        <td>Vergara <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a></td>
        <td>all cells and nuclei segmented and registered to a gene-expression atlas (not a synaptic connectome)</td>
    </tr>
    <tr>
        <td>Ciona Larva</td>
        <td>tunicate (<i>Ciona intestinalis</i>)</td>
        <td>whole CNS (tadpole larva)</td>
        <td>ssTEM</td>
        <td>~517 long (6,928 sections)</td>
        <td>3.85x3.85x60&ndash;100</td>
        <td>177 CNS neurons<br>6,618 synapses</td>
        <td><a href="https://morphonet.org/2Tn9x6ZF">cionectome viewer</a></td>
        <td>Ryan <i>et al.</i>, <a href="REFERENCE.md#2016">2016</a></td>
        <td>first chordate CNS connectome; left&ndash;right asymmetry</td>
    </tr>
</table>


## Fish

Larval zebrafish is the first vertebrate whose whole brain has been imaged and reconstructed at synaptic resolution.

<table>
    <tr>
        <th>Name<br><i>for short</i></th>
        <th>Species</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sample&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;Microscopy&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Size<br><i>μm<sup>3</sup></i></th>
        <th>Resolution<br><i>nm<sup>3</sup></i></th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Number&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Link</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Reference&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Note&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
    </tr>
    <tr>
        <td>Electrosensory Lobe</td>
        <td>mormyrid fish (<i>Gnathonemus petersii</i>)</td>
        <td>anterior electrosensory lobe (cerebellum-like)</td>
        <td>ATUM-mSEM</td>
        <td>450x450x105</td>
        <td>4x4x30</td>
        <td>5,016 of ~10,000 neurons reconstructed<br>29,694 annotated synapses</td>
        <td><a href="https://efish-public.storage.googleapis.com/index.html">efish</a><br><a href="https://zenodo.org/records/19892261">zenodo</a></td>
        <td>Perks <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>FFN segmentation; circuit for cancelling predictable sensory input</td>
    </tr>
    <tr>
        <td>Fish Fire&amp;Wire</td>
        <td>zebrafish</td>
        <td>whole brain (6-dpf larva)</td>
        <td>ssEM</td>
        <td></td>
        <td></td>
        <td>~140,000 neurons (proofreading in progress)</td>
        <td><a href="https://www.janelia.org/fish-firewire">janelia</a></td>
        <td></td>
        <td>whole-brain light-sheet activity and EM of the same behaving fish (Janelia, Harvard, Google); early snapshots on application, with a publication embargo until 1 December 2027; no paper yet</td>
    </tr>
    <tr>
        <td>Adult Zebrafish OB</td>
        <td>zebrafish</td>
        <td>olfactory bulb (adult, ventro-lateral part)</td>
        <td>SBEM</td>
        <td>288x173x98</td>
        <td>9x9x25</td>
        <td>459 proofread neurons</td>
        <td><a href="https://neuroglancer-demo.appspot.com/#!gs://adultob-public/states/all_fully_reconstructed_neurons.json">neuroglancer</a><br><a href="https://neuromaps.app/dataset/zebrafish_adult_ob1">neuromaps</a><br><a href="https://github.com/moenigin/Moenig-2026-zebrafish-adultob">github</a></td>
        <td>Mönig <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>about 18% of the bulb; raw EM and proofread segmentation are public (<i>eLife</i> reviewed preprint)</td>
    </tr>
    <tr>
        <td>Developing Zebrafish OB</td>
        <td>zebrafish</td>
        <td>both olfactory bulbs and adjacent telencephalon (130-hpf larva)</td>
        <td>SBEM</td>
        <td>231x245x115</td>
        <td>10x10x25</td>
        <td>1,778 reconstructed cells</td>
        <td></td>
        <td>Montaño Crespo <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>two-photon calcium imaging and EM of the same larva; no public data found (preprint)</td>
    </tr>
    <tr>
        <td>Fish1</td>
        <td>zebrafish</td>
        <td>brain, anterior spinal cord and peripheral ganglia (7-dpf larva)</td>
        <td>ATUM-mSEM</td>
        <td>2,240x520x261 (bounding box)</td>
        <td>4x4x30</td>
        <td>~187,000 cell bodies<br>~29,500,000 axon-to-dendrite and ~9,500,000 axon-to-axon synapses</td>
        <td><a href="https://fish1-release.storage.googleapis.com/index.html">fish1</a></td>
        <td>Petkova <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>EM + confocal LM of the same specimen; &gt;40,000 molecularly annotated neurons; CAVE community reconstruction (preprint)</td>
    </tr>
    <tr>
        <td>Fish-X</td>
        <td>zebrafish</td>
        <td>brain, anterior spinal cord and right retina (6-dpf larva)</td>
        <td>ATUM-SEM</td>
        <td>22,887 sections</td>
        <td>4x4x33</td>
        <td>176,810 cells (brain and anterior spinal cord) + 70,910 cells (right retina)<br>~25,250,000 postsynaptic densities</td>
        <td><a href="https://ng.zebrafish.digital-brain.cn/Fish-X/Brain_EM_images">neuroglancer</a><br><a href="https://github.com/MiRA-Han-Lab/Fish-X">github</a></td>
        <td>Li <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>neuromodulatory-type-annotated whole-brain reconstruction (preprint)</td>
    </tr>
    <tr>
        <td>Hindbrain CLEM</td>
        <td>zebrafish</td>
        <td>medial midbrain to rhombomere 3 (7-dpf larva)</td>
        <td>ATUM-mSEM (CLEM)</td>
        <td>416x265x112</td>
        <td>4x4x30</td>
        <td>62,745 cell bodies<br>15,017 functionally imaged neurons<br>331 neurons reconstructed, 99 of them functionally identified</td>
        <td><a href="https://jboulanger91.github.io/fish1.5-release/">fish1.5</a><br><a href="https://zenodo.org/records/19231045">zenodo</a><br><a href="https://github.com/jboulanger91/Zebrafish_CLEM">github</a></td>
        <td>Boulanger-Weill <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>released as Fish1.5; two-photon calcium imaging and EM of the same larva; circuit motifs for evidence accumulation (preprint)</td>
    </tr>
    <tr>
        <td>Anchovy Retina</td>
        <td><i>Engraulis encrasicolus</i> (European anchovy)</td>
        <td>outer retina</td>
        <td>SBEM (4 scans)<br>FIB-SEM (2 scans)</td>
        <td>28x21x10 to 77x51x50</td>
        <td>8x8x40 to 25x25x50 (SBEM)<br>9x9x10 (FIB-SEM; part 2 of scan 5 at 13.6x13.6x50)</td>
        <td>6 scans</td>
        <td><a href="https://www.ebi.ac.uk/empiar/EMPIAR-12585/">EMPIAR-12585</a><br><a href="https://www.ebi.ac.uk/empiar/EMPIAR-12592/">EMPIAR-12592</a></td>
        <td>Guder <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>wiring of three horizontal-cell types; seven EMPIAR entries (12585&ndash;12587, 12591, 12592, 12609, 12610)</td>
    </tr>
    <tr>
        <td>Hindbrain Integrator</td>
        <td>zebrafish</td>
        <td>larval hindbrain (oculomotor integrator)</td>
        <td>ATUM-SEM</td>
        <td>250x120x80</td>
        <td>5x5x45</td>
        <td>2,884 neurons<br>75,163 synapses</td>
        <td><a href="https://seunglab.org/zebrafish/data/">seunglab</a></td>
        <td>Vishwanathan <i>et al.</i>, <a href="REFERENCE.md#2017">2017</a>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>functionally identified cells (calcium imaging + EM); modular function prediction; the image, segmentation and synapse volumes listed on the data page no longer open (December 2026)</td>
    </tr>
    <tr>
        <td>GAUSS-EM Zebrafish Eye</td>
        <td>zebrafish</td>
        <td>eye and retina (6-dpf larva)</td>
        <td>mSEM</td>
        <td>269x281x90</td>
        <td>4x4x35</td>
        <td>2,573 sections</td>
        <td><a href="https://webknossos.mpinb.mpg.de/links/4ig-0q1evJ649zfo">webknossos</a></td>
        <td>Fulton <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>demonstration of magnetic section collection on wafers</td>
    </tr>
    <tr>
        <td>Lateral-line Mitochondria</td>
        <td>zebrafish</td>
        <td>lateral-line neuromasts (3&ndash;6 dpf larvae, wild type and mutants)</td>
        <td>SBEM</td>
        <td>16 volumes, 37&ndash;61x39&ndash;70x16&ndash;37 (bounding boxes)</td>
        <td>5x5x40 to 5x5x50</td>
        <td>5,908 mitochondria in 162 cells</td>
        <td><a href="https://webknossos.org/datasets/NM2-63cf0ff1010000f30074777c/view">webknossos (NM2)</a><br><a href="https://webknossos.org/datasets/NM10-62e056300100001c01b79fa4/view">webknossos (NM10)</a></td>
        <td>McQuate <i>et al.</i>, <a href="REFERENCE.md#2023">2023</a></td>
        <td>raw volumes of wild type and <i>opa1</i>, <i>cdh23</i> and <i>cav1.3a</i> mutants, found by name on webKnossos (NM&hellip;; two <i>cav1.3a</i> volumes as 07292020_CaV_A_Left and 07292020_CaV_A_Right)</td>
    </tr>
    <tr>
        <td>Svara2022 (mapzebrain)</td>
        <td>zebrafish</td>
        <td>whole brain without retinae (5-dpf larva)</td>
        <td>SBEM</td>
        <td>~0.058 mm<sup>3</sup><br>(12.5 Tvx, ~29,000 sections)</td>
        <td>14x14x25</td>
        <td>~121,000 cell nuclei</td>
        <td><a href="https://mapzebrain.org">mapzebrain</a></td>
        <td>Svara <i>et al.</i>, <a href="REFERENCE.md#2022">2022</a></td>
        <td>FFN segmentation + automated synapse detection; pretectal motion-processing network; community proofreading</td>
    </tr>
    <tr>
        <td>Adult Spinal Escape Circuit</td>
        <td>zebrafish</td>
        <td>spinal cord, one whole segment (adult)</td>
        <td>SBEM</td>
        <td>251x188x248</td>
        <td>12x12x35</td>
        <td>7,095 sections</td>
        <td><a href="https://webknossos.org/publications/616e71ead3d5bac067f9058a">webknossos</a></td>
        <td>Guan <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a></td>
        <td>raw EM; escape circuit traced from two Mauthner axons to 14 spinal neurons</td>
    </tr>
    <tr>
        <td>Zebrafish OB</td>
        <td>zebrafish</td>
        <td>larval olfactory bulb</td>
        <td>SBEM</td>
        <td>72x108x119</td>
        <td>9.25x9.25x25</td>
        <td>1,022 neurons</td>
        <td><a href="https://bossdb.org/project/wanner16">bossdb</a></td>
        <td>Wanner <i>et al.</i>, <a href="REFERENCE.md#2016">2016</a>; Wanner and Friedrich, <a href="REFERENCE.md#2020">2020</a></td>
        <td>whitening of odor representations</td>
    </tr>
    <tr>
        <td>Neuromasts (Dow2018)</td>
        <td>zebrafish</td>
        <td>lateral-line neuromasts (2&ndash;4 dpf larvae, wild type and mutants)</td>
        <td>SBEM</td>
        <td>up to 68x68x61 each (bounding box, public volumes)</td>
        <td>6x6x30 (most)</td>
        <td>14 neuromasts</td>
        <td><a href="https://webknossos.org/publications/5c5ab2a896ec36b84da1fd0e">webknossos</a></td>
        <td>Dow <i>et al.</i>, <a href="REFERENCE.md#2018">2018</a></td>
        <td>complete hair-cell wiring compared between wild type and mutants; 10 of the 14 volumes open without login</td>
    </tr>
    <tr>
        <td>Svara2018 (spinal cord)</td>
        <td>zebrafish</td>
        <td>spinal cord (6-dpf larva)</td>
        <td>SBEM</td>
        <td>74x74x207</td>
        <td>9x9x21</td>
        <td>68 motoneurons (one hemisegment)</td>
        <td></td>
        <td>Svara <i>et al.</i>, <a href="REFERENCE.md#2018">2018</a></td>
        <td>wiring specificity in speed-related motor circuits</td>
    </tr>
    <tr>
        <td>Hildebrand2017</td>
        <td>zebrafish</td>
        <td>whole brain (5.5-dpf larva)</td>
        <td>ATUM-SEM</td>
        <td>~0.228 mm<sup>3</sup> (16,000 sections)<br>~0.055 mm<sup>3</sup> brain (12,546 sections)</td>
        <td>56.4x56.4x60<br>18.8x18.8x60 (brain)<br>4x4x60 (selected regions)</td>
        <td>2,589 myelinated axon segments</td>
        <td><a href="https://bossdb.org/project/hildebrand2017">bossdb</a></td>
        <td>Hildebrand <i>et al.</i>, <a href="REFERENCE.md#2017">2017</a></td>
        <td>whole-brain serial-section EM; myelinated-axon projectome</td>
    </tr>
</table>


## Birds

Zebra finch circuits for learned vocal behavior, and the retina of a night-migratory songbird.

<table>
    <tr>
        <th>Name<br><i>for short</i></th>
        <th>Species</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sample&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;Microscopy&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Size<br><i>μm<sup>3</sup></i></th>
        <th>Resolution<br><i>nm<sup>3</sup></i></th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Number&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Link</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Reference&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Note&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
    </tr>
    <tr>
        <td>Area X Connectome</td>
        <td>zebra finch</td>
        <td>basal ganglia (area X)</td>
        <td>SBEM</td>
        <td>256x256x384</td>
        <td>10x10x25</td>
        <td>8,576 neurons<br>~20,000,000 synapses</td>
        <td><a href="https://syconn.esc.mpcdf.mpg.de/">syconn</a><br><a href="https://songbird-connectomics.org">project</a></td>
        <td>Rother <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>dataset J0251; songbird basal ganglia connectome (preprint); see also J0126</td>
    </tr>
    <tr>
        <td>European Robin Retina</td>
        <td>European robin</td>
        <td>retina (adult, dorsal periphery)</td>
        <td>mSEM</td>
        <td>1,000x400x36.4</td>
        <td>4x4x40</td>
        <td>380 bipolar cells (in a 150x400x36.4 μm subvolume)</td>
        <td><a href="https://webknossos.mpinb.mpg.de/links/1GsNiZcF0C3fJjJC">webknossos</a><br><a href="https://doi.org/10.17617/3.Z0HMMH">edmond</a></td>
        <td>Günther <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>double-cone circuits of a night-migratory bird, compared with chicken</td>
    </tr>
    <tr>
        <td>MagC Zebra Finch</td>
        <td>zebra finch</td>
        <td>HVC (507 sections) and dorsal RA (203 sections), 2 adult males</td>
        <td>CLEM (ssSEM)</td>
        <td>442x369x26<br>312x282x10 (bounding boxes)</td>
        <td>8x8x50</td>
        <td>507 and 203 sections</td>
        <td><a href="https://bossdb.org/project/templier2019">bossdb</a></td>
        <td>Templier, <a href="REFERENCE.md#2019">2019</a></td>
        <td>magnetic section collection on wafers, with fluorescent tracers imaged on the same sections; no segmentation</td>
    </tr>
    <tr>
        <td>J0126</td>
        <td>zebra finch</td>
        <td>area X</td>
        <td>SBEM</td>
        <td>96x98x114</td>
        <td>9x9x20</td>
        <td>33 labeled training volumes<br>12 validation + 50 test skeletons</td>
        <td><a href="https://storage.googleapis.com/j0126-nature-methods-data/GgwKmcKgrcoNxJccKuGIzRnQqfit9hnfK1ctZzNbnuU/README.txt">bucket (file list)</a><br><a href="https://huggingface.co/datasets/pytc/zebrafinch-j0126">huggingface (labels)</a></td>
        <td>Januszewski <i>et al.</i>, <a href="REFERENCE.md#2018">2018</a></td>
        <td>test volume of FFN; &ldquo;Zebrafinch&rdquo; benchmark of LSD; the training labels are aligned to <code>rawdata</code>, not to <code>rawdata_realigned</code></td>
    </tr>
    <tr>
        <td>HVC</td>
        <td>zebra finch</td>
        <td>HVC (song premotor nucleus)</td>
        <td>SBEM</td>
        <td>166x166x77</td>
        <td>11x11x29</td>
        <td>34 labeled HVC(RA) neurons (12 dendrites reconstructed)<br>528 classified targets of 9 axons</td>
        <td><a href="https://webknossos.org/publications/5c5ae90396ec36b84da1fd16">webknossos</a><br><a href="https://github.com/jmrk84/HVC_paper">github</a></td>
        <td>Kornfeld <i>et al.</i>, <a href="REFERENCE.md#2017">2017</a></td>
        <td>axonal target variation in a sequence-generating network</td>
    </tr>
</table>


## Mouse and Other Rodents

From retina and barrel cortex to the cubic millimeter of visual cortex; cross-species samples are listed under Primates.

<table>
    <tr>
        <th>Name<br><i>for short</i></th>
        <th>Species</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sample&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;Microscopy&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Size<br><i>μm<sup>3</sup></i></th>
        <th>Resolution<br><i>nm<sup>3</sup></i></th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Number&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Link</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Reference&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Note&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
    </tr>
    <tr>
        <td>Eyewire II</td>
        <td>mouse</td>
        <td>retina, temporo-ventral (adult male)</td>
        <td>ATUM-SEM</td>
        <td>~1,050x1,050x90</td>
        <td>8x8x40</td>
        <td>&gt;4,000 ganglion, &gt;13,000 amacrine and &gt;8,000 bipolar cells proofread</td>
        <td><a href="https://eyewire.ai/">eyewire</a><br><a href="https://huggingface.co/datasets/eulerlab/eyewire2-data">huggingface</a></td>
        <td>Ströh <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>two-photon Ca<sup>2+</sup> imaging in the same retina; skeletons and tables are public, raw EM after a free <a href="https://eyewire.ai/ew2_access">access request</a> (preprint)</td>
    </tr>
    <tr>
        <td>dSC1 (Spinal Dorsal Horn)</td>
        <td>mouse</td>
        <td>lumbar spinal cord (L3&ndash;L4), dorsal horn</td>
        <td>ssTEM (GridTape)</td>
        <td>1,500x600x190</td>
        <td>4x4x45</td>
        <td>4,105 sections</td>
        <td><a href="https://bossdb.org/project/xiang2026">bossdb</a><br><a href="https://github.com/htem/spinal_cord_connectome">github</a></td>
        <td>Xiang <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>sensory neuron subtypes and their presynaptic inhibition; public copy at 8x8x45 with segmentation (preprint)</td>
    </tr>
    <tr>
        <td>Neuromuscular Connectome (P0)</td>
        <td>mouse</td>
        <td>interscutularis muscle and its nerve (newborn)</td>
        <td>ATUM-mSEM</td>
        <td>1,671x754x108 (bounding box)</td>
        <td>4x4x60</td>
        <td>20 motor axons, 240 muscle fibers<br>309 neuromuscular junctions</td>
        <td><a href="https://lichtman.rc.fas.harvard.edu/NMJ_Meirovitch_et_al/">neuroglancer</a></td>
        <td>Meirovitch <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>all motor units of one newborn muscle; public copy at 16x16x60</td>
    </tr>
    <tr>
        <td>Cerebellum (Park)</td>
        <td>mouse</td>
        <td>cerebellar cortex, molecular layer of lobule IV/V (P56)</td>
        <td>SBEM</td>
        <td>175x122x50</td>
        <td>12x12x50</td>
        <td>219,774 synapses</td>
        <td><a href="https://bossdb.org/project/park2023">bossdb</a></td>
        <td>Park <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>climbing-fiber input to molecular layer interneurons; segmentation, meshes and synapse tables included</td>
    </tr>
    <tr>
        <td>Aptamer vCLEM</td>
        <td>mouse</td>
        <td>primary somatosensory cortex (adult)</td>
        <td>ATUM-mSEM (CLEM)</td>
        <td>450x745x10</td>
        <td>4x4x30</td>
        <td>451 labeled cells counted by fluorescence (somatostatin-GFP, calretinin, neuropeptide Y)</td>
        <td><a href="https://lichtman.rc.fas.harvard.edu/aptamer_clem/">neuroglancer</a></td>
        <td>Lu <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>fluorescent aptamers for calretinin and neuropeptide Y registered to EM; public EM and automatic segmentation at 8x8x30</td>
    </tr>
    <tr>
        <td>Rat S1 L6 (Cal&igrave;)</td>
        <td>rat</td>
        <td>somatosensory cortex, layer 6 (P14)</td>
        <td>SBEM</td>
        <td>101x101x76</td>
        <td>24.7x24.7x50</td>
        <td>4 oligodendrocytes reconstructed</td>
        <td><a href="https://webknossos.org/links/Ex0xZtJPNY15O9IQ">webknossos</a></td>
        <td>Monaco <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>volume first published by <a href="https://doi.org/10.1016/j.pneurobio.2019.101696">Cal&igrave; <i>et al.</i> 2019</a>, reanalyzed for myelination; EM only</td>
    </tr>
    <tr>
        <td>Synaptopodin KO Rat CA1</td>
        <td>rat</td>
        <td>hippocampal area CA1 (adult; wild type and synaptopodin knockout)</td>
        <td>ssEM</td>
        <td>4 series of ~22,000&ndash;38,000 μm<sup>3</sup></td>
        <td>2x2x45 (nominal)</td>
        <td>182&ndash;302 sections per series</td>
        <td><a href="https://3dem.org/public-data/tapis/public/cloud.data/corral-repl/projects/NeuroNex-3DEM/Public/2025_Kuwajima_Synpo-KO-rats/">3dem</a><br><a href="https://doi.org/10.18738/T8/HDOTFV">texas-data-repository</a></td>
        <td>Kuwajima <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>transmission-mode SEM of serial sections with PyReconstruct tracings</td>
    </tr>
    <tr>
        <td>DRIFT-EM</td>
        <td>mouse</td>
        <td>brain (P60)</td>
        <td>ssSEM</td>
        <td>200x200x74<br>48x54x13</td>
        <td>55x55x40<br>6x6x40</td>
        <td>1,873 and 322 sections</td>
        <td><a href="https://doi.org/10.6084/m9.figshare.31836088">figshare</a></td>
        <td>Medina <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>tape-free collection of ultrathin sections on silicon wafers; two example volumes, no segmentation</td>
    </tr>
    <tr>
        <td>APEX2 Amacrine Cells</td>
        <td>mouse</td>
        <td>retina with APEX2-labeled wide-field amacrine cells</td>
        <td></td>
        <td>430x102x10 (bounding box)</td>
        <td>5x5x60</td>
        <td>168 sections</td>
        <td><a href="https://bossdb.org/project/singer2026">bossdb</a></td>
        <td></td>
        <td>BossDB release of 2026 (Singer Lab) without a linked paper; the EM type is not stated</td>
    </tr>
    <tr>
        <td>MEC (Shi)</td>
        <td>mouse</td>
        <td>medial entorhinal cortex, all layers, and parasubiculum</td>
        <td>ATUM-mSEM</td>
        <td>1,036x923x589</td>
        <td>4x4x35</td>
        <td>38,334 neurons classified</td>
        <td></td>
        <td>Shi <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>~1.2 PB raw; one layer 2 pyramidal cell cluster reconstructed exhaustively; no public data link (preprint)</td>
    </tr>
    <tr>
        <td>CA3</td>
        <td>mouse</td>
        <td>hippocampal area CA3</td>
        <td>ssTEM (GridTape)</td>
        <td>930x1,030x92</td>
        <td>3x3x45</td>
        <td>1,815 pyramidal + 229 inhibitory cells<br>&gt;55,000 mossy-fiber axons</td>
        <td><a href="https://pyr.ai/">pyr</a><br><a href="https://github.com/seung-lab/ca3_paper">github</a></td>
        <td>Zheng <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>gradient of mossy-fiber inputs and selective feedforward inhibition; data shared via the Pyr platform (free account to view, proofreading access by request); public copy at 18x18x45</td>
    </tr>
    <tr>
        <td>V1DD (V1 Deep Dive)</td>
        <td>mouse</td>
        <td>primary visual cortex, all layers</td>
        <td>autoTEM</td>
        <td>1,798x1,143x795 (bounding box)<br>~1 mm<sup>3</sup></td>
        <td>9.7x9.7x45</td>
        <td>207,455 detected nuclei<br>639,326,124 synapses detected</td>
        <td><a href="https://github.com/AllenInstitute/allen_v1dd">allen-sdk</a></td>
        <td></td>
        <td>Allen Institute functional (2-/3-photon) + EM dataset; public CAVE datastack <code>v1dd_public</code> since Aug 2025; used in <a href="https://doi.org/10.1016/j.celrep.2026.117900">Wagner-Carena <i>et al.</i> 2026</a> (<i>Cell Reports</i>)</td>
    </tr>
    <tr>
        <td>CA1</td>
        <td>mouse</td>
        <td>hippocampal area CA1</td>
        <td>ATUM-mSEM</td>
        <td>1,100x921x143</td>
        <td>4x4x35</td>
        <td>3,697 neurons</td>
        <td><a href="https://wklink.org/7023">webknossos</a></td>
        <td>Corteze <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>large-scale hippocampal dataset (preprint); Hebbian plasticity traces across CA3, CA1 and MEC in Grasso <i>et al.</i> 2025</td>
    </tr>
    <tr>
        <td>CA1 Engram</td>
        <td>mouse</td>
        <td>hippocampal CA1 stratum radiatum, 7 days after fear conditioning</td>
        <td>SBEM</td>
        <td>5x ~60x60x30</td>
        <td>4x4x60</td>
        <td>5 volumes, ~200,000 synapses each</td>
        <td><a href="https://doi.org/10.7295/W9P20506">cell-image-library</a></td>
        <td>Uytiepo <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>neurons active during learning labeled with APEX2; raw volumes can be downloaded</td>
    </tr>
    <tr>
        <td>Pacinian Corpuscle</td>
        <td>mouse</td>
        <td>inner core of a Pacinian corpuscle, hindlimb periosteum (adult)</td>
        <td>SBEM</td>
        <td>29x31x80</td>
        <td>7x7x50</td>
        <td>7 lamellar Schwann cells</td>
        <td><a href="https://wklink.org/9314">webknossos (raw)</a><br><a href="https://wklink.org/3248">webknossos (segmentation)</a></td>
        <td>Chen <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>lamellar Schwann cells and touch perception</td>
    </tr>
    <tr>
        <td>Dentate Astrocyte Leaflets</td>
        <td>mouse</td>
        <td>hippocampal dentate gyrus, molecular layer</td>
        <td>FIB-SEM</td>
        <td>up to 35x35x12 (5 stacks)</td>
        <td>4x4x4</td>
        <td>5 stacks of 1,108&ndash;3,301 images</td>
        <td><a href="https://www.ebi.ac.uk/empiar/EMPIAR-12557/">empiar</a></td>
        <td>Benoit <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>astrocyte leaflets around synapses; raw stacks, four of five unaligned</td>
    </tr>
    <tr>
        <td>SmartEM</td>
        <td>mouse</td>
        <td>visual cortex</td>
        <td>ssSEM</td>
        <td>60x68x3<br>139x131x3 (composite, bounding box)</td>
        <td>4x4x30</td>
        <td>94 sections</td>
        <td><a href="https://bossdb.org/project/meirovitch2025">bossdb</a></td>
        <td>Meirovitch <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>fast scan plus a slower rescan of difficult regions; sections re-imaged from Karlupia <i>et al.</i> 2023</td>
    </tr>
    <tr>
        <td>Albino dLGN</td>
        <td>mouse</td>
        <td>visual thalamus (dLGN), albino (2&ndash;3 months)</td>
        <td>ATUM-SEM</td>
        <td>220x220x105</td>
        <td>20x20x40</td>
        <td>2,631 sections</td>
        <td><a href="https://doi.org/10.5061/dryad.j3tx95xs2">dryad</a></td>
        <td>McCracken <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>mistargeted retinal axons form a segregated circuit; reconstructions are public, raw EM is not</td>
    </tr>
    <tr>
        <td>Cochlea RTN4RL2</td>
        <td>mouse</td>
        <td>cochlea, apical turn (wild type and RTN4RL2 knockout)</td>
        <td>SBEM</td>
        <td>108x119x74<br>95x111x80<br>105x110x66</td>
        <td>12x12x50</td>
        <td>3 stacks of 1,310&ndash;1,606 images</td>
        <td><a href="https://www.ebi.ac.uk/empiar/EMPIAR-13506/">empiar</a></td>
        <td>Karagulyan <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>aligned stacks of the inner hair cell region</td>
    </tr>
    <tr>
        <td>Ground Squirrel OPL</td>
        <td>thirteen-lined ground squirrel</td>
        <td>retina, outer plexiform layer (adult)</td>
        <td>SBEM</td>
        <td>32x30x47 (bounding box)</td>
        <td>7x7x50</td>
        <td>85 horizontal-cell axon segments</td>
        <td><a href="https://doi.org/10.5281/zenodo.17187000">zenodo</a></td>
        <td>Zhang <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>blue-cone circuits in a cone-dominated retina; EM stack and reconstructions</td>
    </tr>
    <tr>
        <td>Developing Cerebellum (Dhanyasi)</td>
        <td>mouse</td>
        <td>cerebellar cortex (P0, P3, P7, P10 and P14)</td>
        <td>ATUM-mSEM</td>
        <td></td>
        <td>4x4x30</td>
        <td>5 volumes</td>
        <td></td>
        <td>Dhanyasi <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>development of parallel-fiber input to Purkinje cells; no public data link (preprint)</td>
    </tr>
    <tr>
        <td>MICrONS Cortical mm<sup>3</sup></td>
        <td>mouse</td>
        <td>primary visual cortex and three higher visual areas</td>
        <td>autoTEM</td>
        <td>1,300x870x820</td>
        <td>4x4x40</td>
        <td>200,000 cells<br>524,000,000 synapses</td>
        <td><a href="https://www.microns-explorer.org/cortical-mm3">microns</a><br><a href="https://tutorial.microns-explorer.org/">tutorial</a><br><a href="https://bossdb.org/project/microns_minnie2021">bossdb</a></td>
        <td>MICrONS Consortium, <a href="REFERENCE.md#2021">2021</a>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>two-photon imaging of ~75,000 neurons + EM of the same volume; CAVE datastack <code>minnie65_public</code> (v1926, Sep 2026); companion analyses in <i>Nature</i> 2025; postsynaptic census in Pedigo <i>et al.</i> 2026</td>
    </tr>
    <tr>
        <td>Barrel Column (Si150L4)</td>
        <td>mouse</td>
        <td>somatosensory cortex (S1), one barrel column, all layers</td>
        <td>ATUM-mSEM</td>
        <td>1,300x1,300x250</td>
        <td>4x4x35</td>
        <td>56,528 cell bodies in the dataset<br>9,500 neurons and 92,000,000 synapses in the column volume</td>
        <td><a href="https://wklink.org/7122">webknossos</a></td>
        <td>Sievers <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>first complete cortical column connectome (preprint); ~1.1 PB; the link opens a 150x150x150 μm sample (Si150L4)</td>
    </tr>
    <tr>
        <td>CA3 Module (Sammons)</td>
        <td>mouse</td>
        <td>hippocampal area CA3, all layers (P31)</td>
        <td>ATUM-mSEM</td>
        <td>965x808x62</td>
        <td>4x4x35&ndash;40</td>
        <td>986 neuronal cell bodies</td>
        <td><a href="https://wklink.org/7823">webknossos</a></td>
        <td>Sammons <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>recurrent connectivity of CA3 pyramidal cells, combined with slice recordings and a network model</td>
    </tr>
    <tr>
        <td>scFv vCLEM Cerebellum</td>
        <td>mouse</td>
        <td>cerebellar cortex, Crus 1 (adult)</td>
        <td>ATUM-mSEM (CLEM)</td>
        <td>164x200x26</td>
        <td>4x4x30</td>
        <td></td>
        <td><a href="https://neuroglancer-demo.appspot.com/#!%7B%22layers%22:%5B%7B%22type%22:%22image%22,%22source%22:%22precomputed://gs://vclem-xh/cerebellum/em%22,%22name%22:%22em%22%7D,%7B%22type%22:%22segmentation%22,%22source%22:%22precomputed://gs://vclem-xh/cerebellum/segmentation_32nm%22,%22name%22:%22segmentation%22%7D%5D%7D">neuroglancer</a></td>
        <td>Han <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>five single-chain antibody labels plus nuclear stain registered to EM; public EM and automatic segmentation at 8x8x30</td>
    </tr>
    <tr>
        <td>Cochlear Nerve Fibers</td>
        <td>mouse</td>
        <td>cochlea, inner spiral bundle</td>
        <td>SBEM</td>
        <td>136x283x125<br>124x302x128 (bounding boxes)</td>
        <td>12x12x50</td>
        <td>2 volumes</td>
        <td><a href="https://webknossos.org/publications/667e9a7af786d0f782d69ebc">webknossos</a></td>
        <td>Lu <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>proofread mitochondria segmentation along auditory nerve fibers</td>
    </tr>
    <tr>
        <td>Olfactory Bulb (GAUSS-EM)</td>
        <td>mouse</td>
        <td>olfactory bulb (adult)</td>
        <td>mSEM</td>
        <td>64x64x262</td>
        <td>4x4x35</td>
        <td>7,495 sections</td>
        <td><a href="https://webknossos.mpinb.mpg.de/links/2VjYQ1O3vKUhRZId">webknossos</a></td>
        <td>Fulton <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>example volume for magnetic section collection; public copy at 16x16x35, no segmentation</td>
    </tr>
    <tr>
        <td>PPC</td>
        <td>mouse</td>
        <td>posterior parietal cortex, all layers</td>
        <td>ssTEM (GridTape)</td>
        <td>~1,200x700x100 (2,500 sections)</td>
        <td>4.3x4.3x40</td>
        <td>140 functionally characterized neurons<br>233 synapses between them</td>
        <td><a href="https://catmaid3.hms.harvard.edu/catmaidppc/">catmaid</a><br><a href="https://github.com/htem/PPC_inhibitoryMotifs">github</a></td>
        <td>Kuan <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>two-photon imaging during a decision task + EM; opponent-inhibition motifs</td>
    </tr>
    <tr>
        <td>Cerebellum (Nguyen)</td>
        <td>mouse</td>
        <td>cerebellar cortex</td>
        <td>ssTEM (GridTape)</td>
        <td>998x922x48 (bounding box)<br>~28,000,000 μm<sup>3</sup> imaged</td>
        <td>4x4x40</td>
        <td>&gt;5,500 neurons<br>&gt;150,000 synapses</td>
        <td><a href="https://bossdb.org/project/nguyen_thomas2022">bossdb</a></td>
        <td>Nguyen <i>et al.</i>, <a href="REFERENCE.md#2023">2023</a></td>
        <td>structured connectivity supports resilient pattern separation</td>
    </tr>
    <tr>
        <td>Cochlear Nucleus</td>
        <td>mouse</td>
        <td>ventral cochlear nucleus, auditory nerve root (P60)</td>
        <td>SBEM</td>
        <td>148x158x111</td>
        <td>5.5x5.5x60</td>
        <td>31 complete cell bodies</td>
        <td><a href="https://bossdb.org/project/spirou_manis2023">bossdb</a></td>
        <td>Spirou <i>et al.</i>, <a href="REFERENCE.md#2023">2023</a></td>
        <td>inputs onto globular bushy cells, used for compartmental models; public copy at 44x44x60</td>
    </tr>
    <tr>
        <td>Touch End Organs</td>
        <td>mouse</td>
        <td>Meissner corpuscles, guard hair follicle, Pacinian corpuscle</td>
        <td>FIB-SEM</td>
        <td>55x60x291 (Pacinian)<br>30x40x50 and 35x40x40 (Meissner)<br>80x80x80 (hair follicle)</td>
        <td>6x6x6</td>
        <td>4 volumes</td>
        <td><a href="https://doi.org/10.25378/janelia.23969112">janelia (Pacinian)</a><br><a href="https://doi.org/10.25378/janelia.23969070">janelia (Meissner)</a><br><a href="https://doi.org/10.25378/janelia.23969106">janelia (Meissner, double)</a><br><a href="https://doi.org/10.25378/janelia.23969052">janelia (guard hair)</a></td>
        <td>Handler <i>et al.</i>, <a href="REFERENCE.md#2023">2023</a></td>
        <td>sensory axons and surrounding cells segmented; also on OpenOrganelle</td>
    </tr>
    <tr>
        <td>Developing Cerebellum (P0&ndash;P7)</td>
        <td>mouse</td>
        <td>cerebellar cortex at P0, P3 and P7</td>
        <td>ATUM-SEM</td>
        <td>190x120x50 (P3)<br>190x120x75 (P7)</td>
        <td>4x4x30</td>
        <td>3 volumes (1,450, 1,658 and 2,514 sections)</td>
        <td><a href="https://bossdb.org/project/wilson2019">bossdb (P3, P7)</a><br><a href="https://zenodo.org/records/7594891">zenodo (P0)</a></td>
        <td>Cordero Cervantes <i>et al.</i>, <a href="REFERENCE.md#2023">2023</a></td>
        <td>P3 and P7 come from <a href="https://doi.org/10.1016/j.celrep.2019.10.081">Wilson <i>et al.</i> 2019</a>; P0 is public at 32x32x30</td>
    </tr>
    <tr>
        <td>dLGN (Maher)</td>
        <td>mouse</td>
        <td>visual thalamus (dLGN), binocular core (adult)</td>
        <td>SBEM</td>
        <td>41x41x22.5<br>41x41x15</td>
        <td>5x5x75</td>
        <td>2 stacks (300 and 200 images)</td>
        <td><a href="https://bossdb.org/project/maher_briegel2023">bossdb</a></td>
        <td>Maher <i>et al.</i>, <a href="REFERENCE.md#2023">2023</a></td>
        <td>retinal, cortical and other boutons sorted by volume</td>
    </tr>
    <tr>
        <td>3xTg Alzheimer vCLEM</td>
        <td>mouse</td>
        <td>hippocampal area CA1 (3xTg Alzheimer model, 1 year)</td>
        <td>ATUM-mSEM (CLEM)</td>
        <td>245x238x23</td>
        <td>4x4x30</td>
        <td></td>
        <td><a href="https://neuroglancer-demo.appspot.com/#!%7B%22layers%22:%5B%7B%22type%22:%22image%22,%22source%22:%22precomputed://gs://vclem-xh/alzheimers/em_clahe%22,%22name%22:%22em%22%7D,%7B%22type%22:%22segmentation%22,%22source%22:%22precomputed://gs://vclem-xh/alzheimers/segmentation_32nm%22,%22name%22:%22segmentation%22%7D%5D%7D">neuroglancer</a></td>
        <td>Han <i>et al.</i>, <a href="REFERENCE.md#2023">2023</a></td>
        <td>nanobody labels for amyloid-&beta;, phosphorylated tau and microglia registered to EM; public EM and segmentation at 8x8x30 (preprint)</td>
    </tr>
    <tr>
        <td>MICrONS Layer 2/3 (Pinky)</td>
        <td>mouse</td>
        <td>primary visual cortex</td>
        <td>ssTEM</td>
        <td>250x140x90</td>
        <td>3.58x3.58x40</td>
        <td>450 neurons (416 PyCs)<br>169 non-neuronal cells</td>
        <td><a href="https://www.microns-explorer.org/phase1">microns</a><br><a href="https://bossdb.org/project/microns_pinky2021">bossdb</a></td>
        <td>Turner <i>et al.</i>, <a href="REFERENCE.md#2022">2022</a></td>
        <td>pilot dataset of MICrONS Cortical mm<sup>3</sup></td>
    </tr>
    <tr>
        <td>Cochlea</td>
        <td>mouse</td>
        <td>cochlea</td>
        <td>SBEM</td>
        <td>188x101x100 (public volume)</td>
        <td>11x11x40</td>
        <td>15 inner hair cells<br>234 spiral-ganglion dendrites</td>
        <td><a href="https://webknossos.org/publications/5ff301c3d05b8265cfa51cc8">webknossos</a></td>
        <td>Hua <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a></td>
        <td>neural circuitry of the peripheral auditory system</td>
    </tr>
    <tr>
        <td>Postnatal Barrel Cortex</td>
        <td>mouse</td>
        <td>barrel cortex (P5&ndash;P28)</td>
        <td>SBEM</td>
        <td>10 public volumes, each<br>~74&ndash;127x78&ndash;115x66&ndash;161</td>
        <td>11.24x11.24x30</td>
        <td>13 local connectomes</td>
        <td><a href="https://webknossos.org/publications/601801b6d77f39e121656acf">webknossos</a></td>
        <td>Gour <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a></td>
        <td>postnatal connectomic development of inhibition</td>
    </tr>
    <tr>
        <td>White Matter TBI (DeepACSON)</td>
        <td>rat</td>
        <td>corpus callosum and cingulum, 5 months after sham operation or brain injury</td>
        <td>SBEM</td>
        <td>200x100x65 per sample<br>15x15x15 (high resolution)</td>
        <td>50x50x50<br>15x15x50 (high resolution)</td>
        <td>10 white matter samples from 5 rats</td>
        <td><a href="https://doi.org/10.23729/bad417ca-553f-4fa6-ae0a-22eddd29a230">fairdata</a></td>
        <td>Abdollahzadeh <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a></td>
        <td>axon, myelin and nucleus segmentations; also used to validate diffusion MRI</td>
    </tr>
    <tr>
        <td>L4dense</td>
        <td>mouse</td>
        <td>barrel cortex layer 4</td>
        <td>SBEM</td>
        <td>62x95x93</td>
        <td>11.24x11.24x28</td>
        <td>89 neurons<br>34,221 axons (6,979 with &ge;10 synapses)<br>~400,000 synapses</td>
        <td><a href="https://webknossos.org/publications/5db1ddabdf0a57ec5ce52e0f">webknossos</a><br><a href="https://gitlab.mpcdf.mpg.de/connectomics/L4dense">code</a></td>
        <td>Motta <i>et al.</i>, <a href="REFERENCE.md#2019">2019</a></td>
        <td>dense connectomic reconstruction with focused proofreading (FocusEM)</td>
    </tr>
    <tr>
        <td>e2198 (EyeWire)</td>
        <td>mouse</td>
        <td>retina</td>
        <td>SBEM</td>
        <td>60x350x300</td>
        <td>16.5x16.5x23</td>
        <td>396 ganglion cells</td>
        <td><a href="https://museum.eyewire.org/">eyewire-museum</a><br><a href="https://webknossos.org/publications/5c5ab41196ec36b84da1fd0f">webknossos</a></td>
        <td>Briggman <i>et al.</i>, <a href="REFERENCE.md#2011">2011</a>; Kim <i>et al.</i>, <a href="REFERENCE.md#2014">2014</a>; Bae <i>et al.</i>, <a href="REFERENCE.md#2018">2018</a></td>
        <td>citizen-science reconstruction; direction-selectivity circuit</td>
    </tr>
    <tr>
        <td>MEC (Schmidt)</td>
        <td>rat</td>
        <td>medial entorhinal cortex, layer 2 (P25, P90)</td>
        <td>SBEM</td>
        <td>204x160x104 (P90)<br>4 tiles of ~300&ndash;380x300&ndash;345x234 (P25)</td>
        <td>11.24x11.24x30</td>
        <td></td>
        <td><a href="https://webknossos.org/publications/5c5ab59796ec36b84da1fd12">webknossos</a></td>
        <td>Schmidt <i>et al.</i>, <a href="REFERENCE.md#2017">2017</a></td>
        <td>axonal synapse sorting</td>
    </tr>
    <tr>
        <td>dLGN</td>
        <td>mouse</td>
        <td>visual thalamus (dLGN)</td>
        <td>ATUM-SEM</td>
        <td>400x600x280</td>
        <td>4x4x30</td>
        <td>304 thalamocortical cells and<br>162 retinal axon segments traced</td>
        <td><a href="https://bossdb.org/project/morgan2020">bossdb</a></td>
        <td>Morgan <i>et al.</i>, <a href="REFERENCE.md#2016">2016</a></td>
        <td>fuzzy logic of network connectivity</td>
    </tr>
    <tr>
        <td>Lee2016</td>
        <td>mouse</td>
        <td>primary visual cortex</td>
        <td>ssTEM (TEMCA)</td>
        <td>450x450x150 imaged<br>(450x450x50 aligned and traced)</td>
        <td>4x4x40</td>
        <td>50 functionally characterized neurons<br>1,278 excitatory + 581 inhibitory targets</td>
        <td><a href="https://bossdb.org/project/lee2016">bossdb</a></td>
        <td>Lee <i>et al.</i>, <a href="REFERENCE.md#2016">2016</a></td>
        <td>excitatory network anatomy + function</td>
    </tr>
    <tr>
        <td>Kasthuri</td>
        <td>mouse</td>
        <td>somatosensory cortex</td>
        <td>ATUM-SEM</td>
        <td>40x40x50</td>
        <td>3x3x30</td>
        <td>1,700 synapses and 193 dendrites<br>(in the 1,500 μm<sup>3</sup> saturated volume)</td>
        <td><a href="https://lichtman.rc.fas.harvard.edu/vast/">vast</a></td>
        <td>Kasthuri <i>et al.</i>, <a href="REFERENCE.md#2015">2015</a></td>
        <td>saturated reconstruction; superset of SNEMI3D</td>
    </tr>
    <tr>
        <td>e2006</td>
        <td>mouse</td>
        <td>retina (inner plexiform layer)</td>
        <td>SBEM</td>
        <td>132x114x80</td>
        <td>16.5x16.5x25</td>
        <td>950 neurons</td>
        <td><a href="https://bossdb.org/project/helmstaedter2013">bossdb</a><br><a href="https://webknossos.org/publications/5c5ab4d696ec36b84da1fd10">webknossos</a></td>
        <td>Helmstaedter <i>et al.</i>, <a href="REFERENCE.md#2013">2013</a></td>
        <td>first dense mammalian connectome</td>
    </tr>
    <tr>
        <td>Bock2011</td>
        <td>mouse</td>
        <td>primary visual cortex</td>
        <td>ssTEM (TEMCA)</td>
        <td>450x350x52</td>
        <td>4x4x45</td>
        <td>~1,500 cell bodies<br>245 synapses traced from 10 functionally characterized neurons</td>
        <td><a href="https://bossdb.org/project/bock2011">bossdb</a></td>
        <td>Bock <i>et al.</i>, <a href="REFERENCE.md#2011">2011</a></td>
        <td>function (two-photon) + structure</td>
    </tr>
</table>


## Primates and Human

Surgical biopsies, brain-bank tissue and non-human primates.

<table>
    <tr>
        <th>Name<br><i>for short</i></th>
        <th>Species</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sample&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;Microscopy&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Size<br><i>μm<sup>3</sup></i></th>
        <th>Resolution<br><i>nm<sup>3</sup></i></th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Number&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Link</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Reference&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Note&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
    </tr>
    <tr>
        <td>Human Fovea (HFseg1)</td>
        <td>human</td>
        <td>foveal retina (52-year-old organ donor)</td>
        <td>SBEM</td>
        <td>180x180x150</td>
        <td>5x5x50</td>
        <td>3,008 cells<br>304,280 synapses (predicted)</td>
        <td><a href="https://neuromaps.app/dataset/human_fovea_hfseg1">neuromaps</a></td>
        <td>Kim <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>working-draft connectome with 51 neuronal types; public EM at 10x10x50</td>
    </tr>
    <tr>
        <td>Prefrontal Cortex (postmortem)</td>
        <td>human</td>
        <td>dorsolateral prefrontal cortex, layer 3 (brain bank)</td>
        <td>FIB-SEM</td>
        <td>20.3x16.4x7.9<br>42.6x25.4x11.3 (second volume)</td>
        <td>5x5x5<br>20x20x20 (second volume)</td>
        <td>50 axo-spinous synapses reconstructed</td>
        <td></td>
        <td>Glausier <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>synaptic and mitochondrial nanoarchitecture in tissue stored for ~8 years; no public deposit, data on request</td>
    </tr>
    <tr>
        <td>MEC (Plaza-Alonso)</td>
        <td>human</td>
        <td>medial entorhinal cortex, all layers (autopsy)</td>
        <td>FIB-SEM</td>
        <td>63 stacks, 28,476 μm<sup>3</sup> in total</td>
        <td>5x5x20</td>
        <td>12,974 synapses</td>
        <td><a href="https://bossdb.org/project/plaza-alonso2024">bossdb</a><br><a href="https://doi.org/10.25493/CSB1-Q07">ebrains (upper layers)</a><br><a href="https://doi.org/10.25493/QGH8-MTS">ebrains (deep layers)</a></td>
        <td>Plaza-Alonso <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>DeFelipe lab; laminar synaptic characteristics</td>
    </tr>
    <tr>
        <td>Macaque Inner Retina (TemporalMonkey2)</td>
        <td>macaque</td>
        <td>central retina, 2 mm temporal to the fovea (adult <i>M. nemestrina</i>)</td>
        <td>SBEM</td>
        <td>~200x200x66</td>
        <td>7.5x7.5x70</td>
        <td>937 sections</td>
        <td><a href="http://v2486.host.s.uw.edu/Neitz/TemporalMonkey2/SliceToVolumeTemp.vikingxml">viking</a><br><a href="https://github.com/neitzlab/sbfsem-tools">sbfsem-tools</a></td>
        <td>Marshak <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>used in a series of papers since 2020; opens in the Viking viewer, manually annotated</td>
    </tr>
    <tr>
        <td>Primary Cortex Regions (Cajal)</td>
        <td>human</td>
        <td>BA17, BA3b, BA4, layer 3 (autopsy)</td>
        <td>FIB-SEM</td>
        <td>22 stacks, 9,916 μm<sup>3</sup> in total</td>
        <td>5x5x20</td>
        <td>4,046 synapses</td>
        <td><a href="https://doi.org/10.25493/ZTNS-SJ0">ebrains</a></td>
        <td>Cano-Astorga <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>DeFelipe lab; synapses in primary visual, somatosensory and motor cortex</td>
    </tr>
    <tr>
        <td>H01</td>
        <td>human</td>
        <td>temporal lobe (epilepsy surgery biopsy)</td>
        <td>ATUM-mSEM</td>
        <td>1.05 mm<sup>3</sup><br>(bounding box 4,127x2,851x175)</td>
        <td>4x4x33</td>
        <td>57,180 cells (16,087 neurons)<br>149,871,669 synapses detected<br>104 proofread neurons</td>
        <td><a href="https://h01-release.storage.googleapis.com/landing.html">google</a></td>
        <td>Shapson-Coe <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>petavoxel (1.8 PB raw, ~1.4 PB aligned); blood vessels in <a href="https://jia-wan.github.io/bvem">BvEM</a>, axons in AxonEM (human); the release page counts 183,000,000 annotated synapses</td>
    </tr>
    <tr>
        <td rowspan="2">Synapse Development</td>
        <td>macaque</td>
        <td>V1, layers 2/3 and 4 (P7, P75, P3000)</td>
        <td>ATUM-SEM</td>
        <td>6 volumes, each<br>91&ndash;129x95&ndash;135x15&ndash;38</td>
        <td>6x6x40</td>
        <td rowspan="2"></td>
        <td rowspan="2"><a href="https://bossdb.org/project/wildenberg2023">bossdb</a></td>
        <td rowspan="2">Wildenberg <i>et al.</i>, <a href="REFERENCE.md#2023">2023</a></td>
        <td rowspan="2">synapses form and prune at similar (&ldquo;isochronic&rdquo;) times in primate and mouse</td>
    </tr>
    <tr>
        <td>mouse</td>
        <td>V1, layers 2/3 and 4 (P6, P14, P105, P523)</td>
        <td>ATUM-SEM</td>
        <td>8 volumes, each<br>75&ndash;139x84&ndash;137x12&ndash;54</td>
        <td>6x6x40</td>
    </tr>
    <tr>
        <td>Karlupia2023</td>
        <td>human</td>
        <td>cortex biopsies (multicubic millimeter)</td>
        <td>ATUM-mSEM</td>
        <td>160x160x35 (aligned human stack)</td>
        <td></td>
        <td>1,175 sections (human)<br>8 axons traced by 3 annotators</td>
        <td></td>
        <td>Karlupia <i>et al.</i>, <a href="REFERENCE.md#2023">2023</a></td>
        <td>immersion fixation + staining protocol toward connectomic screening of patient tissue</td>
    </tr>
    <tr>
        <td rowspan="4">Cortical Synapse Sets (Cajal)</td>
        <td rowspan="4">human</td>
        <td>anterior cingulate (BA24) and temporopolar cortex (BA38), layer III</td>
        <td rowspan="4">FIB-SEM</td>
        <td>13,024 μm<sup>3</sup> in total<br>(27 stacks)</td>
        <td rowspan="4">5x5x20</td>
        <td>7,083 synapses</td>
        <td><a href="https://doi.org/10.25493/B3V0-4D8">ebrains</a></td>
        <td>Cano-Astorga <i>et al.</i>, <a href="REFERENCE.md#2023">2023</a></td>
        <td rowspan="4">DeFelipe lab; 3D synapse segmentations and tables without the EM images (EBRAINS holds 10 of 22 stacks for BA21 and the 15 control stacks for transentorhinal cortex)</td>
    </tr>
    <tr>
        <td>temporal cortex (BA21), layer III</td>
        <td>11,158 μm<sup>3</sup> in total<br>(22 stacks)</td>
        <td>4,945 synapses analyzed</td>
        <td><a href="https://doi.org/10.25493/5F04-N97">ebrains</a></td>
        <td>Cano-Astorga <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a></td>
    </tr>
    <tr>
        <td>medial entorhinal cortex, layers II and III</td>
        <td>10,911 μm<sup>3</sup> in total<br>(24 stacks)</td>
        <td>3,561 synapses analyzed</td>
        <td><a href="https://doi.org/10.25493/3GMJ-FEZ">ebrains</a></td>
        <td>Domínguez-Álvaro <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a></td>
    </tr>
    <tr>
        <td>transentorhinal cortex, layer II (control and Alzheimer&rsquo;s disease)</td>
        <td>14,140 μm<sup>3</sup> in total<br>(30 stacks)</td>
        <td>4,646 synapses analyzed</td>
        <td><a href="https://doi.org/10.25493/QDQJ-V0Z">ebrains</a></td>
        <td>Domínguez-Álvaro <i>et al.</i>, <a href="REFERENCE.md#2018">2018</a></td>
    </tr>
    <tr>
        <td rowspan="3">Comparative Cortex</td>
        <td>human</td>
        <td>superior temporal (STG) and inferior frontal (IFG) gyrus, layer 2/3; STG layers 1&ndash;6 (neurosurgery biopsies)</td>
        <td>SBEM<br>mSEM</td>
        <td>167x216x113 (STG) and 170x216x79 (IFG)<br>1,438x1,495x117 and 1,954x2,691x38 (STG, mSEM)</td>
        <td>11.24x11.24x30<br>4x4x37&ndash;38 (mSEM)</td>
        <td rowspan="3">12 public volumes (4 human, 2 macaque, 6 mouse)</td>
        <td rowspan="3"><a href="https://webknossos.org/publications/62b979370e130578529d66ca">webknossos</a><br><a href="https://doi.org/10.17617/3.RW12N6">edmond</a></td>
        <td rowspan="3">Loomba <i>et al.</i>, <a href="REFERENCE.md#2022">2022</a></td>
        <td rowspan="3">layer 2/3 circuits compared across species; interneuron-to-interneuron network expansion in human cortex</td>
    </tr>
    <tr>
        <td>macaque</td>
        <td>S1 and STG, layer 2/3</td>
        <td>SBEM</td>
        <td>168x220x101 (S1)<br>179x228x108 (STG)</td>
        <td>11.24x11.24x30</td>
    </tr>
    <tr>
        <td>mouse</td>
        <td>S1, A2, V2, PPC and ACC, mostly layer 2/3</td>
        <td>SBEM</td>
        <td>6 volumes, 89x57x214 (S1) to<br>291x622x397 (PPC)</td>
        <td>11.24x11.24x28&ndash;30<br>12x12x30</td>
    </tr>
    <tr>
        <td rowspan="2">Primate vs. Mouse V1</td>
        <td>macaque</td>
        <td>primary visual cortex, layer 2/3 (adult)</td>
        <td>ATUM-SEM</td>
        <td>100x90x30</td>
        <td>6x6x40</td>
        <td rowspan="2">15,748 synapses</td>
        <td rowspan="2"></td>
        <td rowspan="2">Wildenberg <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a></td>
        <td rowspan="2">primate neurons receive 2&ndash;5&times; fewer synapses than mouse neurons; the adult macaque tissue (P3000) was reused in Synapse Development</td>
    </tr>
    <tr>
        <td>mouse</td>
        <td>primary visual cortex, layer 2/3 (adult)</td>
        <td>ATUM-SEM</td>
        <td>100x100x30</td>
        <td>6x6x40</td>
    </tr>
    <tr>
        <td>Developing Human Fovea</td>
        <td>human</td>
        <td>fetal foveal retina, fetal days 89 to 127</td>
        <td>SBEM</td>
        <td></td>
        <td>6x6x60 (days 101 and 127)<br>6.77x6.77x80 (day 108)</td>
        <td>6 image stacks</td>
        <td><a href="https://bossdb.org/project/wong_lab_human">bossdb</a></td>
        <td>Zhang <i>et al.</i>, <a href="REFERENCE.md#2020">2020</a></td>
        <td>image tiles with TrakEM2 projects (~3.2 TB, download only), released on BossDB in 2026</td>
    </tr>
    <tr>
        <td>Hippocampus CA1 (Cajal)</td>
        <td>human</td>
        <td>hippocampal CA1 field (autopsy)</td>
        <td>FIB-SEM</td>
        <td>75 stacks, 29,322 μm<sup>3</sup> in total</td>
        <td>5x5x20</td>
        <td>24,752 synapses</td>
        <td><a href="https://doi.org/10.25493/6HRE-F2Y">ebrains</a><br><a href="https://doi.org/10.25493/NRFB-7N5">ebrains (extension)</a></td>
        <td>Montero-Crespo <i>et al.</i>, <a href="REFERENCE.md#2020">2020</a></td>
        <td>DeFelipe lab; 3D synaptic organization across CA1 layers</td>
    </tr>
</table>


## Cell Biology and Non-neural Tissue

vEM beyond connectomics: whole cells, organelles and tissues.

<table>
    <tr>
        <th>Name<br><i>for short</i></th>
        <th>Species</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sample&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;Microscopy&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Size<br><i>μm<sup>3</sup></i></th>
        <th>Resolution<br><i>nm<sup>3</sup></i></th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Number&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>Link</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Reference&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
        <th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Note&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th>
    </tr>
    <tr>
        <td>Human Liver</td>
        <td>human</td>
        <td>periportal liver (healthy donor)</td>
        <td>SBEM</td>
        <td>152x140x33</td>
        <td>8x8x55</td>
        <td>35,790 complete mitochondria analyzed</td>
        <td><a href="https://www.ebi.ac.uk/empiar/EMPIAR-13356/">empiar</a></td>
        <td>Xing <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>masks of cell types, vessels, ER, mitochondria and nuclei, made by deep learning with manual correction (preprint)</td>
    </tr>
    <tr>
        <td>Human Airway Epithelium</td>
        <td>human</td>
        <td>airway epithelium, air-liquid interface culture</td>
        <td>FIB-SEM (enhanced; largest volume)<br>FIB-SEM (two smaller volumes)</td>
        <td>213x103x121<br>44x20x21<br>15x10x7</td>
        <td>8x8x8<br>10x10x10 (two smaller volumes)</td>
        <td>3 volumes</td>
        <td><a href="https://doi.org/10.25378/janelia.25625346">janelia (large)</a><br><a href="https://doi.org/10.25378/janelia.26039314">janelia (2)</a><br><a href="https://doi.org/10.25378/janelia.26035168">janelia (3)</a></td>
        <td>Vijayakumaran <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>differentiating multiciliated cells; nuclei segmented in the largest volume</td>
    </tr>
    <tr>
        <td>Malaria Oocysts</td>
        <td><i>Plasmodium falciparum</i> (in mosquito midgut)</td>
        <td>two oocysts at mid and late sporozoite segmentation</td>
        <td>FIB-SEM (enhanced)</td>
        <td>61x57x62 (mid)<br>61x56x65 (late)</td>
        <td>8x8x8</td>
        <td>6,358 nuclei labeled in the mid-stage volume</td>
        <td><a href="https://doi.org/10.6084/m9.figshare.34918407">figshare (mid)</a><br><a href="https://doi.org/10.6084/m9.figshare.34925229">figshare (late)</a></td>
        <td>Du <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>open Zarr with labels for nuclei, mitochondria, apicoplasts, rhoptries, inner membrane complexes and the sporoblast (preprint)</td>
    </tr>
    <tr>
        <td>Mealybug Bacteriocyte</td>
        <td>citrus mealybug (<i>Planococcus citri</i>) and its bacterial symbionts</td>
        <td>one whole bacteriocyte</td>
        <td>FIB-SEM (enhanced)</td>
        <td>34x35x34</td>
        <td>4x4x4</td>
        <td>1 whole cell</td>
        <td><a href="https://www.ebi.ac.uk/empiar/EMPIAR-13995/">empiar</a><br><a href="https://doi.org/10.25378/janelia.33973168">figshare</a></td>
        <td>Leprich <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>host cell with nested bacteria (<i>Moranella</i> inside <i>Tremblaya</i>); 5 structures labeled (preprint)</td>
    </tr>
    <tr>
        <td>Dinoflagellate Nuclei</td>
        <td>4 dinoflagellate species</td>
        <td>cells with whole nuclei</td>
        <td>FIB-SEM</td>
        <td></td>
        <td>4x4x4</td>
        <td>12 whole nuclei (3 per species)</td>
        <td><a href="https://www.ebi.ac.uk/empiar/EMPIAR-13824/">empiar</a><br><a href="https://zenodo.org/records/21478140">zenodo (chromosomes)</a><br><a href="https://petapixelproject.com/mosaics/biology/dinoflagellates/philipp2026/">viewer</a></td>
        <td>Philipp <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>chromosome morphology across species (preprint)</td>
    </tr>
    <tr>
        <td>FaDu Tumor Spheroid</td>
        <td>human</td>
        <td>carcinoma spheroid loaded with 50 nm gold nanoparticles</td>
        <td>SBEM</td>
        <td>102x102x35</td>
        <td>10x10x50</td>
        <td>1 volume; 20 slices annotated by hand at each of 2 resolutions</td>
        <td><a href="https://www.ebi.ac.uk/biostudies/bioimages/studies/S-BIAD3263">bioimage-archive</a></td>
        <td>Bottone <i>et al.</i>, <a href="REFERENCE.md#2026">2026</a></td>
        <td>automatic instance masks for cells, nuclei and nanoparticles</td>
    </tr>
    <tr>
        <td>Mitochondria Maps (webKnossos)</td>
        <td>mouse</td>
        <td>intestine, testis and brainstem</td>
        <td>ATUM-SEM (intestine)<br>SBEM (testis, brainstem)</td>
        <td>55x40x50 (intestine)<br>156x73x130 (testis)<br>230x247x156 (brainstem)</td>
        <td>8x8x50 (intestine)<br>15x15x50 (testis)<br>15x15x40 (brainstem)</td>
        <td>3 volumes</td>
        <td><a href="https://www.ebi.ac.uk/empiar/EMPIAR-12535/">empiar</a><br><a href="https://wklink.org/9127">webknossos (intestine)</a><br><a href="https://wklink.org/3287">webknossos (testis)</a><br><a href="https://wklink.org/7813">webknossos (brainstem)</a></td>
        <td>Jiang <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>mitochondria segmented automatically in all three volumes, proofread only in selected cells</td>
    </tr>
    <tr>
        <td>HeLa Volume CLEM (CLEM-Reg)</td>
        <td>human</td>
        <td>3 HeLa cell monolayers, each imaged by light microscopy before EM</td>
        <td>FIB-SEM (CLEM)<br>SBEM (CLEM)</td>
        <td>30x35x4.8 and 64x39x4.5 (FIB-SEM)<br>75x69x6.7 (SBEM)</td>
        <td>5x5x5 (FIB-SEM)<br>7x7x50 (SBEM)</td>
        <td>3 matched light and electron volumes</td>
        <td><a href="https://www.ebi.ac.uk/empiar/EMPIAR-10819/">EMPIAR-10819</a><br><a href="https://www.ebi.ac.uk/empiar/EMPIAR-11537/">EMPIAR-11537</a><br><a href="https://www.ebi.ac.uk/empiar/EMPIAR-11666/">EMPIAR-11666</a><br>light: <a href="https://www.ebi.ac.uk/biostudies/studies/S-BSST707">S-BSST707</a>, <a href="https://www.ebi.ac.uk/biostudies/studies/S-BSST1075">S-BSST1075</a>, <a href="https://www.ebi.ac.uk/biostudies/studies/S-BSST1175">S-BSST1175</a></td>
        <td>Krentzel <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>registration benchmark with 4 fluorescence channels per volume</td>
    </tr>
    <tr>
        <td><i>P. falciparum</i> Gametocytes</td>
        <td><i>Plasmodium falciparum</i></td>
        <td>infected red blood cells, mostly gametocytes</td>
        <td>FIB-SEM<br>ssSEM (one stack)</td>
        <td>4 stacks, 22x14x14 to 65x20x45 (FIB-SEM)<br>45x72x3.8 (ssSEM)</td>
        <td>5x5x15<br>5x5x80 (ssSEM)</td>
        <td>50 cropped cells (48 gametocytes, 2 schizonts)</td>
        <td><a href="https://www.ebi.ac.uk/empiar/EMPIAR-12160/">empiar</a></td>
        <td>Evers <i>et al.</i>, <a href="REFERENCE.md#2025">2025</a></td>
        <td>raw stacks and single-cell crops, no segmentation masks</td>
    </tr>
    <tr>
        <td>P7 Mouse Tissues</td>
        <td>mouse</td>
        <td>pancreas, liver, kidney, heart, thymus, hippocampus and skin of one mouse (P7)</td>
        <td>FIB-SEM (enhanced)</td>
        <td>7 volumes, 146x113x115 (pancreas) to 141x143x196 (hippocampus)</td>
        <td>8x8x8</td>
        <td>7 volumes, nuclei segmented in all</td>
        <td><a href="https://doi.org/10.25378/janelia.24051189">liver</a><br><a href="https://doi.org/10.25378/janelia.24020799">kidney</a><br><a href="https://doi.org/10.25378/janelia.23411843">pancreas</a><br><a href="https://doi.org/10.25378/janelia.24020919">heart</a><br><a href="https://doi.org/10.25378/janelia.24085287">thymus</a><br><a href="https://doi.org/10.25378/janelia.24085269">skin</a><br><a href="https://doi.org/10.25378/janelia.24085176">hippocampus</a></td>
        <td>Ackerman <i>et al.</i>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>proofread nucleus segmentations and registered X-ray volumes; on OpenOrganelle (preprint)</td>
    </tr>
    <tr>
        <td>Mouse Liver (Lean, Obese, Fasted)</td>
        <td>mouse</td>
        <td>liver: lean and obese (2022); fasted, pericentral, periportal and perturbed (2024)</td>
        <td>FIB-SEM (enhanced)</td>
        <td>10 volumes, 52x52x62 to 73x82x63</td>
        <td>8x8x8</td>
        <td>4 + 6 volumes</td>
        <td><a href="https://www.ebi.ac.uk/empiar/EMPIAR-10791/">EMPIAR-10791</a><br><a href="https://www.ebi.ac.uk/empiar/EMPIAR-12017/">EMPIAR-12017</a></td>
        <td>Parlakg&uuml;l <i>et al.</i>, <a href="REFERENCE.md#2022">2022</a>, <a href="REFERENCE.md#2024">2024</a></td>
        <td>ER, mitochondria and lipid droplets segmented automatically in most volumes; the pericentral and periportal volumes are raw images only</td>
    </tr>
    <tr>
        <td>CellMap</td>
        <td>mouse, human, monkey, drosophila, zebrafish</td>
        <td>9 cell cultures + 13 tissues (brain, heart, liver, kidney, …)</td>
        <td>FIB-SEM (enhanced)</td>
        <td>22 volumes, 9.4x9.8x2.3 to 210x156x427</td>
        <td>4x4x3.2&ndash;5.2 or 8x8x8<br>(2 volumes at 2x2x2)</td>
        <td>289 annotated crops from 22 datasets<br>48 organelle classes</td>
        <td><a href="https://cellmapchallenge.janelia.org/">challenge</a><br><a href="https://doi.org/10.25378/janelia.c.7456966">data</a></td>
        <td>CellMap Project Team, <a href="REFERENCE.md#2024">2024</a></td>
        <td>ground truth of the CellMap Segmentation Challenge (data released December 2024, submissions through 2025); full volumes on OpenOrganelle</td>
    </tr>
    <tr>
        <td rowspan="3">OpenOrganelle Tissues</td>
        <td>mouse</td>
        <td>liver acinus (9 weeks)</td>
        <td rowspan="3">FIB-SEM (enhanced)</td>
        <td>189x172x397<br>210x156x427</td>
        <td rowspan="3">8x8x8</td>
        <td>2 volumes, 42 and 19 annotated crops</td>
        <td><a href="https://doi.org/10.25378/janelia.24128700">janelia (1)</a><br><a href="https://doi.org/10.25378/janelia.24135486">janelia (2)</a></td>
        <td rowspan="3">CellMap Project Team, <a href="REFERENCE.md#2024">2024</a></td>
        <td rowspan="3">the two liver volumes are the largest tissue volumes on OpenOrganelle; the annotated liver and tumor crops and 23 of the 33 kidney crops are training data of the CellMap challenge; five smaller adult mouse tissues (duodenum, lung, muscle, skin, thymus) were added in 2026 without labels</td>
    </tr>
    <tr>
        <td>mouse</td>
        <td>kidney (8 weeks)</td>
        <td>98x64x178<br>103x101x111</td>
        <td>2 volumes, 33 annotated crops in the first</td>
        <td><a href="https://doi.org/10.25378/janelia.16913035">janelia (1)</a><br><a href="https://doi.org/10.25378/janelia.23411009">janelia (2)</a></td>
    </tr>
    <tr>
        <td>human</td>
        <td>renal cell carcinoma with healthy and marginal tissue</td>
        <td>121x91x130</td>
        <td>1 volume, 18 annotated crops</td>
        <td><a href="https://doi.org/10.25378/janelia.27075529">janelia</a></td>
    </tr>
    <tr>
        <td>OpenOrganelle (COSEM)</td>
        <td>human, mouse, monkey, drosophila, zebrafish, others</td>
        <td>cultured cells and tissues (brain, heart, kidney, liver, pancreas, skin, …)</td>
        <td>FIB-SEM (enhanced)</td>
        <td>10x10x1.7 to 210x156x427</td>
        <td>mostly 8x8x8 or 4x4x3&ndash;5.4</td>
        <td>105 datasets in the public bucket (December 2026)<br>up to 35 organelle classes annotated (COSEM)</td>
        <td><a href="https://openorganelle.janelia.org/">openorganelle</a></td>
        <td>Heinrich <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a>; Xu <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a></td>
        <td>whole-cell organelle segmentations and an open atlas of cells and tissues</td>
    </tr>
    <tr>
        <td>BetaSeg</td>
        <td>mouse</td>
        <td>pancreatic islets (9 weeks), low and high glucose</td>
        <td>FIB-SEM (enhanced)</td>
        <td>20x20x30 (low glucose)<br>30x20x25 (high glucose)</td>
        <td>4x4x4<br>4x4x3.4</td>
        <td>7 complete &beta; cells, &gt;60,000 insulin granules</td>
        <td><a href="https://betaseg.github.io/">betaseg</a><br><a href="https://doi.org/10.25378/janelia.13114499">janelia (high glucose)</a><br><a href="https://doi.org/10.25378/janelia.19196540">janelia (low glucose)</a></td>
        <td>Müller <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a></td>
        <td>microtubules, mitochondria, Golgi, centrioles, nuclei and granules segmented; a subset of MitoEM 2.0</td>
    </tr>
    <tr>
        <td>Phytoplankton Cells</td>
        <td>7 phytoplankton taxa</td>
        <td>cultured whole cells</td>
        <td>FIB-SEM</td>
        <td></td>
        <td>8x8x8, 12x12x12 or 16x16x16</td>
        <td>21 whole cells (3 per taxon)</td>
        <td><a href="https://www.ebi.ac.uk/biostudies/studies/S-BSST575">biostudies</a></td>
        <td>Uwizeye <i>et al.</i>, <a href="REFERENCE.md#2021">2021</a></td>
        <td>cropped and aligned single-cell stacks, mostly binned; no segmentations</td>
    </tr>
</table>


(curated with Xinghui Zhao)
