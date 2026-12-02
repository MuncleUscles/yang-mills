# Exact fixed-trace distance from an SU(2) pair to commuting pairs

PR #31 proves a sharp quartic Wilson-action bound against the full flat set
near nonabelian corners.  The quadratic coefficient degenerates when the
holonomies approach the center.  This note separates those two effects by
fixing the two conjugacy classes and solving the remaining distance problem
exactly.

## The minimax theorem

Write two `SU(2)` elements as unit quaternions

    U = c_a + alpha n,    V = c_b + beta m,

where `alpha=|Im U|`, `beta=|Im V|` and, when nonzero, `n,m` are unit
imaginary axes.  Fixing each trace fixes `c_a,c_b` and therefore
`alpha,beta`.  Put `phi in [0,pi/2]` for the angle between the two unoriented
axis lines.  Central cases `alpha*beta=0` are treated separately.

Among all commuting pairs `(U',V')` with the same two traces, use the max
quaternion chord metric

    max(||U-U'||_R4, ||V-V'||_R4),

allowing the two output axes to choose their orientations independently on
their common projective line.  Its exact minimum is

    D = 2 alpha beta sin(phi/2)
        / sqrt(alpha^2 + beta^2 + 2 alpha beta cos(phi/2)).

If either element is central, or `phi=0`, then the original pair commutes and
`D=0`.

To prove the formula, a same-trace pair commutes exactly when its imaginary
axes are collinear.  Suppose a candidate projective line has angular
distances `x,y` from the two input axes.  Projective triangle inequality gives
`x+y >= phi`.  The two chord costs are

    2 alpha sin(x/2),    2 beta sin(y/2).

They increase on `[0,pi/2]`, so leaving a shortest projective geodesic cannot
improve their maximum.  On that geodesic `y=phi-x`; the first cost increases
and the second decreases, hence the minimax point is their unique balance.
Solving

    alpha sin(x/2) = beta sin((phi-x)/2)

gives

    tan(x/2) = beta sin(phi/2)/(alpha + beta cos(phi/2)),

and substitution gives `D`.  For `alpha=beta` this simplifies to
`D=2 alpha sin(phi/4)`.

## Exact relation to Wilson energy

For the fundamental `SU(2)` plaquette weight

    E = 2 - Re tr(U V U^-1 V^-1),

the quaternion commutator identity gives

    E = 4 alpha^2 beta^2 sin(phi)^2.

Combining it with the distance formula yields the exact factorization

    E = 4 D^2 cos(phi/2)^2
        (alpha^2 + beta^2 + 2 alpha beta cos(phi/2)).

Thus Wilson energy is exactly quadratic in distance **within fixed conjugacy
classes**.  PR #31's quartic behaviour occurs because its family also sends
`alpha,beta` to zero, causing this fixed-trace quadratic coefficient to
vanish.  This complements rather than weakens its unconstrained result.

## Reproducible certificate

The following Python 3/SymPy block verifies the algebra symbolically and
checks the balanced minimizer against dense shortest-geodesic scans, including
central, parallel, orthogonal, equal and unequal cases.

```python
from math import cos, inf, isclose, pi, sin, sqrt
import sympy as sp

def distance(a,b,p):
    if a==0 or b==0 or p==0: return 0.0
    return 2*a*b*sin(p/2)/sqrt(a*a+b*b+2*a*b*cos(p/2))

def objective(a,b,p,x):
    return max(2*a*sin(x/2),2*b*sin((p-x)/2))

a,b,t=sp.symbols('a b t',positive=True,real=True)
q=a*a+b*b+2*a*b*sp.cos(t)
d2=4*a*a*b*b*sp.sin(t)**2/q
energy=4*a*a*b*b*sp.sin(2*t)**2
assert sp.trigsimp(energy-4*d2*sp.cos(t)**2*q)==0
sx=b*sp.sin(t)/sp.sqrt(q); sy=a*sp.sin(t)/sp.sqrt(q)
assert sp.simplify(a*sx-b*sy)==0
assert sp.simplify((2*a*sx)**2-d2)==0

cases=((0,.7,pi/3),(.4,0,pi/4),(.5,.5,0),(.5,.5,pi/2),
       (.2,.9,pi/2),(1,1,pi/3))
grid=tuple((a,b,p) for a in (.1,.3,.6,1) for b in (.15,.4,.8,1)
           for p in (.05,.3,.8,pi/2))
checked=0
for a,b,p in cases+grid:
    exact=distance(a,b,p)
    if a==0 or b==0 or p==0:
        assert exact==0; checked+=1; continue
    steps=200000
    scan=min(objective(a,b,p,p*i/steps) for i in range(steps+1))
    assert abs(scan-exact)<=max(a,b)*p/steps+1e-12
    E=4*a*a*b*b*sin(p)**2
    q=a*a+b*b+2*a*b*cos(p/2)
    assert isclose(E,4*exact*exact*cos(p/2)**2*q,
                   rel_tol=2e-14,abs_tol=2e-14)
    checked+=1
for a in (.1,.5,1):
    for p in (.1,.7,pi/2):
        assert isclose(distance(a,a,p),2*a*sin(p/4),rel_tol=2e-15)
assert checked==70
print('symbolic identity and',checked,'fixed-trace cases passed')
```

An independent audit additionally scanned 400,000 projective sphere lines in
each of 12 random unequal cases; all numerical minima agreed with the formula
within grid error.  The proof above, rather than that finite scan, establishes
global optimality.

## Prior work and limitations

PR #21 supplies the exact corner commutator-energy setting.  PR #31 proves the
sharp unconstrained quartic gap.  Wilson introduced the plaquette action in
*Confinement of Quarks*, Phys. Rev. D 10 (1974), 2445,
https://doi.org/10.1103/PhysRevD.10.2445.  The commutator trace identity is an
axis-coordinate specialization of classical Fricke character identities; see
Robert Horowitz, *Characters of free groups represented in the two-dimensional
special linear group*, CPAM 25 (1972), 635–649,
https://doi.org/10.1002/cpa.3160250602.  Unit-quaternion geometry is classical.
The fixed-trace minimax formula and its exact connection to the track's
quartic degeneration are the contribution here.

This is a finite-dimensional classical `SU(2)` result.  It fixes both traces,
uses max quaternion chord distance and the fundamental Wilson normalization,
and does not address the path integral, continuum or infinite-volume limits,
or prove a quantum mass gap.  The certificate is symbolic/numerical support,
not a formal proof or production verification.
