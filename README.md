# ZPrism — lossless image compression

ZPrism is Zetako’s lossless compressor for medical images, satellite imagery and scientific files. This repository publishes measurements from the [21 December 2026 benchmark report](https://zetako.ai/assets/zprism/zprism-benchmark-results-2026-12-21.pdf). The codec implementation remains proprietary.

[Product overview](https://zetako.ai/products/zprism) · [Benchmark guide](https://zetako.ai/reference/zprism) · [Request an evaluation or a quote](https://zetako.ai/contact?topic=zprism)

## How much storage did ZPrism save?

On 732 colour DICOM frames, ZPrism reduced 1,000.0 MB of uncompressed pixels to 89.1 MB. On 94 JPEG files it reduced 245.0 MB to 194.4 MB. The DICOM baseline counts pixels, while the JPEG baseline counts complete files that were already compressed.

| Test sample | Input measured | Original MB | ZPrism MB | Saved |
| --- | --- | ---: | ---: | ---: |
| 732 colour DICOM frames from 25 series | Pixels | 1,000.0 | 89.1 | 91.09% |
| 2 Sentinel-2 true-colour tiles | Pixels | 723.4 | 319.5 | 55.84% |
| 94 JPEG files | Complete files | 245.0 | 194.4 | 20.64% |
| 22 HDF5 and NetCDF4 files | Complete files | 2,086.5 | 1,056.6 | 49.36% |

These four samples used level 12. MB denotes 1,000,000 bytes. Savings equal 100% minus the reported percentage retained. The sizes in MB are rounded. [Download the table as CSV](benchmarks/2026-12-21.csv).

## How does the result compare with JPEG XL?

For the colour DICOM sample, JPEG XL at effort 9 produced 94.0 MB. ZPrism produced smaller outputs on 24 of the 25 series. JPEG XL performed better on the remaining ultrasound series, retaining 9.24% of the input compared with 9.64% for ZPrism. See [section 3.2 of the report](https://zetako.ai/assets/zprism/zprism-benchmark-results-2026-12-21.pdf#page=2).

## What did the integrity checks cover?

Zetako decoded all 21,933 archives in the full benchmark and compared the SHA-256 digest of each result with its input. All matched. For a pixel test, this verifies the pixel payload. Workflows that require the original container and metadata need a complete-file test.

## How to evaluate a workload

1. Select representative files across modalities, bit depths and existing compression formats.
2. Decide whether the decoder must reproduce a pixel array or every byte of the original file.
3. Measure compressed bytes, encode and decode times and peak memory on the target hardware.
4. Restore each input and check byte equality before comparing storage savings.

See the [measurement notes and source attribution](benchmarks/README.md) for the limits of these results. The published tables support arithmetic checks. Repeating the encoding runs requires the codec and the original inputs.

## Citation

Credit Zetako Compression Lab, Luxembourg, and include the report date, sample, baseline and level. [Citation metadata](CITATION.cff) · [Zetako Compression Lab](https://github.com/Zetako-Compression-Lab)
