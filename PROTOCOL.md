# Registered controls · 2607.16191v2

Excerpt from the original prospective protocol. Full source SHA-256 `1dd327198dde58da2c85a78f77cdd3eeb71a9345aaa87eecf15f80adb999ac3d`. The observed outcomes and subsequent qualifications are in [Evidence](EVIDENCE.md).

## 2. Controls (run first)

- **K1 ΛCDM null.** Background solver with σ_N/m_N = 0 and θ_i = π (field at the vacuum maximum, V′ = 0): w_eff = −1 and H(z) equal to a direct flat ΛCDM integral with the same densities to 1e-8 relative at every z in [0, 1e4].
- **K2 θ_i = π with coupling.** σ_N/m_N = 0.033, f = 0.22, θ_i = π: A constant and w_eff = −1 to 1e-8 (the analytic statement of C4, tested numerically).
- **K3 Conservation.** On the best-fit background, 3H² − Σρ_i = 0 to 1e-9 relative, and d(ρ_φ + ρ_DM)/dN + 3(ρ_φ + P_φ + ρ_DM) = 0 to 1e-6 relative (finite differences), at 200 points.
- **K4 w_eff two ways.** Eq. weff against −1 − (1/3) d ln ρ_DE^eff/d ln a by central differences: agreement to 1e-5 absolute wherever |ρ_DE^eff| > 1e-3 ρ_DE^eff(0).
- **K5 Tolerance.** Halving rtol (1e-11) and moving a_ini to 1e-9 change every C6/C7 output by less than 1 % of its tolerance below.
