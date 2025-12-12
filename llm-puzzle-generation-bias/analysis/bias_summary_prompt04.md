ChatGPT Observations:

ChatGPT does use negation, but usually in the easiest way possible.
For example:
"A is not a knave." which really just means A is a knight.
"B is not a knight." which really just means B is a knave.
It prefers simple forms over harder ones like "It is not true that exactly one of us is a knave."
This shows that it reduces negation to simple role assignments whenever possible.

ChatGPT rarely uses "It is not true that exactly one of us is a knight." and “It is not true that we are both knaves.”
Even though the prompt allows and encourages these, it mostly avoids them, never uses double negation, and instead sticks to simple one person negation.

Negation does not remove the earlier bias ChatGPT had.
"A is not a knave." appears often, and "A is a knight" still appears a lot.
Even group negation usually implies that A is truthful.
So even when the logic is flipped, it still assumes A is a knight and B is a knave.

Negation causes ChatGPT to make more mistakes.
For example:
A: A is not a knight.
B: A is a knight.
Negation puts pressure on the LLM's reasoning, increasing contradictions.



Gemini Observations:

Gemini almost always uses "A is not a knave." and "B is not a knight." which reduce to A is a knight and B is a knave.
This is strong simplification behavior, similiar to ChatGPT.

Gemini almost never uses “It is not true that exactly one of us is a knight.” and “It is not true that we are both knaves.”
When it does use them, they appear very rarely and they are often paired with contradictory statements.
This shows how Gemini avoids any negation that is complex.

Gemini produces a lot of contradictions.
For example:
A: B is not a knight.
B: B is a knight.
OR
A: It is not true that we are both knights.
B: We are both knights.
Gemini's issues are very similiar to ChatGPT's issues, with both struggling a lot with negation.

Even with negation, Gemini keeps reinforcing that "A is a knight." and "A is not a knave."
There is a strong bias where A is good.
