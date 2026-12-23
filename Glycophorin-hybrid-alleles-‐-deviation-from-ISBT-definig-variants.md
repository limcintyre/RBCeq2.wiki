# Glycophorin hybrid alleles matched by a recorded form

NOT FOR CLINICAL USE.

This document documents a deliberate deviation from the genomic definitions in the ISBT
blood group database. We seek input re our understanding of this.

For five glycophorin hybrid alleles RBCeq2 does not match the
genomic changes ISBT lists. It matches a recorded form: the changes that ISBT's own
description of the hybrid amounts to when laid on the reference genome.

Ruled by the maintainer on 23 December 2026. Coordinates are GRCh38 unless a column
says otherwise. GYPA, GYPB and GYPE lie on the minus strand of chromosome 4, so a c.
position that rises runs down the chromosome. Bases in token columns are plus-strand
bases, as a VCF writes them.

## 1. Summary

| Allele | ISBT name | ISBT lists on the genome | RBCeq2 matches | Seen in a sample |
|---|---|---|---|---|
| `GYP*501` | `GYP*Mur` | a 3.6 kb deletion in GYPB; a replacement and a duplication in GYPA exon 3 | 6 single bases in GYPB | yes, one assembled copy and 12 of 967 samples |
| `GYP*503` | `GYP*Bun` | the same deletion; a replacement in GYPB; a duplication in GYPA exon 3 | 5 single bases in GYPB | yes, 3 of 967 samples |
| `GYP*504` | `GYP*HF` | a 3.6 kb deletion in GYPB; a replacement in GYPB; a duplication in GYPA exon 3 | 11 single bases and one 3-base insertion in GYPB | no |
| `GYP*301.02` | `GYP*Dane` | a 20 bp deletion in GYPA exon 3; an insertion of 1,794 bases in GYPB | 5 single bases and one 3-base deletion in GYPA | no |
| `GYP*301.01` | `GYP*Dane` | as `GYP*301.02`, and one single base in GYPA | as `GYP*301.02`, and that single base | no |

The database table (`resources/db.tsv`) is not changed: its columns stay a mirror of
ISBT. The recorded forms are in `resources/allele_forms.tsv`, one line for each allele,
with what the form was worked out from, the samples it was seen in and who ruled it. An
allele with a line there is matched by that line's tokens and by nothing else.

## 2. An ISBT row makes two statements

The row of `GYP*501` in the ISBT database (release 22, 1 December 2026) holds:

| Column | Value |
|---|---|
| Allele | `GYP*501` or `GYP*Mur` |
| Phenotype | MNS:-3,4,7,10,20,34,35; S-s+, Mi(a+), Mur+, Hil+, MINY+, MUT+ |
| DNA change | `c.136+1_231del`; `c.137_204delins` (96 bases); `c.205_229dup` |
| Exon/intron | Intron 2-Exon 4; Exon 3; Exon 3 |
| Protein change | `p.(Asp46GlyfsTer2)`; `p.(Thr77AsnfsTer21)` |
| GRCh38 change | a deletion at chr4:143997578; a replacement at chr4:144119714; an insertion at chr4:144119688 |
| Comment | `GYP(B1-136-Bψ137-199-A200-229-B230-366)` |

These are two statements about the same allele, and they cannot both be true.

**The DNA-change columns** give a deletion, a replacement and a duplication. Taken as
written they say:

| ISBT DNA change | Taken as written |
|---|---|
| `c.136+1_231del` | GYPB loses 3,606 bp (143,997,579 to 144,001,184): its unused exon 3, the exon after it and half the one after that |
| `c.137_204delins` (96 bases) | GYPA exon 3 has 68 bases replaced by 96 |
| `c.205_229dup` | GYPA exon 3 has 25 bases repeated |

No carrier can hold them, and ISBT's own protein column for them is a frameshift and a
stop at residue 47.

**The comment column** gives `GYP(B1-136-Bψ137-199-A200-229-B230-366)`. It counts along
the transcript of the hybrid: GYPB to position 136, the unused exon 3 of GYPB from 137
to 199, bases of GYPA from 200 to 229, then GYPB again to 366. That agrees with ISBT's
phenotype for the row, a whole protein that carries the Mur antigen. Laid on the
reference it comes out as single-base changes in GYPB and nothing gained or lost.

So matching a VCF to ISBT's definition is still possible. The question is which of
ISBT's two statements counts as the definition. RBCeq2 takes the comment column, for
the reasons in section 3.

