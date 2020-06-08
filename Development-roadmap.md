Task 1 -- add netCDF output
- Ref:  https://github.com/sami2py/sami2py/issues/5
- Goal:  add `.to_netcdf`' method to core class
  - For now, this can just point to the `xarray.DataSet.to_netcdf` method.  http://xarray.pydata.org/en/stable/generated/xarray.Dataset.to_netcdf.html
  - Add unit tests to generate netcdf and check output
  - Work through Pull Request and various checks (eg, flake8)

