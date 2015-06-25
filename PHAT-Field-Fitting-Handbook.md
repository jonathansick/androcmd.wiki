On Marvin:

```
build_phat_patches.py phat_field_patches.json --fields
```

This is embedded in androcmd/data and upload to `vos:jonathansick/phat/fields`.

Make the CANFAR compute queue:

```
make_patch_fit_queue.py phat_field_field.sub --bricks {2..23} --json phat_field_patches.json --vodir phat/fields --n 9
```

Fetch results

```
fetch_patch_results.py phat_field_fits.hdf5 --vodir phat/fields
```

Plot results with

```
plot_phat_patchfit.py phat_field_fits.hdf5 --mean-sfr-map field_fit_mean_sfr --mean-age-map field_fit_mean_age --sfh-lines field_fit_sfh
```