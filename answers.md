# CMPS 2200 Assignment 4
## Answers

**Name:** Taylor Blumberg

Place all written answers from `assignment-04.md` here for easier grading.


**1 Quicksort probabilities**

- **1a. (5 pts)** What is the probability that Quicksort does $\Omega({n^2})$ comparisons?  
Let $X$ be a random variable representing the work of Quicksort. We learned in lecture that the work of quicksort is bounded by $O($ number of comparisons $)$. $\Omega({n^2})$ is the lower bound, and by definition, this means that we are looking at doing at least $c_2n^2$ comparisions/work for $c_2 \in \mathbb{R}$. Therefore, we are looking for the probablity that $X > c_2n^2$.  
  Using Markov's inequality, we know that this is equal to:
  $$P[X \ge c_2n^2] \le \frac{E[X]}{c_2n^2}$$
  In lecture, we learned that QuickSort's expected value is $O(n \lg n)$. Therefore,
  $$P[X \ge c_2n^2] \le \frac{O(n \lg n)}{c_2n^2}$$
  By defnition of big-oh, we know that $W(n) \le c_1*n \lg n$ for $c_1 \in \mathbb{R}$.  
  Therefore,
  $$P[X \ge c_2n^2] \le \frac{c_1n \lg n}{c_2n^2}$$
  $$P[X \ge c_2n^2] \le \frac{c_1\lg n}{c_2n}$$

  As $n$ gets large, $\lim_{n \to \infty}{\frac{c_1 \lg n}{c_2n}}$, this limit evaluates to 0 beause of L'Hospital's rule:
$$\lim_{n \to \infty}{\frac{c_1 \lg n}{c_2n}}$$
$$\lim_{n \to \infty}{\frac{\frac{c_1}{n \ln 2}}{c_2}}$$
$$\lim_{n \to \infty}{\frac{c_1}{c_2n \ln 2}}$$
$$\lim_{n \to \infty}{\frac{0}{c_2 \ln 2}} = 0$$
Therefore, for large values of $n$, the probability that Quicksort does at least $n^2$, also known as $\Omega (n^2)$, comparisons approaches 0. For smaller values of $n$, the probability is less than or equal to $\frac{c_1\lg n}{c_2n}$, or
  $$P[X \ge c_2n^2] \le \frac{c_1\lg n}{c_2n}$$
  $$P[W(n) \in \Omega(n^2)] \le \frac{c_1\lg n}{c_2n}$$

- **1b. (5 pts)** What is the probability that Quicksort does $10^c n \lg n$ comparisons, for a given $c>0$? What does this say about the deviation of the actual work from the expected work for Quicksort?  
We want the probability that Quicksort does at least $10^c n \lg n$ comparisons. Like before, let $X$ be a random variable representing the work, aka the number of comparisons of Quicksort. Therefore,
$$P[X \ge (10^c n \lg n)] \le \frac{O(n \lg n)}{10^c n \lg n}$$
Therefore, for some $c_1 \in \mathbb{R}$,
$$P[X \ge (10^c n \lg n)] \le \frac{c_1n \lg n}{10^c n \lg n}$$
$$P[X \ge (10^c n \lg n)] \le \frac{c_1}{10^c}$$

For the deviation of actual work from expected work, we can figure this out by doing the following:

$$\lim_{c \to \infty} \frac{c_1}{10^c}$$
$$\lim_{c \to \infty} \frac{1}{10^c \lg 10} = 0$$

This means that the probability of doing many comparisons gets smaller and smaller as we increase the number of comparisons we are doing. Since the work of Quicksort is the same as the number of comparisons, this means that the probability of the work being greater than the expected value of work is very very small.

**2 From "Maybe" to "Definitely"**

- **2a. (10 pts)** Give an algorithm to improve the guaranteed success probability and state its work.  
According ot the problem, we want the probability that the algorithm returns the correct answer at a higher percentage, but still not all the time ( $ϵ < δ < 1$ is strictly greater than and strictly less than).

Assume $\epsilon = 0.5$ and $δ = .75$

Possible Algorithm:
```
answer = A(I) #probability .5
if C(answer) != True:
  answer = A(I) #proability correct is .25 and probability incorrect is .25 (overall)

return answer
```
The probability of a correct answer is .75 and probability of an incorrect answer is .25. In this case, we have improved the probability that we return a correct answer.

Now, let's expand this idea into terms of $ϵ$ and $δ$.

```
answer = A(I) #probability ϵ
if C(answer) != True:
  answer = A(I)
  #proability correct is (1-ϵ)*ϵ
  #probability incorrect is (1-ϵ)*(1-ϵ) (overall)
return answer
```

