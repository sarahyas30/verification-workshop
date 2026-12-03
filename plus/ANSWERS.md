# Homework plus: answers

Name(s): Sara Yassin 325488104

### 1. Invariants from an LLM

| method | LLM | rounds | mistakes | final invariants by |
| --- | --- | --- | --- | --- |
| count | Claude | 2 | In round 1, there was no bound on c, so OpenJML couldn't prove c++ doesn't overflow and timed out. Round 2 added 0<=c && c <= i | |
| reverse | Claude | 1 | none | LLM |
| isqrt | Claude | 1 | none | LLM |
| dutchFlag | Claude | 1 | none | LLM |


Q: Why is it safe to use invariants written by an LLM here, even if the LLM is often wrong?

A: because LLM only suggests the variants, and we check them using OpenJML. If the LLM is wrong, then the invariant cannot
get through, and the verification will fail.


### 2. The Zune bug

Q: `--unwind 31 --no-unwinding-assertions` says SUCCESSFUL. Does that mean `yearOf` is correct for every day it checked?

A: No, becuase with --no-unwinding-assertions, longer executions are ignored (After K iteration, assume !B).
If there's a day that cause the loop to never end, it will be dropped. SUCCESSFUL means the assert holds for the days 
where the loop finished within K iterations.



Q: What does JBMC report without `--no-unwinding-assertions`? Is K too small, or is something else wrong?

A: It reports Verification failed, unwinding assertion.
It gives a counterexample: days = 1827, which after some iterations it reaches days = 366, year = 1984, which satisfies
(days > 365) and (leap year), but doesn't satisfy (days > 366), so the loop body will change nothing, and the loop will never end.

I tried with K = 50, it fails again, the counterexample is days = 366.
The value of K isn't the problem. The real problem is the conditions inside the loop, which for some inputs, the loop never terminates.



Q: What is wrong with the loop? Which date froze the Zune?

A: When year is a leap year, and days = 366 (the last day of the year), the loop conditions (days > 365) is true, so it 
enters the loop body. The year is a leap year so it checks if days > 366, which is false, so the body changes nothing.
and the loop repeats. This happens on the last day of each leap year.



Q: With your fix, what is the smallest K that gives VERIFICATION SUCCESSFUL with unwinding assertions? What exactly has been proved?

A: Smallest K is K = 30. The biggest input is MAX_DAYS = 365 * 30. At each iteration, we deduct from days 365/366.
So the loop runs 29 times, plus one unwinding to see exit.
What's proved: for every "days" value from 1 to MAX_DAYS, yearOf terminates. Verification successful means a proof for this range
of inputs. It doesn't prove that the year is the correct year, and it says nothing about bigger days values.



Q: A colleague changes `days > 366` to `days >= 366`. Which harness notices, and why?
A: Only yearOfIsRight notices. The counterexample that it reports is days = 366. On Dec31, 1980, it substracts 366
and returns the next year, which gives days = 0, and year = 1981. 
MAX_DAYS = 365*30 ==> The years' range is [1980, 1980 + (30-1)] = [1980, 2009]
The year 1981 is still in the range => yearOfInRange reports SUCCESSFUL   (weak property)
BUT the days is in year 1980, so the returned year is wrong => yearOfIsRight FAILED.   (strong property)



Q (★): Why does `./esc` say OK on the original? What changes with `decreases`?

A: Without decreases, OpenJML say ok because it checks partial correctness: "if the loop ends, then the result is correct".
For Dec31 of a leap year, the loop never ends, so it never returns a result.
With decreases, OpenJML say not verified because it checks complete correctness: "it ends and returns the correct value".
So now it should also make sure that the loop ends



### 3. Range

Q: Why does `size()` not verify? Give concrete values.

A: hi - lo + 1 can overflow. For example: new Range(0, MAX_INT), its size is MAX_INT+1, but instead it will return MIN_INT


Q: Compare JBMC's counterexample with your answer above.

A: JBMC's counterexample is lo = -1646305535, hi = 1073741824, which lead to a range bigger that MAX_INT, so the result still
wraps a negative number. It's the same bug that I mentioned before.


### 4. StackAr

Q: Which tool reports your bug, and how? Could a bug get past OpenJML but not JBMC, or the other way around?

A: I tried to the bug in pop that doesn't decrement 1. Both tools reported an issue.
JBMC reports assert s.size() == n, with capacity 1: push then pop.
OpenJML reports postcondition top == \old(top) - 1.
A bug can get past OpenJML but not JBMC, because OpenJML only checks the code vs our contract, while JMBC compares the stack with a separate array and counter



### 5. SafeLock

Q: Smallest K that finds a bug? Which sequence of events? What is wrong in the code?

A: Smallest K that finds a bug is K = 5. the sequence is: wrong pin, wrong pin, close, wrong pin, correct pin, and the safe opens
even after 3 wrong pins in row. we can see in the report that after calling close SafeLock#1.failed = 0 while wrongInARow = 3.
That means that the bug is in close, which sets failed = 0 even when the door is locked.



Q: Formula size and time for K = 8, 10, 12.

A: K = 8: 46050 variables, 68865 clauses, solved in 0.31s
K = 10: 56941 variables, 87971 clauses, solved in 0.61s
K = 12: 67836 variables, 107563 clauses, solved in 1.15s



Q: Does SUCCESSFUL with K = 12 mean the property holds for every sequence? Can unwinding assertions help?
No, it only checked sequences with at most 12 elements, but longer sequences were not checked.
unwinding assertions cannot help, because there is no upper bound for the sequence length (the user can always make one more event)


