
Please add your name here if you contribute to this document in any way:

- Cian Murphy (UCL, Croydon University Hospital) 
- Ron Finn (UCL)
- Ismail Moghul (UCL)
- Nikolas Pontikos (UCL)
- Jing Yu (Oxford)
- Jake Cross (NHS scientist)

Similar initiatives/handbooks as ours:

https://info.africarxiv.org/covid-19/

https://tinyurl.com/COVID19-Africa-Response

Global MediXchange for Combating COVID-19

https://coronavirustechhandbook.com/home

https://docs.google.com/document/u/0/d/13JfRRw1GEIKz4JCde8WcQBCHnu-7nn11P_z0dHov1eA/mobilebasic

https://www.uptodate.com/contents/coronavirus-disease-2019-covid-19


# General intro to virus biology

 ![Virus cartoon](https://user-images.githubusercontent.com/3852020/81429092-35423300-9155-11ea-85d0-00c114ae2e17.png)

## Genome

Structure of the genome, key proteins:
open reading frame (orf) 1a/b (yellow box) encoding non-structural proteins (nsp) for replication
structural proteins including spike (blue box)
envelope protein (orange box)
membrane protein (red box)
nucleocapsid (cyan box) proteins
accessory proteins (purple boxes) such as orf 3, 6, 7a, 7b, 8 and 9b
the 3'-untranslated region (3'-UTR).

Genomic Characterization of the 2019 Novel Human-Pathogenic Coronavirus Isolated From a Patient With Atypical Pneumonia After Visiting Wuhan Overall, the genome of 2019-nCoV has 89% nucleotide identity with bat SARS-like-CoVZXC21 and 82% with that of human SARS-CoV. The phylogenetic trees of their orf1a/b, Spike, Envelope, Membrane and Nucleoprotein also clustered closely with those of the bat, civet and human SARS coronaviruses. However, the external subdomain of Spike's receptor binding domain of 2019-nCoV shares only 40% amino acid identity with other SARS-related coronaviruses. Remarkably, its orf3b encodes a completely novel short protein. Furthermore, its new orf8 likely encodes a secreted protein with an alpha-helix, following with a beta-sheet(s) containing six strands. Learning from the roles of civet in SARS and camel in MERS, hunting for the animal source of 2019-nCoV and its more ancestral virus would be important for understanding the origin and evolution of this novel lineage B betacoronavirus. These findings provide the basis for starting further studies on pathogenesis, and optimizing the design of diagnostic, antiviral and vaccination strategies for this emerging infection. 

## The proximal origin of SARS-CoV-2

Comparison of alpha- and beta coronaviruses identifies two notable genomic features of SARS-CoV-2:
 (i) on the basis of structural studies  and biochemical experiments SARS-CoV-2 appears to be optimized for binding to the human receptor ACE2; 
(ii) the spike protein of SARS-CoV-2 has a functional polybasic (furin) cleavage site at the S1–S2 boundary through the insertion of 12 nucleotides, which additionally led to the predicted acquisition of three O-linked glycans (O-linked glycosylation is the attachment of a sugar molecule to the oxygen atom of serine (Ser)) around the site.


 
## Computational predictions of protein structures associated with COVID-19
Structure of proteins on surface of virus :
M_protein (responsible for the transmembrane transport of nutrients, the bud release and the formation of envelope), UniProt VME1_WCPV, includes residues 11 - 203.
Protein_3a, UniProt AP3A_WCPV, includes residues 38 - 233.
Nsp2 (non-structural protein 2), UniProt R1AB_WCPV, corresponds to residues 181 - 818.
PL-PRO C terminal domain, UniProt R1AB_WCPV, corresponds to residues 2389 - 2745.
Nsp4 (non-structural protein 4), UniProt R1AB_WCPV, corresponds to residues 2764 - 3252.
Nsp6 (non-structural protein 6), UniProt R1AB_WCPV, corresponds to residues 3570 - 3847.


Phylodynamic Analysis | 176 genomes | 6 Mar 2020 - nCoV-2019 Genomic Epidemiology
Cellular targets and mechanisms of infection

The two key cell surface proteins on the target cell of the virus are ACE2 and TMPRSS2.

ACE2 (angiotensin I converting enzyme 2) is located on chrom X. The gene has a probability of loss intolerance of 1 indicates it has less LoF variants than expected. Only 5 individuals on Gnomad have Loss of function variants in this gene.


