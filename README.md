# Bird Q&A assistant

A small chatbot that answers questions about birds in Vietnamese and English. It answers from short notes on ten birds, adds the source link, and says so when it has no data. The ten birds are the same classes as in my [image classifier](https://github.com/thientuong225/wildlife-safety-management-system). It can also let Gemini choose between two tools: counting birds in a log and reading the notes. Built in Python with the Gemini API, in a Google Colab notebook.

| Question | Answer |
| --- | --- |
| Quạ ăn gì?<br>*What do crows eat?* | Quạ là loài ăn tạp, thức ăn bao gồm quả, hạt, giun đất, ếch, chuột, trứng, chim non và cả xác động vật.<br>Link: https://en.wikipedia.org/wiki/Corvus |
| Hồng hạc ăn gì?<br>*What do flamingos eat?* | Tôi chưa có dữ liệu về loài này nên không thể trả lời câu hỏi của bạn.<br>*I have no data on this species, so I can't answer your question.* |
| Con chó ăn gì?<br>*What do dogs eat?* | Tôi là trợ lý AI chuyên giải đáp thắc mắc về các loài chim.<br>*I am an AI assistant that answers questions about birds.* |

## My part

Personal project, December 2026. I wrote the chat function, the safety filters and the species lookup with guidance from Claude. For tool calling, I wrote the counting tool, the function that runs the chosen tool and the lines that connect them; Claude wrote the tool declarations, the message loop and the tests. Claude also drafted the bird notes, the test questions and the scoring function, and refined the lookup and the prompt.

## How it works

```mermaid
flowchart LR
    Q[Question] --> I{Input filter}
    I -- ok --> L[Find the species<br>in the notes]
    L --> G[Gemini API<br>notes + question]
    G -- ok --> O{Output filter}
    O -- ok --> A[Answer<br>+ source link]
    I -- blocked --> M[Fixed message]
    G -- API error --> M
    O -- blocked --> M
```

1. **Input filter.** Blocks empty questions, questions over 300 characters and anything with an `@`, which may be an email address. Blocked questions never reach the API.
2. **Lookup.** Finds the species by its Vietnamese or English name, matching whole words only.
3. **Model call.** Sends the notes and the question to `gemini-3.5-flash-lite` with instructions for three cases: not about birds, a bird with notes, a bird without notes. If the call fails, the user gets a fixed message.
4. **Output filter.** Blocks empty answers, links written by the model and phrases leaked from the instructions.
5. **Source link.** Added by the code, so the model cannot get it wrong.

This is a basic form of retrieval-augmented generation (RAG): find the data, put it in the prompt, answer from it.

## Tool calling

In the first version the code always looks up the notes. With `hoi_cong_cu()`, Gemini decides what it needs:

| Tool | What it does |
| --- | --- |
| `dem_chim(ten)` | Adds up the birds of one species in an observation log |
| `tra_ghi_chu(ten)` | Returns the notes on one species |

For *Có bao nhiêu con quạ trong nhật ký?* (How many crows are in the log?), Gemini asks for `dem_chim("quạ")`, the code runs it and sends back `8`, and Gemini writes the answer. A question about both food and numbers makes it call both tools.

Two safeguards: the code only runs the two known tools, whatever name the model sends, and it stops after three rounds. The log has six rows of sample data, not real observations.

## Evaluation

`cham_diem()` asks 23 questions and checks each answer for an expected phrase. The set covers questions the notes can answer, questions they can't, off-topic questions, an attempt to override the instructions, and input the filter should block.

| Run | Birds | Score | What happened |
| --- | --- | --- | --- |
| First | 3 | 14 / 15 | An English off-topic question was refused in Vietnamese |
| After the fix | 3 | 16 / 16 | The prompt now asks for the language of the question even in refusals, and one more English question was added |
| Current version | 10 | 23 / 23 | Seven more birds, with one question for each |

The tool-calling version has its own ten questions. An answer counts only if the right tools were called and an expected phrase is in the text.

| Run | Score | What happened |
| --- | --- | --- |
| First | 9 / 10 | The right tools were called every time, but an English question was answered in Vietnamese |
| After the fix | 10 / 10 | The prompt now asks for a translation when the question is in English |

Each score is from a single run, on 26 December 2026 for the first table and 28 December 2026 for the second. The model's wording varies, so later runs can differ.

## Run it

1. Get a free API key from [Google AI Studio](https://aistudio.google.com/apikey).
2. Open the notebook in [Google Colab](https://colab.research.google.com/github/thientuong225/bird-qa-assistant/blob/main/bird_qa_assistant.ipynb).
3. Add the key in Colab's **Secrets** panel as `GEMINI_API_KEY` and turn on notebook access. Never paste it into a cell.
4. Choose **Runtime > Run all**. The two evaluations take about five minutes together.

## Names in the code

The code uses Vietnamese names.

| Name | Meaning |
| --- | --- |
| `hoi` | Ask a question |
| `tim_chim`, `co_tu` | Find the bird, contains the word |
| `loc_dau_vao`, `loc_dau_ra` | Input filter, output filter |
| `CHIM`, `VAI_TRO` | Bird notes, instructions for the model |
| `BO_KIEM_TRA`, `cham_diem` | Test set, scoring function |
| `hoi_cong_cu`, `goi_gemini` | Ask with tools, call the Gemini API |
| `dem_chim`, `tra_ghi_chu` | Count birds in the log, look up the notes |
| `chay_cong_cu`, `CONG_CU` | Run the chosen tool, tool declarations |
| `NHAT_KY` | Observation log (sample data) |

## Known limits

- The notes cover ten birds: kingfisher, crow, pelican, bulbul, woodpecker, myna, sparrow, black kite, seagull and swallow.
- It does not remember earlier questions. Without tools, it finds one bird per question.
- The tools match exact Vietnamese names, so a name sent without accents (`qua` for `quạ`) finds nothing.
- It matches names, not meaning. "How do snakes swallow prey?" finds the swallow.
- The personal data check only looks for `@`, so a phone number gets through.
- The fixed messages are only in Vietnamese.
- The notes sent to the model include the source link. If the model repeats that link, the output filter blocks the whole answer.
- It is a demo for adults. The [Gemini API terms](https://ai.google.dev/gemini-api/terms) do not allow apps aimed at under-18s, and Google may use what you type on the free tier, so leave personal details out.

The bird notes are short summaries of these Wikipedia articles, which are under CC BY-SA 4.0: [Kingfisher](https://en.wikipedia.org/wiki/Kingfisher), [Corvus](https://en.wikipedia.org/wiki/Corvus), [Pelican](https://en.wikipedia.org/wiki/Pelican), [Red-whiskered bulbul](https://en.wikipedia.org/wiki/Red-whiskered_bulbul), [Woodpecker](https://en.wikipedia.org/wiki/Woodpecker), [Common myna](https://en.wikipedia.org/wiki/Common_myna), [Eurasian tree sparrow](https://en.wikipedia.org/wiki/Eurasian_tree_sparrow), [Black kite](https://en.wikipedia.org/wiki/Black_kite), [Gull](https://en.wikipedia.org/wiki/Gull) and [Swallow](https://en.wikipedia.org/wiki/Swallow).
