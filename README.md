# Description
This repository uses the BoltzGen universal binder design repository to generate binders to the Human Leukocyte Antigen I (HLA I) expressing the peptide NY-ESO-1 (pMHC) found on tumor cells. The generated designs are meant to mimic T Cell Receptors (TCRm). All credit for the designs go to BoltzGen.


This is mainly an exercise in protein design on an interesting target and due to this nature, not focused on being novel research. A strong focus of protein design nowadays is on exercising biological judgement, less on writing the code itself. In case of any mistakes in this repository, please reach out.

# Background
T cells recognize antigens presenting different peptides on major histocompatibility complexes (MHCs).[2] The peptide NY-ESO-1 that is presented by MHCs has been linked to cancer.[3] Attempts to recognize this peptide presenting MHC (pMHC) has been a goal for computational biology and has been attempted using RFDiffusion.[4] This repo shows work attempting to generate binder designs for NY-ESO-1 presenting human MHCs (HLA I) using the BoltzGen universal binder design library.[1] The generated protein designs are then to be checked for binding to the target, compared to previous results by the RFDiffusion paper [4] and discussed. 


# Setup
The target for the binder was the HLA-peptide complex in "pMHC target.cif".[5] The input for the BoltzGen run is laid out in "TCRm.yaml". It specifies the target to be the heavy alpha chain of the HLA, while excluding the beta-microglobulin, as it that doesn't appear to be involved in binding. [2] Also marked as non-binding is the region 181 - 274, as that appears visually to be the part involved in membrane binding. Because the T cell needs to be able to bind cancerous cells specifically, differentiating between healthy peptides and cancer peptides presented by the HLA, NY-ESO-1 was included in the binding region. Specifically, the bulge formed by Met<sup>4</sup> and Trp<sup>5</sup> as well as the amino acids Thr<sup>7</sup> and Gln<sup>8</sup> are used as targets, as these have the most exposed residues in the cleft.[4]

The work was done on kaggle notebooks's free NVIDIA T4 GPUs. 
# Design
The script for using BoltzGen's binder design on this target is laid out in "boltzgen-TCRm-design.ipynb". For any other use case, turn to the BoltzGen github repository.[1]

# Results
BoltzGen generated 60 binder designs, out of which 10 passed the internal filters. The top 3 designs based on its internal metrics are laid out in "Rank 1-3 TRCm.cif". The designs bound to the target are also laid out in "Rank 1-3 TRCm with target.cif".
<table>
  <tr>
    <td align="center">
      <img src="images/Rank%201%20design.png" width="250">
      <br>Rank 1
    </td>
    <td align="center">
      <img src="images/Rank%202%20design.png" width="250">
      <br>Rank 2
    </td>
    <td align="center">
      <img src="images/Rank%203%20design.png" width="250">
      <br>Rank 3
    </td>
  </tr>
</table>

# Analysis
The binders rank 1 and 3 have very similar helical shapes to the ones designed in the RFDiffusion paper.[4] Rank 2 has a very different design which may be interesting to investigate. The binding capabilities would need to be validated in actual experiments, but the results metrics are listed in "Results overview TRCm.pdf". 

A main issue with TCRm development is that generated TCRms may be less specific to the peptides presented by the MHCs, than the native TCR. This is especially difficult, because ideally TCRms need to be specific enough to not bind to healthy cells, but also have better binding than TCRs, in order to have the intended therapeutic effect. Literature suggests that TCRms may often utilize hotspots on the MHC rather than the peptide (unlike TCRs) which leads to lower binding specificity for the TCRms. [6] 

To test the specificity of the top 3 binders, their sequences were refolded with Boltz2 against the (HLA-A2.1)/BETA 2-MICROGLOBULIN/PEPTIDE P1049 - complex (PDB 1B0G) as well as the cancer pMHC. The former is the same MHC as our design target, but with a different nonamer (9 AA peptide) that comes from the EMC7 protein that is not associated with any cancer cells. [7][8] The designs did not appear to be specific. All Boltz2 refolding confidence metrics (most importantly iPTM) were comparably high against (HLA-A2.1)/BETA 2-MICROGLOBULIN/PEPTIDE P1049 as against the HLA expressing NY-ESO-1. The small surface area of the peptide is harder to diffuse a protein around, which is why BoltzGen chooses the surface of the HLA I. To improve specificity, future designs will have to explicitly exclude the HLA I's heavy alpha chain and only target the most exposed residues on NY-ESO-1. 


