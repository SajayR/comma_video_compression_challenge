# Adaptive Masking Joint QMC9

This submission is a byte-for-byte output equivalent repack of PR #85,
`adaptive_masking_joint_frame_model`, with a smaller exact semantic-mask
payload.

The renderer, pose stream, postprocess controls, region controls, and
randmulti correction stream decode to the same data as PR #85. The difference
is the mask stream: the original `QMA9` exact mask payload is replaced by a
smaller `QMC9` exact mask payload, and the archive omits a few fixed bytes that
`inflate.py` restores at runtime.

## Expected Result

The inflated raw output matches PR #85 byte-for-byte:

```text
0.raw sha1: b31b1c4fcccf670674d8b2947682785965ad4e00
```

Using PR #85's official GitHub distortion values, the smaller archive gives:

```text
archive.zip:        229,133 bytes
SegNet distortion:  0.00057185
PoseNet distortion: 0.00018940
compression rate:   0.006102810380
projected score:    0.253275369799720
```

The official score should differ from PR #85 only by the rate term because the
inflated video is byte-identical.

## Files

```text
archive.zip           counted compressed payload
inflate.sh            evaluator entrypoint
inflate.py            payload parser, renderer, and frame writer
range_mask_codec.cpp  exact QMA/QMC semantic mask range decoder
```

`archive.zip` contains one stored ZIP member named `x`.

## Validation

Local checks performed:

```text
python -m py_compile *.py
static forbidden-path scan
clean no-source-video inflation
full raw-output hash comparison against PR #85
```
