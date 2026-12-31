# ZPrism benchmark notes

The [CSV](2026-12-21.csv) transcribes four rows from the summary table on page 1 of [Zetako’s report dated 21 December 2026](https://zetako.ai/assets/zprism/zprism-benchmark-results-2026-12-21.pdf). The source report includes the full comparison, reference codec versions, dataset origins, licence details and attributions. No source images or patient records are distributed here.

## Reading the table

- `count` uses the unit in the same row. The two satellite tiles each contain 10,980 × 10,980 pixels.
- `pixels` measures the uncompressed pixel buffer. The colour DICOM result cannot predict the size of an entire medical archive.
- `whole_file` includes the original file structure. The JPEG inputs were already compressed.
- `retained_percent` is the size after compression as a percentage of the input. Subtract it from 100 to obtain `saved_percent`. Computing the ratio from the rounded MB columns can give a slightly different result.
- Each row describes a separate workload. The table omits the earlier monochrome DICOM campaign, which used a different baseline and test date.

## Source identification

The SHA-256 digest of the [source PDF](https://zetako.ai/assets/zprism/zprism-benchmark-results-2026-12-21.pdf) used for this transcription is `41e35967e5dedbbb5346690519e8dbd5278c5d6190659993937cb42ad7974dfc`. This identifies the report version. The per-archive checks described in that report concern the decoded benchmark inputs.

[Compare test methods](https://zetako.ai/reference/methodology) · [Return to the results](../README.md)