$$ϵ + (1-ϵ)*ϵ + (1-ϵ)*(1-ϵ) = 1$$
$$ϵ + ϵ - ϵ^2 + 1 -2ϵ + ϵ^2 = 1$$
$$2ϵ + 1 - 2ϵ = 1$$
$$1 = 1$$
Therefore, the probabilities check out.

probability correct:
δ = ϵ + (1-ϵ)*ϵ
$$ϵ + (1-ϵ)*ϵ \gt ϵ$$
$$ϵ + ϵ - ϵ^2 \gt ϵ$$
$$2ϵ - ϵ^2 \gt ϵ$$
$$ϵ - ϵ^2 \gt 0$$

$ϵ - ϵ^2$ is only positive (greater than 0) for values of $0 <ϵ < 1$ (graphed on desmos), but also graphing on desmos when this is greater than $ϵ$, it is never. So, let's modify our algorithm:

```
answer = A(I) 
#probability correct ϵ
#probability incorrect is (1-ϵ)

if C(answer) != True:
  answer = A(I)
  #probability correct is (1-ϵ)*ϵ

  if C(answer) != True:
    answer = A(I)
    #probability correct is (1-ϵ)*(1-ϵ)*ϵ
    #probability incorrect is (1-ϵ)*(1-ϵ)*(1-ϵ) (overall)

return answer
```

