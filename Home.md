Welcome to the DNASequence wiki!


1.
2.
3.
DNA to AA Convertor
Assignment - DNA translation
In life science Amino Acids are decoded from DNA/RNA where every DNA triplet (3 letters) represents one Amino Acid letter.
DNA building blocks are the following 4 letters: A T G C
AA Translation Table:
Amino Acid DNA
A GCA, GCC, GCG, GCT
B AAC, AAT, GAC, GAT
C TGC, TGT
D GAC, GAT
E GAA, GAG
F TTC, TTT
G GGA, GGC, GGG, GGT
H CAC, CAT
I ATA, ATC, ATT
K AAA, AAG
L CTA, CTC, CTG, CTT, TTA, TTG
M ATG
N AAC, AAT
P CCA, CCC, CCG, CCT
Q CAA, CAG
R AGA, AGG, CGA, CGC, CGG, CGT
S AGC, AGT, TCA, TCC, TCG, TCT
T ACA, ACC, ACG, ACT
V GTA, GTC, GTG, GTT
W TGG
X NNN
Y TAC, TAT
Z CAA, CAG, GAA, GAG
* TAA, TAG, TGA
Given a sequence : https://www.ncbi.nlm.nih.gov/nuccore/LC528232.1?report=fasta
We would like to have a script that converts DNA to AA sequence using the above translation table given the following rules:
The DNA sequence should be divisible by 3
'ATG' triplet is a start codon, meaning the sequence should start with ATG
TAG, TAA, and TGA are stop codons, sequence should end with a stop codon
How many different DNA sequences above 20 chars can you find given the above rules ?
Sequences can also contain start codon not in the first location and stop codons not in the last location , example : MHXMV*ZQM*
* Please note that the biology input here is not accurate and we modified it to fit the programming task.