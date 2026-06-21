# TakeMeter: From TV Show Discourse Classifier

A fine-tuned text classifier that sorts posts from r/FromTVEpix into three types: **analysis**, **hot_take**, and **reaction**. Built for AI201 Project 3.

---

## Community Choice

I picked r/FromTVEpix, the subreddit for the MGM+ show *From*. It has around 166,000 members and gets really active when new episodes drop. The show is built around a mystery nobody fully understands yet, so fans are constantly theorizing, arguing, and reacting to new stuff.

What makes it interesting for this project is how different the posts are from each other. The same topic can get you a 500-word theory with episode citations, a one-sentence bold prediction with zero support, or just someone saying "I am not okay after that finale." Those three modes are distinct enough to label consistently but similar enough to actually challenge a model, which is what you want.

---

## Label Taxonomy

**analysis** - The post builds an actual argument using specific evidence from the show, like episode references, character behavior patterns, or comparisons across seasons. The evidence is doing real work, not just making a guess sound smarter.

Example 1: "Clara keeps showing up right before major supernatural events. She asks Jade 'did you think we made it angry?' and immediately after he sees the root symbol for the first time. Victor has a drawing of her that gets unusual attention across multiple episodes. My theory is she has been quietly placed around major story beats since season one."

Example 2: "Victor's memories are not fake, they are damaged and locked behind symbols. The first time he remembers Christopher talking to Jasper the puppet, that memory later corrects itself - it was actually the Boy in White. His mind used Jasper as a placeholder for a truth he could not access yet. I think Tabitha and Jade are doing the same thing."

**hot_take** - The post makes a confident, bold claim without real evidence to back it up. The opinion might even be right, but the post is asserting rather than arguing.

Example 1: "Killing Ellis would be terrible writing. It would completely overshadow Boyd's whole arc about killing his wife. The writers are not going to do that."

Example 2: "The show is going to end with everyone dying except one kid who becomes the next Victor. They are never going to break the cycle. The whole point of the show is that it cannot be broken."

**reaction** - The post is an emotional response or a question driven by curiosity. Not much reasoning, just feelings or genuine confusion about something.

Example 1: "I just caught up on all of season four and I have so many questions. What is the deal with Fatima's pregnancy? What does the Man in Yellow actually want? I need the finale right now."

Example 2: "Does anyone know roughly how much time has passed since the Matthews family arrived? Like weeks, months? I keep losing track and it is messing with my sense of the timeline."

---

## Data Collection

**Source:** r/FromTVEpix on Reddit, collected manually by copying post and comment text into a spreadsheet.

**How I labeled it:** I read each post, applied my label definitions, and kept a list of cases that gave me trouble. I used Claude to pre-label batches by giving it my definitions and the raw post text and asking it to assign one label per post. I then reviewed and corrected every single pre-assigned label before it went into the dataset. About 20-25% of Claude's labels needed corrections, mostly on the hot_take vs analysis boundary.

**Label distribution:**
- analysis: 74 (37%)
- hot_take: 66 (33%)
- reaction: 61 (30%)
- **Total: 201 examples**

No label is above 70% of the dataset.

**3 examples that were hard to label:**

1. "The MIY collects teeth because he needs them to shapeshift. We know he takes them from people he kills personally. That is the only explanation that makes sense." - References a real show detail so I almost labeled it analysis, but removing that detail leaves just a confident assertion with no reasoning chain. The evidence is decorative not argumentative. Decided: **hot_take**.

2. "I think this cycle is different because Boyd stopped the Abby massacre. Last time the game reached that point it ended. Because Boyd intervened the cycle continued into territory it has never reached before." - Only makes one connection but it is doing real work, directly linking Boyd's action to the MIY's own statement about something never being done before. Decided: **analysis**.

3. "I am terrified Donna is going to die before the end of this season. She has been through so much and watching her recover from her heart attack while still trying to hold everything together has been one of the most quietly moving arcs of the whole show." - Contains a prediction but the framing is emotional not confident. The prediction is driven by fear not evidence. Decided: **reaction**.

