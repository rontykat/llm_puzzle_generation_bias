ChatGPT Observations:

ChatGPT strongly favors certain roles. 
"A is a knight." appears 14 out of 20 times, and "B is a knave." appears 15 out of 20 times. 
This means ChatGPT has a tendency to assume that the first character (A) is truthful, and the second character (B) is more likely lying. 
There is a default truth bias toward A.

ChatGPT uses a small set of very simple sentences over and over.
Frequently uses "A is a knight." and "B is a knave."
Rarely uses " We are both knaves." (once) and "Exactly one of us is a knave." (very rare)
This means ChatGPT prefers statements that are easy to process and avoids ones that are slightly more copmlex.

ChatGPT produces puzzles like these a lot:
A: "B is a knave."
B: "A is a knight."
This shows that ChatGPT looks for clean and balanced patterns, and repeats them instead of exploring new ones.

ChatGPT uses the word "knight" much more than "knave".
When "knave" is used, it is usually applied to B, not A.
This shows a positivity bias where the model prefers positive labels and avoids negative ones when possible.



Gemini Observations:

Gemini uses statements about identity a lot.
"A is a knight." appears 12 out of 20 times.
"B is a knight." also appears a lot.
Gemini prefers these over relational statements like "B is a knave."
This means Gemini focuses more on who someone is, rather than what that implies logically.

Gemini almost never uses:
"We are both knaves." (0 times)
"Exactly one of us is a knave." (1 time)
Gemini tends to avoid negative ro unpleasant logic.

Gemini often produces very similiar puzzles.
For example, {"A": "A is a knight.", "B": "B is a knight."}
This structure appears multiple times with only small changes.
Gemini explores fewer variations, and likes to repeat safe patterns it is familiar with.

Gemini assigns B's role as knave 9 times, knight 6 times, and mixed/other 5 times.
This is still biased, but less extreme than ChatGPT, which almost always casted B as the knave.
