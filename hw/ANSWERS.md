# Homework: answers

Name(s): Sara Yassin 325488104

## OpenJML

### 1. Absolute

Q: What does OpenJML complain about before you write a contract, and for which input?

A: "The message that I got was :
hw/Absolute.java:8: verify: The prover cannot establish an assertion (ArithmeticOperationRange) in method abs: int negation
return -n;
^
1 verification failure
NOT VERIFIED: see the messages above"
It happens because in Java: Math.abs(Integer.MIN_VALUE) < 0, when MIN_VALUE = -2147483648, but |-2147483648| doesn't 
fit into 32-bit integer, and we get an overflow.




Q: Which `requires` did you need, and why? Could you avoid it by changing the `ensures`?

A: as explained previously, we'll need to check //@ requires n != Integer.MIN_VALUE;
No we cannot avoid it by changing the ensures, because 'ensures' checks restrictions on postconditions, but the problem
is an overflow in the code itself, and not a postconditions error.



### 2. SumX

Q: Which proof obligations fail? Is the program wrong?

A: The message that I got: 
hw/SumX.java:16: verify: The prover cannot establish an assertion (Postcondition: hw/SumX.java:6:) in method sum
return s;
^
hw/SumX.java:6: verify: Associated declaration: hw/SumX.java:16:
//@ ensures \result == x * (x + 1) / 2;
^
hw/SumX.java:14: verify: The prover cannot establish an assertion (ArithmeticOperationRange) in method sum: overflow in int sum
s = s + i;
^
3 verification failures
NOT VERIFIED: see the messages above

There are two main fails:
1. Postcondition: The prover can't show that the returned s equals 0+1+...+x.
2. ArithmeticOperationRange: ("overflow in int sum") at s = s + i; . The prover can't show that s + i stays within the int range.

So basically, the program is not wrong: For every 0 ≤ x ≤ 1000 it returns 0 + 1 + … + x, and that value never overflows. 
The problem is the invariant: 0 <= i && i <= x says nothing about s ==> the invariant is too weak.




Q: Largest N for which `x <= N` verifies? What happens with N + 1, and why?
A: We want s to stay within the int range: s = 0 + 1 + ... + N = MAX_INT
0 + 1 + ... + N = N * (N+1)/2 = MAX_INT = 2,147,483,647     ==>    N = 65535

For N + 1, OpenJML reports ArithmeticOperationRange, because the result of s is out of the range in integer.
hw/SumX.java:14: verify: The prover cannot establish an assertion (ArithmeticOperationRange) in method sum: overflow in int sum
s = s + i;
^
hw/SumX.java:10: verify: The prover cannot establish an assertion (LoopInvariant) in method sum
//@ loop_invariant s == i * (i + 1) / 2;    //(\sum int j; 0 <= j && j <= i; j) - result in memory/timeout;
^
2 verification failures
NOT VERIFIED: see the messages above




### 3. Max

Q: Is the remaining failure caused by your invariants or by the code? (Your hypothesis.)

A: The only remaining failure is the first postcondition, \result >= a[j] for all j.
My hypothesis is that the code causes it. The loop condition is i < a.length - 1, so the loop stops at i = a.length - 1 
and never compares the last element a[a.length-1] with m. If the last element is the largest, max returns wrong element.


### 4. BinarySearch

Q: What does OpenJML report, in which method, and for which concrete call? How large must the array be?

A: OpenJML report the following message:
hw/BinarySearch.java:8: verify: The prover cannot establish an assertion (ArithmeticOperationRange) in method midpoint: overflow in int sum
return (lo + hi) / 2;
^
hw/BinarySearch.java:8: verify: The prover cannot establish an assertion (Postcondition: hw/BinarySearch.java:6:) in method midpoint
return (lo + hi) / 2;
^
hw/BinarySearch.java:6: verify: Associated declaration: hw/BinarySearch.java:8:
//@ ensures lo <= \result && \result <= hi;
^
3 verification failures
NOT VERIFIED: see the messages above

It reports, in midpoint function, ArithmeticOperationRange: overflow in int sum on lo + hi and a Postcondition failure 
for lo <= \result && \result <= hi.

A concrete call: Let a be a zero array of length 2^30. Call: search (a, 1)
Every a[mid] < key, so lo keeps moving right, until lo = hi = 2^30. Then lo + hi = 2^31 overflows to −2^31, mid = -2^30, 
and a[mid] throws ArrayIndexOutOfBoundsException.

An int holds values up to Integer.MAX_VALUE = 2^31 − 1. So lo + hi overflows exactly when lo + hi > 2^31 − 1.
lo ≤ hi ≤ length − 1. So the largest possible sum: lo + hi ≤ 2*(length − 1)
2*(length − 1) ≤ MAX_VALUE   ==>   length ≤ 2^30
So the maximum array length that doesn't trigger the bug is 2^30.




Q: What happens without `/*@ pure @*/` on `midpoint`, and why?

