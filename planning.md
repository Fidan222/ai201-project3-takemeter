# TakeMeter Planning - From TV Show Discourse Classifier

## Community

I chose r/FromTVEpix, the subreddit for the MGM+ show *From*. It has around 166,000 members and is really active - new posts and comments go up constantly, especially when a new episode drops. The show is built around a mystery that nobody fully understands yet, which means fans are constantly theorizing, arguing, and reacting to new developments.

What makes this community interesting for a classification task is how wildly different the posts are in terms of quality and approach. Some people write long detailed theories connecting dots across four seasons of the show. Some people just say "Boyd is definitely dying this season, no way he survives" with zero explanation. And some people are just posting like "I just finished season two and I am not okay." Those three modes of posting are really distinct once you start reading through the sub, and that variation is what makes the labels meaningful.

---

## Labels

I landed on three labels.

**analysis** - The post builds an actual argument using specific evidence from the show, like referencing particular episodes, character behavior, visual details, or patterns across seasons.

Example 1: "Clara keeps showing up right before major supernatural events happen. She asks Jade 'did you think we made it angry?' and immediately after he sees the root symbol for the first time. Victor has a drawing of her that gets unusual attention across multiple episodes. Out of everyone in town the MIY specifically chooses to talk to Clara. I think she has been quietly placed around major story beats since season one without ever becoming the focus."

Example 2: "Victor's memories are not fake, they are just damaged and locked behind symbols. The first time he remembers Christopher talking to Jasper the puppet, that memory later corrects itself - it was actually the Boy in White. His mind used Jasper as a placeholder for a truth he could not access yet. I think Tabitha and Jade are doing the same thing. Their memories are real but they might be pointing at the wrong action because they are only getting part of the picture."

**hot_take** - The post makes a confident, bold claim without backing it up with real evidence from the show. The opinion might even be right, but the post is asserting rather than arguing.

Example 1: "Killing Ellis would be terrible writing. It would completely overshadow Boyd's whole arc about killing his wife. The writers are not going to do that."

Example 2: "The show is going to end with everyone dying except one kid who becomes the next Victor. They are never going to break the cycle. The whole point of the show is that it cannot be broken and the creators have been setting up a devastating ending from the start."

**reaction** - The post is an emotional response or a question driven by curiosity rather than an argument. Not much reasoning, just feelings or genuine confusion.

Example 1: "I just caught up on all of season four and I have so many questions. What is the deal with Fatima's pregnancy? What does the Man in Yellow actually want? I need the finale right now."

Example 2: "Does anyone know roughly how much time has passed since the Matthews family arrived? Like weeks, months? I keep losing track and it is messing with my sense of how long these people have been there."

---

## Hard Edge Cases

The trickiest boundary by far is **hot_take vs analysis**. A lot of posts in this community drop in one or two episode references to make their opinion sound more credible, but they are not actually building an argument - they are just dressing up a guess.

Example of a genuinely hard one: "The MIY collects teeth because he needs them to shapeshift. We know he takes them from people he kills personally. That is the only explanation that makes sense."

This mentions a real detail from the show but does not analyze it. It states a conclusion and moves on. No comparison of evidence, no alternatives considered, no reasoning chain.

**My decision rule:** If you removed the show-specific detail and the post would still just be a confident assertion, it is a hot_take. If the show detail is actually doing work - connecting things together, addressing counterarguments, building toward a conclusion - it is analysis. That one-detail post above is a hot_take because the evidence is decorative, not argumentative.

The other tricky boundary is **reaction vs hot_take** for short opinion posts. If someone says "I wonder if Boyd is going to die" that is a reaction. If someone says "Boyd is definitely dying this season, the show has been signaling it the whole time" that leans hot_take even without much evidence, because of the confident framing.

---

## Data Collection Plan

I collected everything from r/FromTVEpix on Reddit, manually copying post and comment text into a Google Sheet with two columns: text and label.

I aimed for around 67 examples per label to get to 200 total with a balanced spread. In practice I ended up with 74 analysis, 66 hot_take, and 61 reaction - close enough that no label is over 70% of the dataset.

For collection I focused on three kinds of threads: Theory posts (good for analysis and hot_take), episode discussion threads (good for reactions and quick opinions), and question posts (good for reactions). If any label had fallen below 55 examples I would have gone back and specifically targeted threads likely to produce that type - for reactions that would be episode threads, for analysis that would be long theory posts and their comment sections.

