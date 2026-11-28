# Classical Vacua Moduli, Hessian Nullity, and Transfer-Matrix Spectral Bounds

## 1. Setting and Track Context
On $\Lambda=(\mathbb{Z}/L\mathbb{Z})^d$ ($d\ge 2,L\ge 1$) with compact group $G$ and unitary $\rho:G\to U(n)$ (`pr-10-51d3068eb273-4b9f0e7dcbd1`), $S_\rho(U)=\sum_{x,\mu<\nu} w_n(\rho(U_p))$ with $w_n(V):=n-\operatorname{Re}\operatorname{tr}V=\frac{1}{2}\|V-I\|_F^2$ ($V\in U(n)$). Accepted work proves: `pr-10` (gauge invariance, $S_\rho=0\iff\mathrm{IsFlat}$ for faithful $\rho$), `pr-12` (axial gauge $U_{x,\tau}\mapsto 1$ on $x_\tau<L-1$ with Polyakov loops $P_b$), `pr-15` (center twists $z\in Z(G)$, $\mathbb{E}[\chi(P_b)]=0$), and `pr-16` (axial-gauge vacua are $\tau$-static with covariantly constant $P_b$). We close three gaps from `pr-10`–`pr-16`: (i) the converse of `pr-16` and bijection $\mathcal{V}_{\mathrm{flat}}/\mathcal{G}\cong\operatorname{Hom}(\mathbb{Z}^d,G)/G$, (ii) exact Wilson Hessian nullity at every flat vacuum, and (iii) the transfer matrix with strong- and weak-coupling gap bounds.

## 2. Classical Vacua Bijection and Exact Hessian Nullity

