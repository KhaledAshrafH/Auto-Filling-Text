<div align="center">

<img src="assets/Auto-Filling-Text-cover-modified.png" alt="Auto Filling Text cover" width="100%" />

# Auto Filling Text

**Google-style next-word suggestions in English and Arabic, powered by N-gram language models.**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/NLTK-154F5B?style=for-the-badge" alt="NLTK" />
  <img src="https://img.shields.io/badge/Tkinter-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Tkinter" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/auto-filling-text"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/Auto-Filling-Text/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**Auto Filling Text** is a search-box style auto-complete. As you type, it suggests the most likely next words, using **statistical N-gram language models** trained on large English and Arabic text corpora. It detects the input language automatically and picks the right model for the context length.

## ✨ Features

- **Bigram model**: suggests the next word after a single word.
- **Trigram model**: uses the last two words for more context-aware suggestions.
- **Bilingual**: English and Arabic models are trained at start-up, and the script is detected from the first character.
- **Ranked suggestions**: about ten candidates (10 for two-word context, 11 for one word), sorted by conditional probability.
- **Tkinter GUI**: a Google-like input box with a live suggestion list. Click a suggestion to complete the text.
- A generic `AutoFilling` class (`AutoFillingGeneral.py`) that builds an N-gram table for any `n`. The app uses it for bigrams; its suggestion lookup only works for `n = 2`, so trigrams have their own class in `main.py`.

## 🧠 How It Works

1. **Tokenise** the corpus with `nltk.word_tokenize`.
2. **Count** every *(context → next word)* pair, where the context is the previous `n − 1` tokens.
3. **Normalise** the counts into conditional probabilities: *P(word | context) = count(context, word) / count(context)*.
4. **Suggest** by looking up the last 1 or 2 typed words and returning the top-ranked next words.

## 💬 Example Suggestions

Real output from the models trained on the full corpora:

| You type | Model | Top suggestions |
|---|---|---|
| `New` | Bigram | York · Zealand · Jersey · Year · Hampshire · Orleans |
| `the United` | Trigram | States · Nations · Kingdom · Arab |
| `at the end` | Trigram | of · for · it |
| `I would like` | Trigram | to · the · them · people |
| `رئيس مجلس` | Trigram (Arabic) | إدارة · الوزراء · الهيئة |
| `وزير الخارجية` | Trigram (Arabic) | الإيطالي · الروسي · الأمريكي · الألماني |

## 📊 Datasets

| Corpus | Words | Articles | Tokens |
|---|---:|---:|---:|
| English (`10_million_words.txt`) | 10,000,618 | 14,441 | 11,468,564 |
| Arabic (`2_million_arabic_words.txt`) | 1,919,107 | 6,499 | 2,008,268 |

The articles come from the [News Articles Corpus](https://www.kaggle.com/datasets/sbhatti/news-articles-corpus) on Kaggle.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | Python 3 |
| **NLP** | NLTK (word tokenisation), Bigram & trigram language models |
| **GUI** | Tkinter, Pillow |
| **Data** | English corpus (~10M words, 14,441 articles), Arabic corpus (~2M words, 6,499 articles) |

## 📁 Project Structure

```text
Auto-Filling-Text
├── main.py                     # trigram model, model training & Tkinter GUI
├── AutoFillingGeneral.py       # generic N-gram model (used for bigrams)
├── 10_million_words.txt        # English corpus
├── 2_million_arabic_words.txt  # Arabic corpus
├── million_words.txt           # smaller English sample (not used by the code)
├── Info.txt                    # corpus statistics
└── AutoFillingGUI.pdf          # GUI walkthrough
```


## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- `pip install "nltk==3.8.1" pillow`
- The NLTK tokenizer data: `python -m nltk.downloader punkt`

### Run

```bash
git clone https://github.com/KhaledAshrafH/Auto-Filling-Text.git
cd Auto-Filling-Text
python main.py
```

> [!NOTE]
> Both languages are trained at start-up (the English model alone takes about two minutes), so the window takes a while to appear. Use NLTK 3.8.1: newer releases add a regex time limit that makes tokenising the 60 MB corpus in one call fail. The GUI shows a `google.png` logo, so place any image with that name next to `main.py`.

## 👥 Team

| Name | GitHub |
|---|---|
| Khaled Ashraf Hanafy | [@KhaledAshrafH](https://github.com/KhaledAshrafH) |
| Samah Moustafa Hussien | [@Samah-20190248](https://github.com/Samah-20190248) |
| Ayatullah Essam El-din | [@oshaesam1](https://github.com/oshaesam1) |

Built for the *Natural Language Processing* course at FCAI, Cairo University. Thanks to **Dr. Hanaa Bayomi Ali** for the guidance.

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