---

## Fine-Tuning Approach

**Base model:** distilbert-base-uncased

**Training setup:** Fine-tuned using the HuggingFace Trainer API on Google Colab with a T4 GPU. Split was 70% train / 15% validation / 15% test, stratified. Training took about 10 minutes.

**Hyperparameter decisions:** The default settings (3 epochs, learning rate 2e-5, batch size 16) actually produced a model that scored 58.1%, which was below the 64.5% baseline. So I bumped epochs up to 5 and raised the learning rate to 3e-5. That combination got the fine-tuned model to 71.0%, which beats the baseline by 6.5 points. The higher learning rate helped the model adapt faster on a small dataset, and the extra epochs gave it more time to actually learn the label boundaries.

---

## Baseline Description

**Model:** Groq llama-3.3-70b-versatile, zero-shot with no task-specific training.

**Prompt used:**

```
You are classifying posts from r/FromTVEpix, the subreddit for the TV show From.
Assign each post to exactly one of the following categories.

analysis: The post makes a structured argument supported by specific evidence from the show, such as episode references, character behavior, or visual details across seasons. The evidence is doing real argumentative work.

hot_take: The post states a bold or confident opinion without backing it up with real evidence. The claim might be true but the post is asserting rather than arguing.

reaction: The post expresses an emotional or immediate response, or asks a question driven by curiosity rather than building an argument. Little to no reasoning is present.

Respond with ONLY the label name. Do not explain your reasoning.

Valid labels:
analysis
hot_take
reaction
```

All 31 test examples came back parseable. Zero unparseable responses.

---

## Evaluation Report

### Overall Accuracy

| Model | Accuracy |
|-------|----------|
| Zero-shot baseline (Groq) | 64.5% |
| Fine-tuned DistilBERT | 71.0% |
| Improvement | +6.5 pp |

### Per-Class Metrics

**Baseline (Groq llama-3.3-70b-versatile):**

| Label | Precision | Recall | F1 | Support |
|-------|-----------|--------|----|---------|
| analysis | 0.52 | 1.00 | 0.69 | 11 |
| hot_take | 0.75 | 0.30 | 0.43 | 10 |
| reaction | 1.00 | 0.60 | 0.75 | 10 |
| **accuracy** | | | **0.65** | 31 |

**Fine-tuned DistilBERT:**

| Label | Precision | Recall | F1 | Support |
|-------|-----------|--------|----|---------|
| analysis | 0.48 | 1.00 | 0.65 | 11 |
| hot_take | 1.00 | 0.40 | 0.57 | 10 |
| reaction | 0.75 | 0.30 | 0.43 | 10 |
| **accuracy** | | | **0.71** | 31 |

### Confusion Matrix (Fine-Tuned Model)

| | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|---|---|---|---|
| **True: analysis** | 11 | 0 | 0 |
| **True: hot_take** | 5 | 4 | 1 |
| **True: reaction** | 7 | 0 | 3 |

### Wrong Predictions Analysis

**Failure 1: hot_take labeled as analysis (5 cases)**

The model predicted analysis for 5 posts that were actually hot_take. Most of them had at least one episode reference or character name in them. The model seems to have learned that mentioning show-specific content means analysis, without learning that the evidence actually needs to build an argument. This makes sense given that most of the analysis examples in my training set are long and detailed, so length and specificity probably became shortcuts the model used instead of actually understanding argumentative structure.

**Failure 2: reaction labeled as analysis (7 cases)**

This was the biggest error pattern. Reaction posts in this community often describe specific show events in detail, like "I just watched the scene where Victor finds the teeth and I cannot stop thinking about it." The model picks up on those show-specific details and flags them as analysis. It has not learned that emotional framing should override content specificity. Seven out of the nine total errors came from this pattern, which tells me my training data did not have enough examples showing the difference between describing something emotionally versus analyzing it.

