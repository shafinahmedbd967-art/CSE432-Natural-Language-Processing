<h1 align="center">💬 CSE432 · Natural Language Processing</h1>

<p align="center">
  From cleaning raw text to Transformers: lecture slides, math notes, my own exam notes and previous questions<br/>
  for the whole NLP course, arranged by midterm and final.
</p>

<p align="center">
  <img alt="Course" src="https://img.shields.io/badge/Course-CSE432-1f6feb">
  <img alt="University" src="https://img.shields.io/badge/Daffodil_International_University-CSE-006a4e">
  <img alt="Topics" src="https://img.shields.io/badge/Topics-Preprocessing_→_Transformer-8957e5">
  <img alt="My notes" src="https://img.shields.io/badge/My_notes-8_PDFs-2ea043">
  <img alt="Question papers" src="https://img.shields.io/badge/Previous_questions-12-d29922">
</p>

---

## 📌 At a glance

| | Midterm | Final |
|---|:---:|:---:|
| **Topics** | Text preprocessing → Naive Bayes | Neural networks → Transformer |
| **Slides and notes from faculty** | 7 | 7 |
| **My exam notes** | 4 | 4 |
| **Previous questions** | 7 | 5 |

### ✍️ About my notes

The 8 note PDFs (4 for the midterm, 4 for the final) are written in **Bangla**, exam-first. Each one is built around the previous question papers: every topic is tagged with the semesters it was asked in, the past questions are worked out step by step, and the topics most likely to come again are marked as important.

## 🗂️ Folder map

```
CSE432-Natural-Language-Processing/
├── Midterm/
│   ├── From Faculty/   Lecture 1-5 slides, N-gram slides, ANN math
│   ├── Notes/          my 4-part midterm notes
│   └── Question/       7 previous midterm papers
└── FInal/
    ├── Slides/         RNN, LSTM, Transformer and math notes
    ├── Notes/          my 4-part final notes
    └── Prev Ques/      5 previous final papers
```

---

## 📘 Midterm: classic NLP

| # | Topic | What it covers | Faculty material | My notes |
|:-:|---|---|---|---|
| 1 | **Introduction, preprocessing & parsing** | What NLP is and why it is hard; tokenization, stop words, stemming and lemmatization; regular expressions, minimum edit distance; context-free grammars and parse trees (CYK) | [Slides (pptx)](Midterm/From%20Faculty/Lecture_1%20-%20Introduction%20and%20Preprocessing.pptx) | [Part 1](Midterm/Notes/NLP%20Midterm%201%20-%20Intro%20Preprocessing%20Parsing.pdf) |
| 2 | **Bag of Words, vector space & TF-IDF** | Bag-of-words and n-gram features, documents as vectors, cosine and Euclidean similarity, TF-IDF and a simple document search | [Slides (pptx)](Midterm/From%20Faculty/Lecture_2_Bag_of_Words%20%26%20TF-IDF%20%282%29.pptx) | [Part 2](Midterm/Notes/NLP%20Midterm%202%20-%20BoW%20VSM%20TF-IDF.pdf) |
| 3 | **N-gram language models** | Chain rule and the Markov assumption, MLE probabilities, perplexity, Laplace / add-k smoothing, interpolation, discounting | [Lecture](Midterm/From%20Faculty/Lecture_3_N-gram.pdf) · [Extra slides](Midterm/From%20Faculty/Ngram_Slide.pdf) | [Part 3](Midterm/Notes/NLP%20Midterm%203%20-%20N-gram%20Language%20Models.pdf) |
| 4 – 5 | **Building models & Naive Bayes** | Types of machine learning, confusion matrix, overfitting; Naive Bayes text classification worked by hand; a softmax ANN example | [Lecture 4](Midterm/From%20Faculty/Lecture_4_Building_Models.pptx) · [Lecture 5](Midterm/From%20Faculty/Lecture_5_Naive_Bayes.pptx) · [ANN math](Midterm/From%20Faculty/ANN%20Math.pdf) | [Part 4](Midterm/Notes/NLP%20Midterm%204%20-%20Building%20Models%20and%20Naive%20Bayes.pdf) |

