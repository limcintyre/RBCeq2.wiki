# RBCeq2 documentation

Software v2.4.4  |  Database v2.5.1

**NOT FOR CLINICAL USE**

RBCeq2 infers blood group genotypes and phenotypes from variant call files (VCFs). It compares the supplied variants with a curated allele database, constructs candidate allele combinations and removes combinations that contradict its rules. Debug logs record the exclusion trail.

Version 2.4.4 adds support for variants encoded with haploid genotypes. It distinguishes a single chromosome copy from a missing gene copy on one of two chromosomes, and reports these states differently. No new haploid command-line option is required.

Use this guide to prepare input, run RBCeq2 and interpret its results. An inferred genotype depends on the variants supplied, their encoding and the database definitions. A reference result is not proof that the gene was fully measured.

## What changed in this release

- Haploid genotype handling and separate chromosome, gene and variant copy counts.
- Explicit output for a missing chromosome slot, an inferred missing gene copy and an undetermined allele.
- More precise handling of no-calls, multiallelic rows, repeated rows and unsupported genotype encodings.
- FILTER decisions based on a curated classification of the label's meaning.
- Better isolation and reporting of blood group and sample failures.

## Contents

1. Quick start
2. Command reference
3. Prepare the VCF
4. Haploid encoding and copy counts
5. Read haploid and missing copy results
6. FILTER and missing evidence
7. Use phase information
8. How allele inference works
9. Structural variants and RH
10. Structural variant matching reference
11. Read genotype and phenotype outputs
12. Troubleshooting and reproducibility
13. Scope and database conventions
14. AI statement

<!-- page -->

# Quick start

## Install and check the version

RBCeq2 requires Python 3.12 or later. Install the matching package and check both the software and database versions:

```bash
python -m pip install rbceq2==2.4.4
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

The folder scan is nonrecursive. Files must end in `.vcf` or `.vcf.gz`. Put the small and structural variants for each sample in one VCF before running RBCeq2. A folder is a collection of sample inputs, not an instruction to merge separate call sets for the same sample.

## Add phase information and reports

```bash
rbceq2 --vcf sample.vcf.gz --out result \
  --reference_genome GRCh38 --phased --PDFs --debug
