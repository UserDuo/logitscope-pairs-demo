# LogitScope Pairs

**[Open the interactive comparison ↗](https://userduo.github.io/logitscope-pairs-demo/)** · [Example pairs](#example-pairs) · [Read the panels](#read-the-panels)

What happens to the next word when a single letter changes? Follow the same sentence through four language models. The two columns show the original sentence and its edited counterpart.

## Example pairs

| Explore | Edit | What to look for |
| --- | --- | --- |
| [Qwen3-8B](https://userduo.github.io/logitscope-pairs-demo/#trace?model=qwen3-8b&pair=LONG_ADJ%3Along_adj_005466_v027%3A0) | **favorite → favotite** | Select the first `color` on both sides. Its probability rises from 1.86% to 5.46% even though the token is unchanged. |
| [Llama-2-7B-chat](https://userduo.github.io/logitscope-pairs-demo/#trace?model=llama2-7b&pair=LONG_NOUN%3Anoun_018345_v053%3A0) | **gray → grey** | Both spellings occupy one token. Follow the comma and the next colour, `blue`, through the layers. |
| [BERT-base-uncased](https://userduo.github.io/logitscope-pairs-demo/#inspect?model=bert-base&pair=NOUN%3Ashort_noun_000172_v005%3A0) | **cat → cot** | At layer 12, the distributions for masked `sleeping` differ by 0.57474 bits. Move one word further to `bag` to see the divergence fall to 0.24158 bits. |
| [T5-base](https://userduo.github.io/logitscope-pairs-demo/#inspect?model=t5-base&pair=LONG_VERB%3Along_verb_006287_v061%3A0) | **show → snow** | Inspect the first predicted token for the missing word `can`. At layer 12 the divergence is 0.13507 bits. |

## Read the panels

1. **Find a pair.** Filter by source or part of speech, or type either spelling. Pick a sentence and click **compare**. Use the arrows to move through matching pairs.
2. **Keep the sentence fixed.** Change the model and click **compare**. **Copy link** saves a direct link to this model and sentence pair.
3. **Follow a prediction.** In Qwen3 and Llama 2, hover over tokens and click to pin them. The waterfall shows predictions across layers. Use **attention** to load saved heads, or **fork diff** to inspect the token edits.
4. **Inspect a masked word or span.** In BERT and T5, click a cell to change the layer and probe. The target is the edited word. Word +1 is the first following word. The Jensen–Shannon divergence (JSD) measures the difference between the two token distributions in bits. It ranges from 0 for identical distributions to 1 for distributions with disjoint support.

The two causal models predict the next token from preceding text. BERT predicts the first token of a masked word and T5 predicts the first answer token for a missing span. Intermediate layers are projected into vocabulary space for inspection. Compare the two sentences within each model first. Architecture, training and prediction task also vary across models.

## Coverage

This public edition includes 40 selected pairs, ten for each of four parts of speech, from eight source groups. Each model has a saved result for every pair. These examples illustrate individual predictions and cannot establish a population ranking of tokenizers.

The site runs in a modern browser with gzip stream support. It reads the saved files from GitHub Pages on demand. There is no inference server, account requirement or model download. The site cannot score new sentences.

Based on [LogitScope](https://github.com/SiddharthaG09/logitscope/tree/0273aef5df81a05640eeaf2a2ff00e02c55b6536).
