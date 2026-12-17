
We will try derive and justify the basis of the analysis of signals.

# Laplace transform

First of all, we shall define a Laplace transform as such:

Given a function $f(t)$, we define the Laplace transform $F(s)$ or $L(f(t))$ to be (unilateral)

$$
F(s) = \int_{0}^{+\infty} (f(t)e^{-st}) dt
$$

There are a few reasons why this might be useful. First of all, when presented with a differential equation, the goal tends to be to find a closed form solution $f(t)$ such that it satisfies the differential equation. As such, due to the properties of the Laplace transform, it can then act as a "sift" to determine what values of $e^{st}$ may contain inside of our function of interest $f(t)$.

To make things clear, when we have a differential equation, we are defining the actual behavior of the system, which tends to be represented by $f(t)$ in an implicit manner. The goal is then to make it explicit, that is, to find a closed form solution to $f(t)$. What's meant be a closed form solution, is that $f(t)$ can be stated without a reference to either itself, or time derivatives of itself. The Laplace transform has interesting properties, as to make solving such equations a lot easier.

I think the definition of the Laplace transform is motivated by the fact that it could be empirically checked that for any homogenous linear ODE, that is:

$$
\sum_{k = 0}^{n}(a_k y(t)^{(k)}) = 0
$$

If we were to place a guess that $y(t) = e^{rt}$, it can be easily derived that:

$$
y^{(n)} = r^n e^{rt} = r^n y(t)
$$

Meaning that, the differential equation would then turn into:

$$
\sum_{k = 0}^{n} (a_k r^k e^{rt}) = 0
$$

Since $|e^{rt}| > 0$

$$
\sum_{k = 0}^{n} (a_k r^k) = 0
$$

Which is nothing but a polynomial equation. As such, if we were to solve for the roots, $r_1, r_2, \dots , r_n$, we would then get $n$ "linearly independent" solutions to the differential equation, and linear combinations of the those solutions would still be able to solve the homogenous linear ODE.

As such, since we can argue that when faced with an ODE, the $y(t)$ can be guessed to have some sort of exponential term in it; as such, it can be a pretty good idea to define the Laplace transform to act as a detector for exponentials, where if there is a value of $s$ such that the magnitude of the integral explodes, then that gives evidence that there is a function at that value of $s$ that grows about as fast, or even faster than $e^{st}$, so it maybe useful to take note of that value of $s$ and explore it further.

But this is quite a qualitative justification to it. The primary rigorous justification for Laplace transforms has to do with something like eigenfunctions.

# Eigenvectors and eigenvalues

Let's first review what eigenvalues and eigenvectors even are.

Suppose we have a linear transformation:

$$
\mathbf{y} = \mathbf{A}\mathbf{x}
$$

We say that, we would find an eigenvector to that linear transformation caused by the matrix $\mathbf{A}$, denoted by let's say, $\mathbf{v}$ when it satisfies the following:

$$
\lambda \mathbf{v} = \mathbf{A} \mathbf{v}
$$

Where $\lambda \in \mathbb{C}$. That is to say, in the direction of that vector $\mathbf{v}$, even a linear transformation caused by vector $\mathbf{A}$ merely caused it to simply scale itself, without changing in direction.

Now why would that be useful? In linear algebra, it is useful because, we would then have some direction which doesn't change, which gives us some grounding when evaluating linear transformations. Moreover, it would also give us the scaling factor of the linear transformation, which is known as the determinant.

How would that be helpful in differential equations? 

Well either way, it seems like eigen-stuff are useful mostly in differential equations and its closely related relative in the discrete world, recurrence relations. Even markov matricies are recurrence relations at the end of the day.

A more general and powerful observation we can make also is that eigen-stuff gets particularly useful when you apply the same linear transformations over and over again, because, it can be reasoned out that because the eigenvectors points in the same direction after one of the same linear transformation, it will point in the same direction after $n$ of the same linear transformation.

Basically, since:

$$
\lambda \mathbf{v} = \mathbf{A} \mathbf{v}
$$

Then:

$$
\lambda^n \mathbf{v} = \mathbf{A}^{n} \mathbf{v}
$$

The link we now need to make is to somehow relate even the differential operator as a sort of "linear transformation". To do this, we move a little to the realm of abstract algebra, where it's almost like meta-mathematics. Essentially, there's probably something in abstract algebra that says, this sort of property of linear transformation can also be applied to differential operators, similar to how the non-commutative nature of linear transformations are similar to the compositions of functions. 

