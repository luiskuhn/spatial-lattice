<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-darkmode.svg">
    <img alt="nf-core/spatiallattice" src="docs/images/logo-lightmode.svg">
  </picture>
</h1>
[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_In_GitHub_Codespaces-black?labelColor=grey&logo=github)](https://github.com/codespaces/new/nf-core/spatiallattice)
[![GitHub Actions CI Status](https://github.com/nf-core/spatiallattice/actions/workflows/nf-test.yml/badge.svg)](https://github.com/nf-core/spatiallattice/actions/workflows/nf-test.yml)
[![GitHub Actions Linting Status](https://github.com/nf-core/spatiallattice/actions/workflows/linting.yml/badge.svg)](https://github.com/nf-core/spatiallattice/actions/workflows/linting.yml)[![AWS CI](https://img.shields.io/badge/CI%20tests-full%20size-FF9900?labelColor=000000&logo=Amazon%20AWS)](https://nf-co.re/spatiallattice/results)[![Cite with Zenodo](http://img.shields.io/badge/DOI-10.5281/zenodo.XXXXXXX-1073c8?labelColor=000000)](https://doi.org/10.5281/zenodo.XXXXXXX)
[![nf-test](https://img.shields.io/badge/unit_tests-nf--test-337ab7.svg)](https://www.nf-test.com)

[![Nextflow](https://img.shields.io/badge/version-%E2%89%A525.10.4-green?style=flat&logo=nextflow&logoColor=white&color=%230DC09D&link=https%3A%2F%2Fnextflow.io)](https://www.nextflow.io/)
[![nf-core template version](https://img.shields.io/badge/nf--core_template-4.0.2-green?style=flat&logo=nfcore&logoColor=white&color=%2324B064&link=https%3A%2F%2Fnf-co.re)](https://github.com/nf-core/tools/releases/tag/4.0.2)
[![run with docker](https://img.shields.io/badge/run%20with-docker-0db7ed?labelColor=000000&logo=docker)](https://www.docker.com/)
[![run with singularity](https://img.shields.io/badge/run%20with-singularity-1d355c.svg?labelColor=000000)](https://sylabs.io/docs/)

## Introduction

[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_In_GitHub_Codespaces-black?labelColor=grey&logo=github)](https://github.com/codespaces/new/nf-core/spatiallattice)
[![GitHub Actions CI Status](https://github.com/nf-core/spatiallattice/actions/workflows/nf-test.yml/badge.svg)](https://github.com/nf-core/spatiallattice/actions/workflows/nf-test.yml)
[![GitHub Actions Linting Status](https://github.com/nf-core/spatiallattice/actions/workflows/linting.yml/badge.svg)](https://github.com/nf-core/spatiallattice/actions/workflows/linting.yml)
[![nf-test](https://img.shields.io/badge/unit_tests-nf--test-337ab7.svg)](https://www.nf-test.com)

**spatial-lattice** is a [Nextflow](https://www.nextflow.io/) pipeline for integrating 2D tissue images acquired with different modalities and physical resolutions into a shared spatial reference. The current prototype pairs multiplexed MACSima imaging with hematoxylin and eosin (H&E) histology: it organizes acquisition cycles, stitches and aligns tiles, segments the fluorescence mosaic, and registers H&E to the MACSima frame using either Stainwarpy or RAMI2D. Its modular organization separates acquisition processing, spatial registration and artifact export, so new modalities and registration tools can be introduced without redesigning the downstream integration interface. MACSima processing draws on tools from the [MCMICRO ecosystem](https://mcmicro.org/).

The main output is one calibrated, multiscale **OME-Zarr** artifact per acquisition, containing the reference image, registered H&E and associated segmentation labels. The exporter retains physical units, marker information, source metadata, checksums and native registration assets, and expresses coordinate relationships using the pinned [NGFF RFC-5 implementation](https://ngff.openmicroscopy.org/rfc/5/). This supports inspection, traceability and reuse in a [FAIR-oriented workflow](https://doi.org/10.1038/sdata.2016.18); writing an OME-Zarr alone does not make a dataset fully FAIR. MultiQC summarizes export validation and run provenance. Future development will extend the integration stage to [SpatialData artifacts](https://spatialdata.scverse.org/en/stable/), additional multiplexed imaging platforms such as CODEX, spatial-omics data and vector annotations.

**Current scope:** per-ROI MACSima/H&E pairs, configurable MACSima segmentation, two registration backends and OME-Zarr export. SpatialData export, CODEX-specific ingestion, spatial-omics integration and vector OME ROIs are not implemented. Full-data H&E segmentation and moving-mask validation remain pending. See [output and validation](#pipeline-output-and-validation).

![spatial-lattice](docs/images/metromap.svg)

## Pipeline steps

1. **Input validation and pairing**
   - Read the per-ROI samplesheet: experiment, sample, rack, well, ROI, raw MACSima cycle folder and H&E image.
   - Match MACSima acquisitions to H&E by the complete sample/ROI identity; reject missing or ambiguous pairs. Preserve exposure-specific acquisition IDs to keep outputs distinct.

2. **MACSima processing — `MACSIMA_MCMICRO`**
   - **`MCSTAGING_MACSIMA2MC` (macsima2mc):** organize the raw cycle/tile images into acquisition groups and produce marker sheets. Apply the selected staging options, such as high-exposure filtering and illumination correction.
   - **`ASHLAR`:** stitch tiles and align imaging cycles into a calibrated multichannel OME-TIFF mosaic. This mosaic remains the reference for registration and OME-Zarr export.
   - **`BACKSUB` (optional):** subtract marker-associated background using the marker sheet. When enabled, its image feeds segmentation; it does not replace the ASHLAR registration/export reference.
   - **`MACSIMA_SEGMENTATION`:** run the selected method (`cellpose3`, `cellpose4` or `mesmer`) and produce instance labels in the MACSima reference frame.
   - Forward the reference mosaic, selected segmentation mask and marker sheet to the downstream integration steps.

3. **H&E segmentation — `STAINSEGMY` (optional)**
   - Segment the native H&E image when `--stainsegmy` is enabled.
   - Forward its mask with the H&E image to the selected registration backend. Without it, registration and export proceed without a moving-image mask.
   - Full-data testing of this route and its transformed masks remains outstanding; see the [annotation backlog](#todo-h-e-segmentation-and-spatial-annotation-transformations).

4. **Spatial Registration**
   - Select one backend; both use MACSima as the fixed image and final output grid.
   - **`SPATIAL_REGISTRATION_STAINWARPY` (default)** wraps `TIF_REGISTRATION_STAINWARPY`:
     - **`STAINWARPY_EXTRACTCHANNEL`:** extract the reference channel from the MACSima mosaic.
     - **`STAINWARPY_REGISTER`:** register H&E to MACSima and emit the registered image, native transformation matrix and registration metrics.
     - **`STAINWARPY_TRANSFORMSEGMASK` (when a moving mask exists):** apply the corresponding registration to the H&E mask.
   - **`SPATIAL_REGISTRATION_RAMI2D` (alternative, `--registration_backend rami2d`):**
     - **`RAMI2D_REGISTER_IMAGES`:** validate calibration/channel settings, register the selected image channels and write H&E on the reference grid. Rigid registration is the default; rigid followed by affine is available.
     - **`RAMI2D_TRANSFORM_LABELS` (when a moving mask exists):** transform the associated H&E labels using the saved registration, with label-preserving interpolation.
     - **`RAMI2D_EXPORT_RESULT`:** package native ITK/Elastix transform files, the registration log and a provenance/parameter record.
   - Both paths emit the same integration bundle: reference image, native and registered H&E, optional transformed moving mask, native transforms and backend metrics. MACSima Cellpose labels already occupy the reference frame and are not transformed again.

5. **Multi-modal OME-Zarr Integration — Exporting OME-Zarr and SpatialData artifacts**
   - **`BUILD_INTEGRATED_OMEZARR` (required subworkflow):** collect the selected backend's result with the matched reference Cellpose mask and marker sheet. Every processing route passes through this integration step before MultiQC.
     - **`INTEGRATED_OMEZARR` → `bin/integrate_omezarr.py`:** read image/label arrays and OME calibration; require compatible reference-grid shapes and isotropic spatial calibration.
     - Write MACSima, its Cellpose labels, registered H&E and optional transformed H&E labels into one OME-Zarr store per acquisition. Preserve full-resolution pixels; create four pyramid levels using Gaussian image downsampling and nearest-neighbour label downsampling.
     - Record NGFF 0.6/RFC-5 coordinate systems and transformations, including native-H&E-to-reference mappings. For RAMI2D, `bin/rami2d_rfc5.py` resolves supported linear transform chains and resize geometry. Already-resampled images are not registered a second time.
     - Preserve marker information, source OME XML and checksums, software versions, native transforms and registration metrics as provenance.
     - Read back and validate the NGFF scene and reference grids; emit the artifact and `integrated_omezarr_mqc.json` for MultiQC.
   - **Output today:** OME-Zarr. **Planned output:** SpatialData artifacts; serialization and interoperability checks are not implemented yet. See [output.md](docs/output.md) for the artifact layout.

6. **Reporting — `MULTIQC`**
   - Combine integration validation results, software versions, workflow parameters and methods into the final MultiQC report.
   - Successful export and schema/grid validation do not establish biological registration accuracy; inspect the image and annotation overlays separately.

See [output.md](docs/output.md) for artifact layout and validation limits.

## Usage

Install [Nextflow](https://www.nextflow.io/docs/latest/install.html) (at least 25.10.4), a compatible Java runtime and Docker. Full-data testing used Nextflow 26.04.6 from the `nf-core` conda environment on Linux. Clone the repository and select the development branch you intend to run; the commands below execute that local checkout. Build the local images on the execution host:

```bash
docker build -f modules/local/rami2d/Dockerfile -t spatial-lattice/rami2d:1.0.2-f6c4cc0 .
docker build -f modules/local/integrated_omezarr/Dockerfile -t spatial-lattice/omezarr:rami2d-rfc5-v1 .
```

These tags are local builds, not published container images. Original acquisition inputs are needed for a full pipeline run; the nf-test suite is the repository test entry point.

The pipeline defaults to the Quay registry. To use these local builds, save the following as `local-containers.config` (these are process settings, not pipeline parameters):

```groovy
process {
    withName: 'INTEGRATED_OMEZARR' {
        container = 'docker.io/spatial-lattice/omezarr:rami2d-rfc5-v1'
    }
    withName: 'RAMI2D_REGISTER_IMAGES|RAMI2D_TRANSFORM_LABELS|RAMI2D_EXPORT_RESULT' {
        container = 'docker.io/spatial-lattice/rami2d:1.0.2-f6c4cc0'
    }
}
```

`samplesheet.csv`:

```csv
experiment,sample,rack,well,roi,raw_images_ROI,HnE_ROI
EXP_1,SAMPLE_1,R1,A1,ROI1,/path/to/raw/roi/folder,/path/to/hne/roi/file
```

Each row represents a single ROI to be processed. The `raw_images_ROI` column points to the parent folder of the raw MACSima tiles, which contains one or more cycle folders.

Now, you can run the pipeline using:

```bash
nextflow run . \
   -profile docker \
   -c local-containers.config \
   --input samplesheet.csv \
   --outdir results/example
```

> [!WARNING]
> Please provide pipeline parameters via the CLI or Nextflow `-params-file` option. Custom config files including those provided by the `-c` Nextflow option can be used to provide any configuration _**except for parameters**_; see [docs](https://nf-co.re/docs/running/run-pipelines#using-parameter-files).

Stainwarpy is the default. For RAMI2D use `--registration_backend rami2d` and provide measured pixel sizes and registration channels in a parameter file; Use `nextflow run . --help` for parameters. RAMI2D 1.0.2 required a lossless interleaved RGB copy of the original planar H&E TIFF in the full-data test; this preparation is not automated by the pipeline. Verify pixel values and calibration when converting inputs.

The backend workflow names are now `SPATIAL_REGISTRATION_STAINWARPY` and `SPATIAL_REGISTRATION_RAMI2D`. Update external selectors that use the previous fully qualified names; the rename can invalidate cached registration tasks on resume. The tool commands and parameters are unchanged.

## Pipeline output and validation

Under `--outdir`, `integrated/<acquisition_id>.ome.zarr` contains MACSima, its Cellpose labels, registered H&E, optional transformed moving labels, physical calibration, RFC-5 transformations and native provenance. Each store includes `macsima`, `macsima/labels/cellpose`, `hne_registered` and, when present, `hne_registered/labels/segmentation`. The MultiQC report is written under `multiqc/`, and run reports/parameters under `pipeline_info/`. See [output.md](docs/output.md).

## Limitations and future work

- Full-data comparisons used `stainsegmy: false`; H&E segmentation and transformed moving-mask validation remain pending.
- SpatialData export, CODEX-specific ingestion, spatial-omics integration and OME vector ROI support are future work.
- RAMI2D testing required a lossless interleaved RGB copy for the planar H&E TIFF; automatic input conversion is not yet implemented.
- Successful export and metadata validation do not establish biological registration accuracy.

## Credits

qbic-pipelines/spatial-lattice was originally written by [Carolin Schwitalla](https://github.com/CaroAMN) in collaboration with [Maximilian Wirth](https://github.com/WirthMax), [Victor Perez](https://github.com/VictorDidier), [Luis Kuhn Cuellar](https://github.com/luiskuhn), and Nadya Panagides.

We thank the following people for their extensive assistance in the development of this pipeline:

[Thusheera Kumarasekara](https://github.com/tckumarasekara)

## Contributions and Support

If you would like to contribute to this pipeline, please see the [contributing guidelines](docs/CONTRIBUTING.md).

For further information or help, don't hesitate to get in touch or open issues.

## Citations

Please cite the tools and methods used in your run, rather than every available backend. [CITATIONS.md](CITATIONS.md) lists publications and software references, including the original Cellpose work used by the nuclei-model example; Cellpose-SAM is not the segmentation method used in this prototype.

| Component or concept | Reference |
| --- | --- |
| Workflow execution and conventions | [Nextflow](https://doi.org/10.1038/nbt.3820), [nf-core](https://doi.org/10.1038/s41587-020-0439-x) |
| Multiplexed image processing | [MCMICRO](https://doi.org/10.1038/s41592-021-01308-y), [macsima2mc](https://github.com/SchapiroLabor/macsima2mc), [ASHLAR](https://doi.org/10.1093/bioinformatics/btac544), [Backsub](https://github.com/SchapiroLabor/Background_subtraction) |
| Segmentation | [Cellpose](https://doi.org/10.1038/s41592-020-01018-x), [Cellpose documentation](https://cellpose.readthedocs.io/en/v3.1.1.1/), [stainsegmy](https://github.com/qbic-pipelines/stainsegmy) |
| Spatial registration | [Stainwarpy](https://github.com/qbic-pipelines/stainwarpy), [RAMI2D pinned source](https://github.com/VictorDidier/RAMI2D/tree/f6c4cc0f48dbd86b866ade8d3bf67177dd45712f) |
| Multiscale data and coordinate metadata | [OME-NGFF RFC-5](https://ngff.openmicroscopy.org/rfc/5/), [ngff-zarr](https://ngff-zarr.readthedocs.io/) |
| Reporting | [MultiQC](https://doi.org/10.1093/bioinformatics/btw354) |
| Data reuse and future integration | [FAIR principles](https://doi.org/10.1038/sdata.2016.18), [SpatialData](https://doi.org/10.1038/s41592-024-02212-x) (planned export) |

You can cite the `nf-core` publication as follows:

> **The nf-core framework for community-curated bioinformatics pipelines.**
>
> Philip Ewels, Alexander Peltzer, Sven Fillinger, Harshil Patel, Johannes Alneberg, Andreas Wilm, Maxime Ulysse Garcia, Paolo Di Tommaso & Sven Nahnsen.
>
> _Nat Biotechnol._ 2020 Feb 13. doi: [10.1038/s41587-020-0439-x](https://dx.doi.org/10.1038/s41587-020-0439-x).
