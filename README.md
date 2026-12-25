# Bute_PhD_Appendices
Appendices for Chapters 3 and 4 of the PhD thesis of T. F. Bute (Rhodes University). Chapter 3 covers the gut bacterial community and predicted functional potential of Megamelus scutellaris in field (Middle Lake, Civic Dam) and mass-reared (Waainek) populations (Appendices 3.1 - 3.7). Chapter 4 covers the gut bacterial community and predicted functional potential of Neochetina weevils after 14 d of dietary exposure to Cr, Ni and Pb, alone and in combination (Appendices 4.1 - 4.3).
## Appendix 3.1 (Appendix_3.1_Read_counts.docx)
Per-sample sequencing read counts at each processing stage.

## Appendix 3.2 (Appendix_3.2_ASV_table.csv)
Amplicon sequence variant (ASV) table. Read counts per ASV in each replicate pool at Middle Lake, Civic Dam and Waainek, with taxonomic assignment. It covers 76 ASVs and 647,480 non-chimeric reads in total.

## Appendix 3.3 (Appendix_3.3_Rarefaction_curves.docx)
Alpha rarefaction curves of observed ASVs for Middle Lake, Civic Dam and Waainek.

## Appendix 3.4 (Appendix_3.4_NSTI.docx)
Weighted nearest-sequenced taxon index (NSTI) per sample for the PICRUSt2 predictions.

## Appendix 3.5 (Appendix_3.5_Differential_pathways.xlsx)
Differentially abundant predicted MetaCyc pathways between sites (LinDA on PICRUSt2 predictions; BH-adjusted P < 0.05). Three sheets: Waainek vs Middle Lake (123 pathways), Waainek vs Civic Dam (90) and Middle Lake vs Civic Dam (29). The log2 fold change is for the second-named site relative to the first.

## Appendix 3.6 (Appendix_3.6_Genus_contributions.csv)
Contribution of each genus (33 genera and unclassified taxa) to each of the 382 predicted pathways in each replicate pool. Sample IDs beginning with "Benoni" are Middle Lake.

## Appendix 3.7 (Appendix_3.7_Rickettsia_contributions.xlsx)
Contribution of Rickettsia to the 29 predicted pathways to which it contributed, in each of the 12 replicate pools (348 rows).

## Chapter 4

### Appendix 4.1 (Appendix_4.1_Morganellaceae_BLAST_Neochetina.docx)
BLAST check of the ASVs classified as Morganellaceae in the Neochetina gut microbiota. Table 4.1 gives, for each of the 26 ASVs labelled endosymbionts within Morganellaceae by the SILVA classifier, the NSTI, the nearest PICRUSt2 reference genome and the best hit from a BLAST search of the NCBI 16S ribosomal RNA reference sequences (megablast, accessed 25 December 2026).

### Appendix 4.2 (Appendix_4.2_NSTI_Neochetina.docx)
Nearest sequenced taxon index (NSTI) of the Neochetina gut microbiota. Table 4.2a gives weighted NSTI for each pool by treatment group. Table 4.2b gives per-ASV NSTI by taxon.

### Appendix 4.3 (Appendix_4.3_Genus_contributions_Neochetina.csv)
Predicted contribution of every genus to each of the 432 MetaCyc pathways in each of the 60 Neochetina pools, from PICRUSt2 stratified output. Columns: sample, function_id (MetaCyc pathway), taxon_label (genus; Unclassified = ASVs without a genus assignment), contribution (taxon_function_abun summed per genus), total (total contribution to that pathway in that pool), percent (contribution / total x 100), contribution_basis, Treatment_group, description (pathway name; NA where none was returned).

### Appendix 4.4 (Appendix_4.4_Spiroplasma_contributions_Neochetina.xlsx)
Predicted contribution of Spiroplasma to the 25 MetaCyc pathways to which it contributed. Sheets: README, Pathway_summary, By_treatment (mean and SD of per-pool percent by treatment group) and By_pool. PWY-8178, PWY-7791, PWY-7851 and PWY-8187 have no pathway name (NA).
