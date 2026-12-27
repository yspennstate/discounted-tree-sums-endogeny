# Non-endogenous fixed points of the discounted tree sum equation: the regular case

[Paper (PDF)](paper/main.pdf)

Zenodo: [doi:10.5281/zenodo.24064346](https://doi.org/10.5281/zenodo.24064346) (all versions).

Yitzchak Shmalo

Aldous and Bandyopadhyay (A survey of max-type recursive distributional equations, Ann. Appl. Probab. 15 (2005),
Conjecture 34) conjectured that the invariant measures mu_a, a > 0, that their Corollary 33 builds for the
discounted tree sum equation X = eta + max_i xi_i X_i from a nonzero solution Y of Y = max_i xi_i Y_i are never
endogenous.

The paper shows that the conditional essential supremum M of Y given the innovations is an endogenous solution of
the homogeneous equation on [0, infinity], and that mu_a is not endogenous as soon as M is infinite with positive
probability. So the conjecture, for all nonzero Y at once, is equivalent to the homogeneous equation having no
endogenous solution on [0, infinity) other than the point mass at 0. When the weights have a characteristic
exponent (with the L log L condition if there are infinitely many positive weights), the disintegration theorem of
Alsmeyer, Biggins and Meiners (Ann. Probab. 40 (2012)) shows that M is infinite on the survival event of an
endogenous fixed point of the smoothing transform, and the conjecture holds. Examples 37 and 38 of the survey are
covered.

Without a characteristic exponent the conjecture can fail. If every weight equals c in (0,1) and the number of
children has generating function 1-(1-s)^c (finite, with infinite mean), every solution of the homogeneous equation
is endogenous; with eta uniform on [0,1] the measures mu_a, a > 0, are then distinct and all endogenous. The
explicit iterates of this generating function are due to Sagitov and Lindo (2016). Which laws with m identically
infinite admit such a solution is not decided.

The same argument covers the boundary case m'(alpha) = 0 when the Alsmeyer-Biggins-Meiners assumptions hold, for
instance with finitely many children and m finite somewhere below alpha. Cases still open include weights for which m jumps from infinity to a value at
most 1, weights with inf m = 1 not attained or inf m > 1, and infinitely many positive weights without a fixed point
of the smoothing transform, as may happen without the L log L condition.

- `paper/main.tex`, `paper/main.pdf`: the paper (8 pages).