Trilogy of ACE2: A peptidase in the renin–angiotensin system, a SARS receptor, and a partner for amino acid transporters
ACE2 has a role in controlling blood pressure. ACE2 helps convert the hormone angiotensin into its active form, which makes blood vessels contract. 
Angiotensin-converting enzyme (ACE) 2 is a homolog to the carboxypeptidase ACE, which generates angiotensin II, the main active peptide of renin–angiotensin system (RAS). After the cloning of ACE2 in 2000, three major ACE2 functions have been described so far. First ACE2 has emerged as a potent negative regulator of the RAS counterbalancing the multiple functions of ACE. By targeting angiotensin II ACE2 exhibits a protective role in the cardiovascular system and many other organs. Second ACE2 was identified as an essential receptor for the SARS coronavirus that causes severe acute lung failure. Downregulation of ACE2 strongly contributes to the pathogenesis of severe lung failure. Third, both ACE2 and its homologue Collectrin can associate with amino acid transporters and play an essential role in the absorption of amino acids in the kidney and gut. In this review, we will discuss the multiple biological functions of ACE2.

Preliminary data from a hospital in Wuhan suggest that high blood pressure increases the risks of someone who has contracted the illness dying of it (so do diabetes and heart disease).

Whether this has anything to do with the fact that the virus’s entry point is linked to blood-pressure regulation remains to be seen.

Once a virion has attached itself to an ace2 molecule, it bends a second protein TMPRSS2 on the exterior of the cell to its will. This is TMPRSS2 (chrom 21, pLI=0)  a protease. A study has shown SARS-CoV-2 binds ACE2 with 10-15 fold higher affinity than SARS-CoV. The polybasic arginine motif at its S1/S2 cleavage region is the optimal recognition motif for cleavage by the ubiquitous host protease furin (R-R/K-X-R is the optimal motif - SARS-CoV-2 motif is R-R-X-R). This raises the strong possibility that furin can prime the S protein, in addition to TMPRSS2. Furin is strongly expressed in an extremely wide range of cells, and is significantly more ubiquitous than TMPRSS2. SARS-CoV lacks this furin recognition motif at its S1/S2 region, which could explain SARS-CoV-2 greatly increased infectiousness compared to its predecessor.


Proteases exist to cleave other proteins asunder, and the virus depends on tmprss2 obligingly cutting open the spike protein, exposing a stump called a fusion peptide.

This lets the virion into the cell, where it is soon able to open up and release its RNA.

Crystal structure of SARS-CoV-2 main protease provides a basis for design of improved α-ketoamide inhibitors 
The main protease is a key enzyme in the life cycle of the coronavirus, as it processes the huge polyproteins, into which the viral RNA is initially translated after it has entered the interior of the human cell. The protease cuts 12 smaller proteins out of the polyproteins, which in turn are components of the replication complex involved in copying the viral RNA genome. 

Evasion of host immunity.  Normally cells display their internal peptide on the surface of the cell to alert immune cells (HLA-class 1).  How does the virus disable this?




# Protective host genetics


The 50,000+ UK Biobank participants, who are all 40+ years of age, constitute a higher risk population and several must be already infected.  It would be good to find out who and to follow-up as they are all genotyped using Axiom array.

https://covid-19genehostinitiative.net/updates/resources-from-rivass-lab
Their goal is to aggregate genetic and clinical information on individuals affected by COVID-19
@FIMM_UH will genotype samples for FREE and make the data available to the scientific community

Angiotensin-converting enzyme 2 (ACE2) mediates influenza H7N9 virus-induced acute lung injury
ACE2 deficiency worsened the disease pathogenesis markedly, mainly by targeting the angiotensin II type 1 receptor (AT1). The current findings demonstrate that ACE2 plays a critical role in influenza A (H7N9) virus-induced acute lung injury and suggest that might be a useful potential therapeutic target for future influenza A (H7N9) outbreaks.

Individual Variation of the SARS-CoV2 Receptor ACE2 Gene Expression and Regulation
The COVID19 coronavirus SARS-CoV2 spreading in Wuhan and now worldwide has been shown to use angiotensin-converting enzyme 2 ACE2 as its host cell receptor, like the severe acute respiratory syndrome coronavirus (SARS-CoV). Epidemiology studies found different sex and age groups have different susceptibility to infection, and very skewed severity and mortality of the virus infection, with male, old age, and comorbidity being the most inflicted. Here by analyzing GTEx and other public data in 30 tissues across thousands of individuals, we found significantly higher expression in Asian females compared to males and other ethnic groups, an age dependent ACE2 expression decrease and a highly significant decrease in type II diabetic patients.


