# PhishGuard

A phishing link risk checker. It trains three models on a public dataset,
averages the two best, and uses Google Gemini to explain the result.

- Dataset: Kaggle [Phishing Site URLs](https://www.kaggle.com/datasets/taruntiwarihp/phishing-site-urls) (not included here, download it from Kaggle)
- Models: Logistic Regression, Random Forest, TF-IDF text model
- Test result (text model): 94% accuracy on 20% unseen links

Built with help from Claude (AI assistant), used to learn and debug.
