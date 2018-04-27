The mathematical formula of the Legendre Polynomials is: 

<a href="https://www.codecogs.com/eqnedit.php?latex=P_n(x)&space;=&space;\frac{1}{2^n&space;n!}\frac{\partial^n&space;}{\partial&space;x^n}(x^2-1)^n" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_n(x)&space;=&space;\frac{1}{2^n&space;n!}\frac{\partial^n&space;}{\partial&space;x^n}(x^2-1)^n" title="P_n(x) = \frac{1}{2^n n!}\frac{\partial^n }{\partial x^n}(x^2-1)^n" /></a>[[1](https://en.wikipedia.org/wiki/Legendre_polynomials)]

and can be obtained recursively using the formula:

<a href="https://www.codecogs.com/eqnedit.php?latex=P_0(x)&space;=&space;1,\;&space;P_1(x)&space;=&space;x,\;&space;(n&plus;1)P_{n&plus;1}(x)&space;=&space;(2n&plus;1)xP_n(x)&space;-&space;nP_{n-1}(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_0(x)&space;=&space;1,\;&space;P_1(x)&space;=&space;x,\;&space;(n&plus;1)P_{n&plus;1}(x)&space;=&space;(2n&plus;1)xP_n(x)&space;-&space;nP_{n-1}(x)" title="P_0(x) = 1,\; P_1(x) = x,\; (n+1)P_{n+1}(x) = (2n+1)xP_n(x) - nP_{n-1}(x)" /></a>[[1](https://en.wikipedia.org/wiki/Legendre_polynomials)]

### Associated Legendre Polynomial
The Legendre Polynomials can be generalized and this generalization is called associated Legendre Polynomials. Their definition can be given as a derivative:

<a href="https://www.codecogs.com/eqnedit.php?latex=P_l^m(x)&space;=&space;\frac{(-1)^m}{2^ll!}(1-x^2)^{m/2}\frac{\partial^{l&plus;m}&space;}{\partial&space;x^{l&plus;m}}(x^2-1)^l" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_l^m(x)&space;=&space;\frac{(-1)^m}{2^ll!}(1-x^2)^{m/2}\frac{\partial^{l&plus;m}&space;}{\partial&space;x^{l&plus;m}}(x^2-1)^l" title="P_l^m(x) = \frac{(-1)^m}{2^ll!}(1-x^2)^{m/2}\frac{\partial^{l+m} }{\partial x^{l+m}}(x^2-1)^l" /></a>[[2](https://en.wikipedia.org/wiki/Associated_Legendre_polynomials#Definition_for_non-negative_integer_parameters_%E2%84%93_and_m)]

or as recursion:

<a href="https://www.codecogs.com/eqnedit.php?latex=(l-m&plus;1)P_{l&plus;1}^m(x)&space;=&space;(2l&plus;1)xP_l^m(x)&space;-&space;(l&plus;m)P_{l-1}^m(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(l-m&plus;1)P_{l&plus;1}^m(x)&space;=&space;(2l&plus;1)xP_l^m(x)&space;-&space;(l&plus;m)P_{l-1}^m(x)" title="(l-m+1)P_{l+1}^m(x) = (2l+1)xP_l^m(x) - (l+m)P_{l-1}^m(x)" /></a>[[2](https://en.wikipedia.org/wiki/Associated_Legendre_polynomials#Definition_for_non-negative_integer_parameters_%E2%84%93_and_m)]

However, those two formulas are not suited for numerical computation. For numerical computation, the following formula can be use (demonstrated in [[3](http://www.scielo.org.co/pdf/racefn/v37n145/v37n145a09.pdf)]):
1. Compute <a href="https://www.codecogs.com/eqnedit.php?latex=P_l^{-l}(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_l^{-l}(x)" title="P_l^{-l}(x)" /></a> with: 

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{(-1)^l}{2^ll!}(1-x^2)^{l/2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_l^{-l}(x)=\frac{(-1)^l}{2^ll!}(1-x^2)^{l/2}" title="\frac{(-1)^l}{2^ll!}(1-x^2)^{l/2}" /></a>

2. Compute <a href="https://www.codecogs.com/eqnedit.php?latex=P_l^{1-l}(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_l^{1-l}(x)" title="P_l^{1-l}(x)" /></a> with: 

<a href="https://www.codecogs.com/eqnedit.php?latex=P_l^{1-l}(x)&space;=&space;\frac{-2lx}{\sqrt{1-x^2}}&space;P_l^{-l}(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_l^{1-l}(x)&space;=&space;\frac{-2lx}{\sqrt{1-x^2}}&space;P_l^{-l}(x)" title="P_l^{1-l}(x) = \frac{-2lx}{\sqrt{1-x^2}} P_l^{-l}(x)" /></a>

3. Compute <a href="https://www.codecogs.com/eqnedit.php?latex=P_l^{-\left|m\right|}(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_l^{-\left|m\right|}(x)" title="P_l^{-\left|m\right|}(x)" /></a> with the recursive formula: 

<a href="https://www.codecogs.com/eqnedit.php?latex=P_l^{m&plus;2}(x)&space;=&space;a_l^m&space;P_l^{m&plus;1}(x)&space;-b_l^m&space;P_l^{m}(x)\text{&space;where&space;}&space;\begin{cases}&space;&&space;a_l^m&space;=&space;2(m&plus;1)\frac{x}{\sqrt{1-x^2}}\\&space;&&space;b_l^m&space;=&space;(l-m)(l&plus;m&plus;1)&space;\end{cases}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_l^{m&plus;2}(x)&space;=&space;a_l^m&space;P_l^{m&plus;1}(x)&space;-b_l^m&space;P_l^{m}(x)\text{&space;where&space;}&space;\begin{cases}&space;&&space;a_l^m&space;=&space;2(m&plus;1)\frac{x}{\sqrt{1-x^2}}\\&space;&&space;b_l^m&space;=&space;(l-m)(l&plus;m&plus;1)&space;\end{cases}" title="P_l^{m+2}(x) = a_l^m P_l^{m+1}(x) -b_l^m P_l^{m}(x)\text{ where } \begin{cases} & a_l^m = 2(m+1)\frac{x}{\sqrt{1-x^2}}\\ & b_l^m = (l-m)(l+m+1) \end{cases}" /></a>

4. If m is positive then obtain <a href="https://www.codecogs.com/eqnedit.php?latex=P_l^{m}(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_l^{m}(x)" title="P_l^{m}(x)" /></a> using:

<a href="https://www.codecogs.com/eqnedit.php?latex=P_l^{\left|m\right|}(x)&space;=&space;(-1)^m&space;\frac{(l&plus;\left|m\right|)!}{(l-\left|m\right|)!}P_l^{-\left|m\right|}(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_l^{\left|m\right|}(x)&space;=&space;(-1)^m&space;\frac{(l&plus;\left|m\right|)!}{(l-\left|m\right|)!}P_l^{-\left|m\right|}(x)" title="P_l^{\left|m\right|}(x) = (-1)^m \frac{(l+\left|m\right|)!}{(l-\left|m\right|)!}P_l^{-\left|m\right|}(x)" /></a>

### Fully Normalized Legendre Polynomial
Fully Normalized have different definitions. In this section, the following one will be used:

<a href="https://www.codecogs.com/eqnedit.php?latex=N_l^{m}(x)&space;=&space;\sqrt{(l&space;&plus;&space;1/2)\frac{(l-m)!}{(l&plus;m)!}}P_l^{m}(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_l^{m}(x)&space;=&space;\sqrt{(l&space;&plus;&space;1/2)\frac{(l-m)!}{(l&plus;m)!}}P_l^{m}(x)" title="N_l^{m}(x) = \sqrt{(l + 1/2)\frac{(l-m)!}{(l+m)!}}P_l^{m}(x)" /></a>[[3](https://www.gnu.org/software/gsl/manual/html_node/Associated-Legendre-Polynomials-and-Spherical-Harmonics.html)]

They can be computed using the following two steps[[4](http://mitgcm.org/~mlosch/geoidcookbook/node11.html)]:
1. Compute Sectoral (l=m) <a href="https://www.codecogs.com/eqnedit.php?latex=N_m^{m}(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_m^{m}(x)" title="N_m^{m}(x)" /></a> using:

<a href="https://www.codecogs.com/eqnedit.php?latex=N_m^{m}(x)&space;=&space;\left(\sqrt{1-x^2}\right)^m&space;\sqrt{\frac{3}{2}}\;\prod_{m}^{i=2}\sqrt{\frac{2i&plus;1}{2i}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_m^{m}(x)&space;=&space;\left(\sqrt{1-x^2}\right)^m&space;\sqrt{\frac{3}{2}}\;\prod_{m}^{i=2}\sqrt{\frac{2i&plus;1}{2i}}" title="N_m^{m}(x) = \left(\sqrt{1-x^2}\right)^m \sqrt{\frac{3}{2}}\;\prod_{m}^{i=2}\sqrt{\frac{2i+1}{2i}}" /></a>

2. Compute non-Sectoral <a href="https://www.codecogs.com/eqnedit.php?latex=N_l^{m}(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_l^{m}(x)" title="N_l^{m}(x)" /></a> using the recursive formula:

<a href="https://www.codecogs.com/eqnedit.php?latex=N_l^{m}(x)&space;=&space;a_l^{m}N_{l-1}^{m}(x)&space;-&space;b_l^{m}N_{l-2}^{m}(x)\begin{cases}&space;&&space;a_l^{m}&space;=&space;\sqrt{\frac{(2l-1)(2l&plus;1)}{(l-m)(l&plus;m)}}\\&space;&&space;b_l^{m}&space;=&space;\sqrt{\frac{(2l&plus;1)(l&plus;m-1)(l-m-1)}{(l-m)(l&plus;m)(2l-3)}}&space;\end{cases}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_l^{m}(x)&space;=&space;a_l^{m}N_{l-1}^{m}(x)&space;-&space;b_l^{m}N_{l-2}^{m}(x)\begin{cases}&space;&&space;a_l^{m}&space;=&space;\sqrt{\frac{(2l-1)(2l&plus;1)}{(l-m)(l&plus;m)}}\\&space;&&space;b_l^{m}&space;=&space;\sqrt{\frac{(2l&plus;1)(l&plus;m-1)(l-m-1)}{(l-m)(l&plus;m)(2l-3)}}&space;\end{cases}" title="N_l^{m}(x) = a_l^{m}N_{l-1}^{m}(x) - b_l^{m}N_{l-2}^{m}(x)\begin{cases} & a_l^{m} = \sqrt{\frac{(2l-1)(2l+1)}{(l-m)(l+m)}}\\ & b_l^{m} = \sqrt{\frac{(2l+1)(l+m-1)(l-m-1)}{(l-m)(l+m)(2l-3)}} \end{cases}" /></a>



