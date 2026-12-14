cross-sectional-equity-ranking

Testing ridge regression vs. tree models to rank 7 major U.S. stocks over 20 day trading periods using walk forward validation. 

 -What This Project Is About

Predicting exact future stock prices is nearly impossible because daily market movements are mostly random noise. Instead of guessing dollar prices, this project solves a simpler problem called cross sectional ranking. Every 20 trading days, the model lines up 7 major U.S. tech/consumer stocks (AAPL,MSFT, GOOGL, AMZN, NVDA, META, TSLA) side-by-side and ranks them from #1 to #7 relative to each other.


-Three Core Questions Tested
1. Do complex machine learning models like Random Forests and Gradient Boosting beat a heavily constrained linear model like Ridge regression?
2.  What happens if the model is tested strictly in chronological order without seeing future price trends?
3.  How can it be proved the model is actually finding smart rankings rather than just blindly buying stocks that are historically successful?


-How the Experiment Was Built

1. The Data & Features

Stocks Analyzed: AAPL, MSFT, GOOGL, AMZN, NVDA, META, and TSLA (2011–2026).
The model only sees historical price patterns available on that exact day such as recent momentum, volatility, and how each stock is performing compared to the other 6.

2. Testing Without Cheating

The model uses purged walk forward validation which means it is trained on the past and tested on the future. The model trained on past years starting in 2011, predicts the next unseen period, and then steps forward in time repeating the process until 2023. Because each prediction covers a 20 day window, the pipeline skips a 20 day buffer between training and testing data so no overlapping price movements ever leak across the split. Data from 2023 to 2026 was completely locked away while building and tuning the models. It was opened only once at the very end to see how well the winning model worked on brand-new data.

3. Sanity Checks Against False Discoveries

Before trusting the final results, the winning model had to pass the Shuffled Timeline Test (The timeline of stock returns was shifted out of alignment with the input features. If the model still looked good on scrambled data, its score would be exposed as a statistical mirage) and the Naive Baseline Check (The model was compared against a simple rule that just bets on each stock's historical average return, proving the model adds real value beyond riding long-term tech growth).


-Final Results 

1. The best model was the Ridge_100000, which is a linear model with heavy penalties on large weights, forcing it to stay conservative and ignore noise. 

2.  Rank accuracy was 0.0405. Positive correlation between predicted rankings and actual 20-day performance. In stock data,  around 0.03–0.05 is considered a solid signal.

3. Out-of-Sample R2 was +0.46%. Explains a positive share of unseen future return variation.

4. Risk-Adjusted Return was   > 1.0. Strong return relative to risk, even after subtracting realistic trading costs. 


-Key Takeaways

Tree based models such as Random Forest and Gradient Boosting memorized past patterns that failed in the future. Heavily regularized ridge regression stayed steady across changing markets, meaning the simpler models beat smarter models. Without walk forward splits, a 20 day purge gap, and drift baselines, it is easy to fool yourself into thinking a broken stock model works.


Development & AI Transparency

I formulated the research questions, directed the experimental design , ran all experiments, caught unit scaling bugs during validation, and verified every empirical result. The Python implementation code in the notebook and the formatting of the README were generated with assistance using Google Gemini under my direction and review.

Disclaimer: This is an educational statistics and machine learning project. It is not financial or investment advice.
