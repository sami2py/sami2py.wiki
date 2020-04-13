AUL2: Establishment of users and their requirements for a specific application

[Full Tracking](https://github.com/sami2py/sami2py/projects/4)

Documentation of progress :point_down:

- Decide on specific users (branching AULs, each with a unique emoji for tracking)
  - Early phase ionospheric research :interrobang:
  - `growin` :seedling:
  - Teaching tool for students :mortar_board:

- Periodic Communication with users (same for all users: :interrobang: :seedling: :mortar_board:)
  - Need to set up a mailing list like scipy: https://scipy.org/scipylib/mailing-lists.html 

- Project Definition
  - :interrobang: The project needs to be able to 
    - Generate a 2-D ionospheric slice in the geomagnetic plane.  
    - Allow the user ease of access to modify and change out available empirical models via python keywords.
    - Archive model runs for a user to access later, including code commit hash.
    - Load and return the resultant modeled ionosphere via an `xarray` object.
    - Do so consistently under a variety of possible computer configurations.
  - :seedling: 
    - All requirements for :interrobang:
    - Provide output ion and neutral densities and temperatures, along with the driving electric fields and winds, suitable for use in field-integrated calculations of the Rayleigh-Taylor Instability growth rate 
  - :mortar_board:
    - Need to work with educators to determine specific needs different from above requirements

- Project metrics
  - :interrobang: :seedling:
    - Unit tests capturing above requirement under mac/linux and windows configurations via continuous integration for python versions compatible with NEP 029
    - Code coverage of >95% for unit tests
    - Documentation consistent with Python in Heliophysics Community (PyHC) Standards.

Back to [AUL1](AUL1) | Onwards to [AUL3](AUL3)

