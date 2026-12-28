# kicad-em-fdtd: archived TinyGPU sources

**This is an independent project. It is not affiliated with, endorsed by or supported by tinygrad or the tiny corp.
Please do not report problems with these files, our setup scripts or anything built from them to tinygrad: report them
to kicad-em-fdtd.**

Copies of two MIT-licensed tinygrad artifacts (attached to this repository's release `pr17776-4ccc1000e`, not
stored in git) that kicad-em-fdtd's TinyGPU back end depends on, kept here so the setup
keeps working if the originals ever become unavailable. They are unmodified. kicad-em-fdtd's setup scripts check them
against the same hashes as the originals (`src/fdtd_tg/py/requirements.txt`, `scripts/tinygpu/intel/provenance.json`),
so a copy from here is exactly as trustworthy as one from tinygrad.

| File | What it is | Original |
|---|---|---|
| `tinygrad-0.14.0-py3-none-any.whl` | tinygrad 0.14.0, the last release with the macOS TinyGPU path; the helper's only dependency | PyPI, `tinygrad==0.14.0` |
| `tinygrad-pr17776-4ccc1000e-tbgpu.tar.gz` | `extra/usbgpu/tbgpu` (the TinyGPU driver and installer source) and `LICENSE`, at commit `4ccc1000e692be577ab3d9fee191fdd0c5ae44f8` of tinygrad PR 17776 (tree `c543e0798e3b0ab3cbccb9f3b3b8756c1be2df6c`); used only by the experimental Intel Mac path, which applies kicad-em-fdtd's patches to it and is built by each user | github.com/tinygrad/tinygrad, PR 17776 |

Not included, on purpose: tinygrad's signed TinyGPU.app (not redistributed here; the Apple silicon setup installs it
from tinygrad) and NVIDIA's GSP firmware (tinygrad downloads it). The supported Apple silicon path therefore still
depends on tinygrad hosting those two.

## How to use

Download the release files into an empty folder, then check them (run on macOS):

```
shasum -a 256 -c SHA256SUMS
```

The wheel, without the network, into a Python 3.12 venv (the same hash kicad-em-fdtd's setup pins):

```
printf 'tinygrad==0.14.0 --hash=sha256:d2a5bea33c637fdf105963632329876b3d3253d38295ac1ffd2ff81646d93be3\n' > requirements.txt
python3.12 -m venv venv && venv/bin/python -m pip install --no-index --find-links . --require-hashes -r requirements.txt
```

The driver source: `tar -xzf tinygrad-pr17776-4ccc1000e-tbgpu.tar.gz` gives a folder with `extra/usbgpu/tbgpu`,
which kicad-em-fdtd's `scripts/tinygpu/intel-setup.sh verify-source --tinygrad <that folder>` accepts in place of a
tinygrad checkout (it needs no git; it checks every file against the pinned hashes). Status: every file verified
against those hashes, and on 2026-12-28 the patched copy built once on an Intel Mac with Xcode 26.3 (17C529)
outside a full tinygrad checkout (version 1.0.0 (4), both signatures valid); that build was not installed or run.

License: both archived files are tinygrad's, MIT, "Copyright (c) 2024, the tiny corp"; `LICENSE` here is tinygrad's
notice, and it is also inside the tarball and the wheel. This README and `SHA256SUMS` are kicad-em-fdtd's (MIT).
Checksums of the release files: `SHA256SUMS`. Project: https://github.com/zrecore/kicad-em-fdtd
