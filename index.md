# DSC180A-Methodology-4

Yujie Kang  
yuk014@ucsd.edu

Section B01: NLP Credit Score Development  
Mentors: Brian Duke, Kyle Nero

**What is the most interesting topic covered in your domain this quarter?**  
The most interesting topic this quarter was learning that transaction-level data alone can potentially be used to infer someone’s creditworthiness. The idea that we can derive a credit score purely from spending patterns, income flow, volatility, and financial regularity without relying on traditional credit bureau data is very novel and surprisingly doable.

**Describe a potential investigation you would like to pursue for your Quarter 2 Project.**  
For Quarter 2 I would like to investigate how credit scoring models are actually constructed in industry. I want to understand which behavioral features matter the most, how financial stability is usually measured, and how risk signals are validated. I also want to explore whether the transaction categorization model that we are building can directly become part of a more data driven creditworthiness metric.

**What is a potential change you’d make to the approach taken in your current Quarter 1 Project?**  
One change I would make is to reduce our reliance on manual feature engineering for text. Our current process is still very pipeline oriented with a lot of hand designed features. In Quarter 2 I think we could transition toward more representation learning so that the model can learn better text embeddings and generalize more naturally to new banks or new merchant patterns.

**What other techniques would you be interested in using in your project?**  
I am especially interested in using LLM based embeddings or transformer encoders for categorization because they already have strong language knowledge. This could allow the model to interpret messy transaction memos more effectively than TF-IDF. Combining those learned embeddings with structured numeric signals (for example month, weekday indicator and amount based features) could improve both accuracy and robustness.