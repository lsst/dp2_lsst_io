.. _processing_failures:

###################
Processing failures
###################

The tables below trace the number of data products that are successfully processed at each step of the DRP. The tables are organized by grouping together products that are produced together, and individual tasks are grouped by their processing stage. Final output data products are highlighted with links to their documentation page.

Key numbers:
 - 4988654 :ref:`images-visit-image` were produced from 5289060 :ref:`images-raw` frames = 94%.
 - 28589 :ref:`catalogs-source` catalogs were produced from 29474 total visits = 97%.
 - 926939 :ref:`images-deep-coadd` images were produced out of 929704 possible band/tract/patch combinations with overlapping calibrated visits in the coadded regions = 99.7%.

Single-visit products
=====================

These are products that contain data from a single visit.

- :ref:`images-visit-image`
- :ref:`catalogs-source`

.. rst-class:: technote-wide-content



.. list-table::
   :header-rows: 1

   * - Tasks
     - Datasets and failures
   * - **Precursor Datasets**
     - :ref:`images-raw`: 5289060
   * - **Single-frame processing** (:ref:`processing_stage1`)
     -
   * - - **isr**
     - **Output Dataset Counts**

       | post_isr_image: 5288244

       **Failures**

       - Data too bad to process: 816
   * - - **calibrateImage**
     - **Output Dataset Counts**

       | preliminary_visit_image: 5288221
       | single_visit_star_footprints: 5219551
       | preliminary_visit_image_background: 5288221
       | preliminary_visit_mask: 5211275

       **Failures**

       - ObjectSizeNoGoodSourcesError: 28694
       - NormalizedCalibrationFluxError: 1139
       - AllCentroidsFlaggedError: 2436
       - MatcherFailure: 9594
       - BadAstrometryFit: 6383
       - MeasureApCorrError: 9296
       - NonfinitePsfShapeError: 2159
       - PsfexTooFewGoodStarsError: 17237
       - NoPsfStarsToStarsMatchError: 90
       - PsfexNoGoodStarsError: 22
       - TooManyCosmicRays: 1
       - AstrometryError: 2
       - ObjectSizeNoSourcesError: 2
       - RuntimeError: 23
   * - **Recalibration** (:ref:`processing_stage2`)
     -
   * - - **refitPsfModelDetector**
     - **Output Dataset Counts**

       | refit_psf_star_detector: 5218106

       **Failures**

       - No work found: 52075
   * - - **consolidateRefitPsfModelDetector**
     - **Output Dataset Counts**

       | refit_psf_star: 29398
       |     (5275472 visit/detector dataIds)
   * - - **fgcmOutputProducts**
     - **Output Dataset Counts**

       | fgcmPhotoCalibCatalog: 28945
       |     (5194385 visit/detector dataIds)
   * - - **gbdesHealpix3AstrometricFit**
     - **Output Dataset Counts**

       | gbdesHealpix3AstrometricFit_fitStars: 1619
       | gbdesHealpix3AstrometricFitSkyWcsCatalog: 72369
       |     (5215558 visit/detector dataIds)

       **Failures**

       - RuntimeError: 145
       - CholeskyError: 17
       - No work found: 40
   * - - **gaussianProcessesTurbulenceFit**
     - **Output Dataset Counts**

       | turbulenceCorrectedSkyWcsCatalog: 72115
       |     (5205164 visit/detector dataIds)

       **Failures**

       - SingularMatrixError: 253
       - NotPositiveDefiniteMatrixError: 1
   * - - **updateVisitSummary**
     - **Output Dataset Counts**

       | visit_summary: 28698
       |     (5150862 visit/detector dataIds)
   * - **Image Reprocessing** (:ref:`processing_stage4`)
     -
   * - - **reprocessVisitImage**
     - **Output Dataset Counts**

       | :ref:`images-visit-image`: 4988654

       **Failures**

       - TooManyCosmicRays: 31
       - One or more upstream datasets was incomplete: 115955
   * - - **standardizeSource**
     - **Output Dataset Counts**

       | source_detector: 4988623
   * - - **consolidateSource**
     - **Output Dataset Counts**

       | source_all: 28589
   * - - **splitPrimarySource**
     - **Output Dataset Counts**

       | :ref:`catalogs-source`: 28589

Image Coaddition Products
=========================

These are products derived from the template or deep coadded images.

- :ref:`images-template-coadd`
- :ref:`images-deep-coadd`
- :ref:`catalogs-object`
- :ref:`object-shear`
- :ref:`object-scarlet-models`