probability correct: let $δ = ϵ + (1-ϵ)ϵ + (1-ϵ)(1-ϵ)ϵ$
$$ϵ + (1-ϵ)ϵ + (1-ϵ)(1-ϵ)ϵ \gt ϵ$$
$$ϵ + ϵ - ϵ^2 + (1-2ϵ+e^2)ϵ \gt ϵ$$
$$ϵ + ϵ - ϵ^2 + ϵ-2ϵ^2+e^3 \gt ϵ$$
$$3ϵ - ϵ^2 -2ϵ^2+ϵ^3 \gt ϵ$$
$$3ϵ - 3ϵ^2 +ϵ^3 \gt ϵ$$
When I graphed this on desmos, I found that $3ϵ - 3ϵ^2 +ϵ^3$ (this is $δ$) is greater than $ϵ$ for all values of $0 < ϵ < 1$ (which $ϵ$ has to be because it's a probability) (in desmos, $ϵ = x$)

![alt text](image-2.png)

This means that for any value of $ϵ,δ \in (0, 1)$, $δ$ (the probaiblity that A' returns the correct answer) is greater than $ϵ$ (the probability that A returns the correct answer), and $ϵ \lt δ \lt 1$ holds.

The probability that this algorithm returns a correct answer is $3ϵ - ϵ^2 -2ϵ^2+ϵ^3$ and the probabliity it returns an incorrect answer is $(1-ϵ)^3$. 

$$3ϵ - ϵ^2 -2ϵ^2+ϵ^3 + (1-ϵ)^3$$
$$3ϵ - ϵ^2 -2ϵ^2+ϵ^3 + (1-2ϵ+ϵ^2)(1-ϵ)$$
$$3ϵ - ϵ^2 -2ϵ^2+ϵ^3 + 1-ϵ -2ϵ +2ϵ^2 + ϵ^2 - ϵ^3 = 1$$
This checks out because the probability of every possible answer adds to one.  
The work of this algorithm depends on the probability we get the correct answer on the first, second, or third try.

If we get the answer correct immediately, the work is the work of A plus the work of checking A and constant time work of returning the correct answer:  
$$W(n) = O(w(n)) + O(v(n)) + O(1) $$
$$W(n) = O(w(n))$$
because $v(n) \in O(w(n))$ and $O(1) \in O(w(n))$ because nothing is faster than constant time.  
Therefore, $W(n) \in O(w(n))$ with a probability of $ϵ$.  

The next case is that we got the wrong answer on the first try and the correct answer on the second try and return it. The work of this is the work of A plus the work of checking A, then the work of A and the work of checking A again plus constant time of returning the answer:  $$W(n) = O(w(n)) + O(v(n)) + O(w(n)) + O(v(n)) + O(1)$$ 
$$W(n) = 2(O(w(n)) + O(v(n))) + O(1) $$
$$W(n) = 2O(w(n)) $$
$$W(n) = O(w(n))$$
Therefore, $W(n) \in O(w(n))$ happens with a probability of $(1-ϵ)ϵ$.  

The next case is that we get the wrong answer twice in a row, and then get either the correct answer or wrong answer, and we return that answer (right or wrong). This is the work of A plus the work of checking A three times: 
$$W(n) = 3(O(w(n)) + O(v(n))) $$
$$W(n) \in O(w(n))$$
Therefore $W(n) \in O(w(n))$ with a probability of $(1-ϵ)^3 + (1-ϵ)ϵ$(returns the wrong answer or returns the correct answer).  

For every case (returning right or wrong answer), $W(n) \in O(n)$ with some probability (noted above for each case). These probabilities add up to one (see previous work), so, therefore, every time, this algorithm has $W(n) \in O(w(n))$ because it runs A and C exactly 1, 2, or 3 times.


- **2b. (6 pts)** Show how to convert $\mathcal{A}$ into an
  algorithm that always produces the correct result, but has an
  expected runtime that depends on $w(n)$ and a success probability
  $\epsilon$.  

```
def A'(I):
  answer = A(I) #the actual answer
  correct_answer = C(answer) #boolean
    
  while correct_answer != True:
    answer = A(I)
    correct_answer = C(answer)
    
  return answer
```
  This is will run until we get the correct answer, then it will return the correct answer, but there is a possiblility that it will run forever/a really long time (we get the wrong answer over and over and over again and eventually get the right answer or just never get the right answer).  
  It's work is the $(O(w(n)) + O(v(n))) + (O(w(n)) + O(v(n))) * $#of times the loop runs $+ O(1)$ (running A and checking it the first time, then running the loop while the answer isn't correct, then reutnring that answer).  
  The number of times the loop runs depends on $\epsilon$ because the number of times that the loop runs depends on if we get the correct answer or not. Let $k$ denote the number of times we get the wrong answer. Then, the loop will run k times (For example, say k=2, meaning we get the correct answer on the third try of using A. When we first run A and C before the loop, we get the wrong answer and get k=1. Then, we enter the loop and get the wrong answer again (k=2, loop has run once). Then we enter the loop again, but get the right answer this time (k=2, loop has run twice). Since we now have the right answer, the loop ends and return the answer.). This means the probability of the work of the algorithm is: 
  
  $$W(n) = O(w(n)) + O(v(n)) + k (O(w(n)) + O(v(n))) + O(1)$$
  $$W(n) = (k+1)(O(w(n)) + O(v(n))) + O(1)$$
The probability of getting the wrong answer $k$ times is $(1-ϵ)^kϵ$ ($(1-ϵ) is the probability of getting it wrong, and since this algorithm always returns the correct answer (eventually) and ends once we get the correct answer, we multiply this once by the probability that we get it correct).  
Therefore, 
$$W(n) = (k+1)(O(w(n)) + O(v(n))) + O(1)$$
$$W(n) = (k+1)(O(w(n)) + O(v(n)))$$
$$W(n) = (k+1)(O(w(n)))$$
Therefore,
$W(n) \in O(w(n))$ with a proability of $(1-ϵ)^kϵ$  
To find the expected runtime of W(n), we do the following:  
$$\sum_{k=0}^{\infty} ((k+1)(O(w(n))))*((1-ϵ)^kϵ)$$
$$\sum_{k=0}^{\infty} (k+1)(O(w(n)))(1-ϵ)^kϵ$$
$$ϵ*O(w(n))\sum_{k=0}^{\infty} (k+1)(1-ϵ)^k$$
I will ignore the ϵ*O(w(n)) while simplifiyng  to make things easier to read:  
$$\sum_{k=0}^{\infty} (k+1)(1-ϵ)^k$$
$$\sum_{k=0}^{\infty} k(1-ϵ)^k + (1-ϵ)^k$$
$$\sum_{k=0}^{\infty} k(1-ϵ)^k + \sum_{k=0}^{\infty}(1-ϵ)^k$$
Since $(1-ϵ)$ is a number between 0 and 1, we can simplify it using the rule for geometric series:
$$\sum_{k=0}^{\infty}(1-ϵ)^k = \frac{1}{1-(1-ϵ)}$$
$$\sum_{k=0}^{\infty}(1-ϵ)^k = \frac{1}{ϵ}$$
Therefore, we now have:
$$ϵ*O(w(n))(\sum_{k=0}^{\infty} k(1-ϵ)^k +\frac{1}{ϵ})$$
Let's now simplify the other summation by letting $x=(1-ϵ)$: 
$$\sum_{k=0}^{\infty} k(1-ϵ)^k$$
$$\sum_{k=0}^{\infty} kx^k$$
First,
$$\sum_{k=0}^{\infty} x^k = \frac{1}{1-x}$$
$$\frac{d}{dx}(\sum_{k=0}^{\infty} x^k) = \frac{d}{dx}(\frac{1}{1-x})$$
$$\sum_{k=0}^{\infty} kx^{k-1} = \frac{1}{(1-x)^2}$$
$$\sum_{k=0}^{\infty} kx^{k-1}x = \frac{x}{(1-x)^2}$$
$$\sum_{k=0}^{\infty} kx^{k} = \frac{x}{(1-x)^2}$$
substitute $(1-ϵ)$ back in for $x$.
$$\sum_{k=0}^{\infty} k(1-ϵ)^{k} = \frac{(1-ϵ)}{(1-(1-ϵ))^2}$$
$$\sum_{k=0}^{\infty} k(1-ϵ)^{k} = \frac{1-ϵ}{ϵ^2}$$
$$\sum_{k=0}^{\infty} k(1-ϵ)^{k} = \frac{1}{ϵ^2}+\frac{-ϵ}{ϵ^2}$$
$$\sum_{k=0}^{\infty} k(1-ϵ)^{k} = \frac{1}{ϵ^2}+\frac{-1}{ϵ}$$
Putting it all back together:  
$$ϵ*O(w(n))(\frac{1}{ϵ^2}+\frac{-1}{ϵ} +\frac{1}{ϵ})$$
$$ϵ*O(w(n))(\frac{1}{ϵ^2})$$
$$\frac{ϵ*O(w(n))}{ϵ^2}$$
$$\frac{O(w(n))}{ϵ}$$

Therefore,
$$E[W(n)] = \frac{O(w(n))}{ϵ}$$

**3 Determinism versus Randomization in Quicksort**


- **3b. (8 pts)** Compare running times using `compare-qsort` between variants of
Quicksort and the provided implementation of selection sort (`ssort`).


<u>comparison of lists of size n, sorted in acending order:</u>
|   n |   ssort |   qsort-fixed-pivot |   qsort-random-pivot |
|-----|---------|---------------------|----------------------|
| 100 |   0.119 |               0.599 |                0.130 |
| 200 |   0.327 |               2.599 |                0.324 |
| 400 |   1.442 |              10.564 |                0.824 |
| 800 |   6.782 |              43.838 |                1.687 |  
  
  \
  \
<u>comparison of lists of size n, not sorted:  </u>
|   n |   ssort |   qsort-fixed-pivot |   qsort-random-pivot |
|-----|---------|---------------------|----------------------|
| 100 |   0.129 |               0.136 |                0.128 |
| 200 |   0.395 |               0.251 |                0.268 |
| 400 |   3.052 |               1.280 |                1.275 |
| 800 |   8.137 |               1.466 |                1.570 |


As we can see in the tables, for already sorted lists, using Quicksort with a fixed pivot of the first element is very very slow. This makes sense because since the pivot is always the first element of the list, there is never a "left half", so esentially, we are recursively sorting the list by reducing it by one element each time.  

For unsorted lists, the difference isn't huge between quicksort with a random pivot versus an fixed pivot, but either one is much much quicker than Selection sort.  

From this, I think it is more beneficial to implement Quicksort with a random pivot because we don't know what type of lists we will be getting. There might be some parts of the list that are sorted, the entire thing, or it could be completeley unsorted. Since the differneces are so small when lists are unsorted, but pretty significant for sorted lists, using a random pivot is the best way to reduce the changes of long runtimes.  

As for comparing to asymptotic bounds, Selection sort is bounded by $O(n^2), and for random pivots, we expect quicksort to run in $O(n \lg n)$. This means that we Quicksort (with random pivot) should run significantly faster than Selection Sort because $O(n \lg n) \in O(n^2)$. As we increase in list size, the numbers in the collumns tend to match these bounds. Selection increases pretty rapidly, and Quicksort with a random pivot increases runtime not nearly as rapidly.

- **3c. (8 pts)** Compare the fastest of your sorting implementations to the Python sorting function `sorted`, conducting the tests in 3b above. 

<u>random/unsorted lists:</u>
|      n |   ssort |   qsort-random-pivot|
|--------|---------|---------------------|
|    100 |   0.005 |               0.102 |
|    200 |   0.010 |               0.203 |
|    400 |   0.024 |               0.462 |
|    800 |   0.052 |               1.091 |
|   1600 |   0.114 |               2.096 |
|   3200 |   0.248 |               4.701 |
|   6400 |   0.561 |               9.966 |
|  12800 |   1.169 |              21.212 |
|  25600 |   2.642 |              46.010 |
|  51200 |   5.242 |             102.079 |
| 102400 |  18.309 |             207.425 |
  
  \
  \
<u>already sorted lists:</u>
|      n |   ssort |   qsort-random-pivot|
|--------|---------|---------------------|
|    100 |   0.001 |               0.103 |
|    200 |   0.001 |               0.199 |
|    400 |   0.003 |               0.601 |
|    800 |   0.005 |               1.095 |
|   1600 |   0.006 |               2.896 |
|   3200 |   0.019 |               4.871 |
|   6400 |   0.024 |              12.277 |
|  12800 |   0.044 |              31.238 |
|  25600 |   0.140 |              54.656 |
|  51200 |   0.269 |             168.756 |
| 102400 |   0.962 |             316.519 |

Here, we can see that python's built in sorting method is much much quicker than Quicksort for sorted and unsorted lists. I suspect that a big reason why python-sort is much faster than my implemented Quicksort is because we cannot run the Quicksort in true parallel with python.