```

Use `--phased` when the input contains useful phase information. Use `--debug` when investigating a result; it exposes candidate alleles, variant evidence and named exclusions. Add `--HPAs` for human platelet antigen results. RHD and RHCE are opt-in with `--RH`; read the prerequisites in Structural variants and RH first.

## Check completion

Inspect the log, output sample count and any failure summary. RBCeq2 can write results for successful samples while returning a non-zero exit status because other samples failed. A blood group marked `Undetermined` requires review even if the rest of the sample completed.

<!-- page -->

# Command reference

Provide `--vcf`, `--out` and `--reference_genome` for an analysis. Option names are case-sensitive.

| Option | Meaning and default |
| --- | --- |
| `--vcf PATH` | A single-sample VCF, a multi-sample VCF or a folder of single-sample `.vcf` / `.vcf.gz` files. |
| `--out PREFIX` | Prefix for output filenames. |
| `--reference_genome BUILD` | Required. `GRCh37` or `GRCh38`. |
| `--processes N` | Worker processes. Default `1`; CLI guidance estimates about 1 GB RAM per process. |
| `--phased` | Use phase information. Off by default. |
| `--no_filter` | Bypass allele exclusions based on VCF FILTER labels. Off by default. Other inference and input checks still apply. |
| `--debug` | Detailed logs. Default logging is at info level. |
| `--validate` | Run additional VCF validation. Off by default; adds processing time. |
| `--PDFs` | Generate one PDF report per successful sample. Off by default. |
| `--HPAs` | Include HPA results. Off by default. |
| `--RH` | Include RHD and RHCE. Off by default; input prerequisites apply. |
| `--min_size N` | Minimum indel/SV size for fuzzy matching, in bases. Default `10`. |
| `-h`, `--help` | Show command help and exit. |
| `-v`, `--version` | Show software and database versions and exit. |

## Migrating old commands

Remove `--depth`, `--quality` and `--microarray` from commands copied from the v2.4.0 PDF. They are not options in v2.4.4. The older example options `--allele_depth` and `--genotype_quality` are also absent.

RBCeq2 does not apply user-set read-depth or genotype-quality thresholds. Perform upstream QC before analysis. Its FILTER handling is more specific than the older description "PASS only"; see FILTER and missing evidence.

There is no `--haploid` option and no user-supplied sex option. The program infers copy context from the input genotypes and database coordinates.

<!-- page -->

# Prepare the VCF

## Basic requirements

Use a tab-delimited VCF with the standard fixed columns, followed by unique sample identifiers:

```text
#CHROM POS ID REF ALT QUAL FILTER INFO FORMAT SAMPLE
```

This line shows the column order; actual VCF fields must be separated by tabs. RBCeq2 accepts chromosome labels with or without `chr`. Use the reference build matching the VCF, and keep sample identifiers short and unique.

For retained variant records, `FORMAT` must contain `GT` exactly once as its first key. Genotype allele indices must refer to declared alleles: `0` is REF, `1` is the first ALT, `2` is the second ALT, and so on. Invalid indices and malformed genotypes are not treated as usable copy-number evidence.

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

Small variants are matched to database tokens using coordinates and REF/ALT representation. Normalize variant representations upstream and preserve genotype indices when splitting or merging records. For supported small-variant rows, RBCeq2 creates one token per ALT and recodes the genotype for each ALT. This does not imply general support for multiallelic structural-variant records.

Do not turn haploid `1` into diploid `1/1` just to make the file look uniform. That removes the copy information this release is designed to use. Likewise, do not change `.` into `0` or `0/0`.

Agreeing duplicate single-base substitution records without an SVTYPE tag are reconciled rather than counted as additional copies. A phased row is preferred, with phase-set support used when choosing between phased rows. Conflicting calls are not resolved by this reconciliation; inspect the log and original records.

A sparse or targeted VCF cannot establish that every relevant locus was tested. Broad compatibility with a VCF container, including gVCF-style inputs, does not imply that RBCeq2 uses reference blocks as a complete coverage model.

<!-- page -->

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

<!-- page -->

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

<!-- page -->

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

`--no_filter` bypasses these FILTER-based allele exclusions. It does not repair missing calls, create missing variants or bypass the genetic logic. For repeated rows, reconciliation and conflict checks still matter.

## Absent records and no-calls are different

An absent variant record means that the input does not contain that record. An explicit `.` or `./.` means the caller made no call. RBCeq2 records no-calls at defining loci and excludes alleles that require them under `no_call_at_defining_variant`.

The program can fall back to a reference allele when evidence is missing or excluded. It also synthesizes reference-state tokens at certain database-defined loci. These are assumptions within the inference model, not measured coverage or confirmed reference genotypes.

**A reference result can therefore reflect missing data.** Read the end-of-run no-call summary and relevant warnings, especially for sparse panels and failed probes. A retained, trustworthy call that contradicts reference can prevent fallback and leave an undetermined result instead.

The ABO c.261delG locus receives a specific warning when its evidence is not trusted because losing it can change the blood group result substantially.

<!-- page -->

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

<!-- page -->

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

<!-- page -->

# Structural variants and RH

Small variants usually require an exact database representation. Larger indels and structural variants can be matched approximately because their coordinates and lengths differ between records and curated definitions.

## Supply complete variant evidence

Bring small and large variants for each sample together in one VCF. Preserve GTs, sample identity, build and phase information when combining call sets. Retain relevant breakpoints outside gene boundaries; a gene-only subset can omit a deletion that spans the gene.

The reader handles supported symbolic alleles such as `<DEL>` and sequence-resolved indels. Relevant INFO fields include `SVTYPE`, `SVLEN`, `END` and breakpoint confidence intervals where provided. Recognizing a record format does not establish that all calls from its caller have been validated.

## What fuzzy matching does

For events meeting `--min_size` (default 10 bases), RBCeq2 compares chromosome, event type, position and length with database definitions. Compatible interval overlap can relax position and length tolerances. Length remains a hard gate: sufficient overlap does not rescue a size mismatch beyond the permitted tolerance.

It first retains the best record for each database definition, then applies deterministic selection per VCF event. A low score describes agreement between encodings; it is not a confidence score for the biological allele or phenotype.

Use `--debug` to review the selected database token and VCF event. A fuzzy match needs particular scrutiny around complex rearrangements, overlapping events and homologous genes. It does not assemble a hybrid or resolve arbitrary gene copy counts.

## RHD and RHCE

RHD and RHCE are excluded by default and enabled together with `--RH`. Their similar sequences make mapping and structural interpretation difficult. Include relevant large-variant evidence and inspect uncertain calls.

Use long-read data with structural-variant calls for the documented RH workflow. The current command help also permits RH gene copy number encoded as GT ploidy; this is interpreted using the single-gene-copy rules described earlier. It is not general support for short-read RH calls without suitable copy-number evidence, and it does not remove mapping or hybrid-allele limitations.

A missing-copy subtype inferred from GT ploidy does not identify a particular deletion breakpoint. A named deletion supported by a matched structural variant is a different kind of evidence.

## Hybrid alleles

Hybrid alleles are not currently supported by RBCeq2. Resolving these alleles requires nonlinear mapping with VACmap. A fuzzy structural-variant match or an inferred missing gene copy does not resolve a hybrid allele.

## Matching details

The next page records the current matching rules for readers who need to interpret a debug match. Most users can proceed directly to the output guide.

<!-- page -->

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

score = position_delta / (position_tolerance + 1)
      + length_delta / (length_tolerance + 1)
      - 0.5 when qualifying overlap is present
```

