# C–H bond activation and selective functionalization

- Date: 2026-12-04 11:08 (Asia/Shanghai)
- Field: Chemistry
- Status: Open — formal statement, NOT proved

## Background

C–H bonds are ubiquitous in organic molecules: they have high bond energies and often share very similar chemical environments. Distinguishing similar C–H bonds and converting them selectively, without relying on pre-installed functional groups, has long been a central goal of organic chemistry. Traditional synthesis often first converts a starting material into an intermediate bearing a reactive site such as a halide or carbonyl before coupling; the C–H activation route aims to form new C–C, C–N, C–O and related bonds directly at inert C–H bonds, shortening routes and reducing by-products.

In early work, as reviewed by John F. Hartwig in 2016, Shulpin and Shilov reported platinum-catalyzed alkane halogenation and H/D exchange in 1969 and the early 1970s; the reactions proceeded through alkylplatinum intermediates, showing that an organometallic catalyst could influence the site selectivity of C–H functionalization. Fujiwara studied oxidative C–C bond formation by cleavage of aromatic or aliphatic C–H bonds. Early research focused largely on light alkane conversion, while later work more often targeted natural products, medicinally active compounds, and aromatic materials.

Homogeneous transition-metal catalysis is one of the main current routes: catalyst and ligand design with palladium, rhodium, ruthenium, iridium and other metals brings the metal close to and cleaves the target C–H bond. Directed-group strategies are among the most studied: a directing group acts like a magnet, guiding the catalyst to a particular C–H bond. Common approaches include monodentate/bidentate directing groups (such as 8-aminoquinoline derivatives) and the use of functional groups already present in the molecule, such as carboxylic acids, amides, or sulfonamides, as weak directing groups. Jin-Quan Yu has pursued enantioselective C–H metalation since 2002 and joined Scripps Research in 2007. His group developed several generations of chiral bifunctional ligands, using native functional groups such as carboxylic acids as directing groups to achieve a series of selective C–H transformations, and has pushed toward remote, meta/para, and enantioselective activation. Methods developed in his group have been used in research at Bristol Myers Squibb, Pfizer, Novartis, AbbVie, and GSK, and he co-founded drug-discovery companies Vividion and ArCHitect; public records list honors including the 2025 Akira Suzuki Award and membership of the American Academy of Arts and Sciences.

Beyond directed metal catalysis, the literature includes carbene insertion (including carbene-bridging C–H activation), metal-controlled radical pathways, and alkane dehydrogenation coupled to isomerization–hydroformylation sequences. Chinese groups have contributed to bidentate-directed asymmetric C(sp3)–H arylation, inert methylene activation, and highly selective linear alkane conversion.

## Proposition

The core open problem: can a general catalytic method be developed that precisely targets a chosen C–H bond in a complex molecule with predictable regio-, stereo- and enantioselectivity, while offering broad substrate scope, viable scale-up conditions, and acceptable cost?

The formal statement is given only as a placeholder proposition (see `candidateStatement` in Topic.lean): for a given substrate scaffold, catalyst, and ligand, determine the selective correspondence between the target C–H bond and the newly formed bond. This repository supplies no provable chemical conclusion or mathematical theorem.

## Expected Contribution

- Synthetic methodology: if highly selective and broadly applicable C–H functionalization matures, it can shorten synthetic routes, improve step economy, and provide new tools for constructing complex natural products and bioactive molecules.
- Drug discovery: late-stage functionalization enables rapid preparation of structural analogues around a related scaffold, supporting modification, structure–activity studies, and molecular editing.
- Green chemistry and process: reducing pre-functionalization steps and waste favors efficient conversion of fine chemicals and material molecules; preparation involves ligand design, metal catalyst screening, reaction optimization, and scale-up validation.

## Limits and Risks

- Distinguishing similar C–H bonds remains difficult; unactivated sp3 C–H bonds have low acidity and high dissociation energy, and remote and enantioselective control are especially challenging.
- Many reactions still require pre-installed directing groups, stoichiometric reagents, or precious-metal catalysts; substrate scope, cost, and scale-up are not fully resolved, and industrialized cases remain limited.
- Selectivity, yield, and functional-group tolerance depend strongly on substrate structure; literature results cannot be extrapolated to any arbitrary complex molecule.
- This repository selects a topic based on public research heat and influence; it does not predict a Nobel Prize outcome and does not represent original research results.

## References

- Shanghai Institute of Organic Chemistry, CAS: Professor Jin-Quan Yu delivers the Wang You Lecture (2025-11-19), http://www.sioc.ac.cn/news/zhxw/202511/t20251125_8016592.html
- Hebei Science and Technology Department (China Science Daily): Catalysis waving the magic wand, turning soap into gold, https://kjt.hebei.gov.cn/www/kxpj22/kxbl56/251766/index.html
- Toutiao (China Science Daily): Science: catalysis waving the magic wand, turning soap into gold, http://m.toutiao.com/group/7041083561251947019/
- Peking University News: Organic chemist Jin-Quan Yu lectures at PKU, https://news.pku.edu.cn/xwzh/d837641e51de428ea63942fa4e64401d.htm
- College of Chemistry, Nankai University: Bidentate-directed Pd(0)-catalyzed intermolecular asymmetric C(sp3)–H arylation, https://chem.nankai.edu.cn/2019/0101/c24075a359105/page.htm
- Department of Chemistry, Zhejiang University: Pd(II)-catalyzed enantioselective C(sp3)–H arylation toward P-stereogenic dialkylphosphinamides, http://www.chem.zju.edu.cn/chemcn/2024/0627/c34751a2940213/page.htm
- John F. Hartwig, Evolution of C–H Bond Functionalization from Methane to Methodology, PMC4809212, https://pmc.ncbi.nlm.nih.gov/articles/PMC4809212/pdf/nihms767861.pdf
- CAS Voice: Progress in carbene-bridging C–H activation, http://m.toutiao.com/group/6851730565096604167/
- CAS Voice: Progress in alkane functionalization, http://m.toutiao.com/group/6902562030696268296/

## Repository Structure

- `README.md`: Chinese summary (this file's counterpart)
- `README.en.md`: English summary, aligned section by section with the Chinese README
- `Topic.lean`: Lean 4 open-proposition stub (`sorry`, proof not completed)
- `lakefile.toml`: Lake project configuration, library name `NobelDaily`
- `lean-toolchain`: pinned toolchain `leanprover/lean4:v4.37.0-rc1`
- `.gitignore`: ignores build artifacts and manifest files
- `CHANGELOG.md`: version changelog (bilingual)

## Honesty Boundary

- "Potential laureate" is a topic judgment based on public research heat, influence, and existing recognition; it is not a prediction of a prize outcome and does not represent original research results.
- The cloud runtime has no Lean toolchain or Mathlib cache installed; `lake build` is not guaranteed to pass. The `sorry` in `Topic.lean` marks an open goal and does not mean a completed proof.
- This repository stores no credentials, tokens, or passwords; such information is not written into files or commit messages.

## License

Apache-2.0. See the license statement in the repository; literature copyrights belong to their original authors and sources.