# Detection 

## SARS-CoV-2 diagnostic pipeline
We are collating an overview of all SARS-CoV-2 tests commercially available or in development for the diagnosis of COVID-19. We cannot guarantee that this is a fully comprehensive list. The below is information directly submitted by test suppliers or obtained from publicly available sources, and is not independently verified. If you have queries or updates, please contact us.

## Viral particle detection with qPCR
The science behind coronavirus testing, and where the US went wrong

A simple explanation on how the current qPCR test works:


A Massively Parallel COVID-19 Diagnostic Assay for Simultaneous Testing of 19200 Patient Samples
Massively parallel diagnostic assay (MPDA) that combines Reverse Transcriptase (RT), Polymerase Chain Reaction (PCR), and Next-generation Sequencing (NGS) for diagnostic COVID-19 testing on up to 19200 patient samples per workflow. To do this, we applied our Non-Repetitive Parts Calculator to computationally design 57600 high-performance RT primers with highly unique barcode sequences that link patient samples to cDNA products across 3 amplicons (N1 and N2 SARS-CoV-2, RNAseP human control).


Antibody (serological) detection using ELISA assay
A serological assay to detect SARS-CoV-2 seroconversion in humans
Seroconversion: when an antibody becomes detectable in the blood
Serological ELISA assays are of critical importance to determine seroprevalence in a given population, define previous exposure and identify highly reactive human donors for the generation of convalescent serum as therapeutic. Sensitive and specific identification of coronavirus SARS-Cov-2 antibody titers will also support screening of health care workers to identify those who are already immune and can be deployed to care for infected patients minimizing the risk of viral spread to colleagues and other patients.

Loop-mediated isothermal amplification (LAMP)
https://www.medrxiv.org/content/10.1101/2020.02.26.20028373v1.full.pdf



 Oxford Nanopore

ARTIC Network provides protocol for rapid, accurate sequencing of novel coronavirus (nCoV-2019): first genomes released

Artic Network

bioinformatics pipeline: Artic Network

Other assays
Rapid Detection of 2019 Novel Coronavirus SARS-CoV-2 Using a CRISPR-based DETECTR Lateral Flow Assay

Coronavirus testing kits to be developed using SFU-invented RNA imaging technology

Coronavirus testing kits to be developed using SFU-invented RNA imaging technology - University Communications

Clinical Presentation and Diagnosis

Clinical features of patients infected with 2019 novel coronavirus in Wuhan, China
Transmission primarily occurs through respiratory droplets introducing the virus into the eyes, nose and mouth of the new host. The now global extent of COVID-19 has made travel history almost moot but extended (>10 minutes) close proximity exposure to an infected individual is mandatory. 
The median period until a newly affected individual becomes symptomatic is not yet definitively known but is reported to be approximately 5 days. There is a marked spectrum of illness severity, ranging from remaining asymptomatic until resolution to rapid deterioration and fatality. 

While no consensus guidelines yet exist, the predominant early symptoms are persistent pyrexia (fever), myalgia (muscle pain) and Lower Respiratory Tract Infection (LRTI) symptoms. Increasing hypoxia, headache, dyspnoea and rhinorrhoea should all raise the index of clinical suspicion too. 

In clinical practice (in the UK at least)  the only tests being employed on scale are nose/throat swabs. These swabs are then sent for PCR with results now taking 24 hours at least. Until then, admission bloods reportedly show a lymphopenic picture, alongside raised CRP. Whether lymphopenia is caused by or leads to COVID-19 infection is unknown. 

In addition, raised D-Dimer, LDH, ALT/ASK and Creatine Kinase (CK) are all frequently present. Bilateral ground-glass changes, particularly in peripherally and basal areas, are seen on Chest X-ray (CXR) and CT. The extent of pulmonary infiltration understandably correlates with severity. 

Illness can rapidly escalate as many patients progress from minimal oxygen to Non-Invasive Ventilation (NIV), even while still in the Emergency Department. 


Extra-Corporeal Membrane Oxygenation ECMO 

Poor prognostic factors are increasing age and comorbidities. 

