## Kotak Mahindra Bank: Risk Analytics, Round 2 (Dec 15, 2026)

### Background
1. **Which branch are you from?**
   - Said: Electronics and Electrical Engineering.
2. **Rate yourself on SQL, Python, ML, statistics, probability and numerical calculation.**
   - Said:
     - SQL: 5/5
     - Python: 3-4/5 (used in projects, not at work)
     - Maths, statistics, probability, calculations: good
     - ML: learnt in a course, but not really used
   - Problem: SQL 5/5, then missed the join question. Statistics "good", then didn't know the t value. ML "not really used" contradicts my fraud project.
   - Better (out of 5):
     - SQL: "4. I'm comfortable with joins, window functions and CTEs, and I practise regularly."
     - Python: "3. I've used pandas and scikit-learn in projects, not at work."
     - Statistics: "3. I know the basics and I'm strengthening hypothesis testing."
     - ML: "2 to 3. I covered regression and neural networks in a course, and applied classification models in my fraud detection project. I'm revising the maths behind them."
### SQL
3. **Given two single-column tables, how many rows will INNER JOIN and LEFT JOIN return?**
   - Values given: ___
   - Said: both answers wrong (INNER and LEFT).
   - Why it's tricky: SQL keeps every pair where A.id = B.id, so duplicates multiply.
   - Method:
     - INNER = for each value, (count in A × count in B), then add up.
     - LEFT = INNER + left rows with no match (B side filled with NULL).
     - NULL never matches NULL.
   - Example: A = 1, 1, 2, 3, NULL and B = 1, 1, 2, 4, NULL.
     - Value 1: 2 × 2 = 4. Value 2: 1 × 1 = 1. INNER = 5.
     - Unmatched in A: 3 and NULL. LEFT = 5 + 2 = 7.
   - Real-world risk: join fan-out. Duplicate keys inflate SUMs, so check for duplicates on the join key first.

### ML and statistics
4. **In regression code, what are X and y?**
   - Said: Y = X + error (missed the coefficients).
   - Better: y = target column, X = feature columns. Linear: y = b0 + b1·x + error.
5. **Identify this logistic regression equation (involved differentiation).**
   - Said: could not identify it.
   - What I remember of it: ___
   - Revise:
     - Model: p = 1 / (1 + e^(−z)), z = b0 + b1·x
     - Sigmoid derivative: p(1 − p)
     - Log loss gradient: average of (p − y)·x
6. **Do you know what a t value is?** (wording from memory)
   - Said: no, I didn't know it.
   - Better: t = coefficient / standard error. |t| above about 2 means p-value below about 0.05, so the effect is unlikely to be just noise.
   - Also used in the t-test: difference in two averages / standard error of the difference.
   - Logistic regression usually reports a z value, read the same way.

### Mental maths
7. **Cube root of 700, without pen.**
   - Said: 8.7. Correct: about 8.88.
   - Method: 9³ = 729, 29 too high. 29 / (3 × 9²) ≈ 0.12, so 9 − 0.12 = 8.88.
8. **95th percentile of 50, 48, 46 ... 2.**
   - Said: 47.5. Correct: 47.6 (by interpolation).
   - Method: sort ascending, n = 25. Position = 0.95 × 24 + 1 = 23.8. 23rd = 46, 24th = 48, so 46 + 0.8 × 2 = 47.6.

### Resume
9. **How was data privacy handled when you had access to client data?**
   - Said: work was done inside a virtual desktop with restricted access.

### Takeaways
- Main gap: regression basics (equation, coefficients, gradient, t value, code).
- Join row counts: multiply matching counts; watch duplicates and NULLs.
- 5 minutes of mental maths daily.
- Percentile = position in sorted data, not % of the max.

**Result:** awaiting