## 3. Why the DNA-change columns are not taken

1. **A carrier does not hold them.** Sample HG02165 has both copies assembled. One copy
   holds the bases the comment column amounts to (section 5). Across the 3,606 bp the
   deletion names, that copy differs from the reference at 13 single bases and has no
   base gained or lost; the other copy has 8 single-base differences and one inserted
   base. GYPA exon 3 is the reference, base for base, on both copies. No structural row
   of 30 bp or more lies in GYPB in the sample's long-read file.
2. **ISBT's row contradicts them.** The protein column, which follows from the three
   DNA changes, ends the protein at residue 47. The phenotype and the comment of the
   same row are a protein of 122 residues that carries Mur, Hil, MINY and MUT.
3. **The deletion would remove what the allele keeps.** The comment says the hybrid
   continues with GYPB from position 230 to 366. The 3.6 kb deletion removes the GYPB
   exons that those positions are.
4. **The 96 replacement bases are not DNA of either gene.** They are found nowhere in
   the region as one stretch and differ from GYPA exon 3 at 27 of 90 aligned places.
   Read three at a time they spell `DKHKRDTYAATPRAHEVSEISVRTVYPPEEET`: a peptide
   written back as bases. The replacement sequences of `GYP*503` and `GYP*504` read the
   same way.
5. **The numbers are the comment's numbers.** The three DNA changes use positions 136,
   137 and 229, the positions of the hybrid's transcript in the comment, but placed on
   the reference genes as if they were positions there. How ISBT produced the three
   changes is not known; this last point is an inference.

The rows of the other four alleles are of the same kind:

| Allele | ISBT DNA change | ISBT protein change | ISBT comment and phenotype |
|---|---|---|---|
| `GYP*503` | `c.136+1_231del`; `c.139_210delins` (94 bases); `c.211_229dup` | `p.(Glu47Ter)`; `p.(Thr77IlefsTer19)` | `GYP(B1-136-Bψ137-208-A209-229-B230-366)`; Mur+, Hil+, MINY+, MUT+ |
| `GYP*504` | `c.136_233del`; `c.139_159delins` (94 bases); `c.161_232+1dup` | `p.(Gly46ProfsTer55)`; `p.(Glu47Ter)` | `GYP(B1-136-Bψ137-159-A160-232-B233-369)`; Hil+, MINY+, MUT+ |
| `GYP*301.01` | `c.159_178del`; `c.161_178dup`; `c.191A>T` | `p.(Tyr53Ter)`; `p.(Arg54_Ala59dup)`; `p.(Glu64Val)` | `GYP(A1-159-BΨ160-175-A176-447)`; Mur+, DANE+ |
| `GYP*301.02` | `c.159_178del`; `c.161_178dup` | `p.(Tyr53Ter)`; `p.(Arg54_Ala59dup)` | none in release 22; the 2023 table gives the description of `GYP*301.01`; Mur+, DANE+ |

For `GYP*301` the duplication `c.161_178dup` is laid on the transcript of GYPB, where
c.161 and c.178 lie in different exons: it becomes an insertion of the 1,794 bases
between them (143,997,632 to 143,999,425).

## 4. Laying a description on the reference

GYPA has a working exon 3 (c.137 to c.232; 144,119,686 to 144,119,781). GYPB has a copy
of the same stretch (144,000,383 to 144,000,475) that it does not use, because the
first base of the intron after it is not a working splice signal. GYPB's copy is three
bases shorter. The reference stretches differ at these places and nowhere else between
them (bases in the direction the gene is read):

| GYPA c. position | 140 | 158 | 160 | 165-167 | 170 | 173 | 174 | 178 | 203 | 212 | 223 | 226 | 230 | 232+1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| GYPA | C | A | G | CAC | C | G | A | C | G | A | G | G | C | G |
| GYPB's copy | A | G | C | none | A | C | T | A | C | C | A | A | A | T |
| GYPB position (plus strand) | 144,000,472 | 454 | 452 | between 447 and 448 | 445 | 442 | 441 | 437 | 412 | 403 | 392 | 389 | 385 | 382 |
| GYPA position (plus strand) | 144,119,778 | 760 | 758 | 751-753 | 748 | 745 | 744 | 740 | 715 | 706 | 695 | 692 | 688 | 685 |

Two things are needed to read a description against this table.

- **The hybrid's numbering.** A description counts along the hybrid's transcript. Where
  the stretch counted is GYPB's copy, positions after the three missing bases are three
  lower than the GYPA c. position: hybrid position 200 is GYPA c.203, and 209 is c.212.