Features:
Loss of smell (anosmia)? https://twitter.com/ENT_UK/status/1241063677186449408/photo/1 
-pyrexia (fever)
-radiological signs (CT scan) Covid-19: is CT scanning ready to answer a diagnostic call? - The BMJ
Coronavirus Disease 2019 (COVID-19): A Systematic Review of Imaging Findings in 919 Patients : American Journal of Roentgenology : Ahead of Print
-acute respiratory distress
-failure to resolve over 3 to 5 days of antibiotic treatment.
- Ddimer lancet paper: https://www.thelancet.com/action/showPdf?pii=S0140-6736%2820%2930566-3
Lymphopenia: risk factor or result of covid infection? 
https://www.thelancet.com/journals/lanres/article/PIIS2213-2600(20)30119-3/fulltext
Kings clinical mx 
https://drive.google.com/open?id=1PpNRhEJDYU3TZlm2qcDg3UDTR0VVas5F
Also CRP, LDH, ALT/AST, CK all seemingly raised 


Critical care patients present with c-reactive protein levels > 100


Cytokine storms why?

Cytokine storms are a surge of immune cells and cytokines (their activating molecules - e.g.interferons, interleukins, growth factors which are secreted by certain immune cells and can have an effect on a variety of other cells).  With influenza or in this particular case COVID-19, they are associated with a surge of immune cells to the lung tissues. This causes fluids and immune cells (such as macrophages to accumulate) causing blockages, damage or cell death in lung tissues.
 

One week after first symptoms and patients seem to be on the mend, cytokine storm occurs. High levels of interleukin (IL8 and IL beta)
Suggested treatment could be colchicine or other anti-inflammatory treatment after one week of first treatment.

Virus-host interactome and proteomic survey of PMBCs from COVID-19 patients reveal potential virulence factors influencing SARS-CoV-2 pathogenesis
The ongoing coronavirus disease (COVID-19) pandemic caused by Severe Acute Respiratory Syndrome Coronavirus-2 (SARS-CoV-2) is a global public health concern due to relatively easy person-to-person transmission and the current lack of effective antiviral therapy. However, the exact molecular mechanisms of SARS-CoV-2 pathogenesis remain largely unknown. We exploited an integrated proteomics approach to systematically investigate intra-viral and virus-host interactomes for the identification of unrealized SARS-CoV-2 host targets and participation of cellular proteins in the response to viral infection using peripheral blood mononuclear cells (PBMCs) isolated from COVID-19 patients. Using this approach, we elucidated 251 host proteins targeted by SARS-CoV-2 and more than 200 host proteins that are significantly perturbed in COVID-19 derived PBMCs. From the interactome, we further identified that non-structural protein nsp9 and nsp10 interact with NKRF, a NF-kB repressor, and may precipitate the strong IL-8/IL-6 mediated chemotaxis of neutrophils and overexuberant host inflammatory response observed in COVID-19 patients. Our integrative study not only presents a systematic examination of SARS-CoV-2-induced perturbation of host targets and cellular networks to reflect disease etiology, but also reveals insights into the mechanisms by which SARS-CoV-2 triggers cytokine storms and represents a powerful resource in the quest for therapeutic intervention.


# Treatments

Scrutinizing the SARS-CoV-2 protein information for the designing an effective vaccine encompassing both the T-cell and B-cell epitopes 

Novel SARS coronavirus (SARS-CoV-2) has caused a pandemic condition world-wide and has been declared as public health emergency of International concern by WHO in a very short span of time. The community transmission of this highly infectious virus has severely affected various parts of China, Italy, Spain and USA among others. The prophylactic solution against SARS-CoV-2 infection is challenging due to the high mutation rate of its RNA genome. Herein, we exploited a next generation vaccinology approach to construct a multi-epitope vaccine candidate against SARS-CoV-2 with high antigenicity, safety and efficacy to combat this deadly infectious agent. The whole proteome was scrutinized for the screening of highly conserved, antigenic, non-allergen and non-toxic epitopes having high population coverage that can elicit both humoral and cellular mediated immune response against COVID-19 infection. These epitopes along with four different adjuvants were utilized to construct a multi-epitope vaccine candidate that can generate strong immunological memory response having high efficacy in humans. Various physiochemical analyses revealed the formation of a stable vaccine product having a high propensity to form a protective solution against the detrimental SARS-CoV-2 strain with high efficacy. The vaccine candidate interacted with immunological receptor TLR3 with high affinity depicting the generation of innate immunity. Further, the codon optimization and in silico expression show the plausibility of the high expression and easy purification of the vaccine product. Thus, this present study provides an initial platform of the rapid generation of an efficacious protective vaccine for combating COVID-19. 

171 covid-19 trials underway 

Challenges to treatment and developing a vaccine; list of current vaccines under development
https://www-nature-com.libproxy.ucl.ac.uk/articles/d41587-020-00005-z

