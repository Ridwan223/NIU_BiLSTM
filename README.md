# NIU_BiLSTM
NIU-BiLSTM-protein-structure
What was reformatted (per the Submission guidelines)
Word file, A4, 1" margins, Arial 12 pt throughout (tables/table notes 10 pt), page numbers in footer.
Max three heading levels (1 / 1.1 / 1.1.1); manual numbering kept.
Abstract < 250 words (≈150); 6 keywords; abbreviations defined at first mention (Q3/Q8, CASP, DSSP, SCOP, MCC, SOV, TP/FP/FN/TN, …).
Citations as numbers in square brackets ([3, 5, 8]); original numbering [1]–[39] kept; all 39 are cited.
References: one consistent NLM/Vancouver-style format with full DOI links. Tracking junk (?utm_source=chatgpt.com) removed from URLs.
Figures (13) placed in the body, captions below as Fig. N Caption with no final period; tables (7) + Algorithm 1 with captions above (Table N Caption), table footnotes beneath.
Equations are native Word (OMML) equations, numbered (1)–(41), right-aligned.
Wide tables (Table 2, Table 6) are on landscape pages. Table 6 was unscrambled into 12 proper columns (the original merged "ΔQ8" and "Train time" into other cells).
Declarations added at the end (Funding, Competing interests, Ethics, Data availability, Code availability, Author contributions). The two competing-interest/conflict statements were merged; the "Data Sources" section was folded into Data availability.
Conclusion renumbered 8 → 7 (Declarations are now unnumbered, before References).
Text changes made (please review)
Removed reviewer-response leftovers (e.g., "It's have added a dedicated subsection…", "revised Table 3") and rewrote them as normal Methods text (3.3.9, 3.4).
Fixed feature dimension: text said 47 in places; Table 5 (7,040 params) and Section 3.3.4 use 54 → made consistent (Eq. 7, Eq. 12, 3.7.1).
Table 4 paragraph claimed best results on all datasets, but the Transformer baseline is higher on CASP12 (88.4/80.1). Text now says so. Removed the unsupported "particularly noticeable for Q8" sentence.
Ablation text said BiLSTM removal was the largest drop, but PSSM removal is larger (7.3 vs 6.8 pp). Reworded accordingly (also in Conclusion).
"Nine" benchmarked methods → "ten" (Table 3 and Fig. 8 have ten). Section 3.1 "three distinct PDB test sets: CASP12 and CB513" → "test sets: CASP12 and CB513".
DNSS2 citation changed [28] → [14] (ref 14 is the DNSS2 paper).
Reference to "Equations (5)–(6)" for Q3/Q8 accuracy replaced by Eq. (4) (no accuracy equation exists).
Moved Table/Algorithm 1 next to first citation; cites of "Table 6" in 3.5.3/3.5.5 changed to "Section 5.13" so tables are cited in order. Added headings 5.13 Ablation Study and 5.14 Effective Receptive Field Analysis.
Light language edits (duplicated sentences removed in 1.1/1.3, broken sentences fixed, future tense → past in Section 2).
Added: "Ethics: Not applicable", and "on reasonable request" to the Code availability statement. Change if not accurate.
Still needs YOU (not fixed — I can't resolve these from the paper)

Placeholders / missing items

3.3.9: "Supplementary Table SX" (highlighted yellow) does not exist — add it or delete the sentence.
Cover letter is required by the journal (Snapp) — not part of this file.
Author ORCIDs/e-mails kept as in your original.
CB513 has no download source in Data availability (only refs [3, 8]).
Figures are only ~760–1100 px wide (≈120–220 dpi at print size). Springer asks ≥600 dpi for combination art (or vector EPS/TIFF): supply originals. Several figures also rely on colour alone (Springer asks for patterns too).

Numbers/claims a reviewer may catch

Abstract: Q8 gain "5.21%–9.5%" does not match Table 3 on CASP12 (about 5.2–12.0 pp vs. SPOT-1D 73.67 … NetSurfP-3.0 66.9).
Table 2: weighted recall 78.9% vs ≈82.2% implied by the class TP/FN counts; ΣTP+ΣFN ≠ per-class N.
Table 7 vs text: text gives 59.4 / 118.9 / 267.3 / 487.6 and "beyond 600 residues"; table gives 72 / 145 / 310 / 488+. Table 7 also lists k=5,d=8 → 38 but Eq. (18) gives 33.
Architecture: NIU-1 output 384 channels but 5 paths × 64 = 320; dilation "up to 16" (Sec. 3.7.2, Table 5) vs {1,2,4,8} (Eq. 16, abstract).
Your own CBAT-Net [26] reports CB513 Q8 78.42% > NIU-BiLSTM's 77.34% (not in Table 3).
Table 3: DeepCNF row cites [23] (Hanson) — DeepCNF's own paper is [32]. It is not stated which values were re-evaluated vs. taken from papers; AlphaFold2 is named as re-evaluated but is not in Table 3.
Table 1: CASP12 "82/56" is unexplained (82 vs 56 targets?).
Introduction: CD-spectroscopy/meta-heuristic claims cite [1] (an IR factor-analysis paper) and the IR factor-analysis claim cites [10] (a CNN-BiGRU paper) — likely mismatched.
Section 1.3 (ii) "convolution-based methods can model … up to 500 residues" reads as a typo for a limitation.
CD-HIT normally cannot cluster protein at 25% identity (min ~40%; PSI-CD-HIT/BLAST needed) — state exactly what tool was used.
Sections 1.4/1.6 say PDB is an evaluation set, Sections 3.5.1/Table 3 use it for training only. The 7 "predicted structural descriptors" have no stated source tool.
Structure: Section 3 contains results (Tables 2–4). Consider moving them to Section 5.
Technical note

Equations render in Word; LibreOffice previews may not show them. Open in Word and check Equations (16), (21–26) and (29–31) once.
