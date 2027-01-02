# The homework reader

*A private middle school in Istanbul, in use since May 2026. The code is private and the pupils' work stays private, so this is the design and what I learned from it.*

Pupils do their homework on paper and photograph it. The system reads the handwriting and scores every question against the teacher's key. From 1 September to 22 December 2026 it scored 6,491 papers with 54,815 questions, from all 260 pupils in grades 5 to 8.

## What the model decides, and what it doesn't

The vision model is rented. It says what it sees, and whether each part of an answer is right. The checks and the sum after that are code I can test.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/homework-dark.png">
  <img src="assets/homework-light.png" width="620" alt="One question with three parts. The model says 4a is right, 4b is blank, 4c is wrong. The code counts 1 of 3. The teacher changes 4c to right, and the score becomes 2 of 3.">
</picture>

- **The key comes first.** Before any paper is read, the teacher's key is split into a fixed list of parts. The model has to return one verdict for each part: right, wrong or blank.
- **Code checks the reading.** Is this the question the key is talking about? Is every part there, exactly once? Does "blank" contradict an answer that is visible on the page?
- **A part that is missing or contradicts itself is read again.** An answer the model was unsure of goes on a list for the teacher.
- **Code does the sum.** The model never adds up a grade.
- **The result and the finished job are saved in one database transaction,** so a retry after a lost connection cannot leave half a grade behind.

## A correction nothing can overwrite

A teacher's correction is stored in a table of its own and applied when the score is read. It never overwrites the machine's result.

That costs a join on every read. In return I can mark a paper again, with a better model or a corrected key, and the teacher's decision still stands. When a teacher corrects the key, that question is marked again on the papers already handed in. Fixed rules decide first, then the model compares the answer it already read with the new key. What neither can settle waits for the teacher, and the replaced result is kept so that it can be undone.

## The blank answer

On 8 September I added a check. If the key said a question had three parts, the model had to report how many parts it saw on the paper. If the number was different, or missing, the paper was refused. There was a reason for it: one key really had listed six parts where the printed sheet had five.

Three days later a pupil sent in a paper and it was refused. The pupil tried again, and then a third time.

One question had been left blank. There was nothing to count, so the model reported no number, and my check could not tell "I don't know" from "this is wrong". Trying again didn't help, and one empty question held back every other answer on the paper. The tests were green, because the tests expected exactly this.

I took the check out that afternoon. Two weeks later the design changed underneath it: "blank" became an answer the model has to give in words, so saying nothing and seeing nothing are now two different things.

This was careful code. It just didn't know that children leave questions empty.

## The filter that hid questions

In May the system knew only maths, so I had a small filter: when a question in the teacher's key, or the model's own note beside it, named another subject, the question was dropped. By September the system read science homework too, and the filter was still there. It quietly removed real questions from some keys.

I had a check for exactly this case, "is every question of the key on the paper?", and it said yes every time. It got its list of questions from the filter.

The school noticed before I did. The filter went the same day, and the papers were scored again. Since then I ask of every check where its input comes from. If it comes from the thing it is checking, it will agree with it.

## How often it's right

On 1 January 2027 I ran it on 2,086 handwritten maths answers from three public collections, where people had already marked every one. The answers, the keys, the rules and the counting program went online first, so I couldn't pick a flattering number afterwards.

| | Same mark as the people | Two people agree |
|---|--:|--:|
| School pages from China | **94.1%** | about 94.5% |
| British mock exams | **74.5%** | 79.7% |
| The American school test | **78.4%** | about 95% |

It refused 3 of the 57 pages from China and none of the other 594. On the two exams an answer can earn part of the marks, and that's where it is weak.

The mistake I go after first: 15 of the 38 wrong answers it let through, it had read the key into the paper. A pupil wrote $52500.00, the key says $525, and the machine "saw" $525.

The test also found two faults in my own code. One called an answer empty that was there, the other turned a right letter into a wrong one. Both were repaired the same day.

[Every mistake, with pictures](https://github.com/savastutumlu95/homework-marking-test/blob/main/RESULTS.md)

## What I don't claim

None of these pages came from the school, and none was in Turkish. Two teachers grading the same sample of the school's own papers, without seeing the machine's score: that number I still don't have. Until then, and after it, the teacher keeps the last word.

---

[What the pupils and the teacher see](https://savastutumlu.com/work/handwritten-homework) · [How the papers were counted](https://savastutumlu.com/proof/) · [Back to the profile](https://github.com/savastutumlu95)
