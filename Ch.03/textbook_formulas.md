# Chapter 3 Textbook-Style Formulas

This reference uses the standard gray-level notation: $r$ is an input
intensity, $s$ is its output intensity, and $s=T(r)$ is a point
transformation. Intensities lie in $[0,L-1]$, where $L$ is the number of
gray levels. These are mathematical transformations, not the notebook's
implementation-specific scaling or display conversions.

## Intensity transformations

### Image negative

$$
s = T(r) = L-1-r
$$

### Logarithmic transformation

$$
s = T(r) = c\log(1+r)
$$

Here $c$ is a positive constant. The transformation expands lower input
levels and compresses higher input levels.

### Power-law (gamma) transformation

$$
s = T(r) = cr^\gamma
$$

The positive constants $c$ and $\gamma$ control the output scale and curve
shape.

### Piecewise-linear transformation

Define the transformation by control points
$(r_0,s_0),(r_1,s_1),\ldots,(r_n,s_n)$. Between consecutive control points:

$$
s=T(r)=s_i+
\frac{s_{i+1}-s_i}{r_{i+1}-r_i}(r-r_i),
\qquad r_i\le r\le r_{i+1}
$$

Each segment's slope determines how contrast is changed over that input range.

## Histogram processing

For a discrete image, the normalized histogram (probability) at gray level
$r_k$ is:

$$
p_r(r_k)=\frac{n_k}{MN}
$$

where $n_k$ is the number of pixels with level $r_k$, and the image has
$M N$ pixels.

### Histogram equalization

For a continuous intensity distribution, the equalization transformation is
the scaled cumulative distribution:

$$
s=T(r)=(L-1)\int_0^r p_r(w)\,dw
$$

For discrete gray levels:

$$
s_k=T(r_k)=(L-1)\sum_{j=0}^{k}p_r(r_j)
$$

### Histogram matching (specification)

1. Compute the input and reference cumulative probabilities, $T(r)$ and $G(z)$.
2. Map each input level $r$ to the reference level $z$ with the closest
   cumulative probability.

## Local-statistics enhancement

Let $m_{xy}$ and $\sigma_{xy}$ be the mean and standard deviation in a
neighborhood centered at $(x,y)$. Let $m_G$ and $\sigma_G$ be the global
image mean and standard deviation. The local enhancement rule is:

$$
g(x,y)=
\begin{cases}
E f(x,y),
& k_0m_G\le m_{xy}\le k_1m_G
\ \text{and}\ k_2\sigma_G\le \sigma_{xy}\le k_3\sigma_G\\
f(x,y),&\text{otherwise}
\end{cases}
$$

Here $E$ controls the enhancement strength, while $k_0,k_1,k_2,k_3$
define the local mean and standard-deviation ranges selected for enhancement.

## Spatial filtering

For a spatial mask $w$ of size $m\times n$, correlation at $(x,y)$ is:

$$
g(x,y)=
\sum_{s=-a}^{a}\sum_{t=-b}^{b}
w(s,t)f(x+s,y+t),
\qquad
a=\frac{m-1}{2},\quad b=\frac{n-1}{2}
$$

Convolution uses the mask rotated by $180^\circ$:

$$
(f*w)(x,y)=
\sum_{s=-a}^{a}\sum_{t=-b}^{b}
w(s,t)f(x-s,y-t)
$$

### Mean filter

An $m\times n$ arithmetic mean filter is:

$$
g(x,y)=\frac{1}{mn}
\sum_{(s,t)\in W_{xy}}f(s,t)
$$

## Derivatives and sharpening

### Gradient and Sobel operators

The gradient of an image is:

$$
\nabla f =
\begin{bmatrix}
\dfrac{\partial f}{\partial x}\\[2pt]
\dfrac{\partial f}{\partial y}
\end{bmatrix}
=
\begin{bmatrix}
G_x\\
G_y
\end{bmatrix}
$$

Its magnitude is:

$$
|\nabla f|=\sqrt{G_x^2+G_y^2}
$$

The Sobel approximations use the masks:

$$
S_x=
\begin{bmatrix}
-1&0&1\\
-2&0&2\\
-1&0&1
\end{bmatrix},
\qquad
S_y=
\begin{bmatrix}
-1&-2&-1\\
0&0&0\\
1&2&1
\end{bmatrix}
$$

### Laplacian

The two-dimensional Laplacian is:

$$
\nabla^2 f=
\frac{\partial^2 f}{\partial x^2}
+\frac{\partial^2 f}{\partial y^2}
$$

A common four-neighbor discrete approximation is:

$$
\nabla^2 f(x,y)\approx
f(x+1,y)+f(x-1,y)+f(x,y+1)+f(x,y-1)-4f(x,y)
$$

with mask

$$
\begin{bmatrix}
0&1&0\\
1&-4&1\\
0&1&0
\end{bmatrix}
$$

The sign convention matters: with this negative-center Laplacian, sharpen by
subtracting the Laplacian response:

$$
g(x,y)=f(x,y)-\nabla^2 f(x,y)
$$


### Unsharp masking and high-boost filtering

Let $\bar f$ be a blurred image. The unsharp mask is the difference between
the original and blurred images:

$$
f_{\mathrm{mask}}=f-\bar f
$$

Unsharp masking and high-boost filtering are:

$$
g=f+k f_{\mathrm{mask}}
= (1+k)f-k\bar f
$$

With $k=1$, this is unsharp masking; with $k>1$, it is high-boost
filtering. In Laplacian sharpening, the derivative response replaces the
high-frequency mask, with the sign chosen consistently with the Laplacian
definition.

