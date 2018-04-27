The mathematical formula of the Legendre Polynomials is: 

<a href="https://www.codecogs.com/eqnedit.php?latex=P_n(x)&space;=&space;\frac{1}{2^n&space;n!}\frac{\partial^n&space;}{\partial&space;x^n}(x^2-1)^n" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_n(x)&space;=&space;\frac{1}{2^n&space;n!}\frac{\partial^n&space;}{\partial&space;x^n}(x^2-1)^n" title="P_n(x) = \frac{1}{2^n n!}\frac{\partial^n }{\partial x^n}(x^2-1)^n" /></a>[[1](https://en.wikipedia.org/wiki/Legendre_polynomials)]

and can be obtained recursively using the formula:

<a href="https://www.codecogs.com/eqnedit.php?latex=P_0(x)&space;=&space;1,\;&space;P_1(x)&space;=&space;x,\;&space;(n&plus;1)P_{n&plus;1}(x)&space;=&space;(2n&plus;1)xP_n(x)&space;-&space;nP_{n-1}(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_0(x)&space;=&space;1,\;&space;P_1(x)&space;=&space;x,\;&space;(n&plus;1)P_{n&plus;1}(x)&space;=&space;(2n&plus;1)xP_n(x)&space;-&space;nP_{n-1}(x)" title="P_0(x) = 1,\; P_1(x) = x,\; (n+1)P_{n+1}(x) = (2n+1)xP_n(x) - nP_{n-1}(x)" /></a>[[1](https://en.wikipedia.org/wiki/Legendre_polynomials)]

### Fully Normalized Legendre Polynomial
Fully Normalized have different definitions. In this section, the following one will be used:

<a href="https://www.codecogs.com/eqnedit.php?latex=N_l^{m}(x)&space;=&space;\sqrt{(l&space;&plus;&space;1/2)\frac{(l-m)!}{(l&plus;m)!}}P_l^{m}(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_l^{m}(x)&space;=&space;\sqrt{(l&space;&plus;&space;1/2)\frac{(l-m)!}{(l&plus;m)!}}P_l^{m}(x)" title="N_l^{m}(x) = \sqrt{(l + 1/2)\frac{(l-m)!}{(l+m)!}}P_l^{m}(x)" /></a>[[3](https://www.gnu.org/software/gsl/manual/html_node/Associated-Legendre-Polynomials-and-Spherical-Harmonics.html)]

They can be computed using the following two steps[[4](http://mitgcm.org/~mlosch/geoidcookbook/node11.html)]:
1. Compute Sectoral (l=m) <a href="https://www.codecogs.com/eqnedit.php?latex=N_m^{m}(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_m^{m}(x)" title="N_m^{m}(x)" /></a> using:

<a href="https://www.codecogs.com/eqnedit.php?latex=N_m^{m}(x)&space;=&space;\left(\sqrt{1-x^2}\right)^m&space;\sqrt{\frac{3}{2}}\;\prod_{m}^{i=2}\sqrt{\frac{2i&plus;1}{2i}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_m^{m}(x)&space;=&space;\left(\sqrt{1-x^2}\right)^m&space;\sqrt{\frac{3}{2}}\;\prod_{m}^{i=2}\sqrt{\frac{2i&plus;1}{2i}}" title="N_m^{m}(x) = \left(\sqrt{1-x^2}\right)^m \sqrt{\frac{3}{2}}\;\prod_{m}^{i=2}\sqrt{\frac{2i+1}{2i}}" /></a>

2. Compute non-Sectoral <a href="https://www.codecogs.com/eqnedit.php?latex=N_l^{m}(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_l^{m}(x)" title="N_l^{m}(x)" /></a> using the recursive formula:

<a href="https://www.codecogs.com/eqnedit.php?latex=N_l^{m}(x)&space;=&space;a_l^{m}N_{l-1}^{m}(x)&space;-&space;b_l^{m}N_{l-2}^{m}(x)\begin{cases}&space;&&space;a_l^{m}&space;=&space;\sqrt{\frac{(2l-1)(2l&plus;1)}{(l-m)(l&plus;m)}}\\&space;&&space;b_l^{m}&space;=&space;\sqrt{\frac{(2l&plus;1)(l&plus;m-1)(l-m-1)}{(l-m)(l&plus;m)(2l-3)}}&space;\end{cases}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_l^{m}(x)&space;=&space;a_l^{m}N_{l-1}^{m}(x)&space;-&space;b_l^{m}N_{l-2}^{m}(x)\begin{cases}&space;&&space;a_l^{m}&space;=&space;\sqrt{\frac{(2l-1)(2l&plus;1)}{(l-m)(l&plus;m)}}\\&space;&&space;b_l^{m}&space;=&space;\sqrt{\frac{(2l&plus;1)(l&plus;m-1)(l-m-1)}{(l-m)(l&plus;m)(2l-3)}}&space;\end{cases}" title="N_l^{m}(x) = a_l^{m}N_{l-1}^{m}(x) - b_l^{m}N_{l-2}^{m}(x)\begin{cases} & a_l^{m} = \sqrt{\frac{(2l-1)(2l+1)}{(l-m)(l+m)}}\\ & b_l^{m} = \sqrt{\frac{(2l+1)(l+m-1)(l-m-1)}{(l-m)(l+m)(2l-3)}} \end{cases}" /></a>



