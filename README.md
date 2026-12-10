# TRAMT · Chinese–English–Russian Terminology Corpus

**[Browse the 395 trilingual terms](data/terms.tsv)** · **[Read the aligned examples and reference translations](https://github.com/yazhan123456/tramt-terminology-corpus-full)** · [Download the full corpus](https://github.com/yazhan123456/tramt-terminology-corpus-full/archive/refs/heads/main.zip)

How much does a translation model gain from seeing a term in use? This corpus was curated to compare a bilingual term pair, the same pair with a short bilingual example, and the same pair with a longer passage. The Chinese entries support translation into both Russian and English. Each entry links to its specific source and aligned examples.

## Inside the corpus

| Resource | Coverage | Unit |
| --- | ---: | --- |
| Terminology | 395 entries drawn from 11 documents | Chinese expression, English and Russian equivalents, entry type and context ID |
| Usage examples | 291 context records | Aligned short and long passages in all three languages. Several terms can share a context. |
| Translation benchmark | 198 aligned segments from 2 separate reports | Chinese segment with English and Russian reference translations, indexed by source spans |

The benchmark includes 130 segments from the report to the 20th National Congress of the Communist Party of China (2022) and 68 from the 2026 Report on the Work of the Government. Neither document supplied the indexed terminology examples. The original study used four translation models and five prompt conditions. Two conditions supplied no dictionary entries. The other three shared the selected entries and varied the material supplied for each term.

## Reading an entry

| ID | Chinese | English | Russian as recorded |
| --- | --- | --- | --- |
| `ramt:0142` | 区域协调发展战略 | coordinated regional development strategy | стратегии согласованного развития регионов |

Open the [worked example in the full corpus](https://github.com/yazhan123456/tramt-terminology-corpus-full#exploring-one-entry) to see this expression in context in all three languages. Its `context_id`, `third_plenum_20th_2024:regional`, links back to the [source spans](data/contexts.jsonl) for both example lengths. Both lengths use the same source document. The Russian column preserves the recorded word form, including inflection. This matters when comparing a term entry with how a model fits it into a new sentence.

## Fields that affect interpretation

- **Entry type.** The frozen dictionary labels 353 entries as `verbatim_source_form` and 42 as `editorial_normalized_or_template`. A normalized entry or a template can differ from the wording of the source passage. The `scope_note` column records the original usage instruction for the 20 entries that have one. The TSV uses standard quoting to preserve punctuation and embedded line breaks.
- **Source spans.** Each `[start,end]` pair indexes Unicode characters in the corresponding UTF-8 snapshot after newline normalization. Counting starts at zero and excludes the end position. Each test span belongs to one language. Multiple spans are joined with a newline unless the record specifies exact separators in `joiners`. Segment IDs are stable identifiers, not row numbers.
- **Paired evaluation.** The `score_set` field describes eligibility in the original four-model, five-condition analysis. The 158 `lexical_and_comet` segments and 14 `lexical_only` segments form the 172-segment common set for BLEU, chrF and TER. COMET uses the 158-segment subset. The other 26 segments remain indexed as `outside_paired_set`. These labels describe scoring coverage, not translation quality.

## Reproducing the passages from source editions

The [full-text repository](https://github.com/yazhan123456/tramt-terminology-corpus-full) provides the aligned examples and reference translations ready to use. To reproduce the extractions independently, the [source register](data/sources.json) lists a SHA-256 digest for every language edition and the publication links recorded in the archive where available. A publication page can differ in layout from the exact plain-text snapshot.

Place the matching `zh.txt`, `en.txt` and `ru.txt` snapshots together in each `snapshots/<doc_id>/` directory. Then run this command with Python 3.8 or later from the repository root.

```sh
python3 scripts/restore_texts.py snapshots ../tramt-restored-data
```

The script verifies all 39 snapshots, reconstructs the 291 contexts and 198 test segments, and writes them to a new directory alongside the term table and source register. The source documents and their translations retain their respective rights.