Position and length are in bases; fractional products are truncated to whole bases. CI_span is the larger sum of absolute offsets from CIPOS or CIEND. Qualifying interval overlap requires at least 10% reciprocal overlap. A position mismatch outside tolerance is rejected unless qualifying overlap is present. A length mismatch outside tolerance is always rejected. Type compatibility is checked before a match is accepted; the generic INDEL type can match a DEL or INS.

The tolerances are implementation defaults, not CLI options or recommended biological equivalence limits.

## Worked examples

**Same deletion interval and length.** Both deltas are zero. With qualifying overlap the score is `-0.5`, not zero. Lower scores are better.

**Insertion with a large size mismatch.** A 12,000-base database insertion and a 5,500-base VCF insertion at the same position differ by 6,500 bases. Even the relaxed 50% length allowance is 6,000 bases, so this pair is rejected.

## Selection and limitations

The matcher retains a best hit per database definition. The pipeline also selects at most one database result for a VCF event, using score and deterministic tie-breaks. It does not retain every equally plausible definition as an independent structural call.

This stage tolerates representation differences. It cannot demonstrate that an event is present when the upstream caller omitted it, determine a deletion's exact sequence from an approximate label, or fully resolve breakend and complex rearrangement structures.

Database breakpoints often artificially follow exon boundaries, making the encoded structural variant shorter than the underlying biological event. This can prevent matching to an SV in the VCF, even when both descriptions refer to the same event.

<!-- page -->

# Read genotype and phenotype outputs

For `--out result`, the main output files are:

| File | Contents |
| --- | --- |
| `result_geno.tsv` | Candidate genotype results by sample and blood group. |
| `result_pheno_numeric.tsv` | Numeric phenotype representation where available. |
| `result_pheno_alphanumeric.tsv` | Alphanumeric phenotype representation where available. |
| `result_<UUID>_log.txt` | Run details, warnings and the detailed trace when `--debug` is enabled. |
| `result_PDFs/` | Optional per-sample reports generated with `--PDFs`. |

Each TSV has samples as rows and blood groups as columns. The first column contains sample identifiers; its header includes the run UUID. The UUID links files from a run and is not itself the sample identifier. Sample rows and blood group columns are sorted.

## Cell syntax

- `/` separates genotype slots: `JK*01/JK*02`.
- `+` joins coexisting components within a Knops slot.
- Commas separate alternative genotype results.
- ` | ` separates alternative phenotype strings. Commas within a phenotype separate antigens.

Genotype, numeric phenotype and alphanumeric phenotype alternatives are independent sets: the first genotype is not guaranteed to correspond to the first phenotype in another cell. A slash can occur inside a phenotype label; do not apply genotype delimiter rules to phenotypes.

Special genotype slots such as `-`, `Novel_gene_deletion` and `Undetermined` are described in Read haploid and missing copy results.

## How phenotypes are combined

RBCeq2 combines antigen definitions from the candidate allele pairs, fills applicable reference antigen states and applies antithetical and blood-group-specific rules. It handles expression modifiers such as weak and partial; ambiguous expression can remain unknown. Numeric and alphanumeric forms are provided where the database supports them.

Genotype weights prioritize alleles within genetic rules. Antigen expression weights serve a different purpose: they combine expression states. Neither is a statistical confidence score.

FUT1, FUT2 and FUT3 contribute to linked H, secretor and Lewis interpretations. Both FUT1 and FUT2 genotype cells include the results from both genes. Other systems have specific rules too; phenotype inference is more than joining the two allele descriptions.

A missing or blank phenotype representation is not a negative antigen result. An undetermined or copy-related genotype deserves review alongside its phenotype, especially when the missing-copy label was inferred from GT ploidy rather than a named deletion allele.

<!-- page -->

# Troubleshooting and reproducibility

## Start with the log

