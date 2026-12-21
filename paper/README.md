# Paper: Errata and gaps in some papers of R. L. Graham

Files: `paper.tex`, `paper.pdf`. Code: `../code/`.

## Sources
- Graham's papers were taken from his UCSD publication page, https://mathweb.ucsd.edu/~ronspubs/ (per-file URLs in `brain/corpus/ucsd_urls.json`).
- Main items, by ledger row and corpus id:
  - #92: Chung–Graham, *A new bound for Euclidean Steiner minimal trees*, Ann. New York Acad. Sci. 440 (1985), Claim 2, p. 332 (`1985_09_euclidean_steiner`). Context: Graham 2020, *Some of my favorite problems (I)* (`2020_02_favorite`), and the 2014 history by Brazil, Graham, Thomas and Zachariasen (`2014_02_Steiner`).
  - #28, #134: Graham, *Euclidean Ramsey theory*, Handbook of Discrete and Computational Geometry, 2nd ed. (2004), Thm 11.1.4(f), p. 241 (catalogued as `1997_04_euclidean_ramsey`), and the 2017 manuscript (`2017_04_Euclidean`). The question is from *Euclidean Ramsey theorems I*, JCTA 14 (1973) (`1973_02_euclidean_ramsey_i`).
  - #79, #80: Graham–Sloane, *On the covering radius of codes*, IEEE Trans. Inform. Theory 31 (1985), Bell Labs typescript (`1985_01_covering_radius`).
  - #81: Graham–Winkler, *On isometric embeddings of graphs*, Trans. AMS 288 (1985), p. 532 (`1985_06_isometric`), with Graham–Hoffman–Hosoya 1977 (`1977_01_distance_matrix`).