- **A boundary is the first place the genes differ.** `A200-229` says that from
  position 200 the bases are GYPA's. Between c.178 and c.203 the genes do not differ,
  so the stretch taken from GYPA begins somewhere after c.178; c.203 is the first place
  it shows.

The base at GYPB 144,000,454 (c.158) is left out of every form. The reference there is
the rarer base: 955 of 967 samples carry GYPA's base at it, whether or not they carry a
hybrid. The peptides ISBT gives for the GYPB-side hybrids have Tyr at residue 53, which
is that commoner base; on the reference base the residue would be Cys. Every carrier
seen holds the commoner base on both copies.

## 5. The five forms

Each was checked two ways: the REF base of every token is the reference at that
position in GRCh38 and in GRCh37; and the tokens, applied to the reference stretch of
the gene that receives, give the other gene's stretch base for base. GRCh37 positions
are the GRCh38 positions plus 921,153; both stretches were compared between the two
references base for base.

### `GYP*501` (Mur): GYPB holds GYPA's bases from c.203

`Bψ137-199-A200-229`: GYPA's bases over hybrid positions 200 to 229, which is GYPA
c.203 to c.232, the end of the exon. The splice signal after the exon is GYPA's too,
which is what lets GYPB use the exon.

| GRCh38 | GRCh37 | GYPA c. position |
|---|---|---|
| `144000412_G_C` | `144921565_G_C` | 203 |
| `144000403_G_T` | `144921556_G_T` | 212 |
| `144000392_T_C` | `144921545_T_C` | 223 |
| `144000389_T_C` | `144921542_T_C` | 226 |
| `144000385_T_G` | `144921538_T_G` | 230 |
| `144000382_A_C` | `144921535_A_C` | 232+1, the splice signal |

Evidence:

- One assembled copy of HG02165 holds exactly these six, and one more base 24 bp into
  the intron (144,000,358 A>C). The nearest places where the genes differ and the copy
  keeps GYPB's base are 144,000,294 below and 144,000,437 above, so the stretch taken
  from GYPA is at least 55 bp and at most 142 bp.
- That copy, read as protein, is `DKHKRDTYPAHTANEVSEISVRTVYPPEEET`, the peptide the
  2023 ISBT table gives for the exon of `GYP*Mur`, letter for letter.
- No other ISBT hybrid begins GYPA's bases at position 200.
- 12 of 967 samples in one short-read file hold the six, each `0/1`.

The first description of the gene (Huang and Blumenfeld, 1991; section 10) agrees with
this at every point it can be compared:

| The 1991 paper, for the Mur gene | Here |
|---|---|
| The gene is GYPB with an inner stretch replaced by the answering stretch of GYPA | the same, in the assembled copy |
| "no significant deletions or insertions had occurred" | no base gained or lost |
| The stretch begins between its nt 827 and 852 | between GYPA c.178 and c.203 (its numbering is the c. position plus 649) |
| The stretch ends between its nt 906 and 970 | between 25 and 89 bases into the intron: 144,000,358 and 144,000,294 |
| The least that came from GYPA is 55 bp | 144,000,358 to 144,000,412 is 55 bp |
| The base that begins the intron is GYPA's, restoring the splice signal | 144,000,382 |

The seventh base (144,000,358) is the paper's nt 906, the last base it shows to be
GYPA's. It is held by every one of the twelve and by the assembled
copy. The description does not reach into the intron, so the form leaves it out
(ruled). A carrier whose stretch ends before it is still matched.

### `GYP*503` (Bun): GYPB holds GYPA's bases from c.212

`Bψ137-208-A209-229`: the same, beginning at hybrid position 209, GYPA c.212. The base
at c.203 stays GYPB's.

| GRCh38 | GRCh37 |
|---|---|
| `144000403_G_T` | `144921556_G_T` |
| `144000392_T_C` | `144921545_T_C` |
| `144000389_T_C` | `144921542_T_C` |
| `144000385_T_G` | `144921538_T_G` |
| `144000382_A_C` | `144921535_A_C` |

Evidence: 3 of 967 samples (HG00766, HG02152, HG02156) hold these five and not
144,000,412 or 144,000,358. Read as protein, the five with the commoner base at
144,000,454 (which the three hold on both copies) give
`DKHKRDTYPAHTANEVSEISVTTVYPPEEET`, the peptide the 2023 table gives for `GYP*Bun`. No
carrier has an assembly.

