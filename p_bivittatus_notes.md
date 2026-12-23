# p_bivittatus Notebook

## Sign-in Information:

12/20/2026: Blastn human TLRs to p_biv reference genome, found a file overwrite issue, fixed in the images.
12/21/2026: Identified the potential TLR transcripts in the p_biv genome with mouse alignments.
12/22/2026: Further deduction of TLR transcripts in the p_biv genome with Komodo dragon and Western terrestrial garter snake TLR transcripts. 


## Part 1: Find the *P. bivittatus* TLRs.

Human TLRs were used first, as TLRs are well conserved amongst vertebrates. Intracellular toll/interleukin-1 receptors must interact with downstream signaling adaptors, while extracellular domains have far more divergence.


### Expectations:

| TLR            | Location in Humans  | Present in Study? |
| -------------- | ------------------- | ----------------- |
| TLR1           | Extracellular       | Yes               |
| TLR2           | Extracellular       | Yes               |
| TLR3           | Intracellular       | Yes               |
| TLR4           | Extracellular       | Yes               |
| TLR5           | Extracellular       | Yes               |
| TLR6           | Extracellular       | Yes               |
| TLR7           | Intracellular       | Yes               |
| TLR8           | Intracellular       | Yes               |
| TLR9           | Intracellular       | Yes               |
| TLR10          | Extracellular       | Yes               |


### Top Hit Results:

| TLR            | Top Hit CTG Label   | Duplicate?        |
| -------------- | ------------------- | ----------------- |
| TLR1           | 000970              | Yes               |
| TLR2           | 000070              | Yes               |
| TLR3           | 000070              | Yes               |
| TLR4           | 000580              | Yes               |
| TLR5           | 000020              | No                |
| TLR6           | 000970              | Yes               |
| TLR7           | 000350              | No                |
| TLR8           | 000480              | No                |
| TLR9           | 000580              | Yes               |
| TLR10          | 000970              | Yes               |


Mouse (*Mus musculus*) TLRs were then used as a comparison, as only human and mice have abundant TLR transcripts on NCBI. Very few reptile/squamate TLRs exist on NCBI, but will be used for the final check with what is available for Blastn.