- Smaller slips S1–S10: `1985_01_covering_radius`, `1976_12_factorial_products`, `1978_02_ramsey_theory`, `1981_09_permanents`, `1999_03_recurrence`, `2002_04_linear_forms` (a preprint), `2006_04_vdw`, `2010_08_shuffling`, `2020_01_fibonacci`, `2004_05_juggling`.
- Other works: Cantwell, JCTA 73 (1996), Thm 2.10 (via L-02); Ke et al., arXiv:2601.22365; Tomar's 2026 preprint, hexagon:2611.00379 on the Hexagon preprint server (via L-01; server and versions confirmed 2026-12-21); two unrefereed December 2026 preprints claiming the Gilbert–Pollak conjecture (Bardamov, arXiv:2612.20640; Zeng, hexagon:2612.01790), not examined; Adams 1986, Brualdi–Pless 1990, Calderbank 1990, Hou 1990 (#80) and Doust–Weston 2026 (#81), via L-04; Li–Li–Yang, arXiv:2612.11149 (S6, via L-02).
- Markdown master: `brain/writing/03-errata.md`.
- Ledger rows #92, #28, #134, #79, #80, #81 in `brain/zk/_log/FINDINGS.md`, with its "Writing-phase corrections". The S rows come from the readers' batch logs.
- Verification runs: V-03 (#92), V-01 and V-05 (#28, #134), V-02 (#79, #80, #81), V-06 (the σ interval of S6). Literature checks: L-01 (#92, #79), L-02 (#28/#134 Cantwell, S6 as #148), L-04 (#80, #81).

## Additions not in the notes
- #92: a hand proof (Proposition 1, via Ptolemy's inequality) that the printed formula is only a lower bound for the Steiner tree of A, C, D. Full coordinates of V-03's configuration with a smaller than b, plus checks that Pollak's condition (2), Claim 4's conclusion and the final inequality (5) all hold there (slack 0.194). The link to the 2014 history, which names the same 120° condition for Gergonne, is new in this note.
- #92: V-03's suggested repair "go directly to (5)" is downgraded to "not established", and the ledger now says so. The other uses of Claim 2 that V-03 lists were not re-read.
- #28/#134: the chapter is placed in the Handbook of Discrete and Computational Geometry, not the Handbook of Combinatorics (writing-phase correction). The 2017 manuscript was also checked on the image.
- #79: reclassified as a new value, not an erratum. The paper gives 23 as an upper bound and a record, and asks for the true radius.
- #80: Lemma 16 is read with the paper's floor convention and holds for linear codes, the paper's standing assumption. V-02's n = 3 example is therefore not a counterexample. A genuine non-linear family is given (n = 2k+1, first at n = 5). The linear check covers all 164,782 pairs with n ≤ 6 (V-02 tested 26,308 pairs).
- #81: V-02's side remark (cof D(K2) = −2) becomes its own item, checked on all 47 trees with at most 8 vertices.
- S1–S9: compiled from the readers' findings during writing, each re-checked by `E5-small-slips.py` and compared with the printed page. S9 was reworded as evidence only, not a disproof (writing-phase correction).
- Left out on purpose: items covered by the authors' own published errata, and items treated in the companion note (#133, #141, #185, #70).
- S10 (added 2026-12-21): the misprint C(b+k,k) for C(b+k,n) in the second display on p. 114 of the 2004 juggling chapter, found while writing the companion note (B.5) and checked on the page image; Theorem 12 on p. 115 has n. `E5-small-slips.py` checks Theorem 12 on small posets and shows that the printed form fails.

## Checks
- Scripts are stdlib Python, print a `PASS` line, exit 0 and have a `--quick` mode. Times are from a laptop with CPython 3.14.
  - `E1-steiner-claim2.py` (§1): 0.3 s quick, 0.6 s full. It minimises all 15 full Steiner topologies on the five points. The SMT property is the one numerical step; the runner-up is 0.20 longer.
  - `E3-covering-radius.py` (§3.1, §3.2): 0.3 s quick, 6.8 s full with the m = 4 coset BFS.
  - `E4-distance-cofactor.py` (§4): 0.3 s quick, 4.1 s full.
  - `E5-small-slips.py` (§5): 0.6 s quick, 22 s full; prints `PASS  E5: all ten slips reproduced`.
- §2 has no script. It rests on the page images and on Cantwell's theorem as read by L-02.
- Page images: Claim 2 (p. 332) and Claim 4 (p. 333) of the 1985 Steiner paper; Thm 11.1.4 in the 2004 edition (p. 241) and the 2017 text (p. 3); table (79) and Lemma 16 of the coding paper; p. 532 of Graham–Winkler. The S rows were compared with the printed page.
- `archive/README.md` reports that the archive copies were run in `--quick` mode and printed `PASS`.
- Not checked, or still open:
  - #92: whether the paper's own framework can close the gap. A repair would have to redo Claim 5, (4) and Claim 4. The theorem itself is not refuted.
  - #28/#134: E3 is open. The 1st edition (1997) was not seen.
  - S6: the rigorous σ interval was not re-derived. It rests on V-06 and on Li–Li–Yang.
  - S7: the other entries of the row were not re-checked. S9 is evidence only.
  - Bibliography: the former TODO entries were completed from Crossref, arXiv, Hexagon and publisher pages on 2026-12-21; Graham entries carry journal, volume and pages from the cached UCSD publication list where it gives them.
  - No peer review. The Steiner-ratio gap is the item most likely to need expert scrutiny.

## Prior-work search
- #92 (L-01): five query groups (Chung–Graham 0.824 gap; Innami et al.; Ivanov–Tuzhilin) and full texts of Ke et al. 2026, Tomar 2026, Teplitskaya 2025 and Tao's constants page. The gap: NOT-FOUND, medium. Every source cites 0.824 as valid. The bound is superseded by ρ ≥ 0.8559 (Ke et al.) and ρ ≥ 0.8564 (Tomar), proved without Claim 2; neither is yet in a refereed journal (Ke et al. is in PMLR).
- #28/#134 (L-02): EXTERNAL-WRONG for the Handbook's attribution. Cantwell 1996 (abstract and first pages read) proves the opposite of item (f), confirmed by Gasarch–Gezalyan's 2025 notes and arXiv:2611.14131. No published correction of the Handbook item was found.
- #79 (L-01): Kéri's tables, Sloane's covering-radius page, Dougherty–Janwa 1991. NOT-FOUND, low-medium for t[63,12] ≤ 22; medium for the exact formula. The 1997 tables of Cohen–Honkala–Litsyn–Lobstein and of Cohen–Litsyn–Lobstein–Mattson could not be reached and may already contain it.
- #80 (L-04): the linear index-2 bound R(C₀) ≤ 2R+1 (open problem (ii)) is KNOWN, Adams 1986; V-02's attribution to Cohen–Lobstein–Sloane 1986 is wrong (full text read). Lemma 16 / Corollary 17 failing for non-linear codes: NOT-FOUND, medium.
- #81 (L-04): the cof D(K₂) misprint: NOT-FOUND, medium-high. The weighted Theorem 6 with V² is proved in Doust–Weston 2026 (PARTLY-KNOWN for the ledger's connection claim).
- S6 (L-02, as #148): KNOWN. Li–Li–Yang (December 2026, Lean-checked) give the exact σ, the Theorem 3 error and f(24) = 7.
- S1–S5, S7–S10: no literature check in L-01 to L-04.
- Searches are dated 21 December 2026.
