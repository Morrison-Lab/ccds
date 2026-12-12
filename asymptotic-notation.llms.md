# Asymptotic notation

Code

Published

Last modified: 2026-12-11 22:29:31 (PST)

The cost of an algorithm depends on the size $n$ of its input. Asymptotic notation compares how two costs grow as $n$ grows, ignoring constant factors and small inputs.

## 1 Upper, lower and tight bounds

> **NOTE:**
>
> *Remark 1* (Where the notation is defined). These notes use the asymptotic notation that the [Recurrence Relations and Growth Rates](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html) page of [*Math for Computer Science*](https://morrison-lab.github.io/mcs/) defines. In each, a bound holds for every integer $n$ from some threshold $N$ on:
>
> - [big-O](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#def-big-o), written $f(n) = {O\mathopen{}\left(g(n)\right)\mathclose{}}$: $f$ is at most a constant multiple of $g$;
> - [big-Omega](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#def-big-omega), written $f(n) = {\Omega\mathopen{}\left(g(n)\right)\mathclose{}}$: $f$ is at least a positive constant multiple of $g$;
> - [big-Theta](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#def-big-theta), written $f(n) = {\Theta\mathopen{}\left(g(n)\right)\mathclose{}}$: both of these at once;
> - [little-o](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#def-little-o), written $f(n) = o(g(n))$: $f$ is at most any fixed fraction of $g$. Then we say that $g$ dominates $f$.
>
> The equals sign in this notation [is one-way](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#rem-big-o-equals-sign). So $n = {O\mathopen{}\left(n^2\right)\mathclose{}}$ is true. But $n^2 = {O\mathopen{}\left(n\right)\mathclose{}}$ is false.

## 2 Examples

> **NOTE:**
>
> **Example 1 (A quadratic is** ${O\mathopen{}\left(n^2\right)\mathclose{}}$ but not ${O\mathopen{}\left(n\right)\mathclose{}}$) Let $f(n) = 3n^2 + 5n$.
>
> For $n \ge 5$, we have $5n \le n \cdot n = n^2$, so
>
> $$\begin{aligned}
> f(n)
> &= 3n^2 + 5n \\
> &\le 3n^2 + n^2 \\
> &= 4n^2.
> \end{aligned}$$
>
> So $f(n) = {O\mathopen{}\left(n^2\right)\mathclose{}}$, with $c = 4$ and $N = 5$ in the definition of [big-O](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#def-big-o). Since $f(n) \ge 3n^2$ for every $n$, also $f(n) = {\Omega\mathopen{}\left(n^2\right)\mathclose{}}$ ([big-Omega](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#def-big-omega)), and so $f(n) = {\Theta\mathopen{}\left(n^2\right)\mathclose{}}$ ([big-Theta](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#def-big-theta)).
>
> But $f(n)$ is not ${O\mathopen{}\left(n\right)\mathclose{}}$. If it were, there would be $c > 0$ and $N$ with $3n^2 + 5n \le c \, n$ for every $n \ge N$. Dividing both sides by $n > 0$ gives $3n + 5 \le c$ for every $n \ge N$, which fails for any $n$ larger than both $N$ and $(c - 5)/3$.

> **NOTE:**
>
> **Example 2 (Counting the operations in an inner product)** The inner product of two vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}\in \mathbb{R}^D$ is
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}^\top \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}= x_1 z_1 + x_2 z_2 + \cdots + x_D z_D.$$
>
> Computing it takes $D$ multiplications, one for each product $x_d z_d$, and $D - 1$ additions to sum the $D$ products: $2D - 1$ arithmetic operations in all. Since $2D - 1 \le 2D$ for every $D \ge 1$, the cost is ${O\mathopen{}\left(D\right)\mathclose{}}$, with $D$ in the role of $n$, $c = 2$ and $N = 1$ in the definition of [big-O](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#def-big-o). Since $2D - 1 \ge D$ for every $D \ge 1$, it is also ${\Omega\mathopen{}\left(D\right)\mathclose{}}$ ([big-Omega](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#def-big-omega)), so it is ${\Theta\mathopen{}\left(D\right)\mathclose{}}$ ([big-Theta](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#def-big-theta)). When a machine learning text says an inner product “costs ${O\mathopen{}\left(D\right)\mathclose{}}$”, it means this count of operations, up to a constant factor.

## References

Back to top
