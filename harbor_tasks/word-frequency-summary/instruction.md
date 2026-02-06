# Word Frequency Summary

## Objective
Read the text in /app/input.txt, compute the top 5 most frequent words, and write the results to /app/output.txt.

## Rules
- A "word" is any contiguous sequence of letters or digits (regex: [A-Za-z0-9]+).
- Comparison is case-insensitive; treat all words as lowercase.
- Count all word occurrences in the file.
- Sort by count descending, then by word ascending (alphabetical).
- Output the top 5 words. If there are fewer than 5 distinct words, output all of them.

## Output Format
Write to /app/output.txt with one line per word:

<word> <count>

## Example
If the top words are:
- data (3)
- known (3)
- processing (3)
- simple (3)
- well (3)

Then /app/output.txt must be:

data 3
known 3
processing 3
simple 3
well 3
