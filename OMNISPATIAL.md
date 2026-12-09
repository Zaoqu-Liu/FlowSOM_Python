# OmniSpatial fork of FlowSOM_Python

This branch (`omnispatial`) is upstream saeyslab/FlowSOM_Python at tag v0.2.2 (commit e13e1d2b1d11e3c4540c444131967b4dc6d05871) plus one change. License (GPL-3.0) and authorship are unchanged.

## The change

`src/flowsom/main.py`, `FlowSOM._update_derived_values`: `ad.AnnData(cluster_median_values.values)` became `ad.AnnData(cluster_median_values.to_numpy(copy=True))`.

pandas 3 (copy-on-write) returns a read-only array from `.values`. The next lines write `cluster_mudata.X[cl, :] = np.nan` for every SOM node that no cell was assigned to, so any grid with an empty node (for example the default 10 x 10 grid on a few hundred cells) failed with `ValueError: assignment destination is read-only` under pandas 3. With pandas < 3 nothing changes.

Upstream's own test suite under pandas 3.1.2: 3 failed, 31 passed, 1 skipped before; 34 passed, 1 skipped after. The version is `0.2.2.post1`; the numbers a call returns are those of upstream 0.2.2.

Upstream main (checked 2026-12-09) still has the line.
