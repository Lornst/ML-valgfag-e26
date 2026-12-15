# Lektion 8: GPT del 2, lokale LLM'er med LM Studio

Uge 43 · 20/10 2026 · Program: [joneikholm.dk/ml/Lektion8/program.html](https://joneikholm.dk/ml/Lektion8/program.html) · [Quiz](https://joneikholm.dk/ML_spring26/Lektion8/quiz.html)

## Pensum-begreber
Antal parametre og modelstørrelse · kvantisering (4-bit; GGUF Q4_K_M på Windows/Linux, MLX på Apple Silicon) · logits → temperature → top-k → top-p → probabilistisk sampling · hvorfor lokale LLM'er (privatliv, GDPR, pris) · OpenAI-kompatibelt API · system prompt · chathistorik

## Program
1. **Installér LM Studio** (https://lmstudio.ai). Linux: hent via [Flatpak](https://flatpak.org/).
2. **Kør Qwen 3.5 0.8B** (ca. 800M parametre mod ca. 5M i vores egne modeller) og test "de 3 prompts":
   - Logik: "All mammals are warm-blooded. A whale is a mammal…"
   - Kode: find de to tal i en liste der ligger tættest på hinanden (korrekt svar for `[10, 3, 8, 1, 6]` er `(6, 8)`)
   - Kreativitet: forklar et neuralt netværk som en dramatisk teaterinstruktør (under 150 ord)
3. **Hvorfor lokale LLM'er:** data forlader ikke maskinen (læger, advokater, forsvar, finans), ingen pris pr. token, GDPR
4. **Sampling-parametre:**
   - *Temperature* dividerer logits før softmax. Lav = skarp og forudsigelig, høj = flad og kreativ.
   - *Top-K* beholder de K mest sandsynlige tokens (fast vindue).
   - *Top-P* beholder den mindste mængde tokens, hvis samlede sandsynlighed ≥ P (tilpasser sig konteksten).
   - Rækkefølge: logits → temperature → softmax → top-k → top-p → vægtet tilfældigt valg. Top-K = 1 giver deterministisk output.
   - Øvelse: sammenlign lav og høj temperatur, Top-K = 1, Top-P 0.5 og 0.99.
5. **Skalér op:** sammenlign Qwen 3.5 0.8B, 4B og 9B på de 3 prompts. Hvornår betyder størrelse noget, og hvad koster det i tid og hardware?
6. **Byg din egen AI-hjemmeside:** start serveren i LM Studio (`localhost:1234`, OpenAI-format), kald `/v1/chat/completions` fra Python, tilføj system prompt, parametre og historik, byg en lille side og del den med `ngrok http 1234`.

## Opgaver

### Opgave 1: de 3 prompts på Qwen 0.8B
Kør de tre prompts (logik, kode, kreativitet) fra punkt 2 på den lille model. Notér hastighed, præcision og ræsonnement: hvor imponerer den, og hvor fejler den?

### Opgave 2: sampling-parametre
Stil det samme spørgsmål flere gange i LM Studio:
- Lav vs. høj temperatur
- Top-K = 1: hvad sker der?
- Top-P = 0.5 vs. 0.99 på et kreativt spørgsmål

### Opgave 3: sammenlign modelstørrelser
Download Qwen 3.5 4B og 9B (4-bit), kør de 3 prompts på alle tre modeller og udfyld en tabel. Diskutér: hvor gør størrelsen en forskel, hvilken model passer til hvilken opgave, og hvad koster den store model i tid og hardware?

### Opgave 4: byg en AI-drevet hjemmeside
Start serveren i LM Studio (`localhost:1234`), kald `/v1/chat/completions` fra Python, tilføj system prompt, parametre og chathistorik, byg en lille hjemmeside med en use case, du selv vælger, og del den med `ngrok http 1234`.

## Ressourcer
- [Jons video: kør LLM på lokal pc](https://go.screenpal.com/watch/c0X0IBVG9VW)
- [Finetuning af LLM (Llama 3.1 8B, Medium)](https://medium.com/@rschaeffer23/how-to-fine-tune-llama-3-1-8b-instruct-bf0a84af7795)
- [Link til GPT-finetuning (OneDrive)](https://1drv.ms/f/c/2c52b13622a6896f/Eg_fpqDCFvRFu3buD3pMDb4Bu0OYPQR8_m9wP5MmMXla7g)
- LLM via API

### Ekstra materiale: hvordan bruger GPT et neuralt netværk til at træne sine vægte?
- [GPT-arkitektur](https://dugas.ch/artificial_curiosity/GPT_architecture.html)
- [Ordvektorer (gist)](https://gist.github.com/aparrish/2f562e3737544cf29aaf1af30362f469)
- [Continuous bag of words (CBOW), video](https://youtu.be/CsgiVnW401c)
- [Word embeddings, Jupyter Notebook](https://drive.google.com/file/d/1r-m1IMOEe42AAJSCC7opteHIr6i3aN4v/view)