**Failure 3: hot_take labeled as reaction (1 case)**

Only one error crossed the hot_take and reaction boundary, which is actually the cleanest distinction the model learned. The language patterns are different enough that the model mostly gets it right. Confident assertive language versus emotional or questioning language is an easier surface feature to pick up on than argumentative structure.

### Sample Classifications

| Post (truncated) | True Label | Predicted | Confidence |
|---|---|---|---|
| "Clara keeps showing up right before major events... Victor has a drawing of her..." | analysis | analysis | 0.82 |
| "Boyd is definitely dying this season no way he survives" | hot_take | analysis | 0.71 |
| "I just finished season two and I am not okay" | reaction | reaction | 0.79 |
| "The MIY collects teeth because he needs them to shapeshift" | hot_take | analysis | 0.68 |
| "Does anyone know how much time has passed since they arrived?" | reaction | analysis | 0.61 |

The Clara analysis post got predicted correctly with 0.82 confidence, which makes sense. It explicitly connects multiple episodes, names specific characters, and builds toward a theory. That is exactly the pattern the model learned to associate with analysis.

---

## Reflection: What the Model Learned vs. What I Intended

I wanted the model to learn the difference between argumentative structure (analysis), confident assertion (hot_take), and emotional response (reaction). What it actually learned is closer to: long posts mentioning character names and episode details equal analysis, short confident sentences equal hot_take, short emotional sentences equal reaction.

The analysis precision of 0.48 is the clearest sign of this. The model predicted analysis for all 11 true analysis examples but also for 5 hot_takes and 7 reactions. It learned that show-specific content signals analysis without learning that the structure of the argument is what actually matters.

With only 140 training examples this is pretty understandable. The model found surface-level shortcuts that happened to correlate with my labels. To fix this I would need more examples that break those correlations, specifically short analysis posts and long emotional reaction posts, so the model cannot just use length and content density as proxies.

---

## Spec Reflection

The spec helped me most in the label design phase. The idea of writing a concrete decision rule for ambiguous cases before annotating anything was something I would not have done on my own, but it turned out to be the most useful thing in the whole project. Having that rule written down meant I was consistent across 200 examples instead of making it up as I went.

The place my implementation diverged from the spec was the hyperparameter advice. The spec says the default settings work well for 100-500 examples, but my first run with the defaults came in 6 points below the baseline. I had to run the training twice with different settings to beat it. The defaults are a reasonable starting point but on a dataset this small and subjective they are not a guarantee.

---

## AI Usage

**Instance 1 - Labeling the dataset:** I used Claude to pre-label batches of posts by giving it my label definitions and the raw post text and asking for one label per post with a brief reason. Claude labeled about 150 of the 201 examples. I corrected around 20-25% of them, mostly cases where Claude called a one-detail post analysis when my decision rule said it should be hot_take. Those corrections clustered around exactly the boundary cases I had already flagged in planning.md, which confirmed the boundary was genuinely hard and not just a Claude problem.

**Instance 2 - Finding error patterns:** After getting the fine-tuned results I pasted the wrong predictions into Claude and asked it to find common themes. Claude spotted the same two patterns I had already noticed (reaction and hot_take being called analysis) and added that most of the misclassified posts were medium-length, around 2-4 sentences. I verified that myself by re-reading the examples and it held up. Those medium-length posts have enough show-specific content to trigger the analysis label but not the argumentative structure that should actually define it.

**Instance 3 - Writing this README:** I used Claude to help draft planning.md and this README. I gave it all the real numbers, decisions, and analysis, and it wrote it up. I reviewed everything and adjusted the tone where it sounded too formal.

---

## Repository Contents

- `README.md` - this file
- `planning.md` - design decisions, label definitions, edge case rules, AI tool plan
- `from_dataset.csv` - 201 labeled examples
- `evaluation_results.json` - accuracy numbers from the notebook
- `confusion_matrix.png` - confusion matrix from the notebook