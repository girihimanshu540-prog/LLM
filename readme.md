# LLM Pipeline Explorer

LLM Pipeline Explorer is a small, browser-based teaching page that demonstrates how text moves through a simple language-model pipeline: vocabulary building, tokenization, embeddings, and sentence similarity.

## Run it

1. Open `index.html` in a modern browser.
2. Click **Build vocabulary** to create the vocabulary from the training sentences.
3. Use **Words kept** to keep the most frequent vocabulary entries. The table and any already-tokenized sentence update as you move the slider.
4. Enter a sentence and click **Tokenize** to see its tokens and character statistics.
5. In **Embeddings in 3D**, keep **Spelling-based** selected and click **Embed and plot** to create the chart and closest-pairs table.
6. To add your own text, enter it under **Try your own word or sentence** and click **Tokenize, embed & add to plot**.

No installation, build step, API key, or application backend is needed. The page is contained in `index.html`; its chart and optional meaning model are loaded from CDNs, so an internet connection is needed for those features.

## What it demonstrates

### Vocabulary and tokenization

- Training text is lowercased, and `.`, `,`, `!`, `?`, and `'` are treated as separate tokens.
- The vocabulary table assigns ID 0 to `[UNK]` and assigns other IDs in frequency order.
- The **Words kept** slider keeps the top N vocabulary tokens and updates their IDs.
- Known words appear as token chips. Unknown words are split into characters, with `##` before each character after the first.
- The page reports character count, token count, and characters per token.

### Embeddings and similarity

- **Spelling-based** mode creates a 64-number vector by hashing overlapping three-letter groups, then scales the vector to unit length.
- For the chart, the 64 values are grouped into three sums for x, y, and z. This simple projection is for demonstration, not a production embedding method.
- The **Closest pairs** table ranks sentence pairs with cosine similarity on their full vectors and shows the five highest scores.
- At least four non-empty sentences are needed to plot.
- Adding your own text shows its tokens and the first eight vector values, appends it to the sentence list, highlights it as a larger orange point, and lists its three closest sentences.

### Meaning-based mode

Meaning-based embeddings use Transformers.js 4.3.2 from jsDelivr and the `Xenova/all-MiniLM-L6-v2` feature-extraction model with mean pooling and normalization. Model download progress is shown; the model may be cached by the browser after the first download.

Meaning mode may not load when the page is opened directly as a `file://` URL. If loading fails, the page displays:

> Meaning mode needs the page served over http - using spelling-based instead

It then switches to spelling-based embeddings automatically. To use meaning mode, open the static page through HTTP.
