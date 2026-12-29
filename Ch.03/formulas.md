# Chapter 3 Notebook Formula Reference

This reference collects the equations implemented or demonstrated in
[`main.ipynb`](./main.ipynb). Unless stated otherwise, images are grayscale,
with intensity levels in \([0,255]\). Let \(f(x,y)\) be the input pixel and
\(g(x,y)\) the output pixel.

## Intensity transformations

### Negative

For \(L=256\) gray levels:

$$
g(x,y) = (L-1) - f(x,y) = 255 - f(x,y)
$$

### Linear contrast stretching

For image minimum \(f_{\min}\) and maximum \(f_{\max}\):

$$
g(x,y) =
\begin{cases}
f(x,y), & f_{\max}=f_{\min} \\
\displaystyle 255\frac{f(x,y)-f_{\min}}{f_{\max}-f_{\min}},
& f_{\max}\ne f_{\min}
\end{cases}
$$

The result is clipped to \([0,255]\) and converted to an 8-bit intensity.

### Logarithmic transformation

For positive strength \(c\), the notebook computes and normalizes:

$$
g(x,y) =
255\frac{c\ln(1+f(x,y))}
{\max_{x,y}\left[c\ln(1+f(x,y))\right]}
$$

The demonstrated strength is \(c=0.1\). Since the result is normalized by its
image maximum, any positive constant \(c\) cancels mathematically.

### Gamma (power-law) transformation

$$
g(x,y) = 255\left(\frac{f(x,y)}{255}\right)^\gamma
$$

The notebook demonstrates \(\gamma=0.4\) for the spine image and
\(\gamma=0.5\) for the final sharpening pipeline.

### Piecewise-linear transformation

Given increasing input control points \(r_i\) and output percentages \(p_i\),
the output control levels are \(s_i=255p_i/100\). Between adjacent points:

$$
g(r) = s_i +
\frac{s_{i+1}-s_i}{r_{i+1}-r_i}(r-r_i),
\qquad r_i \le r \le r_{i+1}
$$

The notebook's example uses control pairs
\((r_i,s_i)=(0,0),(70,0),(170,255),(255,0)\), with output clipped to the
8-bit range.

## Histograms

For an image with \(M\) pixels and \(L\) intensity levels, the histogram,
probability mass function, and cumulative distribution are:

$$
h(r_k) = \#\{(x,y):f(x,y)=r_k\},\qquad
p(r_k)=\frac{h(r_k)}{M},\qquad
C(r_k)=\sum_{j=0}^{k}p(r_j)
$$

### Histogram equalization

The notebook maps each input level with the rounded cumulative distribution:

$$
g(x,y)=\operatorname{round}\left((L-1)C(f(x,y))\right)
$$

This implementation does not subtract the first nonzero CDF value before
scaling.

### Histogram matching (specification)

Let \(C_f\) be the input CDF and \(C_r\) the reference CDF. The mapping for an
input level \(r_k\) is the lowest reference level \(z_j\) whose CDF reaches the
input CDF:

$$
T(r_k)=z_{\min\{j:C_r(z_j)\ge C_f(r_k)\}},\qquad
g(x,y)=T(f(x,y))
$$

If no such level is found, the implementation uses the maximum reference
level.

## Local-statistics enhancement

For each pixel, let \(m_{xy}\) and \(\sigma_{xy}\) be the mean and population
standard deviation in its local window. Let \(m_G\) and \(\sigma_G\) be the
corresponding statistics over the full image. The implemented conditional
enhancement is:

$$
g(x,y)=
\begin{cases}
\operatorname{clip}\!\left(\operatorname{round}(E f(x,y)),0,255\right),
& k_0m_G\le m_{xy}\le k_1m_G
\ \text{and}\ k_2\sigma_G\le \sigma_{xy}\le k_3\sigma_G \\[2pt]
f(x,y),&\text{otherwise}
\end{cases}
$$