Non-profit creates an COVID-19 treatment and vaccine development that is updated daily:
https://techcrunch.com/2020/03/23/non-profit-launches-covid-29-treatment-and-vaccine-tracker-with-daily-updates/
Non-profit:  https://milkeninstitute.org/
Example from Monday March 23: https://milkeninstitute.org/sites/default/files/2020-03/Covid19%20Tracker%20032020v3-posting.pdf




https://twitter.com/rplenge/status/1241734769681084416



## Chloroquine
Hydroxychloroquine, a less toxic derivative of chloroquine, is effective in inhibiting SARS-CoV-2 infection in vitro Influences the PH in blood and makes it harder for virus to infect. Long-term use not recommended due to side-effects such as retinopathy. - also QT interval/TDP, reduced seizure threshold 

## Favipiravir
https://amp.theguardian.com/world/2020/mar/18/japanese-flu-drug-clearly-effective-in-treating-coronavirus-says-china?CMP=share_btn_tw&__twitter_impression=true

https://www.sciencedirect.com/science/article/pii/S2095809920300631

## lopinavir–ritonavir
Covid-19 — The Search for Effective Therapy
What we lack is a specific antiviral agent to treat the infected and, optimally, decrease viral shedding and subsequent transmission.
One antiviral-drug candidate is a combination of the HIV protease inhibitors lopinavir and ritonavir. Lopinavir, which acts against the viral 3CL protease, has modest antiviral activity against SARS-CoV-2.1 Together with ritonavir, which increases drug bioavailability, it is in clinical trials, along with the immunomodulator interferon beta-1b, for the treatment of Middle East respiratory syndrome (MERS) (ClinicalTrials.gov number, NCT02845843). What makes lopinavir–ritonavir particularly attractive is that it is widely available and manufacturable to scale and that it could be prescribed immediately. In fact, there are several case reports and case series where this agent is being used against Covid-19. But does it work? No benefit was observed in the primary end point of time to clinical improvement: both groups required a median of 16 days. But the results for certain secondary end points are intriguing. A slightly lower number of deaths was seen in the lopinavir–ritonavir group, although this observation is difficult to interpret, given the small numbers and the fact that the standard-care group appears to have been sicker at baseline. Removing deaths in the lopinavir–ritonavir group that occurred after randomization but before the first dose of drug was given would provide a more encouraging result, but such a change is debatable, since no such removal occurred in the control group. On the other hand, the trial was an open-label one, and since the end points were being evaluated or influenced by clinicians who were aware of treatment assignment, they were susceptible to potential bias. It is important to note that both groups were heterogeneous and received various additional treatments, including other pharmacologic interventions such as interferon (11%) and glucocorticoids (34%).

NEJM - lopinavir-ritonavir therapy showed no benefit
https://www.nejm.org/doi/full/10.1056/NEJMoa2001282?query=featured_home

SOLIDARITY global megatrial by the WHO using 4 modalities.
https://www.sciencemag.org/news/2020/03/who-launches-global-megatrial-four-most-promising-coronavirus-treatments

DISCOVERY European clinical trial using 5 combined modalities.
https://presse.inserm.fr/en/launch-of-a-european-clinical-trial-against-covid-19/38737/


COVID-19's Self-Replication Machinery Exposed to Drug Designers
If you want to disrupt COVID-19’s intricate self-replication machinery—and bring the virus to a screeching halt—you can’t simply throw a spanner in the works. Instead, you need to create some intricate machinery of your own, machinery that will mesh just so with COVID-19’s most vulnerable parts. Perhaps no part of COVID-19 is more vulnerable than its main protease. COVID-19 needs its main protease, which is called Mpro or 3CLpro, to form a viral replication complex.

Viral Load
[2003.09320] The early phase of the COVID-19 outbreak in Lombardy, Italy
In the night of February 20, 2020, the first case of novel coronavirus disease (COVID-19) was confirmed in the Lombardy Region, Italy. In the week that followed, Lombardy experienced a very rapid increase in the number of cases. We analyzed the first 5,830 laboratory-confirmed cases to provide the first epidemiological characterization of a COVID-19 outbreak in a Western Country. Epidemiological data were collected through standardized interviews of confirmed cases and their close contacts. We collected demographic backgrounds, dates of symptom onset, clinical features, respiratory tract specimen results, hospitalization, contact tracing. We provide estimates of the reproduction number and serial interval. The epidemic in Italy started much earlier than February 20, 2020. At the time of detection of the first COVID-19 case, the epidemic had already spread in most municipalities of Southern-Lombardy. The median age for of cases is 69 years (range, 1 month to 101 years). 47% of positive subjects were hospitalized. Among these, 18% required intensive care. The mean serial interval is estimated to be 6.6 days (95% CI, 0.7 to 19). We estimate the basic reproduction number at 3.1 (95% CI, 2.9 to 3.2). We estimated a decreasing trend in the net reproduction number starting around February 20, 2020. We did not observe significantly different viral loads in nasal swabs between symptomatic and asymptomatic. 