Repeat the analysis with `--debug` and retain the exact command, software version, database version and reference build. Locate the affected sample and blood group. Read the variant pool, candidate definitions, phase sets and named exclusions together.

| Symptom | What to check |
| --- | --- |
| An expected allele is absent | All required variants, correct build and representation, no-calls, FILTER labels and subset/rank exclusions. |
| A surprising reference call | Missing records, failed probes, explicit no-calls, excluded defining evidence and reference fallback warnings. |
| A haploid row is refused | Whether the gene's reported loci agree; non-PAR evidence; valid GT indices; whether the caller really encodes copy number. |
| One allele with `Undetermined` | The reason the reference partner was ruled out, remaining phase constraints and evidence for a second allele. |
| A whole blood group is undetermined | Unsupported dosage or incompatible ploidy, unreadable evidence, and the named blood group refusal. |
| A sample is absent from all results | The sample-failure summary and traceback. Successful samples may still have output. |
| An unexpected structural allele | Selected VCF event, database token, event size/type and breakpoints. |
| More alternatives without phasing | Whether PS blocks and genotype orientation previously resolved those combinations. |

## Optional validation

`--validate` adds basic file, header and text checks. It logs problems without itself stopping analysis, and is not comprehensive VCF validation or QC. Its file-size check has a 2 GiB limit; this is a validator limit, not the main reader's input-size limit. Normal genotype checks run without this flag.

## Failures have different scopes

Some unsupported or contradictory calls are recorded as a blood-group-level refusal; the rest of the sample continues. A failure earlier in sample processing can skip the entire sample. Structural file problems can prevent input loading.

Use a distinct output prefix per run: TSV filenames are reused, while log filenames include a UUID. When some samples fail, RBCeq2 writes successful results and exits with status 1. When all samples fail, it writes no result TSVs and exits with status 1. Blood-group-level refusals do not necessarily produce a non-zero process exit, so checking the exit code alone is insufficient.

## Reproduce an unexpected result

Retain the input VCF and the database used, the full debug block and the run UUID. Compare biological results as sets of alternatives rather than assuming cell order is a ranking. Logs contain timestamps and run identifiers, so byte-for-byte output equality is not the reproducibility contract.

<!-- page -->

# Scope and database conventions

**NOT FOR CLINICAL USE**

## What RBCeq2 does not establish

RBCeq2 does not provide sequencing QC metrics, discover and report arbitrary novel variants, assemble hybrid alleles, or certify the upstream mapping and structural calls. The command-line application provides TSV results and optional per-sample PDFs; future GUI, website and automatic-update plans are not release features.

The name `Novel_gene_deletion` is a missing-copy reporting marker. It does not mean a new deletion has been discovered or characterized. Similarly, a fuzzy match is not confirmation of a structural allele's exact biological identity.

## Database v2.5.1

The bundled `db.tsv` is RBCeq2's curated representation of ISBT allele definitions. It includes GRCh37 and GRCh38 encodings, reference states, subtype relationships, genotype weights and phenotype descriptions. It is the reference used by the running program, not a live query of the ISBT service.

Some states implicit in allele nomenclature are made explicit in the database. The selected genome's reference sequence is not always the sequence associated with the reference blood group allele. This is why `_ref` and a reference allele name are different concepts.

Lane variants are variants where a transcript change results in the nucleotide present in the genomic reference. These are encoded as `_ref`: the allele definition requires no change at that position relative to the selected genomic reference. `_ref` is used for Lane variants as well as variants with an implicit reference state.

Whole-gene deletion definitions also provide subtype names for a gene copy inferred to be absent. Copy number alone supports that subtype-level label, not a specific deletion allele with known boundaries.

## Curated differences

RBCeq2 has intentional representation differences from ISBT source material, including reference-state encoding and handling of adjacent changes. Consult the bundled definitions and notes for the exact representation used for an allele; annotations should not be assumed to remove a token from its defining requirements.

Use the bundled database and its notes when checking a particular allele. Do not infer the current definition from an older PDF example or assume a database edit is just a display change: definitions and relationships affect candidate selection.

## Project information

Project, releases, issues and citation information are maintained at:

https://github.com/limcintyre/RBCeq2

For an issue report, include a shareable minimal example, relevant VCF rows and field definitions, expected and observed results, and the full current debug trace.

Use the repository's citation metadata when citing the software. Keep the software and database versions with exported results so another reader can identify the definitions and rules used.

# AI statement

The original RBCeq2 was written from scratch by hand. Starting with v2.4.4, all code, tests and documentation are written by AI and checked by humans. Code changes also go through thousands of test cases.
