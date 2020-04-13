AUL1: Basic research is documented
- The fundamental research justifying this work is documented in
  - Huba, J.D., G. Joyce, and J.A. Fedder, Sami2 is Another Model of the Ionosphere (SAMI2): A new low‐latitude ionosphere model, J. Geophys. Res., 105, Pages 23035-23053, https://doi.org/10.1029/2000JA000035, 2000.
  - Emmert, J.T., J.L. Lean, and J.M. Picone, Record‐low thermospheric density during the 2008 solar minimum, Geophys. Res. Lett., 37, https://doi.org/10.1029/2010GL043671, 2010.
  - Klenzing, J., A. G. Burrell, R. A. Heelis, J. D. Huba, R. Pfaff, and F. Simões, Exploring the role of ionospheric drivers during the extreme solar minimum of 2008, Ann. Geophys., 31, 2147-2156, https://doi.org/10.5194/angeo-31-2147-2013, 2013.

- Ideas for how the product or service would meet the needs of a user
  - The software provides a sandbox environment for simple ionospheric modification.  Desired modifications are
    - Modification of thermosphere through scaling the neutral species individually and modifying exospheric temperature (implemented as of v0.1.0)
    - Modification of photoionization (implemented as of v0.1.0)
    - Modification of ExB drifts by inputting Fourier coefficients (implemented as of v0.1.0)
    - Modification of winds through alternate input scheme (documented in #40)
  - The software provides easy access to output data through xarray (implemented as of v0.2.0)

- Potential interested users are identified
  - :seedling: The `growin` software package (in development) uses the output from `sami2py` to calculate Rayleigh-Taylor Instability growth rates for a given ionosphere
  - :telescope: We have spoken to several researchers interested in looking at modifications to the ionosphere for early-phase research projects and student-led projects
  - :mortar_board: As a teaching tool for Ionospheric Electrodynamics at the graduate or undergraduate level

After AUL1, the AULs for this project will branch based on the user-base (hereafter identified with the unique emoji)

Onwards to [AUL2](AUL2)