.. list-table::
   :header-rows: 1

   * - Tasks
     - Datasets and failures
   * - **Precursor Datasets:**
     - See *visit_image* failure tracing
   * - **Prepare input images:** (:ref:`processing_stage3`)
     -
   * - - **makeDirectWarp**
     - **Output Dataset Counts**

       | direct_warp: 7566857

       **Failures**

       - InsufficientSourcesError: 25478
       - ZeroFootprintError: 7
       - TooManyMaskedPixelsError: 10087
   * - - **makePsfMatchedWarp**
     - **Output Dataset Counts**

       | psf_matched_warp: 7553364

       **Failures**

       - InsufficientSourcesError: 25478
       - ZeroFootprintError: 7
       - TooManyMaskedPixelsError: 10087
   * - **Template Image Stacking:** (:ref:`processing_stage3`)
     -
   * - - **selectTemplateCoaddVisits**
     - **Output Dataset Counts**

       | template_coadd_visit_selection: 915199

       **Failures**

       - No work found: 70485
   * - - **assembleTemplateCoadd**
     - **Output Dataset Counts**

       | template_coadd: 890585

       **Failures**

       - TooManyMaskedPixelsError: 198
       - No work found: 13270
   * - **Deep Coadd Image Stacking:** (:ref:`processing_stage3`)
     -
   * - - **selectDeepCoaddVisits**
     - **Output Dataset Counts**

       | deep_coadd_visit_selection: 945910

       **Failures**

       - No work found: 39774
   * - - **assembleDeepCoadd**
     - **Output Dataset Counts**

       | compare_warp_artifact_mask: 7542139

       **Failures**

       - TooManyMaskedPixelsError: 626
       - No work found: 31
   * - - **assembleCellCoadd**
     - **Output Dataset Counts**

       | deep_coadd_cell_predetection: 926939

       **Failures**

       - No work found: 2028
   * - **Object Processing:**
     -
   * - - **detectCoaddPeaks**
     - **Output Dataset Counts**

       | :ref:`images-deep-coadd`: 926939
       | object_detection: 891367

       **Failures**

       - InsufficientSourcesError: 25478
       - ZeroFootprintError: 7
       - TooManyMaskedPixelsError: 10087
   * - - **mergeObjectDetection**
     - **Output Dataset Counts**

       | object_detection_merged: 195091
   * - - **deconvolve**
     - **Output Dataset Counts**

       | deconvolved_deep_coadd: 912642

       **Failures**

       - No work found: 10911
   * - - **deblendCoaddFootprints**
     - **Output Dataset Counts**

       | object_deblend: 195091
       | object_scarlet_models: 195091
   * - - **measureObjectForced**
     - **Output Dataset Counts**

       | object_forced_measurement: 912583
   * - - **measureObjectUnforced**
     - **Output Dataset Counts**

       | object_unforced_measurement: 912583

       **Failures**

       - No work found: 10970
   * - - **mergeObjectMeasurement**
     - **Output Dataset Counts**

       | object_ref_measurement: 195091
   * - - **fitDeepCoaddPsfGaussians**
     - **Output Dataset Counts**

       | object_psf_multiprofit: 912583
   * - - **fitDeblendedObjectsExp**
     - **Output Dataset Counts**

       | object_exp_multiprofit: 195091
   * - - **rewriteObject**
     - **Output Dataset Counts**

       | object_unstandardized: 195091
   * - - **fitDeblendedObjectsSersic**
     - **Output Dataset Counts**

       | object_sersic_multiprofit: 195091
   * - - **computeObjectEpochs**
     - **Output Dataset Counts**

       | object_epoch: 195091
   * - - **standardizeObject**
     - **Output Dataset Counts**

       | object_patch: 195091
   * - - **consolidateObject**
     - **Output Dataset Counts**

       | object_all: 2176
   * - - **splitPrimaryObject**
     - **Output Dataset Counts**

       | object: 2176
   * - **Shear Calculation:**
     -
   * - - **metadetectionShear**
     - **Output Dataset Counts**

       | object_shear_patch: 146879

       **Failures**

       - MetadetectionProcessingError: 2064
   * - - **consolidateShearObject**
     - **Output Dataset Counts**

       | object_shear_all: 1706





Image Differencing Products
===========================

Products derived from image differencing.

- :ref:`images-difference-image`
- :ref:`catalogs-dia-source`
- :ref:`catalogs-dia-object`
- :ref:`catalogs-ss-source`
- :ref:`catalogs-ss-object`
- :ref:`catalogs-dia-forced-source`

