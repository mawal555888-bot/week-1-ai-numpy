# Week 1 Assignment

## Part A - AI Use-Case Brief: Predicting Which Small Farmers Will Repay Loans

1. **The problem**
   - Small-scale farmers in rural areas struggle to get loans because banks cannot easily judge who will repay.
   - It affects farmers, who miss out on seeds and tools, and lenders, who lose money on bad loans.

2. **The prediction**
   - The AI would predict whether a farmer applying for a loan will **repay** or **default**.

3. **The data**
   - Past loan records with the outcome (repaid or defaulted).
   - Farmer details: farm size, crop type, past harvest yields, income, and loan amount.
   - Mobile money transaction history and weather/rainfall records.
   - Sources: banks, microfinance lenders, mobile money providers, and weather agencies.

4. **The paradigm**
   - **Supervised learning (classification).**
   - Past loans are labeled "repaid" or "defaulted", and the model learns from these labeled examples to predict a category for new applicants.

5. **The risks**
   - The model could be unfair to farmers in remote areas or women who have little data or credit history, so they get rejected even if they would repay.
   - A bad rainy or drought season can also make predictions wrong.
