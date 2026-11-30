# RBCeq2 documentation

**NOT FOR CLINICAL USE**

**Version guide.** This page describes the v2.4.5 development preview with database v2.5.2. The published release is v2.4.4 with database v2.5.1. For that release, use the [v2.4.4 guide](https://github.com/limcintyre/RBCeq2/wiki/Home/aad8e730b22857af8cfda526c2488127a8296ad3).

The v2.4.4 release also includes downloadable PDFs of the user guide and the worked debug examples. [Download the v2.4.4 guides](https://github.com/limcintyre/RBCeq2/releases/tag/v2.4.4).

RBCeq2 infers blood group genotypes and phenotypes from calls supplied in a VCF or gVCF. It compares those calls with curated ISBT allele definitions and excludes candidate alleles and combinations that contradict the evidence. The debug log records why each candidate was removed. [Use Debug to understand the output](https://github.com/limcintyre/RBCeq2/wiki/Use-Debug-to-understand-the-output).

## What changed in the v2.4.5 preview

- Native gVCF support uses reference and no-call blocks at the database positions they cover.
- Optional `--strict` reports `Undetermined` when an explicitly missing defining genotype prevents a reference assignment. An absent VCF row can still lead to reference fallback.
- Optional `--unused_variants` reports called variants left unused by the result, with coding annotations where available.
- Database v2.5.2 corrects GRCh38 coordinates for all 35 HPA systems. Regenerate HPA results made from GRCh38 input with v2.5.1. HPA4, HPA14 and HPA15 also have corrections affecting GRCh37.
- Phenotype tables now show `Undetermined` when a genotype has an unnamed slot or is absent. RHCE expression and the RHD DEL phenotype display have been corrected.

## Contents

1. [Quick start](#quick-start)
2. [Command reference](#command-reference)
3. [Prepare the VCF](#prepare-the-vcf)
4. [Haploid encoding and copy counts](#haploid-encoding-and-copy-counts)
5. [Read haploid and missing copy results](#read-haploid-and-missing-copy-results)
6. [FILTER and missing evidence](#filter-and-missing-evidence)
7. [Use phase information](#use-phase-information)
8. [How allele inference works](#how-allele-inference-works)
9. [Structural variants and RH](#structural-variants-and-rh)
10. [Structural variant matching reference](#structural-variant-matching-reference)
11. [Read genotype and phenotype outputs](#read-genotype-and-phenotype-outputs)
12. [Troubleshooting and reproducibility](#troubleshooting-and-reproducibility)
13. [Scope and database conventions](#scope-and-database-conventions)
14. [AI statement](#ai-statement)

# Quick start

## Install and check the version

Use Python 3.12 or later. For the **published release** (package v2.4.4, database v2.5.1), install from PyPI.

```bash
python -m pip install rbceq2==2.4.4
rbceq2 --version
```

For the **v2.4.5 preview** described here (database v2.5.2), install the pinned development revision in a separate Python environment. This command requires Git. [README for this revision](https://github.com/limcintyre/RBCeq2/blob/ecae691ec59b3c50fdb946177d699f3b9a48e461/README.md).

```bash
python -m pip install "git+https://github.com/limcintyre/RBCeq2.git@ecae691ec59b3c50fdb946177d699f3b9a48e461"
rbceq2 --version
```

## Run one sample or a cohort VCF

```bash
rbceq2 --vcf sample.vcf.gz --out result \
  --reference_genome GRCh38
```

The same command accepts a multi-sample VCF. Use `GRCh37` for GRCh37 coordinates. RBCeq2 does not convert coordinates between builds.

## Run a folder of single-sample VCFs

```bash
rbceq2 --vcf input_vcfs/ --out cohort \
  --reference_genome GRCh38 --processes 4
```

The folder scan is nonrecursive. Files must end in `.vcf` or `.vcf.gz`, including gVCFs named `.g.vcf` or `.g.vcf.gz`. Each file is processed as one sample. Preserve a caller's genotypes, build and sample identity when preparing inputs.

## Add phase information and reports

```bash
rbceq2 --vcf sample.vcf.gz --out result \
  --reference_genome GRCh38 --phased --PDFs --debug
```

Use `--phased` when the input contains useful phase information. Use `--debug` when investigating a result; it exposes candidate alleles, variant evidence and named exclusions. Add `--HPAs` for human platelet antigen results. RHD and RHCE are opt-in with `--RH`; read the prerequisites in Structural variants and RH first.

## Check completion

Inspect the log, output sample count and any failure summary. RBCeq2 can write results for successful samples while returning a non-zero exit status because other samples failed. A blood group marked `Undetermined` requires review even if the rest of the sample completed.

# Command reference

Provide `--vcf`, `--out` and `--reference_genome` for an analysis. Option names are case-sensitive.

| Option | Meaning and default |
| --- | --- |
| `--vcf PATH` | A genotyped VCF or gVCF with one or more samples, or a folder of single-sample `.vcf` / `.vcf.gz` files. Plain text and gzip are supported. |
| `--out PREFIX` | Prefix for output filenames. |
| `--reference_genome BUILD` | Required. `GRCh37` or `GRCh38`. |
| `--processes N` | Worker processes. Default `1`. Large files also require memory while loading. |
| `--phased` | Use phase information. Off by default. |
| `--no_filter` | Bypass FILTER-based exclusions on variants and gVCF reference blocks. Other inference and input checks still apply. |
| `--strict` | Refuse reference fallback where it depends on an explicitly missing defining genotype. Off by default. |
| `--unused_variants` | Write an extra TSV of unused, called variants at each blood group's database positions. Off by default. |
| `--debug` | Detailed logs. Default logging is at info level. |
| `--validate` | Run additional VCF validation. Off by default; adds processing time. |
| `--PDFs` | Generate one PDF report per successful sample. Off by default. |
| `--HPAs` | Include HPA results. Off by default. |
| `--RH` | Include RHD and RHCE. Off by default; input prerequisites apply. |
| `--min_size N` | Minimum indel/SV size for fuzzy matching, in bases. Default `10`. |
| `-h`, `--help` | Show command help and exit. |
| `-v`, `--version` | Show software and database versions and exit. |

## Migrating old commands

Remove `--depth`, `--quality`, `--microarray`, `--allele_depth` and `--genotype_quality` from commands copied from older PDF examples. Use `rbceq2 --help` to check the options available in your installation.

RBCeq2 does not apply user-set read-depth or genotype-quality thresholds. Perform upstream QC before analysis. Its FILTER handling is more specific than the older description "PASS only"; see FILTER and missing evidence.

There is no `--haploid` option and no user-supplied sex option. The program infers copy context from the input genotypes and database coordinates.

# Prepare the VCF

## Basic requirements

Use a tab-delimited VCF with the standard fixed columns, followed by unique sample identifiers:

```text
#CHROM POS ID REF ALT QUAL FILTER INFO FORMAT SAMPLE
```

This line shows the column order; actual VCF fields must be separated by tabs. RBCeq2 accepts chromosome labels with or without `chr`. Use the reference build matching the VCF, and keep sample identifiers short and unique.

For records used in inference, `GT` must be the first `FORMAT` key. Use `0` for REF, `1` for the first ALT, `2` for the second ALT and so on. Each called index must name an allele declared on the row, including in a partially missing GT. Use canonical integers separated by `/` or `|`. Initial separators (such as `|0|1`) and leading-zero indices (such as `01/1`) cause a named error.

## Genotype forms

| Example GT | What it encodes |
| --- | --- |
| `0/1` or `1/0` | Two copies; one REF and one ALT. |
| `1/1` | Two ALT copies. |
| `0\|1` | Two copies with phase orientation. |
| `0` or `1` | One called allele index. Its interpretation depends on chromosome and gene copy context. |
| `.` or `./.` | No call. A missing value is not a reference call. |
| `0/.` or `.\|1` | Partial no-call; not a complete genotype. |
| `1/2` | Two different ALT alleles from a multiallelic row. |

## Representation matters

Small variants are matched to database tokens using coordinates and REF/ALT representation. For supported multiallelic small-variant rows, RBCeq2 recodes the genotype for each ALT. Some reference-containing combinations remain partially unresolved. Inspect `Undetermined` slots and normalize representations upstream where appropriate, preserving genotype indices. Mixed symbolic structural and small-variant records require caller-specific assessment.

Do not turn haploid `1` into diploid `1/1` just to make the file look uniform. That removes the copy information this release is designed to use. Likewise, do not change `.` into `0` or `0/0`.

Agreeing duplicate single-base substitution records without an SVTYPE tag are reconciled rather than counted as additional copies. A phased row is preferred, with phase-set support used when choosing between phased rows. Conflicting calls are not resolved by this reconciliation; inspect the log and original records.

## Reference-confidence input (gVCF)

From v2.4.5, RBCeq2 reads genotyped reference-confidence files directly. It recognizes the unspecified alternate placeholders `<NON_REF>` and `<*>`. A reference or no-call block supplies evidence at database positions within its inclusive span even when no record starts at those positions. A wholly reference block such as `0/0` supplies reference evidence subject to FILTER. A wholly missing block such as `./.` supplies missing evidence. A placeholder does not identify a specific alternate allele.

Complete calling and coverage QC upstream. An uncovered position remains absent from the input. For v2.4.4, use the caller's final genotyped VCF. Phased gVCF handling with `--phased` has been tested on synthetic inputs. Real phased gVCF validation is outstanding.

# Haploid encoding and copy counts

A single allele index in `GT` can mean that the sample has one chromosome copy at that region, or that a caller is encoding one remaining gene copy. RBCeq2 keeps these questions separate.

| Count | Question | Interpretation |
| --- | --- | --- |
| Chromosome copies | How many chromosome slots are present for this blood group? | One for supported non-PAR X/Y contexts with haploid evidence; otherwise two. |
| Gene copies | Does the caller consistently encode this gene as single-copy? | One when the reported, relevant small-variant loci agree on haploid GTs; otherwise unspecified. |
| Variant copies | How many available copies carry a defining variant token? | Used to decide which allele combinations can be constructed. |

## One chromosome copy

For a blood group outside the pseudoautosomal regions (PAR) on X or Y, RBCeq2 looks for a valid called haploid genotype on that chromosome outside PAR. This evidence is collected before the VCF is narrowed to blood group variants, so it need not be at an allele-defining position.

The database must also identify the blood group as outside PAR. The current database supports this for XK, GATA1 and ATP11C on X. Both conditions are required. Without haploid evidence, RBCeq2 retains two chromosome slots. It does not infer sex from a sample name or regard a no-call as evidence of haploidy.

## One gene copy on two chromosomes

Some callers encode gene copy number through GT ploidy. RBCeq2 interprets a gene as single-copy when at least one relevant reported small-variant locus is haploid and none of the other reported loci contradict that interpretation. Structural-variant breakpoints do not vote in this calculation.

**Agreement is assessed over reported loci, not the whole gene.** One haploid observation can satisfy the rule in a sparse VCF. This is an interpretation of the caller's encoding, not independent evidence of a deletion, its boundaries or its mechanism.

The gene-copy rule also applies inside PAR. A workflow that emits haploid PAR genotypes because it masks the Y copy can therefore be read as a missing gene copy. Confirm what your caller means before using such input.

## Mixed copy encodings

One haploid row among diploid neighbours does not establish a single-copy gene. Incompatible calls may make that blood group undetermined. If most reported loci are haploid but others are diploid, the log identifies the contradiction and dissenting positions.

# Read haploid and missing copy results

Genotype output retains two slash-separated slots. The second slot can be an allele name or a special value. These values have different meanings.

| Output form | Meaning |
| --- | --- |
| `XK*N.16/-` | One chromosome slot in the inferred non-PAR X context. `-` is the absent second chromosome slot. |
| `RHD*09.01/RHD*01N` | Two chromosome slots with one inferred gene copy; the missing copy is named at the database subtype level. |
| `allele/Novel_gene_deletion` | One inferred gene copy, with no suitable missing-gene subtype available in the database. This is a reporting marker, not a defined ISBT allele. |
| `allele/Undetermined` | One allele can be named; the other cannot. This is not a copy-number statement. |
| `Undetermined/Undetermined` | No final genotype could be named for the blood group. |

The first two examples illustrate code-supported output forms, not complete standalone test VCFs. Final calls also depend on the other supplied variants and database rules. Here, `allele` is a placeholder for an actual allele name.

## More than two GT entries

RBCeq2 can read genotypes with more than two allele entries when every copy agrees after per-ALT recoding. For example, `0/0/0/0` carries no ALT and `1/1/1/1` carries ALT on every copy. Acceptance is subject to chromosome-copy consistency checks. This is a projection onto the program's chromosome slots, not a reconstruction of four distinct gene copies.

Mixed dosage such as `0/1/1/1` cannot establish which chromosome carries which copies. It is refused for the affected blood group rather than collapsed to an ordinary heterozygote. A no-call at any ploidy remains missing data.

## Phenotype limitation

Pairing respects one remaining gene copy. The absence label records a copy-number interpretation; it does not establish deletion breakpoints or independently prove an antigen-negative phenotype. Phenotypes are calculated from the selected allele evidence and database rules.

# FILTER and missing evidence

RBCeq2 does not perform sequencing QC. It uses VCF FILTER labels to decide whether defining variant evidence should exclude an allele, using the bundled `filter_values.tsv` classification. If your FILTER value is absent from this classification, please raise an issue to have it included.

## Default FILTER behaviour

| FILTER value or category | Default effect on allele exclusion |
| --- | --- |
| `PASS`, `'.'`, or an empty value | Does not exclude on FILTER grounds. `'.'` means no filtering was applied, not that QC passed. |
| Recognized sample-call quality label | Excludes. Examples include `LowQual`, `LowGQ` and `PloidyConflict`. |
| Recognized cohort statistic | Does not exclude on FILTER grounds. Examples: `LowMLSQ`, `LowGTR`. |
| Recognized label classified as not call correctness | Does not exclude on FILTER grounds. Examples: `DUP`, `RefCall`, `STDEV_POS`, `STDEV_LEN`. |
| Unrecognized label | Excludes and is named in a warning so its meaning can be reviewed. |

A semicolon-separated FILTER field is evaluated label by label. Any excluding or unrecognized label is enough to exclude. Classification is an exact lookup; do not assume differently spelled labels are equivalent.

`--no_filter` bypasses FILTER-based allele exclusions. The same classification applies to gVCF reference blocks. By default, an excluding FILTER on a `0/0` block makes it a no-call at the database positions it covers. With `--no_filter`, that block supplies reference evidence. Explicitly missing genotypes, validity checks and inference rules still apply.

## Absent records and no-calls are different

An explicit missing genotype, including a partial no-call on a small-variant record, becomes `NO_DATA`. It creates no reference token. RBCeq2 excludes candidates requiring the uncalled variant under `no_call_at_defining_variant`. The log identifies the filter that removed the last candidate. The no-call summary lists affected loci and sample counts. Look up the sample's final genotype in the genotype table.

An omitted site in a variant-only VCF can still acquire a reference-state token under the existing inference rules. In default mode, a group can also fall back to a reference allele after an explicit no-call removes the remaining candidates. **A reference result does not establish sequencing coverage.**

The ABO c.261delG locus receives a specific warning when its evidence is not trusted because losing it can change the blood group result substantially.

## Strict mode

Use `--strict` with ordinary VCF or gVCF input to report `Undetermined` for a reference slot that depends on an explicitly missing genotype at a required defining position. Any independently supported slot is retained. A missing genotype can come from the original caller or from a cohort merge that inserted `./.`. A refusal means the supplied input did not establish reference at that slot. It does not identify the reason the genotype was missing.

| Evidence at a database position | How to interpret it with `--strict` |
| --- | --- |
| Explicit no-call, including one supplied by a covering gVCF block | Can cause a reference slot to become `Undetermined` if the reference assignment needs that position. This rule also applies with `--no_filter`. |
| No row and no covering block | Existing absent-row reference synthesis still applies. |
| Accepted gVCF reference block with reported depth or genotype quality below 5 | Reference is accepted. A warning flags the limited evidence. |
| Explicitly uncalled position that led to no refusal | A warning flags incomplete evidence. The genotype stands. |

Each of the two strict warnings is emitted once per affected sample and blood group, with a count of database loci. Use `--debug` to see the positions. Neither warning changes a genotype.

# Use phase information

Phasing describes which variants travel on the same chromosome copy. It can reduce ambiguity when several defining variants are heterozygous. Enable its use with `--phased`.

## Same chromosome or opposite chromosomes

These are schematic fields from two biallelic records in the same phase set, not complete VCF records:

| Record | Cis example GT and PS | Trans example GT and PS |
| --- | --- | --- |
| Variant A | `0\|1:12345` | `0\|1:12345` |
| Variant B | `0\|1:12345` | `1\|0:12345` |

With `FORMAT=GT:PS`, the cis example places both ALTs on the same side. The trans example places them on opposite sides. The phase-set identifier connects the records; the orientation of the genotype describes the side.

A `PS` value alone does not make `0/1` phased. When PS is absent, a token may inherit a phase set from another token at that locus or an interval spanning it; otherwise it stays unknown. An explicit `PS=.` stays missing. Supply numeric PS values where available; there is no universal default phase block.

Do not compare left and right sides across different phase sets as though they establish a shared chromosome. Homozygous evidence is available on both sides and does not resolve the orientation of unrelated heterozygous variants.

## Partially phased input

RBCeq2 can combine phased and unphased evidence. Unphased variants retain uncertainty; they are not all discarded simply because `--phased` is enabled. Candidates are removed when the available phase relationships make them impossible.

Indels and structural variants need useful phase information too. A VCF with phased SNVs but unphased deletions may retain several possible genotypes even when most records are phased.

## What to inspect

If phase changes the result, compare the defining variants, their GT orientation and phase sets. The debug log records allele and pair exclusions. Useful reasons include `ref_not_phased` and `cant_name_second_slot_cuz_ref_impossible`; copy and phase constraints can leave one named allele with an `Undetermined` partner.

A result's slash-separated allele order does not label maternal and paternal chromosomes. Treat alternative results as sets rather than ranked or parent-specific assignments.

# How allele inference works

RBCeq2 uses deterministic rules. It does not use probabilities, machine learning or a likelihood ranking to choose blood group genotypes. The structural-variant matcher uses a separate deterministic distance score to match records to definitions.

## From variants to candidate alleles

The database describes the variants and reference states needed for each allele. RBCeq2 gathers possible alleles, constructs a variant pool and assigns copy and phase information. Large-variant matches can modify the available evidence in deleted regions.

A token such as `19:48703417_G_A` means a particular REF-to-ALT change. A token ending in `_ref` means reference sequence at that position in the selected genome build. It does not necessarily mean the reference blood group allele: a named subtype may itself require a reference-state token.

## From candidates to combinations

Candidate combinations must fit the available variant copies, subtype relationships and any usable phase information. Important rule families include:

- **Defining evidence:** the required variants must be available and usable.
- **Antithetical relationships:** subtype combinations must agree with the defining switch and its copy state.
- **Contained definitions:** an allele whose defining variants are a subset of another is evaluated in the context of the other variants and their possible chromosome assignment.
- **Genotype rank:** database weights can favour a null over a non-null within the applicable relationship. Lower numerical weights have higher priority.
- **Copy and phase consistency:** two candidates cannot use the same available chromosome or variant copy in incompatible ways.
- **Unused evidence:** variants that require another known allele can make an otherwise plausible combination impossible.

These checks are context-dependent. A subset allele is not universally deleted just because a larger definition is present. Several combinations can remain when the input cannot resolve the arrangement.

## Coexisting Knops alleles

Knops supports combinations of antigen-defining alleles on one chromosome. A plus sign joins coexisting components, for example `KN*01.12+KN*01.10`. The slash separates the two chromosome slots.

RBCeq2 constructs and filters these combinations, removes redundant alternatives and combines their antigen definitions. It does not generalize this plus-sign notation to every blood group.

## Audit trail

Named exclusions explain why candidates were removed. The exact number and order of filters are implementation details; use the current log instead of the historical fixed count or screenshots from earlier releases.

# Structural variants and RH

Small variants usually require an exact database representation. Larger indels and structural variants can be matched approximately because their coordinates and lengths differ between records and curated definitions.

## Supply complete variant evidence

Use the structural and small-variant evidence available for the sample. Retain relevant breakpoints outside gene boundaries. A gene-only subset can omit a deletion spanning the gene. A merged file combining structural-variant calls, copy-number calls and phased data is outside the supported input contract.

The reader handles supported symbolic alleles such as `<DEL>` and sequence-resolved indels. Relevant INFO fields include `SVTYPE`, `SVLEN`, `END` and breakpoint confidence intervals where provided. Recognizing a record format does not establish that all calls from its caller have been validated.

## What fuzzy matching does

For events meeting `--min_size` (default 10 bases), RBCeq2 compares chromosome, event type, position and length with database definitions. Compatible interval overlap can relax position and length tolerances. Length remains a hard gate: sufficient overlap does not rescue a size mismatch beyond the permitted tolerance.

It first ranks records for each database definition, then applies deterministic selection per VCF event. A low score describes agreement between encodings. For 10–200 bp database indels, a nearby change of similar length and type can match even when its sequence differs. Inspect the original alleles before interpreting such a match.

Use `--debug` to review the selected database token and VCF event. A fuzzy match needs particular scrutiny around complex rearrangements, overlapping events and homologous genes. It does not assemble a hybrid or resolve arbitrary gene copy counts.

## RHD and RHCE

RHD and RHCE are excluded by default and enabled together with `--RH`. Their similar sequences make mapping and structural interpretation difficult. Include relevant large-variant evidence and inspect uncertain calls.

Use long-read data for RH. The documented evidence is long-read structural-variant calls or a caller that explicitly encodes RH gene copy number as GT ploidy. Confirm the encoding with the caller before using the single-gene-copy rules. Ordinary short-read variant calls do not establish RH copy number.

A missing-copy subtype inferred from GT ploidy does not identify a particular deletion breakpoint. A named deletion supported by a matched structural variant is a different kind of evidence.

## Hybrid alleles

Hybrid alleles are not currently supported by RBCeq2. Resolving these alleles requires nonlinear mapping with VACmap. A fuzzy structural-variant match or an inferred missing gene copy does not resolve a hybrid allele.

## Matching details

For the rules used to interpret a debug match, see the [structural variant matching reference](#structural-variant-matching-reference).

# Structural variant matching reference

Database word tokens use forms such as `25272547_del_59kb`; sequence tokens use `position_REF_ALT`. Word forms support deletion, duplication, insertion, inversion and CNV labels with base, kilobase or megabase units. Only parseable, compatible definitions can match.

## Tolerances and score

Let `L` be the larger event length, with a minimum of one base; VCF lengths use their absolute value. The current default calculations are:

```text
Without qualifying overlap
  position tolerance = min(50000, max(200, int(0.50*L), CI_span))
  length tolerance   = min(100000, max(50, int(0.35*L)))

With qualifying overlap
  position scaling increases to int(0.75*L)
  length scaling increases to int(0.50*L)

raw score = position_delta / (position_tolerance + 1)
          + length_delta / (length_tolerance + 1)
          - 0.5 when qualifying overlap is present
reported score = max(raw score, 0)
```

Position and length are in bases; fractional products are truncated to whole bases. CI_span is the larger sum of absolute offsets from CIPOS or CIEND. Qualifying interval overlap requires at least 10% reciprocal overlap. A position mismatch outside tolerance is rejected unless qualifying overlap is present. A length mismatch outside tolerance is always rejected. Type compatibility is checked before a match is accepted; the generic INDEL type can match a DEL or INS.

The tolerances are implementation defaults, not CLI options or recommended biological equivalence limits.

## Worked examples

**Same deletion interval and length.** Both deltas are zero. Qualifying overlap gives a raw score of `-0.5` and a reported score of `0`. Lower scores indicate closer geometric agreement.

**Insertion with a large size mismatch.** A 12,000-base database insertion and a 5,500-base VCF insertion at the same position differ by 6,500 bases. Even the relaxed 50% length allowance is 6,000 bases, so this pair is rejected.

## Selection and limitations

For each database definition, the matcher ranks hits by reported score and then raw score. If the best hits tie and differ in event or sample evidence (including GT, phase set or FILTER), the run reports `SvMatcher.match/ambiguous_equal_best_sv_evidence` for the affected sample. For each VCF event, the pipeline then selects at most one database result using score and deterministic tie-breaks.

This stage tolerates representation differences. It cannot demonstrate that an event is present when the upstream caller omitted it, determine a deletion's exact sequence from an approximate label, or fully resolve breakend and complex rearrangement structures.

Database breakpoints often artificially follow exon boundaries, making the encoded structural variant shorter than the underlying biological event. This can prevent matching to an SV in the VCF, even when both descriptions refer to the same event.

# Read genotype and phenotype outputs

For `--out result`, the main output files are:

| File | Contents |
| --- | --- |
| `result_geno.tsv` | Candidate genotype results by sample and blood group. |
| `result_pheno_numeric.tsv` | Numeric phenotype representation where available. |
| `result_pheno_alphanumeric.tsv` | Alphanumeric phenotype representation where available. |
| `result_unused_variants.tsv` | Optional table of unused calls, generated with `--unused_variants`. |
| `result_<UUID>_log.txt` | Run details, warnings and the detailed trace when `--debug` is enabled. |
| `result_PDFs/` | Optional per-sample reports generated with `--PDFs`. |

Each TSV has sorted sample rows and blood group columns. The first column contains the sample identifier and its header contains the run UUID. A multi-sample VCF uses VCF sample names. For a single-sample file, including a file in a directory, the identifier is the filename with its final suffix removed. For example, `sample.vcf.gz` appears as `sample.vcf`.

## Cell syntax

- `/` separates genotype slots: `JK*01/JK*02`.
- `+` joins coexisting components within a Knops slot.
- Commas separate alternative genotype results.
- ` | ` separates alternative phenotype strings. Commas within a phenotype separate antigens.

Genotype, numeric phenotype and alphanumeric phenotype alternatives are independent sets: the first genotype is not guaranteed to correspond to the first phenotype in another cell. A slash can occur inside a phenotype label; do not apply genotype delimiter rules to phenotypes.

For the meanings of `-`, `Novel_gene_deletion` and `Undetermined`, see [Read haploid and missing copy results](#read-haploid-and-missing-copy-results).

## How phenotypes are combined

RBCeq2 combines antigen definitions from the candidate allele pairs, fills applicable reference antigen states and applies antithetical and blood-group-specific rules. It handles expression modifiers such as weak and partial; ambiguous expression can remain unknown. Numeric and alphanumeric forms are provided where the database supports them.

Genotype weights prioritize alleles within genetic rules. Antigen expression weights serve a different purpose: they combine expression states. Neither is a statistical confidence score.

FUT1, FUT2 and FUT3 contribute to linked H, secretor and Lewis interpretations. Both FUT1 and FUT2 genotype cells include the results from both genes. Other systems have specific rules too; phenotype inference is more than joining the two allele descriptions.

In both default and strict modes, the phenotype for a genotype with an `Undetermined` slot, or with no genotype, is written as `Undetermined`. Read the genotype to identify any independently resolved allele. For RHD DEL, a numeric phenotype of `RH:1v` now retains the elution modifier in the alphanumeric form `D+el`.

## Unused variants table

`--unused_variants` writes a TSV beside the genotype and phenotype tables. Each cell lists the called variants at that blood group's database positions that the reported result did not use. For example, `1:42830901_C_T : c.219C>T : Heterozygous : PASS` gives the variant, coding annotation, zygosity and FILTER value. A coding field of `(None)` means that exact genomic change lacks an annotation on the selected build. A long allele is shown as type and length.

On GRCh38, the GE variant `2:126696088_A_C` is annotated `c.333A>C`. A genomic change can also restore a transcript reference base. For example, the FUT3 variant `19:5844526_A_G` on the minus strand is annotated `c.314C`. The same coding annotations appear in the debug log.

Entries follow the order of `Vars_unused` in the debug log. Commas separate entries, with a comma inside FILTER escaped as `%2C`. The table excludes no-calls and reference-state tokens (`_ref`). A blank cell means no called variant went unused. The table can be produced without `--debug` and enabling it leaves the other TSVs unchanged.

## PDF reports

Reports requested with `--PDFs` use the same sample identifiers as the TSVs, including suffixes and letter case. A result with at least one `Undetermined` slot and no named non-reference allele is shown and counted as its own class. If any candidate names a non-reference allele alongside an undetermined slot, the report retains that distinction.

# Troubleshooting and reproducibility

## Start with the log

Repeat the analysis with `--debug` and retain the exact command, software version, database version and reference build. Locate the affected sample and blood group. Read the variant pool, candidate definitions, phase sets and named exclusions together.

| Symptom | What to check |
| --- | --- |
| An expected allele is absent | All required variants, correct build and representation, no-calls, FILTER labels and subset/rank exclusions. |
| A surprising reference call | Missing records, failed probes, explicit no-calls, excluded defining evidence and reference fallback warnings. |
| A haploid row is refused | Whether the gene's reported loci agree; non-PAR evidence; valid GT indices; whether the caller really encodes copy number. |
| One allele with `Undetermined` | In strict mode, check for an explicitly missing genotype at a defining position. Also check the reason the reference partner was ruled out, phase constraints and evidence for a second allele. |
| A whole blood group is undetermined | Unsupported dosage or incompatible ploidy, unreadable evidence, and the named blood group refusal. |
| A sample is absent from all results | The sample-failure summary and traceback. Successful samples may still have output. |
| An unexpected structural allele | Selected VCF event, database token, event size/type and breakpoints. |
| More alternatives without phasing | Whether PS blocks and genotype orientation previously resolved those combinations. |

## Optional validation

`--validate` adds basic file, header and text checks. It logs problems without itself stopping analysis, and is not comprehensive VCF validation or QC. Its file-size check has a 2 GiB limit; this is a validator limit, not the main reader's input-size limit. Normal genotype checks run without this flag.

## Failures have different scopes

Some unsupported or contradictory calls cause a blood-group-level refusal while the rest of the sample continues. A malformed retained GT can fail the affected sample. A shared header or FORMAT problem can prevent a whole file from loading.

Use a distinct output prefix per run: TSV filenames are reused, while log filenames include a UUID. When some samples fail, RBCeq2 writes successful results and exits with status 1. When all samples fail, it writes no result TSVs and exits with status 1. Blood-group-level refusals do not necessarily produce a non-zero process exit, so checking the exit code alone is insufficient.

## Reproduce an unexpected result

Retain the input VCF and the database used, the full debug block and the run UUID. Compare biological results as sets of alternatives rather than assuming cell order is a ranking. Logs contain timestamps and run identifiers, so byte-for-byte output equality is not the reproducibility contract.

# Scope and database conventions

**NOT FOR CLINICAL USE**

## What RBCeq2 does not establish

RBCeq2 does not provide sequencing QC metrics, discover and report arbitrary novel variants, assemble hybrid alleles, or certify the upstream mapping and structural calls. The command-line application provides TSV results and optional per-sample PDFs; future GUI, website and automatic-update plans are not release features.

The name `Novel_gene_deletion` is a missing-copy reporting marker. It does not mean a new deletion has been discovered or characterized. Similarly, a fuzzy match is not confirmation of a structural allele's exact biological identity.

## Database v2.5.2

The bundled `db.tsv` is RBCeq2's curated representation of ISBT allele definitions. It includes GRCh37 and GRCh38 encodings, reference states, subtype relationships, genotype weights and phenotype descriptions. It is the reference used by the running program, not a live query of the ISBT service.

The v2.5.2 HPA changes cover 71 allele rows across 35 systems. The earlier database used GRCh37 positions in the GRCh38 column for every HPA system. Re-run earlier GRCh38 HPA analyses with the corrected database and `--HPAs`. On GRCh37 the coordinates for HPA4 and HPA14 also change. HPA15 is on chromosome 6, with `HPA15*02` as reference and `HPA15*01` defined by A>C. The database also corrects coding annotations for HPA13, HPA16 and HPA35 and removes `HPA1*01W` on both builds.

For `RHCE*02.10.01` and `RHCE*02.10.02`, the uncertainty applies to RH2 (C), whose expression can range from weak to negative. RH5 (e) is expressed, weak and partial. The corrected numeric definitions are `?2wpn` and `5wp`. [Database at the preview revision](https://github.com/limcintyre/RBCeq2/blob/ecae691ec59b3c50fdb946177d699f3b9a48e461/src/rbceq2/resources/db.tsv).

Some states implicit in allele nomenclature are made explicit in the database. The selected genome's reference sequence is not always the sequence associated with the reference blood group allele. This is why `_ref` and a reference allele name are different concepts.

Lane variants are variants where a transcript change results in the nucleotide present in the genomic reference. These are encoded as `_ref`: the allele definition requires no change at that position relative to the selected genomic reference. `_ref` is used for Lane variants as well as variants with an implicit reference state.

Whole-gene deletion definitions also provide subtype names for a gene copy inferred to be absent. Copy number alone supports that subtype-level label, not a specific deletion allele with known boundaries.

## Curated differences

RBCeq2 has intentional representation differences from ISBT source material, including reference-state encoding and handling of adjacent changes. Consult the bundled definitions and notes for the exact representation used for an allele; annotations should not be assumed to remove a token from its defining requirements.

Use the bundled database and its notes when checking a particular allele. Do not infer the current definition from an older PDF example or assume a database edit is just a display change: definitions and relationships affect candidate selection.

## Project information

For an issue report, include the package and database versions, build, command, caller and its copy-number convention, expected and observed results, and the complete affected sample/blood-group debug block where shareable. [Project and issue tracker](https://github.com/limcintyre/RBCeq2).

Use the repository's citation metadata when citing the software. Keep the software and database versions with exported results so another reader can identify the definitions and rules used.

# AI statement

The original RBCeq2 was written from scratch by hand. Starting with v2.4.4, all code, tests and documentation are written by AI and checked by humans. Code changes also go through thousands of test cases.