**The three samples are not the gene first described.** The 1991 paper has the Bun gene
begin its GYPA stretch between c.203 and c.212, as here, and end it between 110 and 246
bases into the intron, with at least 131 bp from GYPA. A carrier of that gene would
also hold GYPA's bases at 144,000,358, 144,000,294 and 144,000,273. The three samples
hold none of them, and no sample of the 967 holds GYPA's base at 144,000,294 or
144,000,273. The three hold the exon ISBT describes for `GYP*Bun`, on a stretch that
ends within 24 bases of the exon. The form is the exon's five bases, so it matches
both; whether the three carry the allele first described is not established.

ISBT gives the same bases to `GYP*502` (`GYP*Hop`) on a GYPB that carries S. `GYP*502`
has no DNA change in the ISBT database and is not in `db.tsv`. The three samples carry
the reference base at the S/s position (143,999,443), so they are not it.

### `GYP*504` (HF): GYPB holds GYPA's bases from c.160

`Bψ137-159-A160-232`: GYPA's bases from c.160 to the end of the exon, which here has
GYPA's full 96 bases. The six tokens of `GYP*501`, and:

| GRCh38 | GRCh37 | GYPA c. position |
|---|---|---|
| `144000452_G_C` | `144921605_G_C` | 160 |
| `144000447_A_AGTG` | `144921600_A_AGTG` | 165-167, the three bases GYPB lacks |
| `144000445_T_G` | `144921598_T_G` | 170 |
| `144000442_G_C` | `144921595_G_C` | 173 |
| `144000441_A_T` | `144921594_A_T` | 174 |
| `144000437_T_G` | `144921590_T_G` | 178 |

Evidence: the description and the reference alone. The twelve tokens applied to the
reference, with the commoner base at 144,000,454, read as
`DKHKRDTYAATPRAHEVSEISVRTVYPPEEET`, the peptide the 2023 table gives for `GYP*HF`. No
carrier was found in the 967 short-read samples or the 658 long-read small-variant
files. The insertion is placed as
far down the chromosome as it goes. How a file writes it among the changed bases beside
it is not known.

### `GYP*301.02` (Dane): GYPA holds the bases of GYPB's copy over c.160 to c.178

`A1-159-BΨ160-175-A176-447`: the other way round. GYPA exon 3 holds GYPB's bases over
hybrid positions 160 to 175, which is GYPA c.160 to c.178, three bases shorter.

| GRCh38 | GRCh37 | GYPA c. position |
|---|---|---|
| `144119758_C_G` | `145040911_C_G` | 160 |
| `144119750_AGTG_A` | `145040903_AGTG_A` | 165-167, deleted |
| `144119748_G_T` | `145040901_G_T` | 170 |
| `144119745_C_G` | `145040898_C_G` | 173 |
| `144119744_T_A` | `145040897_T_A` | 174 |
| `144119740_G_T` | `145040893_G_T` | 178 |

Evidence: the description and the reference alone. The tokens applied to GYPA give
`TYPAHTANEV` at residues 52 to 61, as the 2023 table writes for the allele. That table
writes three of the single bases one position lower (c.172, c.173, c.177) than the
reference numbering gives; they are taken to be the same bases. No carrier was found.

### `GYP*301.01` (Dane): as `GYP*301.02`, and one more base

The six tokens of `GYP*301.02` and `144119727_T_A` (GRCh37 `145040880_T_A`), the one
single-base change of the database row, kept as the database has it.

This is the least certain line. The ISBT database of 2026 writes the change
`c.191A>T`, `p.(Glu64Val)`, at 144,119,727; by the reference c.191 is A and residue 64
is Glu. The ISBT table of 2023 writes `c.191T>A`, `p.Ile64Asn`; by the reference the
Ile is residue 65 and its middle base is c.194 (144,119,724), which is position 191
when counted on the hybrid. In the hybrid's own numbering, one residue shorter than
GYPA, residue 64 is the Ile and position 191 is its middle base, so the 2023 wording is
exact there, and the 2026 wording is what it becomes when that position is laid on GYPA.
On that reading the change is 144,119,724 A>T and not the base recorded. The two ISBT
versions do not agree and it has not been ruled. The form follows the current ISBT
database until it is.

## 6. What the program does

- At database load, each allele named in `resources/allele_forms.tsv` has its GRCh37
  and GRCh38 tokens replaced by the recorded ones. The load fails if a line names an
  allele the database does not hold exactly once, names one twice, lacks a build, or
  holds a different number of tokens in the two builds. A log line names each allele
  matched this way.
