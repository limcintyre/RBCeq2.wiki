# Understanding RBCeq2 debug output

**NOT FOR CLINICAL USE**

## Reading a v2.4.5 trace

This section covers RBCeq2 v2.4.5 with database v2.5.2. The KEL examples were recorded on `ecae691`, which has the same source tree as the release tag. For a v2.4.4 log, go straight to the 15 archived examples below. [Wiki home](https://github.com/limcintyre/RBCeq2/wiki/Home) · [v2.4.5 input and output guide](https://github.com/limcintyre/RBCeq2/blob/v2.4.5/README.md) · [Archived v2.4.4 examples](#archived-v244-worked-examples)

Find the run UUID in the genotype TSV header and match it to the log. Check the genome build and options, especially `strict`, `no_filter` and `phased`. Search for `Sample: SAMPLE_ID BG Name: SYSTEM`. Read from that line through the underscore separator, then look for earlier warnings for the same sample and group. Some groups have no detailed block. The genotype and phenotype tables still give their reported results.

### Worked example — one missing KEL genotype in two modes

The synthetic sample `E2_no_call_diploid` has one GRCh38 record. At `chr7:142957921`, the REF is `G`, the ALT is `A`, and FILTER is `PASS`. Read the sample value `./.:30:99` against FORMAT `GT:DP:GQ`. The caller gave a depth of 30 and a genotype quality of 99 but left both GT slots missing. To reproduce the runs, save the VCF and use the commands below. [Synthetic KEL VCF](https://raw.githubusercontent.com/wiki/limcintyre/RBCeq2/assets/debug/E2_no_call_diploid.vcf)

```bash
rbceq2 --vcf E2_no_call_diploid.vcf --out kel_default --reference_genome GRCh38 --processes 1 --debug
rbceq2 --vcf E2_no_call_diploid.vcf --out kel_strict --reference_genome GRCh38 --processes 1 --debug --strict
```

| What to look for | Default | With `--strict` |
| --- | --- | --- |
| `Vars` | `7:142957921_G_A : c.578C>T : No_data` | `7:142957921_G_A : c.578C>T : No_data` |
| Candidate excluded | `KEL*01.01` under `no_call_at_defining_variant` | `KEL*01.01` under `no_call_at_defining_variant` |
| Reference pair | Retained by fallback | `KEL*02/KEL*02` excluded under `reference_fallback_blocked_by_no_data` |
| Reported genotype | `KEL*02/KEL*02` | `Undetermined/Undetermined` |
| Alphanumeric phenotype | `K-,k+` | `Undetermined` |
| Numeric phenotype | `KEL:-1,2` | `Undetermined` |

`Raw` lists `KEL*01.01` because the input represents its defining change. The missing GT removes that candidate in both runs. The reference allele `KEL*02` requires the reference base at the same position. Default mode falls back to the reference pair. Strict mode records a second exclusion because the input leaves that base uncalled. The run-wide no-call summary identifies the locus in one of one samples in both runs. Read the genotype table to see which result the sample received.

Download the two complete sample blocks and compare them side by side. Both keep the original timestamps. [Default KEL trace](https://raw.githubusercontent.com/wiki/limcintyre/RBCeq2/assets/debug/E2_KEL_default.txt) · [Strict KEL trace](https://raw.githubusercontent.com/wiki/limcintyre/RBCeq2/assets/debug/E2_KEL_strict.txt)

```bash
code --diff E2_KEL_default.txt E2_KEL_strict.txt
```

### Worked example — a gVCF block covering the same KEL site

In this two-sample GRCh38 gVCF, a single `PASS` row starts at `chr7:142957920`. Its `<NON_REF>` block ends at `142957921` inclusive, so it covers the KEL-defining base one position beyond the start. Both samples share the same row and FILTER. The field order is `GT:MIN_DP:GQ`. [Synthetic KEL gVCF](https://raw.githubusercontent.com/wiki/limcintyre/RBCeq2/assets/debug/kel-reference-block.g.vcf)

| Sample and field values | Default KEL genotype | Strict KEL genotype | Strict evidence |
| --- | --- | --- | --- |
| `WeakRef` · `0/0:3:30` | `KEL*02/KEL*02` | `KEL*02/KEL*02` | Reference was called. The minimum depth of 3 triggered a warning, and the log lists `7:142957921 depth=3 GQ=30`. |
| `NoCall` · `./.:0:.` | `KEL*02/KEL*02` | `Undetermined/Undetermined` | The block supplied an explicit no-call. The KEL block records `reference_fallback_blocked_by_no_data`. |

Every `KEL*02/KEL*02` result here has the phenotypes `K-,k+` and `KEL:-1,2`. Both strict phenotype cells for `NoCall` contain `Undetermined`. In the default run, the genotype table contains a KEL call for `NoCall` even though that log has **no sample/blood-group KEL block** for `NoCall`. Its `VCF/gVCF_block_target` line still records the projected `./.` at the KEL locus.

```bash
rbceq2 --vcf kel-reference-block.g.vcf --out block_default --reference_genome GRCh38 --debug
rbceq2 --vcf kel-reference-block.g.vcf --out block_strict --reference_genome GRCh38 --debug --strict
```

Compare the complete `WeakRef` blocks and look in the strict run log for the separate depth warning. The strict `NoCall` block shows the excluded pair. [WeakRef default trace](https://raw.githubusercontent.com/wiki/limcintyre/RBCeq2/assets/debug/WeakRef_KEL_default.txt) · [WeakRef strict trace](https://raw.githubusercontent.com/wiki/limcintyre/RBCeq2/assets/debug/WeakRef_KEL_strict.txt) · [NoCall strict trace](https://raw.githubusercontent.com/wiki/limcintyre/RBCeq2/assets/debug/NoCall_KEL_strict.txt)

```bash
code --diff WeakRef_KEL_default.txt WeakRef_KEL_strict.txt
```

### Follow the input evidence

| If the trace shows… | What to check in v2.4.5 |
| --- | --- |
| A missing or unexpected genotype | Read FORMAT on the actual row. GT must come first on rows used for inference. `0` denotes REF and positive indices identify ALTs in row order. Missing and partially missing ordinary GTs provide no usable genotype. A malformed called index can fail a sample. A shared FORMAT error can prevent a file from loading. |
| A phase-dependent exclusion | Confirm `--phased` in the header. Find PS by its FORMAT key and use the phased GT orientation within a shared chromosome and phase set. An unphased `0/1` gives no orientation even if PS has a value. |
| A reference result with no row at the exact locus | Look for a covering gVCF block. A retained reference block supplies the caller’s reference call at database loci within its interval. A missing block GT or a reference block rejected by FILTER leaves those loci uncalled. Without covering evidence, an omitted position can still receive a synthesized reference token in either mode. |
| A strict warning alongside a named genotype | Strict mode reports accepted reference from blocks with recorded depth or GQ below 5. For depth it uses MIN_DP when available, otherwise DP. It also warns about uncalled database loci that led to no refusal. Each warning gives a count for the sample and group. Search the debug log for `Weak reference blocks` or `Uncalled loci without a refusal` to see the loci. Both warnings leave the result in place. |
| A missing reference slot | Follow the named exclusion. Strict mode can replace the unsupported slot with `Undetermined` while retaining an independently supported allele. If any reported candidate has an unnamed slot, both phenotype tables include `Undetermined` alongside any phenotypes from fully named candidates. |
| A token in `Vars_unused` | The debug block can include reference tokens and uncalled evidence. With `--unused_variants`, the optional `PREFIX_unused_variants.tsv` lists called, unused variants at database positions, with coding annotation, zygosity and FILTER. It omits `_ref` and no-calls, works without `--debug` and can report variants for groups with no debug block. |
| A structural match | Read the `BIG VARIANT fuzzy matching map` to compare the input event with the database token. The default `--min_size` is 10 bp. Eligibility for this size-based matching alone does not establish that two events have the same sequence. |

For gVCF input, `<NON_REF>` and `<*>` stand for unspecified alternates. Search the log for `VCF/gVCF_block_source` and `VCF/gVCF_block_target` to trace a reference or missing block from its original interval to a database position. For a discarded reference block, `VCF/gVCF_block_reference_not_established` records the FILTER and the change to a missing GT. `--no_filter` bypasses FILTER-based exclusion, including on blocks. An explicit missing GT still supplies missing evidence in both modes.

### Reading RH annotations

In a supported long-read `--RH` run, read the coding annotation beside the genomic token for the selected build. For example, on GRCh38, `1:25420739_G_C` in RHCE maps to `c.48C>G`, and `1:25321953_TTTCTGG_T` in RHD maps to `c.1219_1224delTTCTGG`. A displayed `(None)` means this exact token lacks a coding annotation. Read its genotype state separately. [Build-specific transcript mappings](https://github.com/limcintyre/RBCeq2/blob/v2.4.5/src/rbceq2/core_logic/constants.py)

For `RHCE*02.10.01` and `RHCE*02.10.02`, database 2.5.2 places uncertain expression on RH2 (C) and records weak partial expression for RH5 (e). For RHD, the expressed DEL phenotype retains its alphanumeric label `D+el`. This expression label and a structural deletion token describe different observations. [RH phenotype correction](https://github.com/limcintyre/RBCeq2/commit/5fa34a9ae68326e6fa21ebd096e034f4d1df32f7)

## Archived v2.4.4 worked examples

Everything below describes v2.4.4 with database 2.5.1. The result strings, warning text and allele definitions in these examples come from those saved runs. Use the v2.4.5 section above for current behavior, particularly for explicit no-calls and phenotype output. [Original wiki revision](https://github.com/limcintyre/RBCeq2/wiki/Use-Debug-to-understand-the-output/aad8e730b22857af8cfda526c2488127a8296ad3)

Use `--debug` to follow a result from its variant evidence to the retained genotype and phenotype. This companion explains 15 worked examples, from a simple pair to phasing, exclusions, structural deletions and haploid encoding.

Start with the field and attribute references, then choose an example that matches your question. Each example includes the complete logged Raw allele definitions, the relevant variant evidence and the reasoning needed to follow the result. The companion text file preserves the entire original blocks.

## Contents

1. Read a debug log
2. Know the fields
3. Every printed allele attribute
4. Separate sequence states from missing evidence
5. A simple retained pair
6. A raw candidate fails FILTER
7. A no call can yield reference
8. All alleles are possible but not all combinations
9. A switch and a fuller allele
10. Phase resolves a second possibility
11. Incomplete phasing leaves ambiguity
12. Knops can coexist on one side
13. A matched heterozygous deletion
14. A homozygous deletion removes a token
15. One X chromosome slot
16. One gene copy with a null allele
17. One remaining reference gene copy
18. Keep the deletion and surviving allele
19. A contradiction makes the group unreadable
20. Use the exclusion names as an index
21. A practical review workflow
22. Sources and example provenance

<!-- page -->

# Read a debug log

`--debug` is the main tool for understanding an RBCeq2 result. It records the evidence available to allele inference, the initial candidates and named reasons for excluding candidates or pairs. Use it when a result is unexpected, several genotypes remain, or a reference call needs closer inspection.

```bash
rbceq2 --vcf sample.vcf.gz --out debug_run \
  --reference_genome GRCh38 --debug
```

Use the same analysis options as the run you are investigating. Adding `--debug` changes logging detail; adding `--phased`, `--no_filter` or `--RH` changes the analysis. A file named `merged.rephased` does not mean the run used `--phased`.

## Find the right run

Start at the log header. Check the program and database versions, reference build, input path, `phased` and `no_filter` values, and the run UUID. Match that UUID to the first-column header in the TSV. The log filename has the form `PREFIX_UUID_log.txt`.

Search for `Sample: SAMPLE_ID BG Name: SYSTEM`. The associated block ends at the underscore separator. Search for the sample's warnings elsewhere in the file too: some diagnostic messages precede the results block.

## Read in this order

1. **Results**: what did the program retain, and what remains ambiguous?
2. **Vars and unused evidence**: what sequence states, copy states and phase information were available?
3. **Raw**: what did the database require for the allele you expected?
4. **Filters applied**: which named rule removed that candidate or pair?
5. **Warnings and TSVs**: did the result fall back, become undetermined or fail at a larger scope?

The printed block is a summary assembled after inference. Results appear first for convenience; this is not the order in which the program made its decisions.

## What a debug block does not prove

The trace explains the program's reasoning from the supplied evidence. It does not establish mapping quality, measured full-gene coverage or serological truth. Some reference-only results may not have a detailed block. An absent block is not, on its own, proof of a failed sample.

<!-- page -->

# Know the fields

| Field | How to read it |
| --- | --- |
| `Genotypes` | Retained output strings. Multiple lines represent alternatives, not a probability ranking. |
| `Phenotypes` | Final numeric and alphanumeric possibilities after phenotype rules. They are not line-by-line assignments to the genotype list. |
| `Vars` | Defining tokens in the blood group's working evidence pool. States can reflect deletion or copy-context processing. |
| `Vars_phase` | Genotype orientation used for phase reasoning. `0/1` has no left/right orientation; `0\|1` does. |
| `Vars_phase_set` | Phase-set identifiers. Compare orientation only with a usable shared set on the same chromosome. |
| `Vars_unused` | Relevant tokens outside that pool, including synthesized reference-state evidence. This is a diagnostic list, not a list of discovered novel variants or a list of every excluded allele. |
| `Vars_unused_phase` and `Vars_unused_phase_set` | Stored GT and PS for unused tokens, before main-pool reference-phase adjustments. Values may already be recoded or synthesized. |
| `Vars_unused_FILTERs` | FILTER values associated with unused evidence. A reference token may say `not read - reference token`. |
| `Raw` | Initial candidate allele definitions. Presence here is not a final call. |
| `BIG VARIANT fuzzy matching map` | The database token and the VCF token selected as its approximate structural match. |
| `Filters applied` | Named exclusion records and some diagnostic candidate collections, including Knops `co_existing`. Read the label before treating an entry as rejected. |

**Status key:** ✓ Accepted means the allele appears in at least one retained genotype, including a Knops component. ✗ Rejected means it appears in none. These are guide annotations, not original log output. Where phase changes the status, both run-specific labels are shown.

## Read an allele definition

The next section defines every printed Allele attribute, including `weight_geno`, and distinguishes these definitions from sample-level Results.

**Two count traps.** A blank `Genotypes:` field can still show `Genotypes count: 1` because of the way the empty string is counted. FUT1 and FUT2 blocks include genotype information from both genes. Always read the actual strings, not just the count.

<!-- page -->

# Every printed allele attribute

An `Allele` block is a database candidate definition. These five attributes describe that candidate; they are not five independent measurements of the sample.

| Attribute | Meaning and how to use it |
| --- | --- |
| `genotype` | The candidate allele name, such as FUT2*01N.02. Search this exact name in Results and the exclusion records. Appearance in Raw means considered, not retained. |
| `defining_variants` | All listed sequence requirements for this allele. Each token includes chromosome, position and sequence change or structural label. A token ending `_ref` requires reference sequence at that position. Match every requirement to its state in Vars or unused evidence; then examine whether those requirements can occupy the same available copy. |
| `weight_geno` | Database priority used by genotype rules. Lower numbers take precedence where the applicable subtype, allele relationship and copy/phase conditions allow it. In the FUT2 example, 1 outranks 8, and both outrank 1000. It is not a probability, read count, genotype quality, antigen strength or automatic instruction to retain only the lowest number (which relates to the first truncating mutation). |
| `phenotype` | The allele's database phenotype, printed as numeric notation `or` alphanumeric notation. The word `or` separates representations of this same allele; it does not identify two competing alleles. A dot means that representation is unavailable. The final sample phenotype is calculated from retained combinations and system-specific rules. |
| `reference` | Whether this is the database's designated reference allele: `True` or `False`. It is not the GT value and does not establish full-gene coverage. A candidate marked False can require `_ref` tokens; a reference allele can have explicit variant requirements relative to the genome assembly. |

## Read a printed pair

`Pair(Genotype: A/B Phenotype: numeric ... alphanumeric: ...)` describes the two candidate components. Its component phenotype strings are not the final combined phenotype. A pair below an exclusion name was rejected for that named reason; consult Results for what survived. The Knops `co_existing` collection is an intermediate candidate list and must be interpreted separately.

<!-- page -->

# Separate sequence states from missing evidence

A typical variant line contains three fields:

```text
1:207322436_G_T : c.155G>T : Heterozygous
```

They are the genomic token, a coding/transcript label where available, and the state used in the pool. The build is given in the run header. Coding labels explain a genomic token; `(None)` in the middle column means no coding label was supplied by that display mapping. It does not mean a no-call.

| State or marker | Meaning |
| --- | --- |
| `Heterozygous` | The token is available on one of two relevant copies in the ordinary diploid context. |
| `Homozygous` | The token is present across the relevant copy context. Do not infer the original raw GT solely from this label. |
| `Hemizygous` | One remaining locus copy carrying the token, from the supported chromosome/gene copy context or deletion adjustment. |
| `No_data` | No usable call for the defining token. It is not a measured reference state. |
| `No_copies` | The position lies in the modeled homozygous deletion context; a token there cannot supply an allele copy. |
| `_ref` in a token | Reference sequence required at that genomic position. A non-reference blood group allele can require such a token. |
| `synthesised_hom_ref` | An internal reference assumption, not a genotype emitted by the input caller. |
| `-` as genotype slot | No second chromosome slot in the inferred single-chromosome context. |
| `Novel_gene_deletion` | Inferred missing gene copy without an unambiguous database absence subtype. It does not prove a novel deletion. |
| `Undetermined` | An allele slot could not be named. This is not a claim that a gene or chromosome is absent. |

## Follow one candidate through the trace

Find its Raw definition. Locate every required token in `Vars` or `Vars_unused`. Check the state and, where relevant, FILTER and phase. Then find its name under the exclusion records. A candidate can satisfy an early representation check but fail later because its evidence is uncalled, excluded, on incompatible chromosome sides or consumed by a more complete allele definition.

`No filters were applied` means no non-empty named exclusion was printed in that block. It does not mean the input skipped all checks, passed sequencing QC or had every locus measured.

<!-- page -->

# A simple retained pair

**Example 01**

Recorded cohort example | HG02771.merged.rephased | CROM | Source A, lines 58-108

Start with a trace where the result is easy to follow. One heterozygous change supports CROM*01.03 and the reference-state requirement is available on both copies.

```text
#Results:
Genotypes count: 1
Genotypes: CROM*01/CROM*01.03
Phenotypes (numeric): CROM:1,2,3
Phenotypes (alphanumeric): Tc(a+b+),Cr(a+)
```

## Variant and phase evidence

All nonempty Data fields from the selected block are shown here. Empty phase and unused-evidence fields are omitted. These are processed evidence states, not a replacement for the source VCF.

```text
Vars:
1:207322436_G_T : c.155G>T : Heterozygous
1:207331122_ref : c.679G : Homozygous
```

## Complete Raw allele definitions

These are all Raw candidates printed in the source block, including candidates later excluded. Every printed attribute is retained. The tick/cross labels are guide annotations; the definition text otherwise differs only in whitespace and wrapping.

```text
Allele ✓ Accepted
 genotype: CROM*01
 defining_variants:
		1:207331122_ref
 weight_geno: 1000
 phenotype: CROM:1 or Cr(a+)
 reference: True
```

```text
Allele ✓ Accepted
 genotype: CROM*01.03
 defining_variants:
		1:207322436_G_T
		1:207331122_ref
 weight_geno: 1000
 phenotype: CROM:3 or Tc(b+)
 reference: False
```


## Connect evidence to the answer

The Raw entry for CROM*01 needs `1:207331122_ref`. CROM*01.03 needs that same state plus `1:207322436_G_T`. The latter is heterozygous, so it does not justify CROM*01.03 on both chromosomes. The retained pair uses it once.

The log reports `No filters were applied`. There is no rejected pair to investigate here: the candidate and pairing stages already produced the retained combination.

## Follow the candidate combinations

Follow the two definitions token by token. CROM*01 needs only c.679G, represented by 1:207331122_ref; CROM*01.03 needs that same reference state plus c.155G>T. The reference state is homozygous, so it can support both sides. The c.155G>T change is heterozygous, so only one side needs the longer CROM*01.03 definition. This gives CROM*01/CROM*01.03.

Both candidates have weight_geno 1000, so this is not a contest decided by unequal weights. The decisive difference is the additional heterozygous defining change. The Raw phenotype is attached to an individual allele; the combined Tc(a+b+),Cr(a+) result is the sample-level phenotype after system-specific phenotype processing.

**Reading habit:** distinguish the reference sequence token shared by both candidates from the reference allele name in the result.

<!-- page -->

# A raw candidate fails FILTER

**Example 02**

Recorded cohort example | HG00315.merged.rephased | KEL | Source B, lines 1024-1093

The expected candidate is KEL*02.25. It appears in Raw, but the final result is KEL*01.01/KEL*02.

```text
#Results:
Genotypes count: 1
Genotypes: KEL*01.01/KEL*02
Phenotypes (numeric): KEL:1,2
Phenotypes (alphanumeric): K+,k+
```
## Variant and phase evidence

All nonempty Data fields from the selected block are shown here. Empty phase and unused-evidence fields are omitted. These are processed evidence states, not a replacement for the source VCF.

```text
Vars:
7:142957921_G_A : c.578C>T : Heterozygous
7:142957921_ref : c.578C : Heterozygous
Vars_phase:
7:142957921_G_A : c.578C>T : 1|0
7:142957921_ref : c.578C : 0|1
Vars_phase_set:
7:142957921_G_A : c.578C>T : 142830168
7:142957921_ref : c.578C : 142830168
Vars_unused:
7:142954365_C_T : c.743G>A : Heterozygous
Vars_unused_phase:
7:142954365_C_T : c.743G>A : 1|0
Vars_unused_phase_set:
7:142954365_C_T : c.743G>A : 142830168
Vars_unused_FILTERs:
7:142954365_C_T : LowQual
```

## Complete Raw allele definitions

These are all Raw candidates printed in the source block, including candidates later excluded. Every printed attribute is retained. The tick/cross labels are guide annotations; the definition text otherwise differs only in whitespace and wrapping.

```text
Allele ✓ Accepted
 genotype: KEL*01.01
 defining_variants:
		7:142957921_G_A
 weight_geno: 1000
 phenotype: KEL:1,-2 or K+,k-
 reference: False
```

```text
Allele ✓ Accepted
 genotype: KEL*02
 defining_variants:
		7:142957921_ref
 weight_geno: 1000
 phenotype: KEL:-1,2 or K-,k+
 reference: True
```

```text
Allele ✗ Rejected
 genotype: KEL*02.25
 defining_variants:
		7:142954365_C_T
		7:142957921_ref
 weight_geno: 1000
 phenotype: KEL:-1,2,25,-28 or K-,k+,VLAN+,VONG-
 reference: False
```


## Find the missing evidence

The defining c.743G>A change is visible and even phased. Its `LowQual` label, however, excludes the dependent allele. The named record identifies that allele directly:

```text
FILTER_not_PASS: Allele
 genotype: KEL*02.25
 defining_variants:
		7:142954365_C_T
		7:142957921_ref
```
Raw means the definition was considered; it does not mean the defining evidence survived. The surviving switch at c.578C>T supports the retained KEL combination. Phasing does not override a FILTER exclusion.

## Follow the candidate combinations

KEL*01.01 requires c.578C>T, while KEL*02 requires the reference state c.578C. Both are heterozygous and occupy opposite sides of the same phase set. KEL*02.25 additionally requires c.743G>A. All three weights are 1000: weight cannot account for the removal of KEL*02.25; the explicit LowQual label and FILTER_not_PASS record do.

The unused phase fields also show c.743G>A as 1|0, while the c.578C reference requirement is 0|1 in the same phase set. Thus phase does not rescue this definition. The recorded reason identifies the FILTER exclusion; it should not be read as a claim that no other constraint could have rejected the same candidate.

**Reading habit:** check `Vars_unused_FILTERs` before concluding that an allele was missed. The legacy reason name `FILTER_not_PASS` is broader shorthand: current filtering uses the label classification described in the main guide, not a literal PASS-only rule.

<!-- page -->

# A no call can yield reference

**Example 03**

Recorded cohort example | HG00102 | FY | Source C, lines 99-158

```text
#Results:
Genotypes count: 1
Genotypes: FY*01/FY*01
Phenotypes (numeric): FY:1,-2
Phenotypes (alphanumeric): Fy(a+b-)
```

## Variant and phase evidence

All nonempty Data fields from the selected block are shown here. Empty phase and unused-evidence fields are omitted. These are processed evidence states, not a replacement for the source VCF.

```text
Vars:
1:159174683_T_C : c.-67T>C : No_data
1:159175354_ref : c.125G : Homozygous
```

## Complete Raw allele definitions

These are all Raw candidates printed in the source block, including candidates later excluded. Every printed attribute is retained. The tick/cross labels are guide annotations; the definition text otherwise differs only in whitespace and wrapping.

```text
Allele ✓ Accepted
 genotype: FY*01
 defining_variants:
		1:159175354_ref
 weight_geno: 1000
 phenotype: FY:1,-2 or Fy(a+),Fy(b-)
 reference: True
```

```text
Allele ✗ Rejected
 genotype: FY*01N.01
 defining_variants:
		1:159174683_T_C
		1:159175354_ref
 weight_geno: 7
 phenotype: FY:-1,-2,-3,-5,-6 or Fy(a-),Fy(b-),Fy3-,Fy5-,Fy6-
 reference: False
```


## Why the null candidate disappears

FY*01N.01 requires c.-67T>C (`1:159174683_T_C`, GRCh37) plus `1:159175354_ref`. The c.-67T>C token is `No_data`, so the allele cannot be confirmed.

```text
no_call_at_defining_variant: Allele
 genotype: FY*01N.01
 defining_variants:
		1:159174683_T_C
		1:159175354_ref
```
FY*01/FY*01 is the resulting reference fallback. It does not demonstrate that `1:159174683` was measured and found to lack c.-67T>C.

## Check whether the problem is widespread

The end-of-run summary reports c.-67T>C (`1:159174683_T_C`) uncalled in **2,141 of 2,318 samples (92.4%)** in this saved run. That makes this a cohort-level input concern, not merely an unusual result in HG00102. The exact warning is included with the full trace.

## Follow the candidate combinations

FY*01 and FY*01N.01 share the c.125G reference requirement. The difference is c.-67T>C: the null definition needs it and the reference definition does not. c.125G is homozygous, but c.-67T>C is No_data. A token appearing in a definition and in Vars is insufficient when its state is uncalled.

FY*01N.01 has weight 7 versus 1000 for FY*01, but a higher-priority definition still needs usable evidence. The no_call_at_defining_variant exclusion removes the null before it can establish the answer. The surviving FY*01/FY*01 call therefore describes the program's fallback, not a measured reference state at `1:159174683` on both chromosomes.

**Reading habit:** follow `No_data` to `no_call_at_defining_variant`, then inspect the run summary. Do not turn missing evidence into a confident reference interpretation.

<!-- page -->

# All alleles are possible but not all combinations

**Example 04**

Recorded cohort example | HG02771.merged.rephased | FUT2 | Source A, lines 674-743

Three FUT2 changes are heterozygous. Their database priorities are 1000 for FUT2*01.03.01, 1 for FUT2*01N.02 and 8 for FUT2*01N.16.

```text
#Results:
Genotypes count: 4
Genotypes: FUT2*01.03.01/FUT2*01N.02
FUT2*01N.02/FUT2*01N.16
FUT2*01/FUT2*01N.02
FUT1*01/FUT1*01
Phenotypes (numeric):
Phenotypes (alphanumeric): Se+
Se-
```
## Variant and phase evidence

All nonempty Data fields from the selected block are shown here. Empty phase and unused-evidence fields are omitted. These are processed evidence states, not a replacement for the source VCF.

```text
Vars:
19:48703029_A_G : c.73A>G : Heterozygous
19:48703417_G_A : c.461G>A : Heterozygous
19:48703728_G_A : c.772G>A : Heterozygous
```

## Complete Raw allele definitions

These are all Raw candidates printed in the source block, including candidates later excluded. Every printed attribute is retained. The tick/cross labels are guide annotations; the definition text otherwise differs only in whitespace and wrapping.

```text
Allele ✓ Accepted
 genotype: FUT2*01.03.01
 defining_variants:
		19:48703029_A_G
 weight_geno: 1000
 phenotype: . or Se+
 reference: False
```

```text
Allele ✓ Accepted
 genotype: FUT2*01N.02
 defining_variants:
		19:48703417_G_A
 weight_geno: 1
 phenotype: . or Se-
 reference: False
```

```text
Allele ✓ Accepted
 genotype: FUT2*01N.16
 defining_variants:
		19:48703728_G_A
 weight_geno: 8
 phenotype: . or Se-
 reference: False
```

FUT2*01 appears as a reference partner in Results and exclusions but has no separate Raw block in this trace. No replacement definition or unlogged weight has been invented. The FUT1 result is copied into this output cell by linked-system processing; it is not a fourth FUT2 definition.


## Why these pairs were excluded

```text
cant_pair_with_ref_cuz_trumped: Pair(Genotype: FUT2*01/FUT2*01N.16 Phenotype: numeric ./. alphanumeric: Se+/Se-) #
```

```text
filter_HET_pairs_by_weight: Pair(Genotype: FUT2*01.03.01/FUT2*01N.16 Phenotype: numeric ./. alphanumeric: Se+/Se-) #
```
Pairing reference with FUT2*01N.16 would put the alternative changes together on the other chromosome. In that arrangement, the higher-priority FUT2*01N.02 takes precedence. Pairing FUT2*01.03.01 with FUT2*01N.16 similarly leaves the priority-1 null unexplained by the proposed combination.

FUT2*01N.16 is not banned everywhere: it remains as the partner of FUT2*01N.02. The rule concerns the pair and possible arrangement. Se+ and Se- remain possible across the surviving FUT2 genotypes.

## Follow the candidate combinations

Read each one-variant definition alongside its weight: c.73A>G defines FUT2*01.03.01 (1000; Se+), c.461G>A defines FUT2*01N.02 (1; Se-), and c.772G>A defines FUT2*01N.16 (8; Se-). Each change is heterozygous and the phase fields are empty. The three variant records do not mean three chromosome copies: several changes may occupy the same copy. FUT2*01 occurs in the pair and result records but has no separate Raw definition in this block; its Se+ phenotype is visible in the pair records.

Work through all three exclusions. Reference/FUT2*01.03.01 omits both observed null-defining changes and is listed under cant_not_include_null. Reference/FUT2*01N.16 would group the alternative changes on the non-reference side, where the weight-1 FUT2*01N.02 takes precedence over weight 8. FUT2*01.03.01/FUT2*01N.16 likewise cannot leave that higher-priority null unrepresented. Conversely, FUT2*01N.02/FUT2*01N.16 can retain the two null labels on opposite sides. This is why all three retained FUT2 pairs include FUT2*01N.02, but FUT2*01N.16 is not removed from every result. The weights govern applicable allele relationships; they are neither probabilities nor scores to add across a pair.

**Reading habit:** the displayed count of four includes `FUT1*01/FUT1*01`, copied into this block by the linked FUT1/FUT2 processing. There are three FUT2 alternatives here, not four.

<!-- page -->

# A switch and a fuller allele

**Example 05**

Recorded cohort example | HG00315.merged.rephased | JK | Source A, lines 3563-3681

The same trace can explain exclusions for different reasons. Here, the antithetical switch and the relationship between shorter and fuller definitions both matter.

## Retained results

```text
#Results:
Genotypes count: 4
Genotypes: JK*01W.06/JK*02
JK*01W.06/JK*02N.06
JK*01/JK*02N.06
JK*01/JK*02W.03
Phenotypes (numeric): JK:1,-2,3
JK:1,2w
JK:1w,-2,3
JK:1w,2
Phenotypes (alphanumeric): Jk(a+b+w)
Jk(a+b-),Jk3+
Jk(a+wb+)
Jk(a+wb-),Jk3+
```
## Variant and phase evidence

All nonempty Data fields from the selected block are shown here. Empty phase and unused-evidence fields are omitted. These are processed evidence states, not a replacement for the source VCF.

```text
Vars:
18:45730450_G_A : c.130G>A : Heterozygous
18:45736573_A_G : c.588A>G : Homozygous
18:45739554_G_A : c.838G>A : Heterozygous
18:45739554_ref : c.838G : Heterozygous
18:45739587_T_C : c.871T>C : Heterozygous
```

## Complete Raw allele definitions

These are all Raw candidates printed in the source block, including candidates later excluded. Every printed attribute is retained. The tick/cross labels are guide annotations; the definition text otherwise differs only in whitespace and wrapping.

```text
Allele ✓ Accepted
 genotype: JK*01
 defining_variants:
		18:45739554_ref
 weight_geno: 1000
 phenotype: JK:1,-2 or Jk(a+),Jk(b-)
 reference: True
```

```text
Allele ✗ Rejected
 genotype: JK*01W.01
 defining_variants:
		18:45730450_G_A
		18:45739554_ref
 weight_geno: 1000
 phenotype: JK:1w,-2 or Jk(a+w),Jk(b-)
 reference: False
```

```text
Allele ✓ Accepted
 genotype: JK*01W.06
 defining_variants:
		18:45730450_G_A
		18:45736573_A_G
		18:45739554_ref
 weight_geno: 1000
 phenotype: JK:1w,-2 or Jk(a+w),Jk(b-)
 reference: False
```

```text
Allele ✓ Accepted
 genotype: JK*02
 defining_variants:
		18:45739554_G_A
 weight_geno: 1000
 phenotype: JK:-1,2 or Jk(a-),Jk(b+)
 reference: False
```

```text
Allele ✓ Accepted
 genotype: JK*02N.06
 defining_variants:
		18:45739554_G_A
		18:45739587_T_C
 weight_geno: 13
 phenotype: JK:-1,-2,-3 or Jk(a-),Jk(b-),Jk3-
 reference: False
```

```text
Allele ✓ Accepted
 genotype: JK*02W.03
 defining_variants:
		18:45730450_G_A
		18:45736573_A_G
		18:45739554_G_A
 weight_geno: 1000
 phenotype: JK:-1,2w or Jk(a-),Jk(b+w)
 reference: False
```

```text
Allele ✗ Rejected
 genotype: JK*02W.04
 defining_variants:
		18:45730450_G_A
		18:45739554_G_A
 weight_geno: 1000
 phenotype: JK:-1,2w or Jk(a-),Jk(b+w)
 reference: False
```


## First check the subtype switch

Both the c.838G>A token and its reference state are heterozygous. The pair must fit one JK*01 background and one JK*02 background. This removes a pair using two JK*01 backgrounds:

```text
filter_pairs_on_antithetical_zygosity: Pair(Genotype: JK*01/JK*01W.01 Phenotype: numeric JK:1,-2/JK:1w,-2 alphanumeric: Jk(a+),Jk(b-)/Jk(a+w),Jk(b-)) #
```
## Then check the extra homozygous change

JK*01W.01 requires c.130G>A plus the switch reference state. JK*01W.06 adds c.588A>G. Because that added change is homozygous, it cannot be moved exclusively to the opposite chromosome to preserve the shorter JK*01W.01 definition. The same relationship applies to the JK*02W.04/JK*02W.03 definitions.

```text
filter_impossible_alleles: Pair(Genotype: JK*01/JK*02W.04 Phenotype: numeric JK:1,-2/JK:-1,2w alphanumeric: Jk(a+),Jk(b-)/Jk(a-),Jk(b+w)) #
Pair(Genotype: JK*01W.01/JK*02 Phenotype: numeric JK:1w,-2/JK:-1,2 alphanumeric: Jk(a+w),Jk(b-)/Jk(a-),Jk(b+)) #
```
Four genotypes remain in Results because other heterozygous variants are unphased in this run.

## Follow the candidate combinations

Build the definition families around the c.838 switch. JK*01 needs c.838G; JK*01W.01 adds c.130G>A; JK*01W.06 adds both c.130G>A and c.588A>G. On the c.838G>A background, JK*02 is the base definition, JK*02W.04 adds c.130G>A, JK*02W.03 adds c.130G>A plus c.588A>G, and JK*02N.06 adds c.871T>C. All have weight 1000 except JK*02N.06, which has weight 13. The distinction between the short and long weak definitions is therefore not an unequal-weight decision.

Test a proposed pair against these requirements. JK*01/JK*01W.06 asks for two copies of the c.838G reference state, but only one is available, explaining the antithetical exclusion. JK*01W.01/JK*02 has the correct switch backgrounds, yet its shorter weak label cannot avoid c.588A>G: that extra defining change is homozygous and therefore also occurs on the side carrying c.130G>A. The corresponding fuller weak definition is JK*01W.06. The same reasoning replaces JK*02W.04 with JK*02W.03 on the other switch background. Plain JK*01/JK*02 is separately excluded under cant_pair_with_ref_cuz_SNPs_must_be_on_other_side. The surviving alternatives reflect unresolved placement of the heterozygous changes; they are not an ordering by weight.

**Reading habit:** do not summarize every rejection as "the allele is impossible." Identify whether the failing constraint is the subtype switch, the fuller definition, or a particular chromosome arrangement.

<!-- page -->

# Phase resolves a second possibility

**Example 06**

Recorded cohort example | HG02585.merged.rephased | DO | Source A, lines 51587-51649

Recorded cohort example | HG02585.merged.rephased | DO | Source B, lines 53482-53546

This comparison uses the same sample and blood group in the saved unphased and phased runs. Both runs used the same input directory, build and FILTER setting.

## Variant and phase evidence

All nonempty Data fields from the selected block are shown here. Empty phase and unused-evidence fields are omitted. These are processed evidence states, not a replacement for the source VCF.

**HG02585.merged.rephased in public_truth_17_unphased**

```text
Vars:
12:14840505_C_T : c.793G>A : Heterozygous
12:14840505_ref : c.793G : Heterozygous
12:14840948_G_A : c.350C>T : Heterozygous
```

**HG02585.merged.rephased in public_truth_17_phased**

```text
Vars:
12:14840505_C_T : c.793G>A : Heterozygous
12:14840505_ref : c.793G : Heterozygous
12:14840948_G_A : c.350C>T : Heterozygous
Vars_phase:
12:14840505_C_T : c.793G>A : 0|1
12:14840505_ref : c.793G : 1|0
12:14840948_G_A : c.350C>T : 0|1
Vars_phase_set:
12:14840505_C_T : c.793G>A : 14778100
12:14840505_ref : c.793G : 14778100
12:14840948_G_A : c.350C>T : 14778100
```

## Complete Raw allele definitions

These are all Raw candidates printed in the source block, including candidates later excluded. Every printed attribute is retained. The tick/cross labels are guide annotations; the definition text otherwise differs only in whitespace and wrapping.

**Definitions for HG02585.merged.rephased**

```text
Allele ✓ Accepted (unphased) / ✗ Rejected (phased)
 genotype: DO*01
 defining_variants:
		12:14840505_C_T
 weight_geno: 1000
 phenotype: DO:1,-2 or Do(a+),Do(b-)
 reference: False
```

```text
Allele ✓ Accepted
 genotype: DO*01.-05
 defining_variants:
		12:14840505_C_T
		12:14840948_G_A
 weight_geno: 1000
 phenotype: DO:1,-2,-5 or Do(a+),Do(b-),Jo(a-)
 reference: False
```

```text
Allele ✓ Accepted
 genotype: DO*02
 defining_variants:
		12:14840505_ref
 weight_geno: 1000
 phenotype: DO:-1,2 or Do(a-),Do(b+)
 reference: True
```

The phased and unphased blocks print the same Raw definitions; they are shown once here.


## Without phase information

```text
#Results:
Genotypes count: 2
Genotypes: DO*01/DO*02
DO*01.-05/DO*02
Phenotypes (numeric): DO:1,2
DO:1,2,5
Phenotypes (alphanumeric): Do(a+b+)
Do(a+b+),Jo(a+)
```
## With phase information

```text
#Results:
Genotypes count: 1
Genotypes: DO*01.-05/DO*02
Phenotypes (numeric): DO:1,2,5
Phenotypes (alphanumeric): Do(a+b+),Jo(a+)
```

Both ALT tokens have orientation `0|1` in phase set `14778100`: the two changes are together. DO*01.-05 is the fuller definition that uses both. The phased run removes DO*01/DO*02 under `filter_impossible_alleles_phased` and retains DO*01.-05/DO*02.

## Follow the candidate combinations

The three Raw definitions are identical in the phased and unphased traces. DO*01 needs c.793G>A, DO*01.-05 needs c.793G>A plus c.350C>T, and DO*02 needs the c.793G reference state; all weights are 1000. Unphased heterozygous calls leave it uncertain whether c.350C>T shares the DO*01 background, so both the short and longer labels remain possible.

In the phased trace both changes are 0|1 in phase set 14778100, while the switch reference state is 1|0. The right-hand copy therefore carries the complete DO*01.-05 definition and the left-hand copy supports DO*02. filter_impossible_alleles_phased removes DO*01/DO*02 because the shorter DO*01 label no longer describes that established arrangement. DO*01.-05's Raw Jo(a-) annotation belongs to one allele; the reported pair phenotype Jo(a+) must be read from Results rather than copied from that single Raw entry.

**Reading habit:** explain the change in terms of the shared phase set and orientation. The word `rephased` in the sample filename is not the evidence; the recorded run option and phase fields are.

<!-- page -->

# Incomplete phasing leaves ambiguity

**Example 07**

Recorded cohort example | HG03729.merged.rephased | JK | Source B, lines 20169-20311

This incompletely phased input resolves one side as JK*01W.06 but leaves two possible second alleles.

```text
#Results:
Genotypes count: 2
Genotypes: JK*01W.06/JK*02
JK*01W.06/JK*02N.26
Phenotypes (numeric): JK:1w,-2,3
JK:1w,2
Phenotypes (alphanumeric): Jk(a+wb+)
Jk(a+wb-),Jk3+
```
## Variant and phase evidence

All nonempty Data fields from the selected block are shown here. Empty phase and unused-evidence fields are omitted. These are processed evidence states, not a replacement for the source VCF.

```text
Vars:
18:45730450_G_A : c.130G>A : Heterozygous
18:45736573_A_G : c.588A>G : Homozygous
18:45736651_A_C : c.663+3A>C : Heterozygous
18:45739554_G_A : c.838G>A : Heterozygous
18:45739554_ref : c.838G : Heterozygous
Vars_phase:
18:45730450_G_A : c.130G>A : 0|1
18:45736573_A_G : c.588A>G : 1/1
18:45736651_A_C : c.663+3A>C : 0/1
18:45739554_G_A : c.838G>A : 1|0
18:45739554_ref : c.838G : 0|1
Vars_phase_set:
18:45730450_G_A : c.130G>A : 45645622
18:45736573_A_G : c.588A>G : .
18:45736651_A_C : c.663+3A>C : 45675712
18:45739554_G_A : c.838G>A : 45645622
18:45739554_ref : c.838G : 45645622
Vars_unused:
18:45731053_CG_C : (None) : Heterozygous
Vars_unused_phase:
18:45731053_CG_C : (None) : 1|0
Vars_unused_phase_set:
18:45731053_CG_C : (None) : 45645622
Vars_unused_FILTERs:
18:45731053_CG_C : PASS
```

## Complete Raw allele definitions

These are all Raw candidates printed in the source block, including candidates later excluded. Every printed attribute is retained. The tick/cross labels are guide annotations; the definition text otherwise differs only in whitespace and wrapping.

```text
Allele ✗ Rejected
 genotype: JK*01
 defining_variants:
		18:45739554_ref
 weight_geno: 1000
 phenotype: JK:1,-2 or Jk(a+),Jk(b-)
 reference: True
```

```text
Allele ✗ Rejected
 genotype: JK*01W.01
 defining_variants:
		18:45730450_G_A
		18:45739554_ref
 weight_geno: 1000
 phenotype: JK:1w,-2 or Jk(a+w),Jk(b-)
 reference: False
```

```text
Allele ✓ Accepted
 genotype: JK*01W.06
 defining_variants:
		18:45730450_G_A
		18:45736573_A_G
		18:45739554_ref
 weight_geno: 1000
 phenotype: JK:1w,-2 or Jk(a+w),Jk(b-)
 reference: False
```

```text
Allele ✓ Accepted
 genotype: JK*02
 defining_variants:
		18:45739554_G_A
 weight_geno: 1000
 phenotype: JK:-1,2 or Jk(a-),Jk(b+)
 reference: False
```

```text
Allele ✓ Accepted
 genotype: JK*02N.26
 defining_variants:
		18:45736573_A_G
		18:45736651_A_C
		18:45739554_G_A
 weight_geno: 13
 phenotype: JK:-1,-2,-3 or Jk(a-),Jk(b-),Jk3-
 reference: False
```

```text
Allele ✗ Rejected
 genotype: JK*02W.03
 defining_variants:
		18:45730450_G_A
		18:45736573_A_G
		18:45739554_G_A
 weight_geno: 1000
 phenotype: JK:-1,2w or Jk(a-),Jk(b+w)
 reference: False
```

```text
Allele ✗ Rejected
 genotype: JK*02W.04
 defining_variants:
		18:45730450_G_A
		18:45739554_G_A
 weight_geno: 1000
 phenotype: JK:-1,2w or Jk(a-),Jk(b+w)
 reference: False
```


## Inspect the unresolved defining change

The c.663+3A>C change needed for JK*02N.26 has GT `0/1`. A PS value is printed beside it, but the slash gives no left/right orientation. It also carries a different PS from the well-phased switch and c.130G>A. These fields do not establish which relevant chromosome carries that change.

The second allele therefore remains JK*02 or JK*02N.26 in this recorded analysis. The different phenotype possibilities reflect the incomplete phasing of the defining variant.

## Follow the candidate combinations

Two separate questions are resolved differently here. c.130G>A and the c.838G reference state are both 0|1 in phase set 45645622, and c.588A>G is homozygous. Together they establish the three requirements of JK*01W.06 on that side. JK*02W.03 and JK*02W.04 instead need c.130G>A together with c.838G>A, which is 1|0 in the same phase set. Their requirements fall on opposite sides, accounting for their remove_unphased records despite that broad reason name.

The unresolved definition is JK*02N.26: c.588A>G plus c.663+3A>C plus c.838G>A, with weight 13 and a null phenotype. Its c.663+3A>C is 0/1, so the displayed phase-set value cannot place it on the c.838G>A side. JK*02 (weight 1000) and JK*02N.26 consequently remain alternatives for that side; the lower weight does not manufacture missing phase evidence. The PASS-labelled unused indel is not a requirement of any displayed Raw definition and should not be substituted for the required splice-region token.

**Reading habit:** a phase-set number does not turn `0/1` into `0|1`. Read both fields and retain uncertainty when the evidence cannot resolve it.

<!-- page -->

# Knops can coexist on one side

**Example 08**

Recorded cohort example | HG03722.merged.rephased | KN | Source A, lines 15225-15304

Two heterozygous changes can be together on one chromosome or on opposite chromosomes when phase is not used. Knops reports these arrangements explicitly.

```text
#Results:
Genotypes count: 2
Genotypes: KN*01.10/KN*01.12
KN*01/KN*01.10+KN*01.12
Phenotypes (numeric): KN:1,-2,3,4,5,-6,-7,8,9,10,11,12,13
Phenotypes (alphanumeric): Kn(a+b-),McC(a+b-),Sl1+,Yk(a+),Vil-,Sl3+,KCAM+,KDAS+,DACY+,YCAD+,KNMB+
```

## Variant and phase evidence

All nonempty Data fields from the selected block are shown here. Empty phase and unused-evidence fields are omitted. These are processed evidence states, not a replacement for the source VCF.

```text
Vars:
1:207580276_A_G : c.3623A>G : Heterozygous
1:207609424_ref : c.4681G : Homozygous
1:207609571_A_T : c.4828A>T : Homozygous
1:207609586_A_G : c.4843A>G : Heterozygous
```

## Complete Raw allele definitions

These are all Raw candidates printed in the source block, including candidates later excluded. Every printed attribute is retained. The tick/cross labels are guide annotations; the definition text otherwise differs only in whitespace and wrapping.

```text
Allele ✓ Accepted
 genotype: KN*01
 defining_variants:
		1:207609424_ref
		1:207609571_A_T
 weight_geno: 1000
 phenotype: KN:1,-2 or Kn(a+),Kn(b-)
 reference: True
```

```text
Allele ✓ Accepted
 genotype: KN*01.10
 defining_variants:
		1:207609571_A_T
		1:207609586_A_G
 weight_geno: 1000
 phenotype: KN:1,-2,-9,10 or Kn(a+),Kn(b-),KCAM-,KDAS+
 reference: False
```

```text
Allele ✓ Accepted
 genotype: KN*01.12
 defining_variants:
		1:207580276_A_G
		1:207609571_A_T
 weight_geno: 1000
 phenotype: KN:1,-2,-11,12 or Kn(a+),Kn(b-),DACY-,YCAD+
 reference: False
```


## Read the separators

`KN*01.10/KN*01.12` puts the components on opposite sides. `KN*01/KN*01.10+KN*01.12` puts both on the same side and reference on the other. The plus sign joins coexisting components; it does not separate alternative results.

Both arrangements yield the one phenotype printed here. Results need not have equal numbers of genotypes and phenotypes.

## Do not mistake a candidate collection for exclusions

The `co_existing` collection below Filters applied includes intermediate candidates, duplicates and temporary phenotype words such as `numeric` and `alpha`. It is not the final answer and not every item in that collection is an exclusion.

`filter_co_existing_subsets` removes incomplete reference/one-component answers, including KN*01/KN*01.10 and KN*01/KN*01.12, which leave the other observed component unexplained.

## Follow the candidate combinations

All three definitions contain c.4828A>T, which is homozygous and can support both sides. KN*01 additionally requires the homozygous c.4681G reference state. KN*01.10 is distinguished by heterozygous c.4843A>G, and KN*01.12 by heterozygous c.3623A>G. All weights are 1000. These two distinct one-copy changes can be assigned in trans, one to each side, or in cis, both on one side; neither assignment requires duplicating a heterozygous change.

A reference/KN*01.10 answer fails to represent c.3623A>G, while reference/KN*01.12 fails to represent c.4843A>G. Those are exactly the incomplete pairs named by filter_co_existing_subsets. The combined cis answer supplies both components with a plus sign on one side. This special coexistence representation matters: replacing the plus sign with a slash would change the chromosome arrangement.

**Reading habit:** use Results to identify retained combinations; use each named collection for its specific purpose.

<!-- page -->

# A matched heterozygous deletion

**Example 09**

Recorded cohort example | HG00149.merged.rephased | RHD | Source A, lines 31285-31338

This RHD result is supported by an actual structural record. It is different from a missing-copy label inferred solely from GT ploidy.

```text
#Results:
Genotypes count: 1
Genotypes: RHD*01/RHD*01N.01
Phenotypes (numeric): RH:1
Phenotypes (alphanumeric): D+
```


```text
BIG VARIANT fuzzy matching map:
	Database_variant: 1:25272547_DEL_59419
	VCF_variant: 1:25268025_del_61kb
```
## Variant and phase evidence

All nonempty Data fields from the selected block are shown here. Empty phase and unused-evidence fields are omitted. These are processed evidence states, not a replacement for the source VCF.

```text
Vars:
1:25272547_DEL_59419 : (None) : Heterozygous
1:25317062_T_C : (None) : Hemizygous
Vars_unused:
1:25284544_G_C : c.149-29G>C : Homozygous
Vars_unused_phase:
1:25284544_G_C : c.149-29G>C : 1/1
Vars_unused_phase_set:
1:25284544_G_C : c.149-29G>C : .
Vars_unused_FILTERs:
1:25284544_G_C : PASS
```

## Complete Raw allele definitions

These are all Raw candidates printed in the source block, including candidates later excluded. Every printed attribute is retained. The tick/cross labels are guide annotations; the definition text otherwise differs only in whitespace and wrapping.

```text
Allele ✓ Accepted
 genotype: RHD*01
 defining_variants:
		1:25317062_T_C
 weight_geno: 1000
 phenotype: RH:1 or D+
 reference: True
```

```text
Allele ✓ Accepted
 genotype: RHD*01N.01
 defining_variants:
		1:25272547_DEL_59419
 weight_geno: 46
 phenotype: RH:-1 or D-
 reference: False
```


## Connect the map to the pair

The VCF deletion has a different start and a rounded 61-kb label. The matcher links it to the database deletion token. The deletion is heterozygous, while the remaining small-variant token is hemizygous after the deletion context is applied.

The retained pair represents the present RHD allele and the named deletion RHD*01N.01. The final phenotype is D+. A deletion on one side does not imply that D must be absent from the sample.

## Follow the candidate combinations

RHD*01 needs 1:25317062_T_C and is marked reference: True with weight 1000; RHD*01N.01 needs the matched deletion token and has weight 46. This is a useful reminder that reference: True describes the blood-group allele, not whether the defining token ends in _ref. Here the reference RHD allele is supported by a substitution token.

The deletion is heterozygous and the RHD*01 defining token is hemizygous, so the final pair accounts for one deleted copy and one surviving copy. Weight 46 does not force two deletion alleles: the observed deletion state is one-copy, unlike Example 10. The unused c.149-29G>C record is PASS but is not a defining requirement of either displayed Raw allele; unused does not mean every such record failed FILTER.

**Reading habit:** the map identifies which VCF record supported the database token. The compact token does not contain enough precision to recalculate the matching score. `(None)` in the coding-label column is also not evidence of a missing genotype.

<!-- page -->

# A homozygous deletion removes a token

**Example 10**

Recorded cohort example | HG02478.merged.rephased | RHD | Source A, lines 18909-18973

Compare this with the preceding RHD example. The structural deletion is now homozygous and the internal reference-state token is marked `No_copies`.

```text
#Results:
Genotypes count: 1
Genotypes: RHD*01N.01/RHD*01N.01
Phenotypes (numeric): RH:-1
Phenotypes (alphanumeric): D-
```

## Variant and phase evidence

All nonempty Data fields from the selected block are shown here. Empty phase and unused-evidence fields are omitted. These are processed evidence states, not a replacement for the source VCF.

```text
Vars:
1:25272547_DEL_59419 : (None) : Homozygous
1:25317062_ref : c.1136T : No_copies
```

## Complete Raw allele definitions

These are all Raw candidates printed in the source block, including candidates later excluded. Every printed attribute is retained. The tick/cross labels are guide annotations; the definition text otherwise differs only in whitespace and wrapping.

```text
Allele ✓ Accepted
 genotype: RHD*01N.01
 defining_variants:
		1:25272547_DEL_59419
 weight_geno: 46
 phenotype: RH:-1 or D-
 reference: False
```

```text
Allele ✗ Rejected
 genotype: RHD*10.00
 defining_variants:
		1:25317062_ref
 weight_geno: 1000
 phenotype: RH:1p or D+partial
 reference: False
```


## Why a raw allele is removed

RHD*10.00 is present in Raw because its definition uses `1:25317062_ref`. The deletion context means no available copy remains at that position. The exclusion states the conflict:

```text
hom_deletion_at_defining_variant: Allele
 genotype: RHD*10.00
 defining_variants:
		1:25317062_ref
 weight_geno: 1000
 phenotype: RH:1p or D+partial
```
The result names the matched deletion on both chromosome slots: RHD*01N.01/RHD*01N.01, with D-.

## Follow the candidate combinations

Compare the definitions before considering weight. RHD*01N.01 requires the homozygous deletion (weight 46); RHD*10.00 requires the c.1136T reference-state token (weight 1000). That token is No_copies, so the partial-D candidate cannot be supported even though its required token is printed. hom_deletion_at_defining_variant states a physical copy conflict, not simply a preference for weight 46 over 1000.

The separate excluded_due_to_rank_ref entry removes RHD*01/RHD*01N.01, while Results retains the deletion on both sides. RHD*01 appears in that pair record but has no separate Raw definition in this block; do not treat it as a third fully evidenced Raw candidate. The homozygous deletion and unavailable internal token explain why a remaining D-positive copy is not represented.

**Reading habit:** `No_copies` is an absence implied by the modeled deletion. It is different from `No_data`, where the caller supplied no usable measurement, and from an ordinary `_ref` token on an available copy.

<!-- page -->

# One X chromosome slot

**Example 11**

Recorded cohort example | HG01873.snv_sv.vcf | XK | Source D, lines 254772-254813

Synthetic fixture | B1_haploid_alt_nonPAR_X | XK | Source E, lines 34978-35019

The first block is a recorded DRAGEN cohort result. The second is a deliberately constructed fixture with a different XK allele. Both retain the slash and use `-` for the missing second chromosome slot.

## Variant and phase evidence

All nonempty Data fields from the selected block are shown here. Empty phase and unused-evidence fields are omitted. These are processed evidence states, not a replacement for the source VCF.

**HG01873.snv_sv.vcf in dragen_per_sample**

```text
Vars:
X:37727623_C_G : c.509-13C>G : Hemizygous
```

**B1_haploid_alt_nonPAR_X in ploidy_state_fixtures**

```text
Vars:
X:37686082_T_G : c.121T>G : Hemizygous
```

## Complete Raw allele definitions

These are all Raw candidates printed in the source block, including candidates later excluded. Every printed attribute is retained. The tick/cross labels are guide annotations; the definition text otherwise differs only in whitespace and wrapping.

**Definitions for HG01873.snv_sv.vcf**

```text
Allele ✓ Accepted
 genotype: XK*N.33
 defining_variants:
		X:37727623_C_G
 weight_geno: 8
 phenotype: XK:-1 or Kx-
 reference: False
```

**Definitions for B1_haploid_alt_nonPAR_X**

```text
Allele ✓ Accepted
 genotype: XK*01.02
 defining_variants:
		X:37686082_T_G
 weight_geno: 1000
 phenotype: XK:1 or Kx+
 reference: False
```

XK*01 appears in the rejected reference-containing pairs but is not printed as a separate Raw candidate in these two blocks. The definitions above show the complete logged candidates rather than an inferred reconstruction of the missing reference entry.


## Cohort example

```text
#Results:
Genotypes count: 1
Genotypes: XK*N.33/-
Phenotypes (numeric): XK:-1
Phenotypes (alphanumeric): Kx-
```

## Synthetic comparison

```text
#Results:
Genotypes count: 1
Genotypes: XK*01.02/-
Phenotypes (numeric): XK:1
Phenotypes (alphanumeric): Kx+
```

`Hemizygous` describes one available token copy. The model used here combines haploid evidence outside PAR on X with the database location of XK. The output preserves the distinction from a two-slot homozygous result.

The allele definitions explain the different phenotypes: XK*N.33 has Kx- and XK*01.02 has Kx+. The `-` after the genotype slash does not itself mean antigen negativity.

## Follow the candidate combinations

The cohort Raw definition of XK*N.33 contains only c.509-13C>G, weight 8, Kx-. The synthetic XK*01.02 definition contains only c.121T>G, weight 1000, Kx+. Each required token is hemizygous. Both traces reject a reference/alternative pair under excluded_due_to_rank_ref, but only the null example has a low weight. The shared one-copy interpretation is therefore essential to understanding these outputs; the reason label is not a universal assertion that the alternative has a lower numerical weight.

XK*01 is visible in the rejected pairs with Kx+, but neither block prints a separate Raw definition for it. The retained allele occupies the available chromosome slot, and '-' marks the missing chromosome slot. The two contrasting allele phenotypes show directly why the minus slot marker must not be translated into Kx-: XK*01.02/- is Kx+.

**Reading habit:** read the copy marker and allele phenotype as separate pieces of information. Do not silently rewrite `allele/-` as `allele/allele`.

<!-- page -->

# One gene copy with a null allele

**Example 12**

Synthetic fixture | D2_gene_cn1_no_del_record | FY | Source E, lines 51315-51366

This synthetic FY example represents one remaining gene copy on two chromosome slots. There is no deletion token or fuzzy matching map in the block.

```text
#Results:
Genotypes count: 1
Genotypes: FY*01N.01/Novel_gene_deletion
Phenotypes (numeric): FY:-1,-2,-3,-5,-6_erythroid_cells_only
Phenotypes (alphanumeric): Fy(a-b-),Fy3-,Fy5-,Fy6-_erythroid_cells_only
```

## Variant and phase evidence

All nonempty Data fields from the selected block are shown here. Empty phase and unused-evidence fields are omitted. These are processed evidence states, not a replacement for the source VCF.

```text
Vars:
1:159204893_T_C : c.-67T>C : Hemizygous
1:159205564_ref : c.125G : Hemizygous
```

## Complete Raw allele definitions

These are all Raw candidates printed in the source block, including candidates later excluded. Every printed attribute is retained. The tick/cross labels are guide annotations; the definition text otherwise differs only in whitespace and wrapping.

```text
Allele ✗ Rejected
 genotype: FY*01
 defining_variants:
		1:159205564_ref
 weight_geno: 1000
 phenotype: FY:1,-2 or Fy(a+),Fy(b-)
 reference: True
```

```text
Allele ✓ Accepted
 genotype: FY*01N.01
 defining_variants:
		1:159204893_T_C
		1:159205564_ref
 weight_geno: 7
 phenotype: FY:-1,-2,-3,-5,-6 or Fy(a-),Fy(b-),Fy3-,Fy5-,Fy6-
 reference: False
```


## Follow the present allele

Here, "promoter change" means c.-67T>C (`1:159204893_T_C`, GRCh38), the regulatory-region variant in the FY*01N.01 definition. That allele requires this variant together with the reference sequence at c.125 (`1:159205564_ref`). Both tokens are hemizygous here. The reference/null pair is explicitly excluded:

```text
excluded_due_to_rank_ref: Pair(Genotype: FY*01/FY*01N.01 Phenotype: numeric FY:1,-2/FY:-1,-2,-3,-5,-6 alphanumeric: Fy(a+),Fy(b-)/Fy(a-),Fy(b-),Fy3-,Fy5-,Fy6-) #
```
The retained allele is FY*01N.01. The second slot is `Novel_gene_deletion` because the copy interpretation has no suitable unambiguous database absence subtype. It is not a breakpoint-defined deletion allele and the label does not establish biological novelty.

The phenotype includes `erythroid_cells_only`. That qualifier is part of the result and should not be dropped when quoting it. Phenotypes follow the selected allele evidence and system rules, not the missing-copy marker alone.

## Follow the candidate combinations

The Raw reference FY*01 definition contains c.125G alone, weight 1000. FY*01N.01 contains that same requirement plus c.-67T>C, weight 7. Both required tokens are hemizygous in this trace, so the one remaining copy carries the fuller null definition. A reference/null pair would reuse the single c.125G copy as if it supported two present alleles.

The retained result therefore separates the observed present-copy definition from the inferred absent copy: FY*01N.01/Novel_gene_deletion. Novel_gene_deletion is not an additional Raw allele with a displayed variant definition or weight. Unlike Example 09, no matched structural-variant token supplies a named deletion here. The cell-type qualifier is introduced in the final phenotype and is not printed in the Raw allele phenotype, so quoting only Raw would lose it.

**Reading habit:** `_ref` is a sequence requirement. It can be necessary for a null allele and does not automatically imply the reference blood group allele.

<!-- page -->

# One remaining reference gene copy

**Example 13**

Synthetic fixture | D3_haploid_ref_gene_cn1 | FY | Source E, lines 4975-5015

The missing-copy marker also appears when the remaining copy carries reference FY.

```text
#Results:
Genotypes count: 1
Genotypes: FY*01/Novel_gene_deletion
Phenotypes (numeric): FY:1,-2
Phenotypes (alphanumeric): Fy(a+b-)
```


## Variant and phase evidence

All nonempty Data fields from the selected block are shown here. Empty phase and unused-evidence fields are omitted. These are processed evidence states, not a replacement for the source VCF.

```text
Vars:
1:159205564_ref : c.125G : Hemizygous
```

## Complete Raw allele definitions

These are all Raw candidates printed in the source block, including candidates later excluded. Every printed attribute is retained. The tick/cross labels are guide annotations; the definition text otherwise differs only in whitespace and wrapping.

```text
Allele ✓ Accepted
 genotype: FY*01
 defining_variants:
		1:159205564_ref
 weight_geno: 1000
 phenotype: FY:1,-2 or Fy(a+),Fy(b-)
 reference: True
```


## Why reference and gene absence can appear together

The caller's haploid reference encoding can supply copy evidence before reference VCF rows are removed from the variant pool. The log then shows the required reference-state token as hemizygous and retains FY*01 for the present copy.

`FY*01/Novel_gene_deletion` describes the inferred arrangement: a present reference allele and an inferred absent gene copy. The Fy(a+b-) phenotype is compatible with the retained FY*01 allele; it is not contradicted by the missing-copy label.

## Limits of this inference

Gene-copy inference tests agreement among the relevant reported small-variant positions. Even one reported haploid position can satisfy that rule. This trace does not independently show that the entire gene was measured, or where a deletion begins and ends.

## Follow the candidate combinations

Only one Raw allele is printed: FY*01, requiring c.125G, weight 1000, reference: True. The required token is hemizygous, not homozygous. Its presence supports the allele identity on the remaining gene copy, while its copy state prevents reading this as the usual two-copy FY*01/FY*01 arrangement.

No Raw definition or weight is printed for Novel_gene_deletion because it is a missing-copy label in the result. Nor is there a structural token or fuzzy map tying that label to deletion breakpoints. The debug block supports the reported single-copy interpretation, but inspecting the source calls is still necessary to assess how much of the gene supplied the copy evidence.

**Reading habit:** distinguish "a reference copy remains" from "two reference copies were measured." The `No filters were applied` line does not add coverage evidence.

<!-- page -->

# Keep the deletion and surviving allele

**Example 14**

Synthetic fixture | C2_haploid_snv_inside_het_del | RHAG | Source E, lines 42199-42256

This synthetic RHAG fixture supplies both an actual heterozygous deletion and a haploid-encoded internal SNV. The answer needs to account for each.

```text
#Results:
Genotypes count: 1
Genotypes: RHAG*01.-01/RHAG*01N.15
Phenotypes (numeric): RHAG:-1,-2,3,-5,-6,-7
Phenotypes (alphanumeric): Duclos-,Ol(a-),DSLK+,Kg-,SHER-,THIN-
```

## Variant and phase evidence

All nonempty Data fields from the selected block are shown here. Empty phase and unused-evidence fields are omitted. These are processed evidence states, not a replacement for the source VCF.

```text
Vars:
6:49605174_del_32kb : (None) : Heterozygous
6:49619204_G_C : c.316C>G : Hemizygous
```

## Complete Raw allele definitions

These are all Raw candidates printed in the source block, including candidates later excluded. Every printed attribute is retained. The tick/cross labels are guide annotations; the definition text otherwise differs only in whitespace and wrapping.

```text
Allele ✓ Accepted
 genotype: RHAG*01.-01
 defining_variants:
		6:49619204_G_C
 weight_geno: 1000
 phenotype: RHAG:-1 or Duclos-
 reference: False
```

```text
Allele ✓ Accepted
 genotype: RHAG*01N.15
 defining_variants:
		6:49605174_del_32kb
 weight_geno: 11
 phenotype: RHAG:-1,-2,-3,-5,-6,-7 or Duclos-,Ol(a-),DSLK-,Kg-,SHER-,THIN-
 reference: False
```


## Trace the two rejected shortcuts

```text
cant_not_include_null: Pair(Genotype: RHAG*01/RHAG*01.-01 Phenotype: numeric RHAG:1/RHAG:-1 alphanumeric: Duclos+/Duclos-) #
```

```text
cant_pair_deletion_with_ref_cuz_HEM_SNP_defines_an_allele: Pair(Genotype: RHAG*01/RHAG*01N.15 Phenotype: numeric RHAG:1/RHAG:-1,-2,-3,-5,-6,-7 alphanumeric: Duclos+/Duclos-,Ol(a-),DSLK-,Kg-,SHER-,THIN-) #
```
The first pair, RHAG*01/RHAG*01.-01, omits the null deletion. The second, RHAG*01/RHAG*01N.15, retains the deletion but leaves the defining SNV on the surviving copy unexplained.

The retained pair is RHAG*01.-01/RHAG*01N.15. The full block also has a fuzzy map linking the structural token to the database. A named matched deletion is preserved; the program does not append another generic description of the same absent gene copy.

## Follow the candidate combinations

RHAG*01.-01 requires the internal c.316C>G change, has weight 1000 and carries a Duclos- annotation. RHAG*01N.15 requires the deletion token, has weight 11 and a broader negative phenotype. The deletion is heterozygous; the internal SNV is hemizygous. They therefore describe different sides: the deleted copy and the surviving copy bearing the SNV. Choosing only the lower-weight allele would discard the surviving-copy evidence.

RHAG*01 is printed in both rejected pairs, with Duclos+, but its separate definition is absent from Raw. The two exclusions replace that proposed reference side for different reasons: one pair omits the required deletion, and the other omits the required SNV-defined surviving allele. The retained pair includes both. The fuzzy-map database and VCF tokens happen to be identical in this example; the map records their association, rather than adding a second deletion.

**Reading habit:** a long reason name often states the contradiction directly. Here, `HEM_SNP_defines_an_allele` tells you why the surviving side cannot simply be reference.

<!-- page -->

# A contradiction makes the group unreadable

**Example 15**

Synthetic fixture | E1_haploid_among_diploid_same_gene | FY | Source E, lines 2519-2611

This fixture mixes haploid and diploid calls at relevant FY loci. The useful explanation begins in an earlier warning, not in the final results block.

```text
#Results:
Genotypes count: 1
Genotypes:
Phenotypes (numeric):
Phenotypes (alphanumeric):
```

## Variant and phase evidence

All nonempty Data fields from the selected block are shown here. Empty phase and unused-evidence fields are omitted. These are processed evidence states, not a replacement for the source VCF.

```text
Vars_unused:
1:159204893_T_C : c.-67T>C : 1
1:159205564_ref : c.125G : Homozygous
1:159205847_G_A : c.408G>A : Heterozygous
Vars_unused_phase:
1:159204893_T_C : c.-67T>C : 1
1:159205564_ref : c.125G : synthesised_hom_ref
1:159205847_G_A : c.408G>A : 0/1
Vars_unused_phase_set:
1:159204893_T_C : c.-67T>C : .
1:159205564_ref : c.125G : 1
1:159205847_G_A : c.408G>A : .
Vars_unused_FILTERs:
1:159204893_T_C : PASS
1:159205564_ref : not read - reference token
1:159205847_G_A : PASS
```

## Complete Raw allele definitions

These are all Raw candidates printed in the source block, including candidates later excluded. Every printed attribute is retained. The tick/cross labels are guide annotations; the definition text otherwise differs only in whitespace and wrapping.

```text
Allele ✗ Rejected
 genotype: FY*01
 defining_variants:
		1:159205564_ref
 weight_geno: 1000
 phenotype: FY:1,-2 or Fy(a+),Fy(b-)
 reference: True
```

```text
Allele ✗ Rejected
 genotype: FY*01N.01
 defining_variants:
		1:159204893_T_C
		1:159205564_ref
 weight_geno: 7
 phenotype: FY:-1,-2,-3,-5,-6 or Fy(a-),Fy(b-),Fy3-,Fy5-,Fy6-
 reference: False
```

```text
Allele ✗ Rejected
 genotype: FY*01N.03
 defining_variants:
		1:159205564_ref
		1:159205847_G_A
 weight_geno: 3
 phenotype: FY:-1,-2,-3,-5,-6 or Fy(a-),Fy(b-),Fy3-,Fy5-,Fy6-
 reference: False
```


## Find the earlier warning

The warning at Source E line 52 names `get_ref/haploid_GT_where_neither_count_is_one`, with `GT: 1`, `chrom_copies: 2` and `locus_copies: None`. One haploid row among diploid observations does not establish one gene copy.

The usable Vars pool is empty. `Vars_unused` retains diagnostic evidence, including a raw `1` where the token could not be assigned a normal state. The PASS labels in the full block cannot resolve contradictory copy encoding.

The later `defining_variant_missing_from_pool` records show affected candidates being removed. The debug result strings are blank; the TSV writer renders the missing genotype as `Undetermined/Undetermined`. Other blood groups can continue.

## Follow the candidate combinations

The three Raw candidates share c.125G: FY*01 needs it alone (weight 1000), FY*01N.01 also needs c.-67T>C (7), and FY*01N.03 also needs c.408G>A (3). Every one is listed under defining_variant_missing_from_pool because the usable Vars pool is empty. Even the numerically strongest candidate, FY*01N.03, cannot be retained from evidence that has been moved out of that pool.

Read the unused fields literally. The c.-67T>C row retains the raw single-allele GT '1'; the c.408G>A row is diploid 0/1; and c.125G is a synthesised_hom_ref token, with FILTER text 'not read - reference token'. These are not three concordant measurements of one gene copy. PASS on the variant rows answers the VCF filter question, not the copy-consistency question. The empty genotype is the consequence of rejecting the inconsistent evidence, not an inferred FY deletion or a reference call.

**Reading habit:** `Genotypes count: 1` is misleading when the actual field is empty. Read the result text, the earlier warning and the written TSV together.

<!-- page -->

# Use the exclusion names as an index

Use a reason to locate the relevant evidence, not as a substitute for it. The same allele may be rejected in one pair and retained in another.

| Name or family | Question to ask | Ex. |
| --- | --- | --- |
| `FILTER_not_PASS` | Which required token had an excluding FILTER label? | 02 |
| `no_call_at_defining_variant` | Which defining state was uncalled? | 03 |
| `cant_pair_with_ref_cuz_trumped` | If all relevant changes are together, does a higher-priority allele take precedence? | 04 |
| `filter_HET_pairs_by_weight` | Does the proposed pair leave the priority-defining change unexplained? | 04 |
| `filter_pairs_on_antithetical_zygosity` | Does the pair fit the observed subtype switch? | 05 |
| `filter_impossible_alleles` | Does fuller defining evidence invalidate the shorter candidate in this pair? | 05 |
| `filter_impossible_alleles_phased` | Does phase establish the fuller definition on the same side? | 06 |
| `co_existing` | Is this an intermediate Knops candidate collection rather than an exclusion? | 08 |
| `filter_co_existing_subsets` | Does a partial Knops result omit another observed component? | 08 |
| `hom_deletion_at_defining_variant` | Is a required position unavailable because of a homozygous deletion? | 10 |
| `excluded_due_to_rank_ref` | Why is the reference-containing pair not compatible with the higher-priority or copy-aware interpretation? | 11, 12 |
| `cant_not_include_null` | Does the pair omit a required null allele? | 04, 14 |
| `cant_pair_deletion_with_ref_cuz_HEM_SNP_defines_an_allele` | Does the surviving copy require a named non-reference allele? | 14 |
| `defining_variant_missing_from_pool` | Why is required evidence absent from the usable pool? Check earlier warnings. | 15 |

Names preserve the program's spelling and abbreviations. `cuz` means because; `HET` and `HEM` refer to heterozygous and hemizygous evidence; `SNP` is used in some function names even where the prose uses SNV.

The list is an index to these examples, not an exhaustive inventory or a fixed count of filters. A later constraint may also rule out a candidate already removed; the trace is not a proof that only one rule could reject it.

<!-- page -->

# A practical review workflow

## An expected allele is missing

Find its Raw definition and trace every required token. A candidate not in Raw may lack a required representation altogether. A candidate in Raw may fail because a token is uncalled, excluded, incompatible with the available copies or on the wrong chromosome side. Look under both Vars and unused evidence, then read the named exclusion.

## Several genotypes remain

Identify the variants that distinguish the alternatives. Check which are heterozygous, whether each has an oriented GT, and whether their phase sets can be compared. Several supported alternatives can be the correct output of incomplete evidence. They are not automatically a software bug.

## The result is reference or undetermined

Read the no-call summary, FILTER exclusions and earlier sample/blood group warnings. Reference can be a fallback when evidence is missing. Undetermined can preserve uncertainty after a contradiction or an unnamed slot; it is not synonymous with a deletion. Check the actual strings even when the displayed genotype count is one.

## Prepare a useful report

Keep the run UUID, software and database versions, build and exact options. Include the complete block from the sample/BG line to the underscore separator, plus associated warnings and relevant source VCF records. Explain the expected result and identify the first piece of evidence that seems inconsistent with the exclusion.

Do not send only the final genotype or a screenshot of one filter name. The complete block shows both the retained result and the alternatives the program ruled out. The companion text file demonstrates this evidence format for every example in this guide.

## How these examples were checked

The excerpts were taken from existing read-only gold logs; no analysis was rerun and no gold result was changed. Each full block is preserved exactly, including timestamps and original line breaks, in `RBCeq2_v2.4.4_debug_traces.txt`. Source filenames and line ranges accompany the blocks.

The saved headers report software 2.4.4 and database 2.5.1. A version label does not identify the exact installed source revision. The original explanations were checked against repository revision `92e5290`; these archived runs are teaching evidence, not fresh validation of that checkout. The next page records their dates, builds and input categories.

<!-- page -->

# Sources and example provenance

**All saved runs declare RBCeq2 2.4.4 and database 2.5.1.** Their log UUIDs match the corresponding saved genotype TSV headers. Source IDs below are used in the example captions and the companion trace file.

| Source | Saved run | Date and build | Used for |
| --- | --- | --- | --- |
| A | `public_truth_17_unphased` | 3 September 2026; GRCh38; phase off | CROM, rank, JK, Knops and RHD examples; unphased DO comparison. |
| B | `public_truth_17_phased` | 3 September 2026; GRCh38; phase on | KEL FILTER, phased DO and partially phased JK. |
| C | `1kg_microarray` | 3 September 2026; GRCh37; phase off | FY no-call and the associated run summary. |
| D | `dragen_per_sample` | 3 September 2026; GRCh38; phase off | Recorded cohort XK single-slot result. |
| E | `ploidy_state_fixtures` | 7 September 2026; GRCh38; phase off | Explicitly synthetic single-copy and contradictory-input examples. |

## Log UUIDs

```text
A  7b36bafe-42da-4651-8ea1-504798131339
B  d1a18082-718b-4b35-b90e-119b3882ccd6
C  cc754f9f-c6b3-4727-a2a7-056467727c4e
D  8462a64d-4748-4d45-b180-b48ca0e39ffb
E  2c7e5d57-6e45-4932-aa33-be187faff3ca
```

## Scope of the examples

The cohort blocks are recorded program outputs, not assertions that serology confirms every result. The synthetic fixtures make a particular encoding or rule easy to see; they are not patient observations. Neither type establishes broader caller validation or clinical suitability.

The excerpts deliberately preserve the original reason names and result strings. The Raw definitions include every printed attribute for every candidate in the selected block. Excerpts omit timestamp prefixes, empty lines and sections not being discussed; long lines wrap for printing. Separate excerpt blocks are separate selections, not adjacent records. No new runtime output has been invented.

The complete source blocks and associated warnings remain unaltered in the companion text file. Consult that file whenever the shortened page leaves a question about the surrounding evidence.

**NOT FOR CLINICAL USE**
