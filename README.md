# sm8550-samsung-q5q.dts

Device tree source for the **Samsung Galaxy Z Fold5** (`samsung,q5q`, Qualcomm SM8550 / Snapdragon 8 Gen 2), copied unchanged from the mainline Linux kernel.

## Original work

- Upstream project: **Linux kernel** — https://github.com/torvalds/linux
- Upstream file: [arch/arm64/boot/dts/qcom/sm8550-samsung-q5q.dts](https://github.com/torvalds/linux/blob/master/arch/arm64/boot/dts/qcom/sm8550-samsung-q5q.dts)
- File authors, from the header of the file: **Alexandru Marc Serdeliuc**, **David Wronek**, and **Linaro Limited**
- Last upstream commit touching this file: [`bbc442a`](https://github.com/torvalds/linux/commit/bbc442a64823f1483177b387ca5fc06c563b2e2f) — "arm64: dts: qcom: sm8550: Move PCIe phy and GPIOs to root port node" (Krishna Chaitanya Chundru, 2026-09-28)
- License of this file: BSD-3-Clause, as declared by its own SPDX line (see [LICENSE](LICENSE))

This copy is maintained and developed further by **Hamedo Dev (حميدو ديف)**. All original work and copyright belong to the authors named above; this repository only preserves their file.

## What this file is

It is the board device tree for the Galaxy Z Fold5: regulators, volume key, simple framebuffer, reserved memory regions, PCIe, UFS, display and the rest of the board wiring described for the SM8550 platform. A mainline Linux kernel reads it at boot to know how this specific phone is built.

It is one file, not a project. It is not a ROM, not a flashable image, and it does not run on its own. To build it you need a Linux kernel source tree, because the file includes `sm8550.dtsi`, `pm8550.dtsi`, `pm8550vs.dtsi` and `pmk8550.dtsi` from the same tree.

## Using it

Drop the file back into a kernel source tree at the same path:

```
arch/arm64/boot/dts/qcom/sm8550-samsung-q5q.dts
```

Then build the dtb as usual, for example:

```
make ARCH=arm64 samsung/q5q.dtb
```

Nothing else is changed from upstream.

## Integrity

- Size: 14,763 bytes, 612 lines
- SHA-256: `1419c3ef1d0f7f434c95aa8103650e7946bae0b09c89cc0fb2d770e5a12fdaca`
- Git blob SHA at upstream: `bf0b16d690e6b5519e2a2527bc48026fec9b01aa`
- Fetched 2026-12-18 from branch `master` (kernel HEAD `93204efc930bd7e1d6c4ac323e77b7d1bd856023`)

See [NOTICE](NOTICE) for provenance details.