**Previous midterm questions:** [Fall 23](Midterm/Question/Natural%20Language%20Processing%20-%20Midterm%20-%20Fall%2023.pdf) · [Spring 24](Midterm/Question/Natural%20Language%20Processing%20-%20Midterm%20-%20Spring%2024.pdf) · [Fall 24](Midterm/Question/Natural%20Language%20Processing%20-%20Midterm%20-%20Fall%2024.pdf) · [Spring 25](Midterm/Question/Natural%20Language%20Processing%20-%20Midterm%20-%20Spring%2025.pdf) · [Summer 25](Midterm/Question/Natural%20Language%20Processing%20-%20Midterm%20-%20Summer%2025.pdf) · [Fall 25](Midterm/Question/Natural%20Language%20Processing%20-%20Midterm%20-%20Fall%2025.pdf) · [Summer 26](Midterm/Question/Natural%20Language%20Processing%20-%20Midterm%20-%20Summer%2026%20%281%29.pdf)

---

## 📗 Final: neural NLP

| Topic | What it covers | Faculty material | My notes |
|---|---|---|---|
| **ANN & multiclass classification** | Neurons, activation functions, forward pass, softmax, cross-entropy | [ANN sample math](FInal/Slides/ANN%20Sample%20Math%20%282%29%20%282%29.pdf) · [Multiclass notes](FInal/Slides/Multiclass_Classification_Notes%20%282%29.docx) | [Part 1](FInal/Notes/NLP%20Final%201%20-%20ANN%20and%20Multiclass%20%281%29.pdf) |
| **RNN** | Sequence modelling, the hidden state, vanishing gradients | [Lecture 11](FInal/Slides/Lecture_11_RNN%20%282%29.pdf) · [RNN math](FInal/Slides/RNN_Mathematical_Notes%20%282%29.pdf) | [Part 2](FInal/Notes/NLP%20Final%202%20-%20RNN%20and%20LSTM%20basics.pdf) |
| **LSTM** | Forget / input / output gates, cell state, step-by-step calculation | [LSTM math](FInal/Slides/LSTM_Mathematical_Note_Updated%20%281%29.pdf) | [Part 2](FInal/Notes/NLP%20Final%202%20-%20RNN%20and%20LSTM%20basics.pdf) |
| **Seq2Seq & BLEU** | Encoder–decoder models for translation, evaluating output with the BLEU score | [Detailed note](FInal/Slides/Detailed_Note_V2%20%281%29.pdf) | [Part 3](FInal/Notes/NLP%20Final%203%20-%20Seq2Seq%20and%20BLEU.pdf) |
| **Transformer** | Self-attention, queries / keys / values, multi-head attention, positional encoding | [Transformer note](FInal/Slides/transformer_note%20%281%29.pdf) | [Part 4](FInal/Notes/NLP%20Final%204%20-%20Transformer.pdf) |

**Previous final questions:** [Fall 24](FInal/Prev%20Ques/Natural%20Language%20Processing%20-%20Final%20-%20Fall%2024.pdf) · [Spring 25](FInal/Prev%20Ques/Natural%20Language%20Processing%20-%20Final%20-%20Spring%2025.pdf) · [Summer 25](FInal/Prev%20Ques/Natural%20Language%20Processing%20-%20Final%20-%20Summer%2025.pdf) · [Fall 25](FInal/Prev%20Ques/Natural%20Language%20Processing%20-%20Final%20-%20Fall%2025.pdf) · [Summer 26](FInal/Prev%20Ques/Natural%20Language%20Processing%20-%20Final%20-%20Summer%2026.pdf)

---

## 🧭 How to use this repo

1. **Midterm:** read my notes Part 1 → 4 next to the matching lecture slides. Each part starts with the topics that were asked before, so do those first, then practise the calculations by hand (edit distance, TF-IDF and cosine similarity, N-gram probabilities and perplexity, Naive Bayes).
2. **Final:** read my final notes Part 1 → 4 in order, since each topic builds on the previous one (ANN → RNN → LSTM → Seq2Seq → Transformer). Use the faculty math notes for the step-by-step calculations.
3. **Practise:** solve the previous papers for each exam, newest first, and check your answers against the worked solutions in the notes.

> 💡 `.pptx` files don't preview on GitHub: download them, or open them with PowerPoint or Google Slides.

---

<sub>Lecture slides, the course outline and previous question papers belong to the course teachers and Daffodil International University. They are collected here only as a study archive for fellow students. Notes and code are my own work unless the file says otherwise.</sub>

<p align="center"><b>Shafin Ahmed</b> · CSE, Daffodil International University · <a href="https://github.com/shafinahmedbd967-art">GitHub</a></p>