Reinfection Risk
Reinfection could not occur in SARS-CoV-2 infected rhesus macaques

Due to anecdotal reports out of China and Japan about reinfection, a group in China has done a small study (n=4) of rhesus macaques on whether they can be reinfected after an initial challenge with SARS-CoV-2.

Summary: This data suggest that primary SARS-CoV-2 infection could protect from subsequent exposures which will have important implications for vaccine design. How do these data position themselves with the reports suggesting that discharged patients (as many as 14%) tested positive after recovery? One point made by the authors is that it is now known whether these patients experienced a “relapse” or “reinfection” after recovery. One explanation then, is that patients were simply not fully recovered, despite meeting discharge criteria. Another could be attributed to the “false negative” RT-PCR test results before their discharge. The unsuccessful rechallenge in this particular study suggests that the positive tests from previously recovered and discharged patients are likely not due to reinfection and that there may be more complicated reasons for the result.


Risk Prediction
Predicting Mortality Risk in Patients with Coronavirus or Influenza using Artificial Intelligence
Risk factors include:

Public policy
CDC: Considerations for School Closure
Public health: Virus spread and testing strategies

How many tests for COVID-19 are being performed around the world?
Unfortunately WHO has no central resource for testing


Global map of the pandemic: Johns Hopkins Coronavirus Resource Center

Social media influence on the virus for knowledge gathering: 
At the Front Lines of Coronavirus, Turning to Social Media
Last week, many people were astonished to hear that Dr. Kurt Kloss, an emergency room physician in New York, reached out to a Facebook group for some 20,000 of his colleagues seeking advice about how to handle the coronavirus outbreak. “If you were in charge of Federal response to the Pandemic,” his post began, “what would your recommendation be?” And like many of my colleagues, I have been gathering information from Facebook, Twitter and other social media outlets. One private Facebook group I’m a member of, created by Dr. Kabir Rezvankhoo, an E.R. and intensive-care-unit doctor in Texas whom I used to work with, is reserved for doctors who have or are likely to care for critically ill patients with Covid-19. The group quickly grew to nearly 15,000 members. When I asked Dr. Rezvankhoo why he initiated the group, his reply was simple: “Because information on the new coronavirus is difficult to come across.”


Age profile of susceptibility, mixing, and social distancing shape the dynamics of the novel coronavirus disease 2019 outbreak in China

Contact tracing
Coronavirus: The detectives racing to contain the virus in Singapore
https://co.vid19.sg/cases
Covidnearyou.org
Self reporting in the US



Competitions/hackathons:
COVID19 Global Forecasting (Week 1)

NLP competitions to stay on top of literature: COVID-19 Open Research Dataset Challenge (CORD-19)

Some very cool ideas here both at a scientific and social level:
WirVsVirus - Der Hackathon der Bundesregierung - Corona / Covid-19



Virus origins: possible human involvement

This is based off some conversation by on Facebook: https://www.facebook.com/scientistsforeu/posts/2401062689995726
But the sources are peer-reviewed papers.
Some people believe the Wuhan  lab has been working on this a while ago, published in 2013: Isolation and characterization of a bat SARS-like coronavirus that uses the ACE2 receptor

Then warning about this in 2015. https://www.nature.com/news/engineered-bat-virus-stirs-debate-over-risky-research-1.18787

Then this in 2015: A SARS-like cluster of circulating bat coronaviruses shows potential for human emergence

A bat infected an intermediary animal which was then sold onto the wet market. I tend to think that a lab worker may have been infected by the virus during handling.

There are a lot of similarities between different betacoronavirus and the other species particularly bats where one species of bat possesses a coronavirus that is 96% identical to SARS-CoV-2. So it is not surprising lab would have viruses similar to those of SARS-COV-2. Even more likely it was transferred to humans in the open air meat market in Wuhan where the first patients worked.

