# 🧠 Encoder-Decoder Model using PyTorch

This project demonstrates a simple implementation of an **Encoder–Decoder architecture** using PyTorch. It is one of the foundational models used in sequence-to-sequence (Seq2Seq) tasks such as machine translation, text summarization, and speech recognition.

---

## 🚀 Overview

The model consists of two main components:

* **Encoder**: Processes the input sequence and compresses it into a fixed-size **context vector**.
* **Decoder**: Uses this context vector to generate the output sequence.

---

## 🏗️ Architecture

Input Sequence → Encoder → Context Vector → Decoder → Output

---

## 📦 Tech Stack

* Python
* PyTorch

---

## 📌 Key Concepts

### 🔹 Encoder

* Uses an RNN to process the input sequence step-by-step
* Outputs the final hidden state as the **context vector**

### 🔹 Decoder

* Takes the context vector as the initial hidden state
* Generates output sequence step-by-step

---

## ⚠️ Limitation

The model uses a **fixed-size context vector**, which leads to an **information bottleneck**:

* Long sequences → Loss of important information
* Performance degrades for complex tasks

---

## 💡 Why Attention?

To overcome this limitation, **Attention Mechanisms** were introduced:

* Allows the model to focus on different parts of the input sequence
* Improves performance significantly

---

## 🔍 Decoding Strategies

### ✅ Greedy Decoding

* Selects the most probable token at each step
* Fast but may not produce optimal results

### ✅ Beam Search

* Keeps track of top-k sequences
* Produces better results but is computationally expensive

---

## 📁 Project Structure

```
.
├── seq2seq.ipynb
└── README.md
```

---

## ▶️ How to Run

```bash
pip install torch
python main.py
```

---

## 📊 Example

Input shape:

```
(batch_size, sequence_length, input_size)
(3, 7, 10)
```

Output:

```
Context vector shape: (1, 3, 20)
Decoder output shape: (3, 1, 5)
```

---

## 📈 Future Improvements

* 🔥 Add Attention mechanism
* 🔥 Replace RNN with LSTM/GRU
* 🔥 Move to Transformer architecture

---

## 🙌 Learning Outcome

* Understood Seq2Seq architecture
* Learned how RNN-based Encoder–Decoder works
* Explored decoding techniques (Greedy & Beam Search)

---

## ⭐ If you found this useful

Give this repo a ⭐ and feel free to connect!

---