**Theorem 1A (Converse to `pr-16` and Moduli Bijection).** *(1) If $V_s$ is static flat on $\{x_\tau=0\}$ and $P(b)\in G$ obeys $V_s(b,\mu)^{-1}P(b)V_s(b,\mu)=P(b+e_\mu)$ ($\mu\neq\tau$), then $V(x,\mu)=V_s(b(x),\mu)$ ($\mu\neq\tau$), $V(x,\tau)=1$ ($x_\tau<L-1$), $V(x,\tau)=P(b(x))$ ($x_\tau=L-1$) is flat on $\Lambda$. (2) Every flat $U$ is gauge equivalent to $W^{(h)}$ ($W^{(h)}_{x,\mu}=h_\mu$ if $x_\mu=L-1$, else $1$) with $[h_\mu,h_\nu]=1$, and $W^{(h)}\sim_{\mathcal{G}} W^{(h')}$ iff $h,h'$ are simultaneously $G$-conjugate; thus $\mathcal{V}_{\mathrm{flat}}/\mathcal{G}\cong\operatorname{Hom}(\mathbb{Z}^d,G)/G$.*

*Proof.* (1) Spatial plaquettes vanish as $V_s$ is flat; mixed $(x,\tau,\mu)$ equal $1$ for $x_\tau+1<L$ (staticity) and $P(b)V_s(b,\mu)P(b+e_\mu)^{-1}V_s(b,\mu)^{-1}=1$ at $x_\tau+1=L$. (2) Induct on $k=0,\dots,d-1$: given $U_{x,j}=1$ ($j<k,x_j<L-1$) and $U_{x,\mu}$ ($\mu\ge k$) independent of $(x_0,\dots,x_{k-1})$, apply `pr-12` along $k$ on $\{x_0=\dots=x_{k-1}=0\}$. Its transform $g$ ignores $(x_0,\dots,x_{k-1})$, keeping $U_{x,j}=1$ ($x_j<L-1$), while `pr-16` makes $U_{x,\mu}$ ($\mu>k$) independent of $x_k$. At $k=d-1$, $U_{x,\mu}=1$ on $x_\mu<L-1$; flatness on $(x,\mu,\nu)$ ($x_\mu=L-1,x_\nu<L-1$) gives $U_{x,\mu}\equiv h_\mu$ on $\{x_\mu=L-1\}$, and $x_\mu=x_\nu=L-1$ gives $[h_\mu,h_\nu]=1$. Any $g$ taking $W^{(h)}\mapsto W^{(h')}$ obeys $g(x+e_\mu)=g(x)$ ($x_\mu<L-1$), so $g\equiv g_0$ and $h'_\mu=g_0 h_\mu g_0^{-1}$. $\square$

**Theorem 1B (Exact Wilson Hessian Nullity).** *For compact Lie $G$ with faithful unitary $\rho:G\to U(n)$ and Lie algebra $\mathfrak{g}$, expanding $U_{x,\mu}=W^{(h)}_{x,\mu}\exp(A_{x,\mu})$ gives Hessian $H^{(h)}$ of $S_\rho$ with $\dim\ker H^{(h)}=|\Lambda|\dim G+(d-1)\dim Z_G(h)$ ($Z_G(h):=\bigcap_\mu Z_G(h_\mu)$), splitting into $|\Lambda|\dim G-\dim Z_G(h)$ pure-gauge modes and $d\dim Z_G(h)$ moduli modes. At central $h\in Z(G)^d$ (e.g. $h=1$ and `pr-15` twists), $\dim Z_G(h)=\dim G$, all $d\dim G$ zero-momentum modes are quartic via $\frac{L^d}{2}\sum_{\mu<\nu}\|[\rho_*(A_\mu),\rho_*(A_\nu)]\|_F^2$, and under $\operatorname{tr}(\rho_*(T_a)^\dagger\rho_*(T_b))=\frac{1}{2}\delta_{ab}$ the least nonzero eigenvalue is $2\sin^2(\pi/L)$.*

*Proof.* Since $\rho_*$ is injective and $S_\rho=\frac{1}{2}\sum_p\|\rho(U_p)-I\|_F^2$, $\ker H^{(h)}=Z^1(\Lambda;\mathfrak{g}_{\operatorname{Ad}(h)})$ in the $\operatorname{Ad}(h)$-twisted cubical complex, with $\dim B^1=|\Lambda|\dim G-\dim H^0$. As $\operatorname{Ad}(h_\mu)$ commute, $\mathfrak{g}_{\mathbb{C}}=\bigoplus_\chi V_\chi$ splits into joint eigenspaces ($\chi=(\lambda_0,\dots,\lambda_{d-1})\in(S^1)^d$). For $\chi=\mathbf{1}$ ($V_{\mathbf{1}}=\mathfrak{z}_G(h)_{\mathbb{C}}$), $H^0=V_{\mathbf{1}}$ and $\dim H^1=d\dim Z_G(h)$. For $\chi\neq\mathbf{1}$, some $\lambda_{\mu_0}\neq 1$; $(1-\lambda_{\mu_0})a_\nu=(1-\lambda_\nu)a_{\mu_0}$ around cycles makes $a$ the coboundary of $\xi=(1-\lambda_{\mu_0})^{-1}a_{\mu_0}$, so $H^0(V_\chi)=H^1(V_\chi)=0$. At $h\in Z(G)^d$, $\operatorname{Ad}(h_\mu)=I$ yields Fourier eigenvalues $2\sum_\mu\sin^2(\pi k_\mu/L)$ ($\mathbf{k}\neq\mathbf{0}$). $\square$

## 3. Transfer Matrix Positivity and Superselection Sectors

On $\Lambda=(\mathbb{Z}/L_s\mathbb{Z})^{d-1}\times(\mathbb{Z}/L_\tau\mathbb{Z})$ ($L_s\ge 1,L_\tau\ge 2$) with Haar probability $d\mu_G$ and weight $\propto e^{-\kappa S_\rho(U)}$ ($\kappa>0$), let $\mathcal{H}_{L_s}=L^2(G^{E_s})^{\mathcal{G}_s}$, $(M_{\kappa/2}\psi)(U_s)=e^{-\frac{\kappa}{2}S_{\rho,\mathrm{sp}}(U_s)}\psi(U_s)$, $(K_\kappa\phi)(u)=\int_G e^{-\kappa w_n(\rho(uv^{-1}))}\phi(v)\,d\mu_G(v)$.

**Theorem 2.** *(1) $Z_{L_s,L_\tau}(\kappa)=\operatorname{Tr}_{\mathcal{H}_{L_s}}(T_{\kappa,L_s}^{L_\tau})$ for $T_{\kappa,L_s}=M_{\kappa/2}K_\kappa^{\otimes E_s}M_{\kappa/2}$. (2) For faithful $\rho$, every Peter–Weyl eigenvalue $\hat{k}_\lambda(\kappa)$ of $K_\kappa$ is $>0$; thus $T_{\kappa,L_s}$ is positive-definite and positivity-improving, with unique positive ground state $\Omega_{\kappa,L_s}>0$ and gap $\Delta_{L_s}(\kappa)=-\ln(\Lambda_1/\Lambda_0)>0$. (3) Spatial center twists (`pr-15`) commute with $T_{\kappa,L_s}$, giving $\mathcal{H}_{L_s}=\bigoplus_{e\in\widehat{Z(G)}^{d-1}}\mathcal{H}_{L_s,e}$ with $\Omega_{\kappa,L_s}\in\mathcal{H}_{L_s,\mathbf{0}}$.*

*Proof.* (1) Substituting $V_{x,\mu}=g_x U_{x,\mu}(t+1)g_{x+e_\mu}^{-1}$ ($g_x=U_{x,\tau}(t)$) via Haar bi-invariance and gauge invariance gives $K_\kappa^{\otimes E_s}$. (2) Modulo $e^{-\kappa n}$, $K_\kappa$'s kernel is $\sum_{m\ge 0}\frac{(\kappa/2)^m}{m!}(\chi_\rho+\overline{\chi_\rho})^m$. Since $\rho\oplus\bar\rho$ is faithful and self-conjugate, Stone–Weierstrass on matrix entries puts every irrep $\pi_\lambda$ in $(\rho\oplus\bar\rho)^{\otimes m_\lambda}$; term $m_\lambda$ has positive integer overlap with $\chi_\lambda$ while all terms are $\ge 0$, so $\hat{k}_\lambda(\kappa)>0$. Positive $M_{\kappa/2}$ yields a strictly positive continuous kernel on $G^{E_s}/\mathcal{G}_s$, giving Perron–Frobenius uniqueness of $\Omega_{\kappa,L_s}>0$. (3) By `pr-15`, spatial twists preserve $S_{\rho,\mathrm{sp}}$, $d\mu_G$, and $K_\kappa$, forcing $\Omega_{\kappa,L_s}\in\mathcal{H}_{L_s,\mathbf{0}}$. $\square$

## 4. Sharp Strong-Coupling Mass Gap via Dobrushin Contraction

**Lemma.** *If $\frac{d\mu_2}{d\mu_1}\propto e^h$ with $\operatorname{osc}(h)\le\delta$, then $d_{\mathrm{TV}}(\mu_1,\mu_2)\le\tanh(\delta/4)$.*
*Proof.* Shift $0\le h\le\delta$, take $A=\{e^h>\mathbb{E}_{\mu_1}[e^h]\}$, $p=\mu_1(A^c)$; $d_{\mathrm{TV}}\le\frac{p(1-p)(e^\delta-1)}{p+(1-p)e^\delta}\le\tanh(\delta/4)$ (at $p=e^{\delta/2}/(1+e^{\delta/2})$). $\square$

**Theorem 3.** *For compact $G$, unitary $\rho:G\to U(n)$, $d\ge 2$, $L_s,L_\tau\ge 2$, and $\kappa<\frac{1}{n}\operatorname{artanh}\!\bigl(\frac{1}{6(d-1)}\bigr)$, let $\alpha=6(d-1)\tanh(n\kappa)<1$. Then: (1) $\sup_\ell\sum_{\ell'\neq\ell}C_{\ell,\ell'}\le\alpha<1$; (2) for $F,H$ on slices $0,\tau\ge 1$, $|\operatorname{Cov}_{\mu_\kappa}(F,H)|\le\frac{1}{2}\operatorname{osc}(F)\|\delta(H)\|_\infty|S_F|\frac{\alpha^\tau}{1-\alpha}$; (3) uniformly in $L_s\ge 2$, $\Delta_{L_s}(\kappa)\ge-\ln\bigl(6(d-1)\tanh(n\kappa)\bigr)>0$.*

*Proof.* Each link $\ell$ shares $2(d-1)$ plaquettes with $3$ others ($L=2$ keeps the bound by $\tanh(2x)\le 2\tanh x$). Varying one neighbor shifts $\kappa\operatorname{Re}\operatorname{tr}\rho(U_p)\in[-n\kappa,n\kappa]$, giving oscillation $\le 4n\kappa$ and $C_{\ell,\ell'}\le\tanh(n\kappa)$. Dobrushin comparison (Georgii, Thm. 8.20) on $S_F$ weights paths $S_F\to S_H$ by $\sum_{m\ge\tau} C^m$ (plaquettes span $\le 1$ time step), giving (2) uniformly in $L_s,L_\tau$. Choosing $F$ at $t=0$ with $\langle\Omega_1,F\Omega_0\rangle\neq 0$ and taking $L_\tau\to\infty$, then $\tau\to\infty$, yields (3). $\square$

*Comparison (`lgt`, Douglas 2026):* `lgt` requires $\kappa<\frac{1}{32n(d-1)}$ ($\approx 0.01042/n$ at $d=4$); Theorem 3 holds up to $\frac{1}{n}\operatorname{artanh}(\frac{1}{18})\approx\frac{0.05561}{n}$ ($5.34\times$ larger) for all compact $(G,\rho)$.

## 5. Dirichlet-Form Upper Bound and Abelian Gap Collapse

**Theorem 4.** *(1) For real $f\in L^\infty(G^{E_s})^{\mathcal{G}_s}$ with $\mathbb{E}_\infty[f]=0$, $1-e^{-\Delta_{L_s}(\kappa)}\le\frac{\mathbb{E}_\infty^{\text{2-sl}}[|f(U_s(0))-f(U_s(1))|^2]}{2\,\mathbb{E}_\infty[|f(U_s(0))|^2]}$. (2) For spatial Polyakov loop $f=\operatorname{tr}\rho(P_\mu)$ (`pr-12`) with nontrivial center charge (`pr-15`), $1-e^{-\Delta_{L_s}(\kappa)}\le\frac{n L_s^2\,\mathbb{E}_\infty[w_n(\rho(U_{p_{\mathrm{t}}}))]}{\mathbb{E}_\infty[|\operatorname{tr}\rho(P_\mu)|^2]}$. (3) For compact Lie $G$, $\mathbb{E}_\infty[w_n(\rho(U_{p_{\mathrm{t}}}))]\le\frac{C(G,d)\ln(\kappa+2)}{\kappa}$ uniformly in $L_s,L_\tau$; hence for $G=U(1)$, $\Delta_{L_s}^{U(1)}(\kappa)=O\bigl(L_s^2\frac{\ln\kappa}{\kappa}\bigr)\to 0$ as $\kappa\to\infty$.*

*Proof.* (1) $\Lambda_0\|f\Omega_0\|^2-\langle f\Omega_0,T(f\Omega_0)\rangle=\frac{1}{2}\iint T(U,V)\Omega_0(U)\Omega_0(V)|f(U)-f(V)|^2$. (2) Axial-fixing timelike links at $t=0,1$ (`pr-12`) preserves $f(U_s(1))$ (`pr-15`); Cauchy–Schwarz and `pr-10` ($2w_n(V)=\|V-I\|_F^2$) bound the numerator. (3) Packing $B_{\kappa^{-1/2}}(I)^{|E|}$ gives $-\ln Z(\kappa)\le 8|P|+|E|(\ln c_G^{-1}+\frac{\dim G}{2}\ln\kappa)$; concavity $\kappa\mathbb{E}_\kappa[S_\rho]\le -\ln Z(\kappa)$ and $|E|/|P|=\frac{2}{d-1}$ finish the proof. $\square$

## 6. Python 3.13.15 Verification
```python
import itertools, math
for d in (0.1, 0.5, 1.0, 2.0, 4.0):
  assert max(abs((1-p)*math.exp(d)/(p+(1-p)*math.exp(d))-(1-p)) for p in [i/900 for i in range(1,900)])<=math.tanh(d/4)+1e-12
mm=lambda A,B:[[sum(A[i][k]*B[k][j] for k in (0,1)) for j in (0,1)] for i in (0,1)]
dag=lambda A:[[A[j][i].conjugate() for j in (0,1)] for i in (0,1)]
def hess_null(d,L,ang):
  T=[[[0.5j*s[r][c] for c in (0,1)] for r in (0,1)] for s in ([[0j,1],[1,0j]],[[0j,-1j],[1j,0j]],[[1,0j],[0j,-1]])]
  I2,sites=[[1+0j,0j],[0j,1+0j]],list(itertools.product(range(L),repeat=d))
  idx={s:i for i,s in enumerate(sites)};c=lambda x:complex(math.cos(x),math.sin(x))
  W={(x,m):([[c(ang[m]),0j],[0j,c(-ang[m])]] if x[m]==L-1 else I2) for x in sites for m in range(d)}
  ad=lambda U:[[2*sum(mm(dag(T[a]),mm(mm(U,T[b]),dag(U)))[r][r] for r in (0,1)).real for b in (0,1,2)] for a in (0,1,2)]
  nv,rows=len(sites)*d*3,[]
  for x in sites:
    for m in range(d):
      for nu in range(m+1,d):
        xm,xn=list(x),list(x);xm[m]=(xm[m]+1)%L;xn[nu]=(xn[nu]+1)%L;xm,xn=tuple(xm),tuple(xn)
        J=[[0.0]*nv for _ in (0,1,2)];A12=ad(mm(W[(x,m)],W[(xm,nu)]))
        for k,M in [((idx[x]*d+m)*3,ad(W[(x,m)])),((idx[xm]*d+nu)*3,A12),((idx[xn]*d+m)*3,[[-v for v in r] for r in A12]),((idx[x]*d+nu)*3,[[-v for v in r] for r in ad(W[(x,nu)])])]:
          for r in (0,1,2): J[r][k:k+3]=[J[r][k+b]+M[r][b] for b in (0,1,2)]
        rows+=J
  rk=0
  for j in range(nv):
    p=max(range(rk,len(rows)),key=lambda r:abs(rows[r][j]))
    if abs(rows[p][j])<1e-10: continue
    rows[rk],rows[p]=rows[p],rows[rk]
    for r in range(rk+1,len(rows)):
      f=rows[r][j]/rows[rk][j];rows[r][j:]=[rows[r][q]-f*rows[rk][q] for q in range(j,nv)]
    rk+=1
  return nv-rk
assert hess_null(2,3,[0.0,0.0])==30 and hess_null(2,3,[0.37,0.78])==28
Ib=lambda m,x:sum((0.5*x)**(2*k+m)/(math.factorial(k)*math.factorial(k+m)) for k in range(50))
for k in (0.05,0.1,0.15): assert 2*math.log(Ib(0,k)/Ib(1,k))>=-math.log(6*math.tanh(k))
print("ALL CHECKS PASSED")
```

## 7. Limitations
1. Nonformal note (not Lean-checked against `pr-10`–`pr-16`).
2. Theorem 3 covers $\kappa<\frac{1}{n}\operatorname{artanh}\!\bigl(\frac{1}{6(d-1)}\bigr)$, not $\kappa\to\infty$.
3. Non-Abelian upper bounds via Theorem 4(2) need a lower bound on $\mathbb{E}_\infty[|\operatorname{tr}\rho(P_\mu)|^2]$ as $\kappa\to\infty$; the 4D Clay mass gap remains open.
