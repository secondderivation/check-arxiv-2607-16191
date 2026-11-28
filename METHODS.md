# Selected implementation excerpts

Verbatim functions from the two project implementations, provided for inspection. The complete programs and their inputs are outside this documentary edition.

## A · ncdm

Source file SHA-256 `3df999cd9eb6a16c040ed7cb10723238895034635880448fe3d6f2e8b3c42298`.

```python
def ncdm(a, massive=True):
    """(rho, P) of the massive species in M_Pl^2 H_100^2; massless limit if massive=False."""
    r0 = 3 * OMEGA_NU1_MASSLESS / a ** 4
    if not massive:
        return r0, r0 / 3
    y = np.clip(Y0 * a, 1e-6, 1e4)
    return r0 * np.exp(_rho_tab(np.log(y))), r0 * np.exp(_p_tab(np.log(y))) / 3
```

## B · halfup

Source file SHA-256 `db37b0439253f45c13c656b1ba889c48cb312e0e88b96b8f0642ebc29da2436b`.

```python
def halfup(x,places): return str(Decimal(str(x)).quantize(Decimal(1).scaleb(-places),rounding=ROUND_HALF_UP))
```
