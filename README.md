# LogitScope Pairs

**[Open the interactive comparison ↗](https://userduo.github.io/logitscope-pairs-demo/)** · [Full study](#full-study) · [Layer replays](#example-pairs) · [Read the panels](#read-the-panels)

What happens to a prediction when a single letter changes? Explore **22,051 sentence pairs × 4 models** in a browser. Each of the 88,204 saved results compares an original sentence with its variant.

## Full study

Open the same pair in [Qwen3](https://userduo.github.io/logitscope-pairs-demo/#study?model=qwen3-8b&pair=247047&probe=1), [Llama 2](https://userduo.github.io/logitscope-pairs-demo/#study?model=llama2-7b&pair=247047&probe=1), [BERT](https://userduo.github.io/logitscope-pairs-demo/#study?model=bert-base&pair=247047&probe=1) or [T5](https://userduo.github.io/logitscope-pairs-demo/#study?model=t5-base&pair=247047&probe=1). Qwen3 splits `favotite` into three pieces. In the batch experiment, the probability of the first token of the following word `color` rises from 1.75% to 5.88%, with a JSD of 0.24170 bits.

1. **Find a pair** by spelling, a multiword phrase, archive ID such as `247047`, or study index such as `#22051`. Use the range menu to browse 100 matches at a time. Source, part of speech, split and change filters apply together. Some pairs occur in multiple sources and count once.
2. **Compare the same edit** by changing the model or clicking another model in the table. Results update automatically. If the current change filter would exclude the pair in the other model, it clears. Use **Copy link** to share the pair, model and probe.
3. **Select a word** in the strip above both sentences. Target is the edited word. The remaining buttons count words after it. The underlined spans mark the probe. Each column shows the observed first token, its probability, the entropy of the prediction distribution in nats and the top three predictions. A leading ▁ represents whitespace. JSD uses the full distributions, in bits.
4. **Inspect relative power shifts** at 64 wavelet scales. For each pair we divide the variant–root power difference by the mean power of both sentences across all scales and positions. The chart averages over positions at each scale and displays percentages rounded to 0.1 percentage points. Its vertical range adapts to the selected pair. The table reports the mean signed change and the mean absolute local change before cancellation. Wavelet Rényi entropy uses the normalized power over scales and positions for each sentence, with α = 2.5. ΔH is the variant value minus the root value.
5. **Choose Held out** to inspect paired SHAP contributions to the XGBoost prediction of word +1 JSD. Each feature's contribution is shown in bits for that pair. The 4,385 held-out pairs have these estimates. The other groups contain 16,963 fit pairs, 679 overlap pairs and 24 pairs without a following word.

| Probe | Target | +1 | +2 | +4 | +8 | +16 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Pairs per model | 22,051 | 22,027 | 19,760 | 15,847 | 9,624 | 3,185 |

Unavailable probes are disabled. The comparison table always reports JSD at +1 and uses N/A when no word follows. The same 22,051 pairs contribute to the wavelet summaries for each model. In 48 contexts, potentially identifying text is masked for public display. Measurements are unchanged.

## Example pairs

The **Layer replay** view opens a separate set of 40 detailed captures with layer and attention controls. Twenty-five pairs also occur in the full study. Capture settings can affect the measurements, so the numbers below apply to the replay run only. Return via **Full study** to use the batch results.

| Explore | Edit | What to look for |
| --- | --- | --- |
| [Qwen3-8B](https://userduo.github.io/logitscope-pairs-demo/#trace?model=qwen3-8b&pair=LONG_ADJ%3Along_adj_005466_v027%3A0) | **favorite → favotite** | Select the first `color` on both sides. Its probability rises from 1.86% to 5.46% even though the token is unchanged. |
| [Llama-2-7B-chat](https://userduo.github.io/logitscope-pairs-demo/#trace?model=llama2-7b&pair=LONG_NOUN%3Anoun_018345_v053%3A0) | **gray → grey** | Both spellings occupy one token. Follow the comma and the next colour, `blue`, through the layers. |
| [BERT-base-uncased](https://userduo.github.io/logitscope-pairs-demo/#inspect?model=bert-base&pair=NOUN%3Ashort_noun_000172_v005%3A0) | **cat → cot** | At layer 12, the distributions for masked `sleeping` differ by 0.57474 bits. Move one word further to `bag` to see the divergence fall to 0.24158 bits. |
| [T5-base](https://userduo.github.io/logitscope-pairs-demo/#inspect?model=t5-base&pair=LONG_VERB%3Along_verb_006287_v061%3A0) | **show → snow** | Inspect the first predicted token for the missing word `can`. At layer 12 the divergence is 0.13507 bits. |

## Read the panels

These controls apply to the layer replays. For the default view, see [Full study](#full-study).

1. **Find a pair.** Filter by source or part of speech, or type either spelling. Pick a sentence and click **compare**. Use the arrows to move through matching pairs.
2. **Keep the sentence fixed.** Change the model and click **compare**. **Copy link** saves a direct link to this model and sentence pair.
3. **Follow a prediction.** In Qwen3 and Llama 2, hover over tokens and click to pin them. The waterfall shows predictions across layers. Use **attention** to load saved heads, or **fork diff** to inspect the token edits.
4. **Inspect a masked word or span.** In BERT and T5, click a cell to change the layer and probe. The target is the edited word. Word +1 is the first following word. The Jensen–Shannon divergence (JSD) measures the difference between the two token distributions in bits. It ranges from 0 for identical distributions to 1 for distributions with disjoint support.

The two causal models predict the next token from preceding text. BERT predicts the first token of a masked word and T5 predicts the first answer token for a missing span. Intermediate layers are projected into vocabulary space for inspection. Compare the two sentences within each model first. Architecture, training and prediction task also vary across models.

## Coverage

The full study includes 22,051 matched pairs across eight source groups. The 40 layer replays include ten examples for each part of speech. Across-model differences also reflect training data, architecture and prediction task.

The site runs in a modern browser with gzip stream support. It reads the saved files from GitHub Pages on demand. There is no inference server, account requirement or model download. The site cannot score new sentences.

Based on [LogitScope](https://github.com/SiddharthaG09/logitscope/tree/0273aef5df81a05640eeaf2a2ff00e02c55b6536).
