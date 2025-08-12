# SimpleTokenizer

A minimal JavaScript tokenizer that learns its vocabulary from a given text file (corpus.txt) and supports both encoding (text → token IDs) and decoding (token IDs → text).
Perfect for understanding the basics of tokenization without relying on external libraries.
---

## 📂 Project Structure
.
├── corpus.txt      # Source text used to build the vocabulary
├── token.js        # Main tokenizer logic & CLI tool
├── vocab.json      # Auto-generated vocabulary mapping
├── package.json
└── README.md

---

## ⚙️ How It Works

1. Read Corpus – Loads all the text from corpus.txt.
2. Tokenize Words – Splits the text into words by spaces.
3. Build Vocabulary – Assigns each unique word a unique token ID.
4. Save Mapping – Stores the word–ID mapping in vocab.json.
5. Uses the fixed vocabulary for:
   - **Encode:** Converts words into token IDs. Unknown words are given the ID -1..
   - **Decode:** Converts token IDs back into words. Unknown IDs become <UNK>.
6. **Extend Vocabulary-**If -1 appears during encoding, you can add that word to the corpus for future use.

---

## 🚀 Getting Started

```bash
# Clone or download this repo
git clone <your-repo-url>
cd <your-folder-name>

# Install dependencies (none needed for core functionality)
npm install

# Now run the code with code runner or node command. 