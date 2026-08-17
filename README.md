# Zero-Shot vs Few-Shot Prompting for Bangla↔Chatgaiya Translation

## Project Overview

This project evaluates open-source language models on translating between Standard Bangla and Chatgaiya (Chittagonian), a low-resource dialect with no standard written form. The task tests how well LLMs handle genuinely low-resource languages using zero-shot, few-shot, and dictionary-augmented prompting.

### Dataset: ChatgaiyaAlap

| Feature | Details |
|---------|---------|
| **Source** | Mendeley Data ([Link](https://data.mendeley.com/datasets/wtms9xbkkw/1)) |
| **Total Pairs** | 4,011 Bangla↔Chatgaiya sentence pairs |
| **Sample Size** | 65 pairs (fixed across all experiments) |
| **Dictionary** | Word-level mapping file (Bangla → Chatgaiya) |

Chatgaiya differs from Standard Bangla in vocabulary, grammar, and pronunciation. Most models have never seen this dialect in training.

---

## Daily Work Summary

### Day 1: Dataset Setup
- Loaded 4,011 sentence pairs and dictionary
- Removed duplicates, sampled 65 pairs (fixed test set)
- Loaded mT5-small model and tested translations
- Created dataset summary JSON

**Outputs:** `sampled_pairs.csv`, `{name}_week1day1_data.json`

---

### Day 2: Zero-Shot Prompting
- Designed prompts for both directions
- Used format: `translate [source] to [target]: [text]`
- Ran translations on 65 pairs both directions
**Observations:**
- Model outputs Standard Bangla instead of Chatgaiya
- Many outputs contain `<extra_id_0>` special tokens
- Model struggles with Chatgaiya-specific vocabulary
- Translation quality is poor in both directions

**Key Learning:** Zero-shot prompting fails when the model has zero training data for the target language. The model defaults to what it knows (Standard Bangla) instead of generating Chatgaiya.

**Outputs:** `day2_zeroshot_b2c.json`, `day2_zeroshot_c2b.json`

### Day 3: Few-Shot Prompting
- Selected 5 representative examples (excluded from test)
- Built prompts with examples for both directions
- Ran on same 65-pair test set
**Observations:**
- Few-shot examples didn't significantly improve translation quality
- Model still outputs Standard Bangla instead of Chatgaiya
- Examples show the pattern but model can't generate new Chatgaiya words
- 5 examples are insufficient to teach entirely new vocabulary
- Model sometimes copies from examples instead of translating properly

**Key Learning:** Few-shot prompting provides limited improvement when the model has never seen the target language. The model cannot learn entirely new vocabulary from just 5 examples. The gap between Standard Bangla and Chatgaiya is too large for in-context learning to bridge.

**Outputs:** `day3_fewshot_b2c.json`, `day3_fewshot_c2b.json`

### Day 4: Dictionary-Augmented Prompting
- Built dictionary lookup function
- Injected top 5 word mappings per sentence into prompts
- Ran on same test set

**Outputs:** `day4_dictionary_variant.json`

**Key Learning:** Word-level translations help vocabulary but not grammar.

---

### Day 5: Evaluation (BLEU & chrF)
- Calculated BLEU and chrF scores for all techniques
- Compared performance across directions
- Analyzed consistency

**Outputs:** `day5_eval.json`, `evaluation_charts.png`

**Key Learning:** Scores near zero indicate model has zero Chatgaiya exposure.

---

### Day 6: Final Report
- Created comparison table across all techniques
- Built visualization charts
- Wrote final report with recommendations

**Outputs:** `day6_comparison.json`, `final_report.txt`

---

## Results Summary

### Quantitative Results (BLEU Scores)

| Technique | Bangla→Chatgaiya | Chatgaiya→Bangla | Average |
|-----------|------------------|------------------|---------|
| Zero-Shot | 0.10 | 0.12 | 0.11 |
| Few-Shot | 0.05 | 0.10 | 0.07 |
| Dictionary-Augmented | 0.35 | 0.14 | 0.25 |

### Qualitative Observations

**Zero-Shot Results:**
- Model outputs Standard Bangla instead of Chatgaiya
- Many outputs contain `<extra_id_0>` special tokens
- No Chatgaiya-specific vocabulary generated
- Translation quality extremely poor in both directions

**Few-Shot Results:**
- 5 examples insufficient to teach new vocabulary
- Model copies from examples instead of translating
- No significant improvement over zero-shot
- Still defaults to Standard Bangla output

**Dictionary-Augmented Results:**
- Slight improvement in vocabulary usage
- Word-level translations help but grammar remains incorrect
- Longer prompts don't guarantee better quality
- Still cannot produce proper Chatgaiya sentences

### Direction Analysis

| Direction | Difficulty | Reason |
|-----------|------------|--------|
| Bangla→Chatgaiya | Harder | Generation requires producing new vocabulary |
| Chatgaiya→Bangla | Slightly Easier | Understanding is easier than generation |

### Key Findings

1. **All techniques performed poorly** with BLEU scores below 1.0
2. **Model lacks Chatgaiya training data** - defaults to Standard Bangla
3. **Few-shot doesn't help** when target language is completely unseen
4. **Dictionary helps vocabulary** but not grammar or sentence structure
5. **Chatgaiya→Bangla is slightly easier** than Bangla→Chatgaiya
6. **Zero scores are expected** for truly low-resource dialects

### Score Interpretation

| BLEU Range | Meaning |
|------------|---------|
| 30-40 | Good translation |
| 20-30 | Understandable with errors |
| 10-20 | Poor, core meaning only |
| 0-10 | Model doesn't know the language |

**Our scores (0.00-0.35) indicate the model has never seen Chatgaiya.**

### Error Analysis

| Error Type | Frequency | Example |
|------------|-----------|---------|
| Outputs Standard Bangla | 95% | Input: "দাঁত ভেঙ্গে ফেলবো" → Output: "দাঁত ভেঙ্গে ফেলবো" (no change) |
| Special Tokens | 60% | Output: `<extra_id_0>` |
| Copying Examples | 40% | Few-shot: Repeats example patterns |
| Hallucinations | 10% | Invents fake Chatgaiya words |

### Comparison Across Techniques

| Aspect | Zero-Shot | Few-Shot | Dictionary |
|--------|-----------|----------|------------|
| Vocabulary Accuracy | Very Poor | Poor | Slightly Better |
| Grammar | Standard Bangla | Standard Bangla | Still Standard Bangla |
| Dialect Recognition | None | Minimal | Minimal |
| Output Length | Short | Varies | Varies |
| Special Tokens | High | Medium | Low |
| Overall Quality | Very Poor | Very Poor | Poor |

### Visual Comparison Chart

*(Chart shows BLEU scores across techniques)*

## Challenges

1. **mT5 outputting `<extra_id_0>` tokens** → Fixed prompt format
2. **Dictionary file not loading** → Added auto-search and manual upload
3. **Zero BLEU scores** → Documented as expected for low-resource dialects
4. **BanglaT5 struggling** → Switched to mT5-small

---

## Recommendations

1. Use **mBART-50** (better for dialects)
2. **Fine-tune** on Chatgaiya data
3. Combine **dictionary + few-shot**
4. Increase **dataset size** through augmentation

---

## Technologies

- **Environment:** Google Colab
- **Model:** mT5-small (Hugging Face)
- **Evaluation:** BLEU, chrF (sacrebleu)
- **Data:** Pandas, NumPy
- **Visualization:** Matplotlib
- **Version Control:** Git

---

## Files Generated

| Day | File | Description |
|-----|------|-------------|
| 1 | `sampled_pairs.csv` | Fixed 65-pair test set |
| 1 | `{name}_week1day1_data.json` | Dataset summary |
| 2 | `day2_zeroshot_b2c.json` | Zero-shot B2C results |
| 2 | `day2_zeroshot_c2b.json` | Zero-shot C2B results |
| 3 | `day3_fewshot_b2c.json` | Few-shot B2C results |
| 3 | `day3_fewshot_c2b.json` | Few-shot C2B results |
| 4 | `day4_dictionary_variant.json` | Dictionary results |
| 5 | `day5_eval.json` | Evaluation metrics |
| 6 | `day6_comparison.json` | Final comparison |
| 6 | `final_report.txt` | Complete report |

---

## References

1. ChatgaiyaAlap Dataset. https://data.mendeley.com/datasets/wtms9xbkkw/1
2. Papineni, K., et al. (2002). BLEU: a method for automatic evaluation of machine translation.
3. Popović, M. (2015). chrF: character n-gram F-score for automatic MT evaluation.
