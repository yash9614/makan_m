# Sentiment Method Comparison Practice

**Time:** 1 day.

Compare two lexicon sentiment methods against hand labels on a small sample you can read end to end. The sample below has 45 original sentences: 17 positive, 17 negative and 11 neutral, including a few with negation, contrast or sarcasm. No dataset download is needed. VADER and TextBlob run offline.

## Practice question

- [ ] **N1.** Label each sentence yourself before running anything, or use the labels provided. Score every sentence with VADER and with TextBlob, and map each score to positive, neutral or negative with fixed thresholds. Report accuracy and macro-F1 for each method against the hand labels, the confusion matrix of each method, and a disagreement matrix showing where the two methods differ. Then read the sentences where they disagree and explain at least two of them.

  **Reference solution**

  ```python
from sklearn.metrics import accuracy_score, confusion_matrix, f1_score
from textblob import TextBlob
from vaderSentiment.vaderSentiment import SentimentIntensityAnalyzer

# 45 original sentences with hand labels: positive, negative or neutral.
SAMPLE = [
    ("The delivery arrived two days early and everything was intact.", "positive"),
    ("Support answered within minutes and fixed the billing error.", "positive"),
    ("I love how quickly the dashboard loads now.", "positive"),
    ("The new filter makes monthly reports much easier to build.", "positive"),
    ("Great value for the price, and setup took five minutes.", "positive"),
    ("The analyst explained the revenue drop clearly.", "positive"),
    ("Checkout was smooth and the receipt arrived right away.", "positive"),
    ("This course finally made window functions click for me.", "positive"),
    ("The replacement part fit perfectly.", "positive"),
    ("Friendly staff and a clean, quiet waiting area.", "positive"),
    ("The export matched our totals exactly, which saved hours.", "positive"),
    ("Battery life is excellent even with heavy use.", "positive"),
    ("Thanks for resolving the refund without any hassle.", "positive"),
    ("The instructions were clear and the install worked first time.", "positive"),
    ("Our team adopted the new report faster than expected.", "positive"),
    ("The package arrived crushed and two items were missing.", "negative"),
    ("I waited forty minutes on hold and nobody helped.", "negative"),
    ("The app crashes every time I open the reports tab.", "negative"),
    ("Terrible experience: the refund still has not arrived.", "negative"),
    ("The documentation is confusing and out of date.", "negative"),
    ("Delivery was late again, and support blamed the customer.", "negative"),
    ("The chart labels overlap and cannot be read.", "negative"),
    ("I regret buying this; it stopped working after a week.", "negative"),
    ("Hidden fees made the cheap plan expensive.", "negative"),
    ("The food was cold and the order was wrong.", "negative"),
    ("Nobody replied to my complaint for three weeks.", "negative"),
    ("The update removed features we relied on.", "negative"),
    ("Slow, buggy and overpriced.", "negative"),
    ("The invoice total does not match the quoted price.", "negative"),
    ("Customer service was rude and dismissive.", "negative"),
    ("The meeting is scheduled for Tuesday at 10 am.", "neutral"),
    ("The report contains twelve columns and four thousand rows.", "neutral"),
    ("Orders are shipped from the warehouse in Pune.", "neutral"),
    ("The file was exported as a CSV.", "neutral"),
    ("Please find the agenda attached.", "neutral"),
    ("The store opens at nine and closes at eight.", "neutral"),
    ("This table lists products by category.", "neutral"),
    ("The subscription renews monthly.", "neutral"),
    ("We received the survey responses on Monday.", "neutral"),
    ("The dashboard has three tabs.", "neutral"),
    ("Not bad at all, I would order again.", "positive"),
    ("The camera is fine, but the battery is disappointing.", "negative"),
    ("Yeah, great, another update that breaks the printer.", "negative"),
    ("It works, nothing more to say.", "neutral"),
    ("I expected worse, so this was a pleasant surprise.", "positive"),
]

LABELS = ["negative", "neutral", "positive"]
vader = SentimentIntensityAnalyzer()

def vader_label(text):
    score = vader.polarity_scores(text)["compound"]
    if score >= 0.05:
        return "positive"
    if score <= -0.05:
        return "negative"
    return "neutral"

def textblob_label(text):
    score = TextBlob(text).sentiment.polarity
    if score > 0.1:
        return "positive"
    if score < -0.1:
        return "negative"
    return "neutral"

texts = [t for t, _ in SAMPLE]
truth = [l for _, l in SAMPLE]
preds = {
    "VADER": [vader_label(t) for t in texts],
    "TextBlob": [textblob_label(t) for t in texts],
}
print("sentences:", len(SAMPLE))
for name, p in preds.items():
    print(f"{name}: accuracy={accuracy_score(truth, p):.3f} macro_f1={f1_score(truth, p, average='macro'):.3f}")
    cm = confusion_matrix(truth, p, labels=LABELS)
    print("  rows=true, cols=predicted:", LABELS)
    for label, row in zip(LABELS, cm):
        print(f"  {label:9}", row.tolist())

print("disagreement matrix, rows=VADER, cols=TextBlob:", LABELS)
dm = confusion_matrix(preds["VADER"], preds["TextBlob"], labels=LABELS)
for label, row in zip(LABELS, dm):
    print(f"  {label:9}", row.tolist())
agree = sum(a == b for a, b in zip(preds["VADER"], preds["TextBlob"]))
print("methods agree on", agree, "of", len(SAMPLE))
print("cases where the methods disagree:")
for (text, gold), a, b in zip(SAMPLE, preds["VADER"], preds["TextBlob"]):
    if a != b:
        print(f"  [{gold}] VADER={a} TextBlob={b}: {text}")
```

  **Output of the reference run** (vaderSentiment 3.3.2, TextBlob 0.20.1, scikit-learn 1.10.0)

  ```text
sentences: 45
VADER: accuracy=0.711 macro_f1=0.710
  rows=true, cols=predicted: ['negative', 'neutral', 'positive']
  negative  [9, 7, 1]
  neutral   [0, 10, 1]
  positive  [0, 4, 13]
TextBlob: accuracy=0.644 macro_f1=0.648
  rows=true, cols=predicted: ['negative', 'neutral', 'positive']
  negative  [8, 8, 1]
  neutral   [0, 10, 1]
  positive  [0, 6, 11]
disagreement matrix, rows=VADER, cols=TextBlob: ['negative', 'neutral', 'positive']
  negative  [7, 2, 0]
  neutral   [1, 18, 2]
  positive  [0, 4, 11]
methods agree on 36 of 45
cases where the methods disagree:
  [positive] VADER=positive TextBlob=neutral: The delivery arrived two days early and everything was intact.
  [positive] VADER=positive TextBlob=neutral: The analyst explained the revenue drop clearly.
  [positive] VADER=neutral TextBlob=positive: Checkout was smooth and the receipt arrived right away.
  [negative] VADER=negative TextBlob=neutral: I regret buying this; it stopped working after a week.
  [negative] VADER=neutral TextBlob=negative: Slow, buggy and overpriced.
  [neutral] VADER=positive TextBlob=neutral: Please find the agenda attached.
  [negative] VADER=negative TextBlob=neutral: The camera is fine, but the battery is disappointing.
  [neutral] VADER=neutral TextBlob=positive: It works, nothing more to say.
  [positive] VADER=positive TextBlob=neutral: I expected worse, so this was a pleasant surprise.
```

  **Explanation:** On this sample VADER reaches accuracy 0.711 and macro-F1 0.710, and TextBlob reaches accuracy 0.644 and macro-F1 0.648. Both methods often label negative sentences as neutral: VADER does this for 7 of 17 negative sentences, and TextBlob for 8 of 17. Plain statements of a problem, such as a mismatched invoice total, contain no strongly negative word, so a lexicon misses them.

  The methods agree on 36 of 45 sentences. The disagreements are useful review cases:
  - "The camera is fine, but the battery is disappointing." is negative. VADER gets it right, while TextBlob calls it neutral because the positive word "fine" offsets the complaint.
  - "Please find the agenda attached." is neutral, but VADER calls it positive because of "please".
  - "I expected worse, so this was a pleasant surprise." is positive. VADER gets it right, and TextBlob calls it neutral.

  A transformer can be added behind a flag, for example by loading a sentiment pipeline only when an environment variable is set. Score it on the same sentences and add it to the same table. It is optional because it downloads a model.

## Definition of Done

- [ ] Every sentence has a hand label recorded before the methods are compared.
- [ ] Accuracy and macro-F1 are reported for each method against those labels.
- [ ] A confusion matrix per method and a disagreement matrix between methods are included.
- [ ] At least two disagreements are explained by reading the sentence.

## Metric check

Compare each method with a majority-class baseline. The largest class has 17 of 45 sentences, so a baseline that always predicts positive or always predicts negative scores about 0.378 accuracy. Both methods should beat that baseline; if one does not, check the thresholds and the label mapping first.
