# Chapter 4 Textbook-Style Formulas

## Nyquist-Shannon sampling condition

To avoid aliasing, a band-limited signal with highest frequency $f_{\max}$
must be sampled at least twice as fast:

$$
f_s=\frac{1}{\Delta X}\ge2f_{\max},
\qquad
\Delta X\le\frac{1}{2f_{\max}}
$$

For an image, apply the condition independently along each axis:

$$
\Delta X\le\frac{1}{2f_{\max,X}},
\qquad
\Delta Y\le\frac{1}{2f_{\max,Y}}
$$

## Roots of unity and the 1-D DFT

The $N$th roots of unity are powers of

$$
W_N=e^{-j2\pi/N},\qquad W_N^k=e^{-j2\pi k/N}
$$

Their orthogonality relation is

$$
\sum_{k=0}^{N-1}W_N^{mk}=
\begin{cases}
N,&m=0\pmod N\\
0,&m\ne0\pmod N
\end{cases}
$$

The 1-D discrete Fourier transform (DFT) and its inverse are

$$
F(u)=\sum_{x=0}^{N-1}f(x)W_N^{ux}
=\sum_{x=0}^{N-1}f(x)e^{-j2\pi ux/N}
$$

$$
f(x)=\frac{1}{N}\sum_{u=0}^{N-1}F(u)W_N^{-ux}
=\frac{1}{N}\sum_{u=0}^{N-1}F(u)e^{j2\pi ux/N}
$$

## From 1-D to 2-D DFT

Applying a 1-D DFT along each image dimension gives the separable 2-D DFT:

$$
F(u,v)=
\sum_{x=0}^{M-1}\sum_{y=0}^{N-1}
f(x,y)e^{-j2\pi\left(\frac{ux}{M}+\frac{vy}{N}\right)}
$$

The inverse transform is

$$
f(x,y)=\frac{1}{MN}
\sum_{u=0}^{M-1}\sum_{v=0}^{N-1}
F(u,v)e^{j2\pi\left(\frac{ux}{M}+\frac{vy}{N}\right)}
$$

For spatial sample intervals $\Delta x$ and $\Delta y$, the frequency sample
intervals are

$$
\Delta u=\frac{1}{M\Delta x},
\qquad
\Delta v=\frac{1}{N\Delta y}
$$

After centering the frequency origin, the radial distance from the origin is
$D(u,v)=\sqrt{u^2+v^2}$.

## Low-pass and high-pass filters

Let $D_0$ be the cutoff frequency and $n$ the Butterworth filter order.

### Ideal low-pass filter (ILPF)

$$
H_{ILPF}(u,v)=
\begin{cases}
1,&D(u,v)\le D_0\\
0,&D(u,v)>D_0
\end{cases}
$$

### Butterworth low-pass filter (BLPF)

$$
H_{BLPF}(u,v)=
\frac{1}{1+\left(\frac{D(u,v)}{D_0}\right)^{2n}}
$$

### Gaussian low-pass filter (GLPF)

$$
H_{GLPF}(u,v)=
\exp\left(-\frac{D^2(u,v)}{2D_0^2}\right)
$$

The high-pass filters complementary to these low-pass filters are

$$
H_{HP}(u,v)=1-H_{LP}(u,v)
$$

Thus, $H_{IHPF}=1-H_{ILPF}$, $H_{BHPF}=1-H_{BLPF}$, and
$H_{GHPF}=1-H_{GLPF}$.

## Laplacian and high-boost filtering

The Laplacian frequency response is

$$
H_{\nabla^2}(\omega_x,\omega_y)=
-(\omega_x^2+\omega_y^2)
$$

With the Chapter 3 negative-center Laplacian convention, sharpening by
subtraction gives

$$
g(x,y)=f(x,y)-\nabla^2 f(x,y),
\qquad
H_S(\omega_x,\omega_y)=1-H_{\nabla^2}(\omega_x,\omega_y)
$$

See the [Chapter 3 Laplacian formulas](../Ch.03/textbook_formulas.md#laplacian-and-sharpening-kernels)
for the spatial-domain sign convention.

For high-boost filtering, let $\bar f$ be a low-pass filtered image and
$A\ge1$:

$$
g(x,y)=Af(x,y)-\bar f(x,y)
$$

Its frequency-domain transfer function is

$$
H_{HB}(u,v)=A-H_{LP}(u,v)
=(A-1)+H_{HP}(u,v)
$$

When $A=1$, this reduces to high-pass (unsharp-mask) filtering; $A>1$
retains a scaled portion of the original image as well as enhancing detail.

## High-frequency emphasis filtering

High-frequency emphasis adds a low-frequency component to a scaled high-pass
filter:

$$
H_{HFE}(u,v)=a+bH_{HP}(u,v),
\qquad 0<a<b
$$

The constants $a$ and $b$ control the retained low-frequency content and the
emphasis applied to high frequencies.

## Homomorphic filtering

Model an image as the product of illumination $i(x,y)$ and reflectance
$r(x,y)$. Taking the logarithm changes the product into a sum:

$$
f(x,y)=i(x,y)r(x,y),
\qquad
z(x,y)=\ln f(x,y)=\ln i(x,y)+\ln r(x,y)
$$

One homomorphic transfer function is

$$
H_{H}(u,v)=
(\gamma_H-\gamma_L)
\left[1-\exp\left(-c\frac{D^2(u,v)}{D_0^2}\right)\right]
+\gamma_L
$$

where $\gamma_L<1$, $\gamma_H>1$, and $c,D_0>0$. It attenuates slowly
varying illumination and boosts reflectance detail. The filtering pipeline is:

$$
f(x,y)
\xrightarrow{\ln}
z(x,y)
\xrightarrow{\mathcal{F}}
Z(u,v)
\xrightarrow{\times H_H(u,v)}
S(u,v)
\xrightarrow{\mathcal{F}^{-1}}
s(x,y)
\xrightarrow{\exp}
g(x,y)
$$

## Correlation in the frequency domain

For circular cross-correlation, with $F$ and $G$ the DFTs of $f$ and $g$,

$$
\mathcal{F}\{f\star g\}(u,v)=F(u,v)G^*(u,v)
$$

Therefore,

$$
f\star g=\mathcal{F}^{-1}\{FG^*\}
$$

where $G^*$ is the complex conjugate of $G$. For comparison, convolution
corresponds to multiplication without conjugation:

$$
\mathcal{F}\{f*g\}=FG
$$