# Ethical Considerations
The distance between the user of a machine learning algorithm and the data center that processes it, may blind one to the amount of resources being spent on these computations. If one looks into the actual locations of these data centers, often in the US, one can find them very close to residential areas. The kaggle notebooks may allegedly run on the Google data center in Council Bluffs, Iowa, which is considered one of the "thirstiest" data centers in the world. Even if we assume, extremely generously, that 1% of the compute used on such computational biology tasks, including course work, hackathons, hobby coding and genuine research, may at all be useful at advancing medicine, do not the rights of those residents near data centers to clean water have premier consideration? Is keeping their water clean and accessible not a larger service to public health, than any computational biology task? Please consider this next time you run GPUs for hours, as I certainly will. Advance towards the health of tomorrow can't come at the expense of the health of today.

# Sources and Licenses
## [1] BoltzGen
This project uses BoltzGen for computational protein binder design.

BoltzGen was developed by Hannes Stärk and colleagues. The software was used to generate and evaluate candidate protein designs using the configuration and workflow documented in this repository.

Software: HannesStark/boltzgen

Paper: Stark et al., BoltzGen: Toward Universal Binder Design (2025).

License: The BoltzGen source code is distributed under the MIT License. See the original repository for its license and applicable notices.


The project specific contribution consists of the target selection, configuration, execution, and analysis documented here. The underlying BoltzGen software and its design methodology are credited to their original authors.

Repo: https://github.com/HannesStark/boltzgen/tree/main

## Literature

[2] Damian, D. (2026). Human leukocyte antigen (HLA) and tumor immunity: A critical link in cancer immunotherapy. Immunity, Inflammation and Disease, 14(2), e70363. https://doi.org/10.1002/iid3.70363

[3] Webb, A. I., Dunstone, M. A., Chen, W., Aguilar, M.-I., Chen, Q., Jackson, H., Chang, L., Kjer-Nielsen, L., Beddoe, T., McCluskey, J., Rossjohn, J., & Purcell, A. W. (2004). Functional and structural characteristics of NY-ESO-1-related HLA A2-restricted epitopes and the design of a novel immunogenic analogue. *Journal of Biological Chemistry, 279*(22), 23438–23446. https://doi.org/10.1074/jbc.M314066200

[4] Householder, K. D., Xiang, X., Jude, K. M., Deng, A., Obenaus, M., Zhao, Y., Wilson, S. C., Chen, X., Wang, N., & Garcia, K. C. (2025). De novo design and structure of a peptide-centric TCR mimic binding module. *Science, 389*(6758), 375–379. https://doi.org/10.1126/science.adv3813

[5] Webb, A. I., Dunstone, M. A., Chen, W., Aguilar, M. I., Chen, Q., Jackson, H., Chang, L., Kjer-Nielsen, L., Beddoe, T., McCluskey, J., Rossjohn, J., & Purcell, A. W. (2004). Functional and structural characteristics of NY-ESO-1-related HLA A2-restricted epitopes and the design of a novel immunogenic analogue. Journal of Biological Chemistry, 279(22), 23438–23446. https://doi.org/10.1074/jbc.M314066200

[6] Raybould, M. I. J., Nissley, D. A., Kumar, S., & Deane, C. M. (2023). Computationally profiling peptide:MHC recognition by T-cell receptors and T-cell receptor-mimetic antibodies. Frontiers in Immunology, 13, 1080596. https://doi.org/10.3389/fimmu.2022.1080596
PDB ID: pdb_00001s9w

[7] 1B0G — HLA-A2.1/β2-microglobulin/peptide P1049 (ALWGFFPVL) complex. https://www.rcsb.org/structure/1B0G

[8] The Human Protein Atlas - EMC7 protein expression summary
https://www.proteinatlas.org/ENSG00000134153-EMC7
