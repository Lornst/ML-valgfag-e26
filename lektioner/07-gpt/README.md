# Lektion 7: RNN, word embeddings, self-attention og GPT

Uge 41 · 6/10 2026 · Program: [joneikholm.dk/…/Lektion7/program.html](https://joneikholm.dk/ML_spring26/Lektion7/program.html)

## Pensum-begreber
RNN og hidden state · vanishing gradient → LSTM · GRU, bidirectional RNN · one-hot vs. dense embeddings · Word2Vec (CBOW, skip-gram) · token- og positional embedding · Query/Key/Value · attention: `softmax(Q·Kᵀ)·V` · causal mask · transformer block · fine-tuning vs. træning fra bunden

## Program

**Session 1: RNN og word embeddings**
1. **Hvorfor RNN?** Feedforward-netværk har ingen "hukommelse" af sekvenser. Mål: kunne forklare hidden state.
2. **Demo i simulationsværktøjet:** træn på "hello", derefter på "helllo". Hvad sker der? Se loss falde.
3. **Øvelse:** se [Opgave 1](#opgave-1-lær-et-ord-i-simulationsværktøjet)
4. **Word embeddings:** fra one-hot til dense vektorer, Word2Vec, Embedding Projector. Mål: kunne forklare, hvorfor lignende ord ender tæt på hinanden.

**Session 2: self-attention og GPT**

5. **Self-attention** med sætningen "hunden er glad": token- og positional embeddings → Q/K/V → scores → softmax → vægtet sum → FFN
6. **Byg nanoGPT trin for trin** i 8 blokke: hyperparametre · data (chunk/pad) · TextVectorization + x/y forskudt med 1 · causal attention mask · TokenAndPositionEmbedding · TransformerBlock · build/compile/fit · TextGenerator-callback
7. **Original vs. forbedret model:** 4 transformerblokke, AdamW + cosine decay, dropout, pre-LayerNorm, GELU. Loss ~1.0 mod 4+ før.
8. **Øvelse:** se [Opgave 2](#opgave-2-nanogpt-på-ny-tekst)
9. **Øvelse:** se [Opgave 3](#opgave-3-finetune-llama-32-3b)

## Opgaver

### Opgave 1: lær et ord i simulationsværktøjet
Træn modellen til at lære et ord på 7 eller flere bogstaver. Eksperimentér med epochs og learning rate. Diskutér: hvad gør et ord svært eller nemt at lære?

### Opgave 2: nanoGPT på ny tekst
- Udskift Shakespeare-teksten med en anden tekst (bog eller artikel)
- Mål: loss < 4.0
- Vis at modellen kan forudsige ud fra en prompt, f.eks. "to be or not to be"
- Kode: [Forbedret nanoGPT (Colab)](https://colab.research.google.com/drive/1zTS2WNtnr5arodGTzoGI-xKl9R1l0fwh) · [Mini GPT-videoer](mini-gpt-videoer.md)

### Opgave 3: finetune Llama 3.2 3B
Udleveret Colab-notebook (T4 GPU, Unsloth). Fine-tuning betyder at fortsætte træningen af en færdig model på dine egne data.
- **Del 1:** kør alle celler, og sammenlign output før og efter træning
- **Del 2:** skift til det alternative datasæt i celle 8, og sammenlign svarene
- **Del 3:** byg dit eget instruction → output-datasæt (mindst 10 eksempler) om et emne, du vælger, og test med 3 spørgsmål

## Ressourcer
- [Find praktikvirksomhed med "CNN"](https://joneikholm.dk/ml/praktikplads-konvolution.html)
- [Word embeddings med dyrs nuttethed og størrelse (Word2Vec-blog)](https://tomytjandra.github.io/blogs/python/natural-language-processing/gensim/2020/04/24/understanding-word2vec-with-gensim-and-elang.html)
- [Visualisering af word embeddings (TF Projector)](https://projector.tensorflow.org/)
- [King − man + woman = queen-beregning](https://www.cs.cmu.edu/~dst/WordEmbeddingDemo/)
- [Self-attention (Google Sheet)](https://docs.google.com/spreadsheets/d/1WrBGFOF68VA_KUBkwncjAeIjSDOTESyorP4K4B9yMTU/edit)
- [MyGPT: Jons videoer](mini-gpt-videoer.md) ([original](mini-gpt-videoer.md))
- [Forbedret nanoGPT (Colab)](https://colab.research.google.com/drive/1zTS2WNtnr5arodGTzoGI-xKl9R1l0fwh)
- [NumPy-array forklaring](https://www.w3resource.com/numpy/ndarray/index.php): 2D-øvelser, anden halvdel
- nanoGPT og finetuning af LLM (kun delvist gennemgået i timen)