---

## Evaluation Metrics

Accuracy alone is not enough here. With three roughly balanced labels, a model that just always guesses the most common label would hit around 37% accuracy - technically better than random but completely useless. I need to know if the model has actually learned all three distinctions, not just that it is doing okay overall.

So here is what I am looking at:

**Per-class F1** for each label. F1 combines precision and recall into one number per class. If the analysis F1 is 0.80 but reaction F1 is 0.30, I know the model learned two labels and basically gave up on the third.

**Confusion matrix** to see specifically which labels are getting mixed up and in which direction. If the model keeps predicting hot_take when the true label is analysis, that is a specific problem I can actually investigate.

**Overall accuracy** to do a clean side-by-side comparison with the zero-shot baseline.

**Precision and recall separately** per class, so I can tell whether the model is being too aggressive (low precision) or too conservative (low recall) on any given label.

---

## Definition of Success

Here is what I consider the bar:

**Minimum - good enough to be useful:**
- Overall accuracy above 70% on the test set
- No individual label with F1 below 0.60
- Fine-tuned model beats the zero-shot baseline by at least 10 percentage points

**Strong - genuinely useful:**
- Overall accuracy above 80%
- All per-class F1 scores above 0.70
- No single confused label pair accounting for more than 40% of all errors

A community tool that gets it wrong more than 30% of the time would lose people's trust fast. The F1 floor makes sure the model has not just learned two labels well and completely ignored the third one. These thresholds are specific enough that I can just look at the notebook output at the end and tell immediately whether I hit them or not.

---

## AI Tool Plan

**Label stress-testing:** I asked Claude to generate boundary cases between analysis and hot_take by giving it my label definitions and asking for posts that include some evidence but not enough to count as real analysis. A few of the examples it generated I genuinely could not classify, which told me my decision rule was not specific enough yet. I revised it to clarify the difference between decorative evidence and argumentative evidence before I started annotating.

**Annotation assistance:** I used Claude to pre-label batches of posts by giving it my label definitions along with the raw post text and asking it to assign one label per post with a short reason. I reviewed and corrected every single one before it went into the dataset - I did not just accept whatever it said. Posts that were pre-labeled are flagged in a notes column. This is disclosed in the README AI usage section.

**Failure analysis:** After fine-tuning I am going to paste my misclassified test examples into Claude and ask it to find patterns - things like whether errors cluster around short posts, sarcastic posts, posts with exactly one piece of evidence, or a specific pair of labels. Then I will verify whatever it finds by reading the examples myself. Whatever patterns hold up (or do not hold up) will go into my evaluation report.


---

## Hard Edge Cases - Documented Annotation Decisions

Here are three specific examples from the dataset that genuinely gave me pause during labeling and what I decided.

**Case 1: The teeth shapeshifting post**

Post: "The MIY collects teeth because he needs them to shapeshift. We know he takes them from people he kills personally. That is the only explanation that makes sense."

Could be: hot_take or analysis. It references a real detail from the show (the teeth collection) which made me initially think analysis. But removing that detail leaves just a confident assertion with no reasoning chain. The evidence is decorative, not argumentative. Decided: **hot_take**.

**Case 2: The cycle theory with one supporting detail**

Post: "I think this cycle is different because Boyd stopped the Abby massacre. Last time the game reached that point it ended. Because Boyd intervened the cycle continued into territory it has never reached before. That is why MIY says they are doing something no one has done before."

Could be: analysis or hot_take. This one has a specific claim and connects two events across the show, which points toward analysis. But it only makes one connection and does not consider alternatives or go deeper. I applied the decision rule: the episode detail is doing real argumentative work here, connecting Boyd's intervention to the MIY's statement. Decided: **analysis**.

**Case 3: The emotional post with a weak opinion embedded**

Post: "I am terrified Donna is going to die before the end of this season. She has been through so much and watching her recover from her heart attack while still trying to hold everything together has been one of the most quietly moving arcs of the whole show."

Could be: reaction or hot_take. There is a prediction embedded here (Donna is going to die) but the framing is emotional rather than confident, and the post is primarily expressing feelings about the character rather than asserting a claim. The prediction is driven by fear not by evidence or argument. Decided: **reaction**.