Early Transmission Dynamics in Wuhan, China, of Novel Coronavirus–Infected Pneumonia
The majority of cases (55%) with onset before January 1, 2020, were linked to the Huanan Seafood Wholesale Market, as compared with 8.6% of the subsequent cases.


Publications arguing for this being a natural zoonotic transmission (some of these publications listed on this document):

The proximal origin of SARS-CoV-2

Emergence of SARS-CoV-2 through Recombination and Strong Purifying Selection
COVID-19 has become a global pandemic caused by a novel coronavirus SARS-CoV-2. Understanding the origins of SARS-CoV-2 is critical for deterring future zoonosis and for drug discovery and vaccine development. We show evidence of strong purifying selection around the receptor-binding motif (RBM) in the spike gene and in other genes among bat, pangolin and human coronaviruses, indicating similar strong evolutionary constraints in different host species. We also demonstrate that SARS-CoV-2’s entire RBM was introduced through recombination with coronaviruses from pangolins, possibly a critical step in the evolution of SARS-CoV-2’s ability to infect humans. Similar purifying selection in different host species and frequent recombination among coronaviruses suggest a common evolutionary mechanism that could lead to new emerging human coronaviruses. 



“Zoonotic transfer of virus is an extremely extremely rare event. There are thousands of live animal wet markets in China. It can't be just coincidence that this outbreak happens in a city which has the country's only P4 biological lab which studies bat coronavirus which has 96% genome similarity to COVID-19 virus?”




Methods and Resources

https://www.beiresources.org/Catalog/BEIPlasmidVectors/NR-52310.aspx
Plasmid vector containing the spike protein

Protocols

COVID-19 Research Resources
A free Laboratory Information Management System I like to use called Benchling which you may already use yourselves or know about, is starting to but together all the free resources shared by their users for COVID-19. There is only 4 at the moment, just protocols but hopefully this will grow:


.



The interaction (shown), captured through cryogenic electron microscopy by Qiang Zhou of the Westlake Institute for Advanced Study and colleagues, reveals some of the chemistry behind how the coronavirus hijacks angiotensin-converting enzyme 2 (ACE2). The researchers think the structure could lead to the development of antibodies that block this interaction.
Jason McLellan, the University of Texas at Austin researcher who led the team that recently revealed the structure of the coronavirus’s spike protein, says the work of Zhou’s team will help scientists better understand how coronaviruses use this blood pressure–regulating enzyme to get into human cells.
ACE2 helps convert the hormone angiotensin into its active form, which makes blood vessels contract. The SARS-CoV-2 spike protein has two elements involved in infecting human cells. Amino acids in the receptor-binding domain of the S1 subunit bind to the protein-cleaving part of ACE2 called the peptidase domain, and the S2 subunit of the spike protein helps the virus fuse to the human cell. The new structure shows the first of these two events.
The scientists found that ACE2 binds the spike through polar interactions formed from a bridge-like structure on the enzyme. Several amino acids in the receptor-binding domain interact with amino acids in ACE2 that seem to be required for spike protein–ACE2 binding to occur, Zhou says.




Relevant protein structures on PDB:

PDB Covid-19 Resources 

6VXX: Structure of the SARS-CoV-2 spike glycoprotein (closed state)



Local aid groups:

https://covidmutualaid.org/local-groups/




Schematic of SARS-CoV-2 Spike protein (S protein) primary structure/modular organisation. From left to right: SS - Signal sequence. NTD - N-terminal domain. RBD - Receptor-Binding domain. SD1/2 - Spacer domain 1 and 2. S1/S2 - TMPRSS2 and possibly furin cleavage site. S2’  - S2’ protease cleavage site (it has not been determined what host cell protease cleaves this site). FP - Fusion peptide. HR1 - Heptad repeat 1. CH - central helix. CD - connector domain. HR2  - Heptad repeat 2. TM - Transmembrane domain. CT - cytoplasmic tail. 


Above on the previous page is a multiple sequence alignment of SARS-CoV-2 spike protein (called 2019-nCoV) with the first SARS-Cov and RaTG13 (the bat coronavirus most closely related to SARS-CoV-2). Green represents the receptor binding domain. Blue represents the fusion peptide. It has been shown previously that residues 433-437 and 460-472 directly interact with human ACE2 in SARS-CoV. What is interesting is that SARS-CoV-2 has many conserved residues with SARS-CoV in this region, but differences where it instead aligns with RaTG13, which cannot bind ACE2. Could these mutations result in the 10-15 fold stronger binding affinity to ACE2 in SARS-CoV-2 compared to SARS-CoV?