The notebook demonstrates \(E=22.8\), \(k_0=k_2=0\), \(k_1=k_3=0.1\), with
window sizes 15 and 3. Local windows use reflected image boundaries.

## Spatial filters and edge detection

### Sobel gradient

The horizontal and vertical Sobel kernels are:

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

Applying them gives \(G_x\) and \(G_y\); the gradient magnitude is:

$$
M(x,y)=\sqrt{G_x(x,y)^2+G_y(x,y)^2}
$$

For display, the notebook scales by the \(p\)-th percentile \(Q_p\) of
nonzero magnitudes (default \(p=99.5\)) and clips:

$$
g(x,y)=\operatorname{clip}\left(255\frac{M(x,y)}{Q_p},0,255\right)
$$

If all magnitudes are zero, the output is zero.

### Mean and median filters

For a square \(n\times n\) neighborhood \(W_{xy}\), the mean filter is:

$$
g(x,y)=\frac{1}{n^2}\sum_{(i,j)\in W_{xy}}f(i,j)
$$

The median filter is:

$$
g(x,y)=\operatorname{median}\{f(i,j):(i,j)\in W_{xy}\}
$$

The demonstrated median window is \(3\times3\); the pipeline also uses a
\(5\times5\) mean filter. Window sizes must be positive odd integers, and
boundaries are reflected.

### Laplacian and sharpening kernels

The default (negative-center) four-neighbor Laplacian used by the code is:

$$
\nabla^2_- =
\begin{bmatrix}
0&1&0\\
1&-4&1\\
0&1&0
\end{bmatrix}
$$

The opposite-sign form is \(L_+=-\nabla^2_-\). The notebook's composite
four-neighbor sharpening kernel adds the identity kernel to \(L_+\):

$$
I+L_+ =
\begin{bmatrix}
0&-1&0\\
-1&5&-1\\
0&-1&0
\end{bmatrix}
$$

For eight neighbors, the corresponding positive-center Laplacian and
composite sharpening kernel are:

$$
L_{+,8}=
\begin{bmatrix}
-1&-1&-1\\
-1&8&-1\\
-1&-1&-1
\end{bmatrix},
\qquad
I+L_{+,8}=
\begin{bmatrix}
-1&-1&-1\\
-1&9&-1\\
-1&-1&-1
\end{bmatrix}
$$

More generally, the high-boost composite kernel is \(kI+L_+\) (or
\(kI+L_{+,8}\)), where \(I\) has a 1 at its center and zeros elsewhere.
Setting \(k=1\) gives the composite kernels above.

## Frequency-domain display

For the 2-D discrete Fourier transform \(F(u,v)=\mathcal{F}\{f(x,y)\}\), the
notebook centers the transform and displays its log magnitude:

$$
S(u,v)=20\ln\left(1+\left|\operatorname{fftshift}(F(u,v))\right|\right)
$$

## Correlation, convolution, and the sharpening pipeline

For image \(f\) and kernel \(w\), the implemented correlation is:

$$
(f\star w)(x,y)=\sum_i\sum_j f(x+i,y+j)w(i,j)
$$

Convolution flips the kernel by \(180^\circ\) before correlation:

$$
(f*w)(x,y)=(f\star w^{180^\circ})(x,y),
\qquad
w^{180^\circ}(i,j)=w(-i,-j)
$$

The notebook's multi-step sharpening example forms a Laplacian image \(b\),
Sobel magnitude \(d\), and smoothed edge image \(e\), then:

$$
e=\operatorname{mean}_{5\times5}(d),\qquad
m(x,y)=\frac{e(x,y)}{255},\qquad
f(x,y)=b(x,y)m(x,y)
$$

$$
g(x,y)=\operatorname{clip}(a(x,y)+f(x,y),0,255),\qquad
h(x,y)=255\left(\frac{g(x,y)}{255}\right)^{0.5}
$$

Here \(a\) is the original image, and \(h\) is the final power-law transformed
result. The notebook also demonstrates direct Laplacian sharpening by adding
the Laplacian response to the original image.
