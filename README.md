# PhishGuard

A phishing link risk checker. You paste a link, and it gives a phishing risk
score and a short plain-English explanation. Links are only analysed as text
and are never opened.

## How it works

1. **Machine learning:** three models are trained on a public dataset and
   compared. The final checker averages the Random Forest and the TF-IDF text model.
2. **AI explanation:** the link and its risk score are sent to Google Gemini,
   which writes a short explanation and one safety tip. Gemini does not decide
   the result, the models do. If Gemini is unavailable, a fixed warning is shown.
3. **Interface:** a simple notebook page with a link box and a "Check link" button.

## Dataset

Kaggle [Phishing Site URLs](https://www.kaggle.com/datasets/taruntiwarihp/phishing-site-urls)
(not included in this repository, download it from Kaggle).

- 549,346 links originally, 507,195 after removing empty and repeated links
- 392,897 good and 114,298 bad
- 80% used for training, 20% (101,439 links) for testing

## Models and results

Tested on 101,439 links the models had never seen. Precision and recall are
for the "bad" (phishing) class.

| Model | Accuracy | Precision | Recall |
|---|---|---|---|
| Logistic Regression | 79% | 52% | 57% |
| Random Forest | 89% | 73% | 79% |
| TF-IDF text model | 94% | 86% | 90% |

The first two models use 9 hand-made features (length, number of dots,
"@" symbol, IP address, suspicious words and others). The text model reads
small pieces of the link's text instead.

**Extra check:** the final checker was also tried on 16 links from outside the
dataset and got 15 correct. This is a small sample, so treat it as a rough check.

## Limitations

- Only the shape and text of a link are used, so some genuine technical sites
  (for example docs.rs) can be flagged wrongly.
- Shortened links such as bit.ly are hard to judge.
- No domain age or website reputation data is used.
- A small hand-written trusted list is checked first.
- Results come from one dataset and may be lower on other sources.

This is a warning assistant, not a final judge. Be careful with unknown links.

## How to run

1. Download `phishing_site_urls.csv` from the Kaggle link above.
2. Open the notebook in Google Colab and upload the CSV.
3. Create a free key in [Google AI Studio](https://aistudio.google.com) and
   add it in Colab Secrets with the name `GEMINI_API_KEY` (turn on Notebook access).
4. Click **Runtime → Run all**. The link box appears at the bottom.

## Tools

Python, pandas, scikit-learn, matplotlib, Google Gemini API, Google Colab.

## Author

Sumeet Kumar, BSCS, DHA Suffa University. AI Lab project, Fall 2026.

Built with help from Claude (AI assistant), used to learn and debug.