A: I got additional problem report:
hw/BinarySearch.java:21: verify: The prover cannot establish an assertion (Assignable: hw/BinarySearch.java:20:) in method search: \everything
int mid = midpoint(lo, hi);
^
hw/BinarySearch.java:20: verify: Associated declaration: hw/BinarySearch.java:21:
while (lo <= hi) {
^
hw/BinarySearch.java:17: verify: The prover cannot establish an assertion (LoopInvariant) in method search
//@ loop_invariant (\forall int j; 0 <= j && j < lo; a[j] < key);
^
hw/BinarySearch.java:18: verify: The prover cannot establish an assertion (LoopInvariant) in method search
//@ loop_invariant (\forall int j; hi < j && j < a.length; a[j] > key);
^

Without pure, OpenJML must assume midpoint may change anything, including the array a, so it can no longer prove the loop
invariants about a (LoopInvariant and Assignable errors)
while using pure lets OpenJML know that after mid = midpoint(lo, hi), the array a is exactly as it was.



## JBMC

### 5. Max, again

Q: What input did JBMC find, and what goes wrong? Was your hypothesis of exercise 3 right?

A: a = {3, 32770}. max sets m = a[0] = 3. The loop condition is false so the loop body never runs, and it skips to ckeck 
the last element, but a[1] > m. So the postcondition (ensures (\forall 0 <=j< a.length; \result >= a[j])) fails 
for j=1. The hypothesis was correct.




Q: Smallest `--unwind` and `--max-nondet-array-length` that find it? Relation to the small scope hypothesis?

A: The smallest values are --unwind 2 and --max-nondet-array-length 2.
- Array length 2: if the array contains only one element, it will also be the last element and already assigned to m. 
so nothing is skipped. With two elements and more, the last element is skipped, and if it has the bigger value, the result will be wrong.
- Unwind 2: the harness should reach the check for the second element. with unwind 1, it only checks the first one.
- Small scope hypothesis states most bugs have small counterexamples. In our example, an array of length 2 and 2 unwindings are enough
to expose the bug.




Q: Why does `--unwind 5` with unwinding assertions fail on the fixed version? Smallest K with `--max-nondet-array-length 4`, and why not one less? What has been proved?

A: 
- With unwind 5, by default, maximum array length is 5. Then the harness loop runs 5 times, but JBMC needs 6 unwindings to reach the loop
end (when j < a.length becomes false). So it cannot confirm the loop is finished and the unwinding assertions fail.
This doesn't mean that max is wrong, but the check isn't complete.
- With length 4, the smallest K is 5. For K = 4, the loop runs 4 times and needs one more unwinding to reach the end of the loop, so
the verification fails.
- So for arrays of up to N elements and N+1 unwindings, JBMC report SUCCESSFUL.
That prove that for arrays with up to N elements, max will return the actual value that is ≥ all the elements.
But it says nothing about arrays of N+1 and more elements, because JBMC never considered them.
with fewer unwindings, the unwinding assertion fails, and the verification fails.




### 6. SumX

Q: Which values of `x` were checked with `--unwind 10 --no-unwinding-assertions`? Why does it fail with unwinding assertions? Which K is a proof? Sizes and times for K = 10, 100 and that K.

A: x = 0...9 were checked. 
With unwinding assertions, JBMC asserts that the loop has finished. For x>=10 the loop hasn't finished, so the unwinding assertion fails.
But the preconditions allows  0<=x<=1000, which means 1001 iterations. Therefore K = 1001 is a proof.

For K = 10: unwinding assertion fails, 4638 variables, 13644 clauses, solved in 0.03s
For K = 100: unwinding assertion fails, 9587 variables, 30260 clauses, solved in 0.05s
For K = 1001: successful, 66870 variables, 666136 clauses, solved in 3.03s




Q: What did OpenJML need from you, and what did JBMC need?

A: OpenJML needed strong loop invariants to imply the postcondition (s = i*(i+1)/2) and a decrease clause.
JBMC needed a harness (precondition as assume and postcondition as assert), and a bound K that covers the longest execution.




### 7. BinarySearch

Q: Why does JBMC miss the bug with the `search` harness? Could a larger bound help?

A: The harness only consider arrays f at most 5 elements. Then lo + hi <= 8 < MAX_INT, which can never overflow.
As explained in previous section, an array with at least 2^30 elements will lead to the bug.
JBMC encodes every array element as a variable in its formula.
2^30 elements means 2^30 variables in addition to loop unwinding... so the solver will never finish.
In theory, a larger bound can help finding the bug, but in practice it's impossible  




Q: What did the `midpoint` harness find?

A: Before restoring the fix:
It fails, due to overflow which resulted in m = -998244352 which is below lo.
midpoint has no loop, so unwind 1 covers all int inputs.

After restoring the fix: VERIFICATION SUCCESSFUL




## Comparison

### 8. Comparison

| program | OpenJML: result, what you wrote | JBMC: result, bound used |
| --- | --- | --- |
| SumX | initial postcondition and overflow failures. verified after adding the loop invariant s = i(i+1)/2, proof for 0<=x<=1000| wrote with harness, successful with unwind 1001 (a proof for x<=1000) |
| Max | 3 loop invariants and decrease were added. Postcondition failure pointed at the code bug. after the fix, verified for all arrays | first it gave a counterexample which shows the code bug, after the fix, successful with array length 4 and 5 unwindings, a proof only for length <=4 |
| BinarySearch | found the lo+hi overflow. verified after the fix | at the beginning, the search harness missed the bug. After completing the midpoint harness, it finds the bug with unwind 1 and proves the fix |




Q: When would you use each tool?
A: JBMC- for bug finding, falsification, and test input generation.
because when it finds a bug, it gives a concrete counterexample
It's a complete proof inside its bounds. That's enough when the code has no loops, or small loops with known bounds.

OpenJML- Mathematical proof for all inputs