The alignment also highlights the complete lack of a polybasic arginine/furin recognition motif at the S1/S2 cleavage site in SARS-CoV and RaTG13 present in SARS-CoV-2 (both just have a single arginine). What is also interesting is that all three viruses have conserved S2’ cleavage sites. This could indicate that this is not a factor in SARS-CoV-2 increased infectiousness.   

Figures taken from: Cryo-EM structure of the 2019-nCoV spike in the prefusion conformation (Wrapp et al. 2020). 
https://science.sciencemag.org/content/sci/367/6483/1260.full.pdf
The sequence alignment is in the supplementary data (actually a lot of interesting data/figures are)

Structural basis for the recognition of the SARS-CoV-2 by full-length human ACE2
https://science.sciencemag.org/content/early/2020/03/03/science.abb2762/tab-pdf
Angiotensin-converting enzyme 2 (ACE2) is the cellular receptor for SARS coronavirus (SARS-CoV) and the new coronavirus (SARS-CoV-2) that is causing the serious epidemic COVID-19. Here we present cryo-EM structures of full-length human ACE2, in the presence of a neutral amino acid transporter B0AT1, with or without the receptor binding domain (RBD) of the surface spike glycoprotein (S protein) of SARS-CoV-2, both at an overall resolution of 2.9 Å, with a local resolution of 3.5 Å at the ACE2-RBD interface. The ACE2-B0AT1 complex is assembled as a dimer of heterodimers, with the Collectrin-like domain (CLD) of ACE2 mediating homo-dimerization. The RBD is recognized by the extracellular peptidase domain (PD) of ACE2 mainly through polar residues. These findings provide important insights to the molecular basis for coronavirus 
recognition and infection.

Structural analysis of SARS-CoV-2 and prediction of the human interactome (https://www.biorxiv.org/content/10.1101/2020.03.28.013789v1.full.pdf)
We calculated the structural properties of >2500 coronaviruses and computed >100000 human protein interactions with severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2). Using the CROSS method, we found that the SARS-CoV-2 region encompassing nucleotides 23000 and 24000 is highly conserved at the structural level, while the region 1000 nucleotides up-stream varies significantly. The two sequences code for a domain of the spike S protein that binds to the host receptor angiotensin-converting enzyme 2 (ACE2) that mediates human infection and in the homologue from Middle East respiratory syndrome coronavirus (MERS-CoV) interacts with sialic acids. We predicted structured regions at the 5 prime and 3 prime ends where our calculations indicate strong propensity to bind proteins. Using the catRAPID method, we computed 3500 protein interactions with the 5 prime end and identified Cyclin T1 CCNT1, ATP-dependent RNA helicase DDX1, Zinc Finger Protein ZNF175 and other 20 high-confidence candidate partners. We propose these proteins, also implicated in HIV replication, to be further investigated for a better understanding of host-virus interaction mechanisms.
 


Cytotoxic T cells and NK cells behaviour in the early stages of infection
NKG2A is a receptor found on the surface of natural killer (NK) cells. This inhibitory receptor “CD94/NK group 2 member A” dampens the immune response of these immune cells, and is used as a marker to monitor the total amount of NK cells in circulation. (https://www.jci.org/articles/view/123955)

Patients suffering from a SARS-CoV-2 infection present a strong reduction in the total number of circulating NK and CD8+ T cells. The inhibitory receptor NKG2A was found to be strongly upregulated in those patients, which is a mark of exhausted NK cells. On the other hand, in convalescing patients the expression of NKG2A was restored to its basal levels (https://www.nature.com/articles/s41423-020-0402-2.pdf).

   

Zheng et al suggest that SARS-CoV-2 could lower antiviral immunity from the early stages of the infection. Although T and NK cells exhaustion has only been studied in human chronic infection and tumorigenesis settings until now, it seems that the same mechanism takes place In place in Covid 19 patients. 
Targeting the inhibitory “checkpoint” receptor NKG2A would help reinvigorate NK cells and CTLs and help fight the virus during the early stages of infection. 
 

Review on NKG2A: https://www.cell.com/action/showPdf?pii=S0092-8674%2818%2931573-3




https://www.biorxiv.org/content/10.1101/2020.03.22.002386v2 
Protein protein interaction map

Transmission rate:

https://cmmid.github.io/topics/covid19/current-patterns-transmission/global-time-varying-transmission.html


Transmission dataset
https://www.kaggle.com/sudalairajkumar/novel-corona-virus-2019-dataset





