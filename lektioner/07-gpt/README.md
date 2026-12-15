# Lektion 7: RNN, word embeddings, self-attention og GPT

Uge 41 · 6/10 2026 · Program: [joneikholm.dk/…/Lektion7/program.html](https://joneikholm.dk/ML_spring26/Lektion7/program.html)

## Pensum-begreber
RNN og hidden state · vanishing gradient → LSTM · GRU, bidirectional RNN · one-hot vs. dense embeddings · Word2Vec (CBOW, skip-gram) · token- og positional embedding · Query/Key/Value · attention: `softmax(Q·Kᵀ)·V` · causal mask · transformer block · fine-tuning vs. træning fra bunden

## Program

**Session 1: RNN og word embeddings**
1. **Hvorfor RNN?** Feedforward-netværk har ingen "hukommelse" af sekvenser. Mål: kunne forklare hidden state.
2. **Demo i simulationsværktøjet:** træn på "hello", derefter på "helllo". Hvad sker der? Se loss falde.
3. **Øvelse:** træn modellen på et ord med 7+ bogstaver. Eksperimentér med epochs og learning rate. Hvad gør et ord svært at lære?
4. **Word embeddings:** fra one-hot til dense vektorer, Word2Vec, Embedding Projector. Mål: kunne forklare, hvorfor lignende ord ender tæt på hinanden.

**Session 2: self-attention og GPT**

5. **Self-attention** med sætningen "hunden er glad": token- og positional embeddings → Q/K/V → scores → softmax → vægtet sum → FFN
6. **Byg nanoGPT trin for trin** i 8 blokke: hyperparametre · data (chunk/pad) · TextVectorization + x/y forskudt med 1 · causal attention mask · TokenAndPositionEmbedding · TransformerBlock · build/compile/fit · TextGenerator-callback
7. **Original vs. forbedret model:** 4 transformerblokke, AdamW + cosine decay, dropout, pre-LayerNorm, GELU. Loss ~1.0 mod 4+ før.
8. **Øvelse: nanoGPT på ny tekst.** Udskift Shakespeare, nå loss < 4.0, og forudsig ud fra en prompt.
9. **Øvelse: finetune Llama 3.2 3B** (Colab, T4 GPU, Unsloth):
   - Del 1: kør alle celler og sammenlign output før og efter træning
   - Del 2: skift til det alternative datasæt i celle 8
   - Del 3: byg dit eget instruction → output-datasæt (mindst 10 eksempler) og test med 3 spørgsmål

## Ressourcer
- [Find praktikvirksomhed med "CNN"](https://joneikholm.dk/ml/praktikplads-konvolution.html)
- [Word embeddings med dyrs nuttethed og størrelse (Word2Vec-blog)](https://tomytjandra.github.io/blogs/python/natural-language-processing/gensim/2020/04/24/understanding-word2vec-with-gensim-and-elang.html)
- [Visualisering af word embeddings (TF Projector)](https://projector.tensorflow.org/)
- [King − man + woman = queen-beregning](https://www.cs.cmu.edu/~dst/WordEmbeddingDemo/)
- [Self-attention (Google Sheet)](https://docs.google.com/spreadsheets/d/1WrBGFOF68VA_KUBkwncjAeIjSDOTESyorP4K4B9yMTU/edit)
- [MyGPT: Jons videoer](mini-gpt-videoer.md) ([original](https://docs.google.com/document/d/1IlF1RmfBjOe58NUZHCOjye55Qxk3DIOCJC_l5wBpZMI/edit))
- [Forbedret nanoGPT (Colab)](https://colab.research.google.com/drive/1zTS2WNtnr5arodGTzoGI-xKl9R1l0fwh)
- [NumPy-array forklaring](https://www.w3resource.com/numpy/ndarray/index.php): 2D-øvelser, anden halvdel
- nanoGPT og finetuning af LLM (kun delvist gennemgået i timen)
