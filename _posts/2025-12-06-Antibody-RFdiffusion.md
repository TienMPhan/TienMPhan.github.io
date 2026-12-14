---
layout: distill
title: Designing Antibodies from Scratch
date: 2025-12-06 18:51:00
description: How RFdiffusion Achieves Atomic-Level Precision
tags: PLMs
categories: structure-prediction
featured: false
related_posts: true
---

The first fully computational method for designing antibodies that bind to user-specified epitopes with atomic accuracy has arrived. In a landmark paper published in [Nature](https://rdcu.be/eYoo4), Bennett, Watson, Ragotte, and colleagues from David Baker's laboratory at the University of Washington demonstrate that fine-tuning RFdiffusion—a protein structure diffusion model—enables the de novo generation of antibody variable heavy chains (VHHs), single-chain variable fragments (scFvs), and full antibodies targeting specific molecular sites. Cryo-electron microscopy confirms that designed complementarity-determining regions (CDRs) achieve **sub-angstrom accuracy**, with experimental structures deviating by as little as 0.2-1.1 Å from computational predictions. This breakthrough represents a fundamental shift from traditional antibody discovery, which relies on animal immunization, phage display, or random library screening without precise epitope control.

The implications extend far beyond academic interest. With over **160 FDA-approved antibody therapeutics** and a market projected to reach **$445** billion within five years, the ability to computationally design antibodies targeting specific disease-relevant sites could revolutionize drug development timelines and expand the range of tractable therapeutic targets.

## Why antibody design has remained computationally intractable

Antibodies have evolved over millions of years to achieve their binding function through six highly variable complementarity-determining regions—three on the heavy chain (CDRH1, CDRH2, CDRH3) and three on the light chain (CDRL1, CDRL2, CDRL3). The CDRH3 loop presents particular challenges: unlike other CDRs that adopt relatively conserved canonical conformations, CDRH3 varies dramatically in length (3-30+ residues) and structure, enabling recognition of diverse antigen surfaces. This conformational diversity has historically made computational design extraordinarily difficult.

Traditional computational antibody engineering methods like [RosettaAntibodyDesign](https://doi.org/10.1371/journal.pcbi.1006112) and [AbDesign](https://doi.org/10.1002/prot.24779) have focused on grafting known CDR conformations and optimizing sequences within existing structural frameworks. These approaches achieve modest improvements in affinity for existing antibodies but cannot generate truly novel binders targeting arbitrary epitopes. Deep learning methods including [DeepAb](https://doi.org/10.1016/j.patter.2021.100406), [IgFold](https://rdcu.be/eYLP5), and [ABlooper](https://doi.org/10.1093/bioinformatics/btac016) have accelerated antibody structure prediction but remain unable to design new antibodies de novo. Previous attempts using vanilla RFdiffusion—the powerful protein structure diffusion model—failed because it generates helical and beta-strand interfaces rather than the irregular loop-mediated contacts characteristic of antibody-antigen interactions.

The core innovation of this work lies in recognizing that antibody design requires specialized training. By fine-tuning RFdiffusion on antibody-antigen complex structures with a novel conditioning strategy, the Baker lab transformed a general protein structure generator into a precision antibody design tool.

## Diffusion models learn protein structure through controlled denoising

Understanding the antibody design pipeline requires familiarity with how diffusion models operate on protein structures. RFdiffusion builds on denoising diffusion probabilistic models (DDPMs), which learn to generate data by reversing a gradual noising process.

### The forward noising process

During training, protein structures are progressively corrupted over $T$ timesteps. RFdiffusion represents protein backbones using the AlphaFold2/RoseTTAFold frame representation, where each residue is described by a $\text{Cα}$ coordinate (translation) and an $\text{N-Cα-C}$ rigid orientation (rotation). The noising process treats these components independently:

For **translations**, Gaussian noise progressively obscures atomic coordinates:

$$q(z_t | z_{t-1}) = \mathcal{N}(z_t; \sqrt{1-\beta_t}z_{t-1}, \beta_t\mathbb{I})$$

The variance schedule parameters $\beta_t$ increase from approximately 0.01 to 0.07 over 200 timesteps. A key mathematical convenience allows sampling the noised structure at any timestep directly from the original:

$$q(z_t | z_0) = \mathcal{N}(z_t; \sqrt{\bar{\alpha}_t}z_0, (1-\bar{\alpha}_t)\mathbb{I})$$

where $\bar \alpha_t = \prod_{s=1}^{t}(1 - \beta_s)$.

For **rotations**, noise must respect the non-Euclidean geometry of $\text{SO(3)}$, the group of 3D rotations. RFdiffusion employs Brownian motion on $\text{SO(3)}$, using the Isotropic Gaussian on $\text{SO(3)}$ ($\text{IGSO3}$) distribution:

$$q(r_t | r_0) = \text{IGSO3}(r_t; \mathbb{I}_3, 2\sigma_t^2)$$

The $\text{IGSO3}$ density involves an infinite series expansion over spherical harmonics, with the rotation angle $\omega$ playing a central role. As $t \to T$, rotations converge to the uniform distribution on $\text{SO(3)}$.

### The reverse denoising process

Generation proceeds by sampling from the prior (random translations and orientations) and iteratively denoising. The neural network predicts the denoised structure $\hat{X}_0$ at each timestep, rather than predicting the noise directly (as in image diffusion models). This design choice leverages RoseTTAFold's inductive biases for producing physically realistic protein structures.

For translations, the learned reverse transition takes the form:

$$p_\theta(z_{t-1}|x_t) = \mathcal{N}(z_{t-1}; \mu_\theta(x_t), \beta_t\mathbb{I})$$

where the mean incorporates both the current noised state and the predicted clean structure. For rotations, reverse steps involve score functions on $\text{SO(3)}$ computed using the predicted clean rotations $\hat{r}_0$.

The training objective minimizes mean squared error between true and predicted structures:

$$\mathcal{L} = \mathbb{E}_{x_0, x_t \sim q}\left[||x_0 - \hat{x}_\theta(x_t)||^2\right]$$

This formulation is mathematically equivalent (up to constants) to minimizing the KL divergence between the true and learned reverse processes.

## Antibody-specific adaptations transform RFdiffusion's capabilities

The critical innovation enabling antibody design lies not in architectural changes but in how the model is trained and conditioned. Three modifications distinguish antibody-RFdiffusion from its general-purpose parent.

### Framework template conditioning preserves scaffold integrity

Antibody therapeutics rely on well-characterized, stable framework regions while varying only the CDR loops. To maintain this modularity, the authors provide the framework structure as a conditioning input during training and inference. Rather than supplying 3D coordinates (which would constrain the antibody-antigen docking orientation), they use RoseTTAFold's template track to encode framework geometry as a **two-dimensional matrix of pairwise distances and dihedral angles** between framework residues.

This representation specifies internal framework structure without defining its global position relative to the target antigen. During generation, RFdiffusion simultaneously designs CDR loop conformations and samples diverse rigid-body placements (docking orientations) of the antibody against the target. The humanized VHH framework h-NbBcII10FGLA and the Herceptin-derived scFv framework served as templates throughout the study.

### Hotspot residue conditioning directs epitope targeting

Users specify their desired binding epitope through "hotspot" residues—target amino acids the antibody should contact. During training, 0-20% of interface residues are randomly provided as hotspots. The model learns to generate CDR conformations that make contacts with these specified residues while maintaining structural compatibility with the full epitope region.

At inference, users specify 3-6 hotspot residues at their target site. The authors recommend including at least three hydrophobic residues (favorable for binding interfaces) and avoiding glycosylated or disordered regions. This hotspot conditioning enables the precise epitope targeting that distinguishes RFdiffusion from experimental methods like immunization, where epitope selection is difficult to control.

### Fine-tuning on antibody-antigen complexes

Training used antibody complex structures from the Protein Data Bank, with several key considerations. The noising process corrupts only antibody frames while keeping target structures fixed. The framework sequence and structure template are provided at each training step, teaching the model to preserve framework integrity while designing novel CDRs. Training converged rapidly—approximately 5 epochs over 3 days on 8 NVIDIA A100 GPUs—likely because the pre-trained RoseTTAFold weights already encode deep knowledge of protein structure.

## The complete design pipeline integrates multiple computational tools

**Figure 1** of the paper illustrates the multi-step computational workflow. RFdiffusion generates backbone structures (step 1), ProteinMPNN designs amino acid sequences for the generated CDR loops (step 2), and fine-tuned RoseTTAFold2 (RF2) predicts structures from designed sequences to validate designs (step 3).

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0" style="max-width: 100%; margin: auto;">
        {% include figure.liquid loading="eager" path="assets/img/RFantibody/Fig1.png" class="img-fluid rounded z-depth-1" zoomable=true%}
    </div>
</div>
<div class="caption">
    <p><b>Figure 1: An overview of RFdiffusion for antibody design</b>. <b>(a)</b> shows the diffusion process: at time $T$, residue frames are drawn from noise distributions (Gaussian for translations, uniform $\text{SO(3)}$ for rotations), then iteratively denoised to generate an scFv bound to a target. <b>(b)</b> demonstrates framework conditioning—providing a VHH template generates VHHs, while an scFv template generates scFvs, both targeting user-specified epitopes. <b>(c)</b> illustrates how diverse docking orientations emerge because the framework template encodes internal geometry without specifying the framework-target relationship. <b>(d)</b> shows epitope specification through hotspot residues, where different hotspot selections direct designs to different target surface regions. <b>Source</b>: Bennett et al. 2026, Figure 1.</p>
</div>

The validation step deserves particular attention. At the project's outset, AlphaFold2 could not accurately predict antibody-antigen complexes, motivating the authors to fine-tune RF2 specifically for antibody structure prediction. The fine-tuned RF2 receives the target structure, epitope hotspots, and designed antibody sequence, then predicts the complex structure. Designs passing a "self-consistency" filter—where RF2's prediction matches the RFdiffusion design—are prioritized for experimental testing. Extended Data Figure 2 demonstrates that fine-tuned RF2 reliably distinguishes true antibody-antigen pairs from decoy complexes, particularly when the holo (bound) target conformation is provided.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0" style="max-width: 100%; margin: auto;">
        {% include figure.liquid loading="eager" path="assets/img/RFantibody/Extended-Fig2.png" class="img-fluid rounded z-depth-1" zoomable=true%}
    </div>
</div>
<div class="caption">
    <p><b>Figure S1: Fine-tuned RoseTTAFold2 can distinguish true complexes from decoy complexes</b>. <b>Source</b>: Bennett et al. 2026, Extended Figure 2.</p>
</div>

## Experimental validation confirms epitope-specific binding for VHHs

The authors designed VHHs targeting six disease-relevant antigens: _Clostridium difficile_ toxin B (TcdB), influenza H1 hemagglutinin, RSV sites I and III, SARS-CoV-2 receptor-binding domain (RBD), and $\text{IL-7Rα}$. After computational filtering, designs were screened either by yeast surface display (9,000 designs per target) or _E. coli_ expression with surface plasmon resonance (SPR; 95 designs per target).

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0" style="max-width: 100%; margin: auto;">
        {% include figure.liquid loading="eager" path="assets/img/RFantibody/Fig2.png" class="img-fluid rounded z-depth-1" zoomable=true%}
    </div>
</div>
<div class="caption">
    <p><b>Figure 2: Biochemical characterization of designed VHHs</b>. <b>(a)</b> shows the RSV site III binder VHH_RSV_01 with a measured Kd of <b>1.4 μM</b>. <b>(b)</b> ddisplays the influenza hemagglutinin binder VHH_flu_01 achieving <b>78 nM</b> affinity, representing the highest-affinity design in the study. <b>(c)</b> demonstrates SARS-CoV-2 RBD binding (VHH_RBD_D4, Kd = <b>5.5 μM</b>), with competition experiments confirming on-target epitope engagement—binding is abolished when the structurally characterized de novo binder AHB2 occupies the same site. <b>(d)</b> shows the TcdB Frizzled epitope binder VHH_TcdB_H2 with <b>262 nM</b> affinity, similarly validated by competition with a known binder (FZD48). <b>Source</b>: Bennett et al. 2026, Figure 2.</p>
</div>

Notably, the TcdB Frizzled epitope has no antibodies targeting it in the Protein Data Bank, demonstrating that success cannot be attributed to memorization of training data. Extended Data Figure 5 shows that designed VHH sequences are highly dissimilar from the closest matches in the Structural Antibody Database (SAbDab), with CDR sequence identities typically below 50%.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0" style="max-width: 100%; margin: auto;">
        {% include figure.liquid loading="eager" path="assets/img/RFantibody/Extended-Fig5.png" class="img-fluid rounded z-depth-1" zoomable=true%}
    </div>
</div>
<div class="caption">
    <p><b>Figure S2: Cryo-EM structure determination statistics for a de novo designed VHH bound to an influenza HA trimer</b>. <b>Source</b>: Bennett et al. 2026, Extended Figure 5.</p>
</div>

## Cryo-EM structures reveal atomic-level design accuracy

Structural validation using cryo-electron microscopy provides the study's most striking results. The authors determined structures for VHH-hemagglutinin complexes at **3.0 Å resolution** and VHH-TcdB complexes at 4.6-5.7 Å resolution.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0" style="max-width: 100%; margin: auto;">
        {% include figure.liquid loading="eager" path="assets/img/RFantibody/Fig3.png" class="img-fluid rounded z-depth-1" zoomable=true%}
    </div>
</div>
<div class="caption">
    <p><b>Figure 3: cryo-EM characterization of VHH designs</b>. For the influenza hemagglutinin complex (<b>a-h</b>), 2D class averages clearly show VHH density attached to the hemagglutinin stem region. The 3D reconstruction reveals two VHHs bound per hemagglutinin trimer, consistent with partial glycan occlusion at one site. Critically, superposition of the cryo-EM structure with the computational design model shows <b>1.45 Å backbone RMSD</b> for the entire VHH and <b>0.8 Å RMSD</b> for the CDR3 loop. Side-chain conformations at the interface (residues V100, V101, S103, F108) match design predictions, confirming atomic-level accuracy. <b>Source</b>: Bennett et al. 2026, Figure 3.</p>
</div>

An intriguing observation involves glycan N296, which partially occludes the target epitope on unbound hemagglutinin protomers. The cryo-EM structure reveals that this glycan repositions to accommodate VHH binding—a dynamic effect not modeled during design but accommodated by the flexible glycan.

For TcdB-targeting VHHs (panels i-n), both the original design `VHH_TcdB_H2` and its affinity-matured variant `VHH_TcdB_H2_ortho` bind the intended Frizzled epitope with designed orientations. The affinity-matured variant achieves **single-digit nanomolar affinity** while maintaining the original binding pose, demonstrating that downstream optimization preserves designed epitope specificity.

## scFv design demonstrates scalability to six CDR loops

Having validated VHH design with three CDRs, the authors extended their approach to scFvs, which require designing all six CDR loops plus the heavy-light chain interface. This more challenging problem prompted an innovative combinatorial strategy.

Gene synthesis for scFvs presents practical challenges—sequences are too long for standard oligonucleotide assembly. The authors developed a stepwise protocol that enables "intelligent" heavy-light chain pairing: designs with similar binding orientations can exchange CDRs while maintaining structural compatibility. This structure-aware combinatorial assembly generates libraries where most recombinants remain functional, dramatically expanding accessible sequence space while avoiding random incompatible pairings.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0" style="max-width: 100%; margin: auto;">
        {% include figure.liquid loading="eager" path="assets/img/RFantibody/Fig4.png" class="img-fluid rounded z-depth-1" zoomable=true%}
    </div>
</div>
<div class="caption">
    <p><b>Figure 4: scFv characterization</b>. <b>(a)</b> shows a multiple sequence alignment of six TcdB-binding scFvs, revealing distinct CDR sequences despite targeting similar epitopes. <b>(b-c)</b> display AlphaFold3 predictions of scFv5 and scFv6 bound to TcdB, showing similar but not identical epitope engagement. SPR measurements <b>(d-g)</b> reveal affinities ranging from 460 nM (scFv5) to <b>72 nM</b> (scFv6). Conversion of scFv6 to full-length IgG1 format maintained affinity (68 nM), demonstrating direct applicability to therapeutic antibody development. <b>Source</b>: Bennett et al. 2026, Figure 4.</p>
</div>

The authors also designed scFvs targeting the PHOX2B peptide-MHC complex, a neuroblastoma-associated neoepitope. This therapeutically relevant but technically challenging target (low pMHC stability, requirement for peptide-specific rather than MHC-only binding) yielded binders with ~400 nM affinity that specifically recognize the R6 residue distinguishing PHOX2B from related peptides.

## High-resolution scFv structure confirms six-CDR atomic accuracy

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0" style="max-width: 100%; margin: auto;">
        {% include figure.liquid loading="eager" path="assets/img/RFantibody/Fig5.png" class="img-fluid rounded z-depth-1" zoomable=true%}
    </div>
</div>
<div class="caption">
    <p><b>Figure 5: crowning structural achievement</b>. A <b>3.6 Å cryo-EM structure</b> of scFv6 bound to TcdB that validates all six designed CDR loops. The 2D class averages <b>(a)</b> show clear density for both TcdB and the scFv. The 3D reconstruction <b>(b)</b> reveals scFv6 engaging the Frizzled epitope exactly as designed. <b>Source</b>: Bennett et al. 2026, Figure 5.</p>
</div>

Quantitative comparison with the design model (panels e-f) demonstrates remarkable accuracy across all CDRs: **CDRH1 = 0.4 Å, CDRH2 = 0.3 Å, CDRH3 = 0.7 Å, CDRL1 = 0.2 Å, CDRL2 = 1.1 Å, CDRL3 = 0.2 Å** backbone RMSD. The overall VH-VL domain achieves 0.9 Å RMSD. Panel (g) shows that even side-chain rotamers at the interface match design predictions, with designed polar contacts faithfully reproduced in the experimental structure.

This level of accuracy—approaching crystallographic error—establishes that computational antibody design can achieve the atomic precision required for structure-based therapeutic optimization.

## Comparison with existing antibody design methods reveals paradigm shift

The RFdiffusion antibody approach differs fundamentally from prior computational methods. RosettaAntibodyDesign grafts known CDR conformations and optimizes sequences through Monte Carlo sampling—achieving ~33% sequence recovery compared to ProteinMPNN's ~52%. AbDesign similarly relies on combinatorial assembly of natural CDR structures. Both methods can improve existing antibodies but cannot generate binders to novel epitopes.

Deep learning structure predictors like [AlphaFold2](https://rdcu.be/eYLQ3), [IgFold](https://rdcu.be/eYLP5), and [ABlooper](https://doi.org/10.1093/bioinformatics/btac016) solve the forward problem (sequence → structure) but not the inverse design problem. These tools validate designs but cannot create them. Interestingly, the authors' retrospective analysis shows that [AlphaFold3](https://rdcu.be/eYLR1) would have improved design success rates substantially if it had been available during the study. AlphaFold3's ipTM (interface predicted template modeling) score discriminates successful from unsuccessful designs with **0.86 AUC**, suggesting that combining RFdiffusion design with AlphaFold3 validation could dramatically increase hit rates in future campaigns.

Other protein diffusion models—including [Chroma](https://rdcu.be/eYLSG), [Genie](https://doi.org/10.48550/arXiv.2402.15391), and [FrameDiff](https://doi.org/10.48550/arXiv.2302.02277)—achieve impressive results on general protein design but have not demonstrated antibody-specific capabilities. Chroma excels at programmable protein generation with composable conditioners; [Genie 2](https://doi.org/10.48550/arXiv.2405.15489) shows high diversity and multi-motif scaffolding ability. RFdiffusion's advantage lies in leveraging pre-trained RoseTTAFold weights that encode deep structural knowledge, combined with antibody-specific fine-tuning.

Experimental methods remain important benchmarks. Phage display screens $10^{12}$ variants but requires extensive epitope mapping post-selection. Yeast display enables quantitative FACS selection and affinity maturation. Animal immunization produces high-affinity antibodies through in vivo selection but cannot precisely target epitopes. Hybridoma technology provides unlimited monoclonal production but requires months of work and animal facilities.

RFdiffusion's **6-week timeline** from design to validated binders (including gene synthesis and screening) compares favorably to experimental timelines of months to years. More importantly, the ability to specify epitopes computationally addresses a gap no experimental method can fill.

## Current limitations and paths forward

The authors candidly acknowledge significant room for improvement. Experimental success rates remain low (0-2% of designs yield binders), necessitating high-throughput screening. Initial affinities (tens to hundreds of nanomolar) require affinity maturation to reach therapeutic potency. One design (SARS-CoV-2 RBD) bound the correct epitope but with an incorrect binding orientation—a failure mode detectable by AlphaFold3 but missed by the fine-tuned RF2 filter available during the study.

Several technical advances could improve performance. **Architectural improvements** from recent generative modeling work (flow matching, improved $\text{SE(3)}$ equivariance) may increase designability and diversity. **All-atom modeling** through RoseTTAFold-All-Atom could enable design of antibodies against glycan-containing epitopes—critical for many viral targets. **Humanization-aware sequence design** through modified ProteinMPNN training could reduce potential immunogenicity of designed CDRs.

The combination of RFdiffusion design with AlphaFold3 validation appears particularly promising. Retrospective analysis shows that only 9% of VHH designs and 4% of scFv designs pass stringent AlphaFold3 filters, while experimental hits cluster above these thresholds. Prospective use of AlphaFold3 filtering could increase success rates dramatically.

## The future of computational antibody design

This work establishes that de novo antibody design with atomic precision is possible, though not yet routine. The key advance is not merely generating antibodies against targets—experimental methods accomplish this regularly—but **precisely controlling which epitope is targeted**. This capability enables therapeutic applications previously inaccessible: blocking specific protein-protein interactions, avoiding interference with endogenous molecules, targeting conserved viral epitopes resistant to mutation, and engaging conformationally sensitive sites that induce desired signaling.

The authors have released their code ([github.com/RosettaCommons/RFantibody](https://github.com/RosettaCommons/RFantibody.git)) for academic, personal, and commercial use, democratizing access to these capabilities. Combined with Xaira Therapeutics' billion-dollar investment in AI-driven drug discovery (led by study co-authors), this work positions computational antibody design at the forefront of biotechnology.

As David Baker noted in interviews, the remaining challenges lie not in basic design capability but in achieving the binding affinities, expression levels, stability, and immunogenicity profiles required for clinical translation. The computational framework established here—generating structural diversity through diffusion, designing sequences through inverse folding, and validating through structure prediction—provides the foundation for systematic optimization of these therapeutic properties.

For the first time, antibody engineers can start with a target structure, specify exactly which residues they want to contact, and computationally generate candidate antibodies achieving that specification with atomic accuracy. The implications for drug discovery, diagnostics, and fundamental biology research are profound. We are witnessing the emergence of truly rational antibody design.

---

This note draws on the Nature publication "Atomically accurate de novo design of antibodies with RFdiffusion" by Bennett et al. ([DOI: 10.1038/s41586-025-09721-5](https://rdcu.be/eYLNY)).
