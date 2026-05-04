# hnerv_muon_ft_sidecar

Compact repack of PR #98, `hnerv_muon_finetuned_from_pr95`, plus a tiny
latent-correction sidecar.

Contents:

- schema-driven decoder packing with fixed tensor order, per-tensor byte maps,
  and fp16 scales;
- compact column-major uint8 latent packing;
- Brotli-compressed sidecar with one candidate index per frame pair, selected
  from `dim in 0..27` and `delta in {+-0.02, +-0.05, +-0.10}`;
- PR #98's decode-side channel postprocess.

Projected from the full 600-pair grid search:

```text
archive.zip:        178,489 bytes
SegNet distortion:  0.00056219
PoseNet distortion: 0.00003288
compression rate:   about 0.00475394
projected score:    about 0.19320
```

The sidecar is included in `archive.zip`; inflation does not read source video
or any repository assets outside the submission code and normal installed
libraries.