So the leap we have to make is this: if a matrix maps a vector from one space to another, we define a functional to map a function in one space, to a function in another space.

So essentially, a linear transformation can be defined:

$$
A: \mathbb{R}^{n} \rightarrow \mathbb{R}^{n}
$$

While, a functional can be defined:

$$
D: F \rightarrow F
$$

Where $F$ is some kind of function space. Getting quite abstract...

# Linear operators

Essentially, a matrix $\mathbf{A}$ or a derivative $\frac{d}{dt}$ can be thought of as an operator. And in our case, it seems like an operator (or the subset of operators we're interested in) transforms a certain object of a certain type, to another object of the same type (a vector to a vector, a function to a function, etc). Now we need to establish that our operator is linear by defining two types of elements such that it makes sense in their own respective world:

- the scalar element
- the addition operator

Without going into abstract algebra, I'll just clumsily define that the scalar element is a number in $\mathbb{C}$ and the addition operator is just your standard addition you use when doing $2 + 2 = 4$.

So in summary, right now, we have the following "objects":

- the scalar element, which is a number in $\mathbb{C}$
- the object itself, which can be a vector, or a function, or anything else
- the addition operation
- the operator itself

We define that an operator $L$ is linear iff, given the objects $u$ and $v$, and scalars $a$ and $b$:

$$
L(au + bv) = L(au) + L(bv) = aL(u) + bL(v)
$$

Notice that to define an operator, we can't just state it abstractly, rather, there must be some sort of definition or algorithm as to how to perform it. The only way to prove that an operator is linear to go through that algorithm and then observe that this property does get satisfied.

Well, either way, we can prove that both matricies and functions are linear operators by that definition.

For matricies:

$$
\mathbf{A} (a \mathbf{u} + b \mathbf{v})
$$

If we're really doing this from first principles, state that:

$$
\mathbf{A} = \begin{bmatrix}\mathbf{\alpha_1} & \mathbf{\alpha_2} & \cdots & \mathbf{\alpha_n} \end{bmatrix}
$$

And:

$$
\mathbf{u} = \begin{bmatrix}
u_1\\
u_2\\
\vdots\\
u_n\\
\end{bmatrix}
$$

Similarly:

$$
\mathbf{v} = \begin{bmatrix}
v_1\\
v_2\\
\vdots\\
v_n\\
\end{bmatrix}
$$

As such:

$$
\mathbf{A} (a \mathbf{u} + b \mathbf{v}) = \begin{bmatrix}\mathbf{\alpha_1} & \mathbf{\alpha_2} & \cdots & \mathbf{\alpha_n} \end{bmatrix} 
\begin{bmatrix}
au_1 + bv_1\\
au_2 + bv_2\\
\vdots\\
au_n + bv_n\\
\end{bmatrix}
$$

So:

$$
\mathbf{A} (a \mathbf{u} + b \mathbf{v}) = \begin{bmatrix}(au_1 + bv_1)\mathbf{\alpha_1} & (au_2 + bv_2)\mathbf{\alpha_2} & \cdots & (au_n + bv_n)\mathbf{\alpha_n} \end{bmatrix}
$$

I think it's reasonable that we can break up the scalar.

$$
\mathbf{A} (a \mathbf{u} + b \mathbf{v}) = \begin{bmatrix}au_1\mathbf{\alpha_1} & au_2 \mathbf{\alpha_2} & \cdots & au_n\mathbf{\alpha_n} \end{bmatrix}
+
\begin{bmatrix}bv_1\mathbf{\alpha_1} & bv_2 \mathbf{\alpha_2} & \cdots & bv_n\mathbf{\alpha_n} \end{bmatrix}
$$

It's also reasonable to be able to factor $a$ and $b$ out, and from there, we can see that:

$$
\mathbf{A} (a \mathbf{u} + b \mathbf{v}) = a \mathbf{A}\mathbf{u} + b \mathbf{A}\mathbf{v}
$$

Similarly, for derivatives, suppose the derivative operator $D = \frac{d}{dt}$, and we define that:

$$
D(f(t)) = \lim_{h \rightarrow 0} {\frac{f(t + h) - f(t)}{h}}
$$

It is clear to see that:

$$
\begin{aligned}
D(au(t) + b v(t)) & = \lim_{h \rightarrow 0} {\frac{au(t + h) + bv(t + h) - au(t) - av(t)}{h}}\\
& = \lim_{h \rightarrow 0} {\frac{au(t + h) - au(t) + bv(t + h)  - av(t)}{h}}\\
& = \lim_{h \rightarrow 0} \frac{au(t + h) - au(t)}{h} + \lim_{h \rightarrow 0} {\frac{bv(t + h)  - bv(t)}{h}}\\
& = a D(u(t)) + b D(v(t))
\end{aligned}
$$

So we've established that these two operators are linear operators. Now, what kind of benefit does that buy us? 

Quite a bit actually, essentially, the way we build complexity is usually as such:

Because we understand what $L(u)$ and $L(v)$ is, we then automatically understand what $L(au + bv)$ is.

Now, we might define that every single linear operator can have a property such that, if there exists an object within the space we're interested in called $v$, such that $v$ statisfies:

$$
L(v) = \lambda v
$$

Where $\lambda$ is a scalar which we use in whatever thing we're talking about, we state that $\lambda$ is an eigenvalue and that "special object" $v$ is the eigen "vector", and it seems like in whatever field that deals with linear operators, it will always be useful to search for these so-called eigenvectors and eigenvalues.

Similarly, the in discrete world, the shift operator is also a linear operator, and we'll explore that later.

So essentially, in the world of matrices, when we're looking for eigenvectors and eigenvalues, it is necessary to identify the values that the matrix represents. However, when it comes to the derivative operator, there is really only is one derivative operator.

That is to say, we define that there exist an eigen-object (which is function, therefore, eigenfunction) for the derivative operator which statisfies the following:

$$
D (y) = \lambda y
$$

That is to say:

$$
\frac{dy}{dt}  = \lambda y
$$

This differential equation can be guessed, or can be solved through integration

$$
\frac{1}{y} dy = \lambda 1 dt
$$

$$
\int \frac{1}{y} dy = \int \lambda dt
$$

$$
ln(y) = \lambda t + C
$$

$$
y = e ^{\lambda t + C} = A e^{\lambda t}
$$

Where $A \in \mathbb{C}$

Therefore, we can say that for the differential operator, $Ae^{\lambda t}$ its eigenfunction.

# Right shift operator

Similarly, if we're talking about the right shift operator $R$ applied to a function $f[n]$ where $n$ is a natural number (let's say that it's causal), defined:

$$
R(f[n]) = f[n - 1]
$$

Let's first prove that the right shift operator is a linear operator. In this realm:

- our scalar is any complex number
- our object of interest are discrete functions
- the operator is the right shift operator, that takes in a discrete function and returns another discrete function

So, for scalars $a$, $b$, and function $u[n]$, and $v[n]$:

$$
R(au[n] + bv[n])
$$

Suppose that we define $f[n] = au[n] + bv[n]$. From there:

$$
R(f[n]) = f[n - 1]
$$

As such:

$$
R(f[n]) = f[n - 1] = au[n - 1] + bv[n - 1]
$$

But by definition:

$$
R(au[n] + bv[n]) = aR(u[n]) + bR(v[n])
$$

We will now begin to find the eigen-object of the right-shift operator, also called eigenfunction since it's a discrete function.

We state that $f[n]$ is an eigenfunction of the right shift operator iff it satisfies:

$$
R(f[n]) = \lambda f[n]
$$

That is to say:

$$
R(f[n]) = \lambda f[n] = f[n - 1]
$$

or:

$$
f[n] = \frac{1}{\lambda} f[n - 1]
$$

So:

$$
f[n] = (\frac{1}{\lambda})^{n} f[0]
$$

That is to say:

$$
f[n] = \lambda ^{-n} f[0]
$$

is the eigenfunction for the right-shift operator $R$.

Ok, so that's neat that we know that for these operators, there are certain functions that reduce linear combinations and compositions of derivatives and right-shifts to polynomial equations for the eigenvalues, now how do we use this fact to try to justify the these transformations which "sifts" for those eigenfunctions. This is the primary justification behind both the Laplace transform, and the Z-transform.

# Spectral decomposition

Let's talk about the value of eigenvectors for a second. So suppose that we have an $n \times n$ matrix $\mathbf{A}$.

Suppose that we have found its eigenvalues and eigenvectors, and let's suppose that the matrix isn't degenerate.

As such, if the eigenvectors are linearly independent and form a basis, then any vector in $\mathbb{R}^{n}$ will be capable of the following:

$$
\mathbf{x} = c_1 \mathbf{v_1} + c_2 \mathbf{v_2} + \cdots + c_n \mathbf{v_n}
$$

Then, we can simply write the linear transformation:

$$
\mathbf{A}\mathbf{x} = c_1 \lambda_1 \mathbf{v_1} + c_2 \lambda_2 \mathbf{v_2} + \cdots + c_n \lambda_n \mathbf{v_n}
$$

That is to say:

$$
\mathbf{x} = \mathbf{S} \begin{bmatrix}c_1 \\ c_2 \\ \vdots \\ c_n \end{bmatrix}
$$

Then, performing the linear transformation of $\mathbf{A}$ is simply a matter of:

$$
\mathbf{A}\mathbf{x} = \mathbf{S} \begin{bmatrix}\lambda_1 c_1 \\ \lambda_2 c_2 \\ \vdots \\ \lambda_n c_n \end{bmatrix}
$$

Or:

$$
\mathbf{A}\mathbf{x} = \mathbf{S} \mathbf{\Lambda} \begin{bmatrix}c_1 \\c_2 \\ \vdots \\ c_n \end{bmatrix}
$$

And subsequently:

$$
\mathbf{A}^n\mathbf{x} = \mathbf{S} \mathbf{\Lambda}^{n} \begin{bmatrix}c_1 \\c_2 \\ \vdots \\ c_n \end{bmatrix}
$$

This type of transformation is called the spectral transformation, that is, the transformation going from $\mathbf{x}$ to get the vector $\begin{bmatrix}c_1 \\ c_2 \\ \vdots \\ c_n \end{bmatrix}$.

Basically, given an arbitrary object of the linear operator, in this case, the vector, we want to put it in terms of the eigenvectors for that given linear transformation, which then allows us to turn the problem of repeated linear operator application into a problem of polynomials in terms of the eigenvalues.

# Laplace Transform (Part 2)

When talking in terms of eigen-stuff, the Laplace transform has the following notable property:

$$
L {D (f(t))} (s) = s L (f(t)){s}
$$

Which seems very similar to the property of eigenfunctions, only that this is for any arbitrary function, and we still need to wrap everything in the Laplace transform.

But there's pattern that I think probably has some sort of basis in some grand unifying idea here. Essentially, we found that for the derivative operator, its eigenfunction is $e^{\lambda t}$, and for some reason, that's the reciprocal of our kernel. Similarly, for our right-shift operator, we found that the eigenfunction is $\lambda^{-n}$, and again, it's the reciprocal of our kernel. So is this a coincidence? There has to be some relation that makes it obvious as to why we would define such a transformation in relation to its corresponding eigenfunction right?

Well, I don't know, I think trying to explore in any further is going to take too much time.

Either way, we have a way to sift out eigenfunctions out of our arbitrary vectors, which corresponds to the poles if we were to graph it in the s plane, but let's not get into that for now.

Essentially, we can use the Laplace transform to turn:

$$
q(D) y(t) = p(D) x(t)
$$

into:

$$
q(s) Y(s) = p(s) X(s)
$$

And then:

$$
\frac{Y(s)}{X(s)} = \frac{p(s)}{q(s)}
$$

But actually, since we're talking about Linear Time Invariant systems (LTI systems), perhaps we can express everything in terms of eigenfunctions instead, since all we really care about is converting differentiation into polynomials.

Ok, so if we're inputting an exponential, we don't need the Laplace transform really, but if we're inputting something arbitrary like an impulse, or a unit step.

Essentially, when talking about an exponential input, say $e^{rt}$, then we can say that the resulting output will simply be the shape of the input, scaled by some scalar.

That is:

$$
y(t) = \frac{p(r)}{q(r)} x(t)
$$

We define:

$$
H(r) = \frac{p(r)}{q(r)}
$$

And state that this is the "transfer function" of the system, which in the case of inputs that correspond to the eigenfunctions of the derivative operator, that is, that they are of the form of a complex exponential, we can infer that the resulting output will be a complex exponential of the same frequency, though it will be scaled and phase shifted in accordance to the system, or its equivalent representation as $H(r)$.

For more general inputs however, we require the Laplace transform. Now, when we're talking about filters, we can say that we're analyzing the system in terms of arbitrary input signals, but since we can decompose those signals to its frequency components, it would be easier to suppose that our signals are complex exponentials of a certain frequency, and see how arbitrary transfer functions has an affect on the output signal. In that sense, perhaps Laplace transform might not be needed at all, and perhaps we only need to understand eigenfunctions.

The particular filters we're interested in for now in terms of its uses in simple gyro-filtering is:

- the first order low-pass filter
- the second order Bi-quadratic low-pass filter
- the notch filter