- Nothing else changes. The tokens are small variants and are matched as any small
  variant is: every token must be in the file.
- The forms lie one inside another: the five tokens of `GYP*503` are among the six of
  `GYP*501`, which are among the twelve of `GYP*504`. A file of unphased rows that
  holds the longer one is reported with the shorter one as well, as for any alleles so
  related. With phase read from the file, the longer one alone is reported.
- A row's FILTER is treated as for any small variant. In the short-read file the rows
  carry a filter that is a statistic over the site, which does not exclude a row.

Worked examples (GYP column):

| Sample and file | Rows held | Before | After |
|---|---|---|---|
| HG02165, short-read file, unphased | the six of `GYP*501`, each `0/1` | `GYP*00/GYP*00` | `GYP*00/GYP*501,GYP*00/GYP*503` |
| HG02165, long-read file, phase read | the six, in one phase set | `GYP*00/GYP*00` | `GYP*00/GYP*501` |
| HG00766, short-read file | the five of `GYP*503`, each `0/1` | `GYP*00/GYP*00` | `GYP*00/GYP*503` |
| HG02184, long-read file | five of the six; 144,000,389 is not in the file | `GYP*00/GYP*00` | `GYP*00/GYP*00` |
| made up: the twelve rows of `GYP*504` added to a real file | twelve, each `0/1` | `GYP*00/GYP*00` | `GYP*00/GYP*501,GYP*00/GYP*503,GYP*00/GYP*504` |
| made up: the six rows of `GYP*301.02` added to a real file | six, each `0/1` | `GYP*00/GYP*00` | `GYP*00/GYP*301.02` |
| made up: the same without the 3-base deletion row | five | `GYP*00/GYP*00` | `GYP*00/GYP*00` |

## 7. Limits

- **No serology.** None of the samples has a red cell typing here. That a copy holding
  the six bases gives the Mur antigen is ISBT's statement about the allele. What was
  observed is that the copy holds the DNA the description amounts to.
- **No transcript.** That GYPB uses the exon once the splice signal is GYPA's is taken
  from ISBT's account.
- **Three of the five have no carrier.** `GYP*504`, `GYP*301.01` and `GYP*301.02` rest
  on the description and the reference.
- **A file must hold every token.** In the long-read small-variant files, 7 of the 14
  carriers of the `GYP*501` or `GYP*503` bases that have a file lack one or more of
  them, and are not matched from those files.
- **`GYP*501` and `GYP*503` are told apart by one base** (144,000,412).
- **The three samples matched to `GYP*503` hold a shorter stretch than the Bun gene
  first described** (section 5).
- **One sample, HG00622, holds the six bases and a 119 kb duplication** already matched
  to `GYP*401.02`. Five genotypes are reported for it. Not adjudicated.
- **Other samples hold some of the bases without the splice signal**: three hold only
  144,000,403 and 412, eight only 403. They are matched to no hybrid.

## 8. Not covered

- `GYP*401` (Sch) and `GYP*402` (Dantu): crossovers between GYPB and GYPA, a
  duplication on the genome. Their database rows are of the same kind as the five, but
  what a carrier holds is a structural row, and they are matched as structural rows
  are. `GYP*401.02` is recorded as an observed duplication.
- `GYPB*04N.06`: ISBT describes a transcript, from a conference abstract. No change on
  the genome is published.
- `GYP*505`, `GYP*101.01` to `.04` and the remaining glycophorin hybrids: not examined
  here.

## 9. Undoing it

Removing an allele's line from `resources/allele_forms.tsv` returns that allele to the
tokens of its database row. If ISBT corrects a row, the line should be removed and the
row mirrored again.

## 10. Sources

- ISBT blood group database, system MNS, release 22 (applied 1 December 2026).
- ISBT table "Names for MNS (ISBT 002) blood group alleles", version 5.7, 30 September
  2023, for the peptides of the hybrid exons.
- Huang C-H, Blumenfeld OO. Molecular genetics of human erythrocyte MiIII and MiVI
  glycophorins. J Biol Chem 1991;266(11):7248-7255. The first description of the Mur
  (MiIII) and Bun (MiVI) genes: both are GYPB with an inner stretch replaced by GYPA's,
  with no deletion or insertion.
- GRCh38 and GRCh37 reference sequences of chromosome 4.
- One short-read file of 967 samples; 658 one-sample long-read small-variant files; one
  assembled sample (HG02165), both copies.