.. list-table::
   :header-rows: 1

   * - Tasks
     - Datasets and failures
   * - **Precursor Datasets**
     - See *visit_image* and *template_coadd* failure tracing
   * - **Image Differencing** (:ref:`processing_stage4`)
     -
   * - - **buildTemplate**
     - **Output Dataset Counts**

       | template_detector: 3650252

       **Failures**

       - No work found: 12472
   * - - **subtractImages**
     - **Output Dataset Counts**

       | difference_kernel_sources: 3552399
       | difference_image_predetection: 3552399
       | template_matched: 3552399

       **Failures**

       - ExceedsMaxVarianceScaleError: 88696
       - InsufficientKernelSourcesError: 71
       - NoKernelCandidatesError: 104
       - No work found: 8982
   * - **Detection Processing** (:ref:`processing_stage4`)
     -
   * - - **detectAndMeasureDiaSource**
     - **Output Dataset Counts**

       | :ref:`images-difference-image`: 3552364
       | dia_source_unfiltered: 3512643

       **Failures**

       - NoDiaSourcesError: 35326
       - BadSubtractionError: 4395
       - TooManyCosmicRays: 35
   * - - **filterDiaSource**
     - **Output Dataset Counts**

       | dia_source_unstandardized: 3512643
   * - - **computeReliability**
     - **Output Dataset Counts**

       | dia_source_reliability: 3512643
   * - - **filterDiaSourcePostReliability**
     - **Output Dataset Counts**

       | dia_source_high_reliability: 3512643

       **Failures**

       - NoDiaSourcesError: 35326
       - BadSubtractionError: 4395
       - TooManyCosmicRays: 35
   * - - **standardizeDiaSource**
     - **Output Dataset Counts**

       | dia_source_detector: 3512643
   * - - **generateEphemerides**
     - **Output Dataset Counts**

       | preloaded_ss_object_visit: 28698
   * - - **associateDiaSource**
     - **Output Dataset Counts**

       | ss_source_associated: 158701
       | dia_source_patch: 184484
       | dia_object_pre_calc: 184484

       **Failures**

       - No work found: 4861
   * - - **consolidateDiaSource**
     - **Output Dataset Counts**

       | :ref:`catalogs-dia-source`: 2114
   * - - **calculateDiaObject**
     - **Output Dataset Counts**

       | dia_object_patch: 185377
   * - - **consolidateDiaObject**
     - **Output Dataset Counts**

       | :ref:`catalogs-dia-object`: 2114
   * - **Solar System Objects** (:ref:`processing_stage4`)
     -
   * - - **consolidateSsTables**
     - **Output Dataset Counts**

       | :ref:`catalogs-ss-object`: 1
       | :ref:`catalogs-ss-source`: 1
   * - **DIA Forced Photometry** (:ref:`processing_stage4`)
     -
   * - - **forcedPhotDiaObjectDetector**
     - **Output Dataset Counts**

       | dia_object_forced_source_unstandardized: 6203513

       **Failures**

       - No work found: 2215
   * - - **standardizeDiaObjectForcedSource**
     - **Output Dataset Counts**

       | :ref:`catalogs-dia-forced-source`: 183881

       **Failures**

       - No work found: 1177



Forced Source
=============

- :ref:`catalogs-forced-source`

.. rst-class:: technote-wide-content


.. list-table::
   :header-rows: 1

   * - Tasks
     - Datasets and failures
   * - **Precursor Datasets**
     -
       | :ref:`images-visit-image`: 4988654
       | difference_image: 3552364
       | object_patch: 195366
       | See *visit_image*, *difference_image*, and *object* failure tracing
   * - **Forced Photometry** (:ref:`processing_stage4`)
     -
   * - - **forcedPhotObjectDetector**
     - **Output Dataset Counts**

       | object_forced_source_unstandardized: 6208791
   * - **Table Reformatting** (:ref:`processing_stage4`)
     -
   * - - **standardizeObjectForcedSource**
     - **Output Dataset Counts**

       | object_forced_source_all: 192151

       **Failures**

       - No work found: 30
   * - - **splitPrimaryObjectForcedSource**
     - **Output Dataset Counts**

       | :ref:`catalogs-forced-source`: 192151


Stellar Motions Products
========================

- :ref:`isolated-star-stellar-motions`

.. rst-class:: technote-wide-content


.. list-table::
   :header-rows: 1

   * - Tasks
     - Datasets and failures
   * - **Precursor Datasets**
     -
       | preliminary_visit_summary: 0
       | recalibrated_star: 28698
       | preliminary_visit_table: 1
       | See *visit_image* failure tracing
   * - **Source Association** (:ref:`processing_stage1`)
     -
   * - - **associateIsolatedStar**
     - **Output Dataset Counts**

       | isolated_star: 8006
       | isolated_star_association: 8006
   * - **Stellar Motion Fit** (:ref:`processing_stage2`)
     -
   * - - **fitStellarMotion**
     - **Output Dataset Counts**

       | :ref:`isolated-star-stellar-motions`: 7809

       **Failures**

       - RuntimeError: 8

