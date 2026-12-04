.. _processing_failures:

###################
Processing failures
###################

The tables below trace the number of data products that are successfully processed at each step of the DRP. The tables are organized by grouping together products that are produced together, and final output data products are highlighted with links to their documentation page.

Single-visit products
=====================

These are products that contain data from a single visit:

- :ref:`images-visit-image`
- :ref:`catalogs-source`

.. rst-class:: technote-wide-content


+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+
|   Tasks                                | Dataset counts                                    | Failures                                               |
+========================================+===================================================+========================================================+
|   **Precursor Datasets:**              | :ref:`images-raw`: 5289060                        |                                                        |
+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+
|   **Single-frame processing:**         |                                                   |                                                        |
+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+
| - **isr**                              | | post_isr_image: 5288244                         | - Data too bad to process: 816                         |
+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+
| - **calibrateImage**                   | | preliminary_visit_image: 5288221                | - ObjectSizeNoGoodSourcesError: 28694                  |
|                                        | | single_visit_star_footprints: 5219551           | - NormalizedCalibrationFluxError: 1139                 |
|                                        | | preliminary_visit_image_background: 5288221     | - AllCentroidsFlaggedError: 2436                       |
|                                        | | preliminary_visit_mask: 5211275                 | - MatcherFailure: 9594                                 |
|                                        | |                                                 | - BadAstrometryFit: 6383                               |
|                                        | |                                                 | - MeasureApCorrError: 9296                             |
|                                        | |                                                 | - NonfinitePsfShapeError: 2159                         |
|                                        | |                                                 | - PsfexTooFewGoodStarsError: 17237                     |
|                                        | |                                                 | - NoPsfStarsToStarsMatchError: 90                      |
|                                        | |                                                 | - PsfexNoGoodStarsError: 22                            |
|                                        | |                                                 | - TooManyCosmicRays: 1                                 |
|                                        | |                                                 | - AstrometryError: 2                                   |
|                                        | |                                                 | - ObjectSizeNoSourcesError: 2                          |
|                                        | |                                                 | - RuntimeError: 23                                     |
+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+
|   **Recalibration:**                   |                                                   |                                                        |
+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+
| - **refitPsfModelDetector**            | | refit_psf_star_detector: 5218106                | - No work found: 52075                                 |
+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+
| - **consolidateRefitPsfModelDetector** | | refit_psf_star: 29680                           |                                                        |
|                                        | |     (5284048 visit/detector dataIds)            |                                                        |
+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+
| - **fgcmOutputProducts**               | | fgcmPhotoCalibCatalog: 28945                    |                                                        |
|                                        | |     (5194385 visit/detector dataIds)            |                                                        |
+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+
| - **gbdesHealpix3AstrometricFit**      | | gbdesHealpix3AstrometricFit_fitStars: 1619      | - RuntimeError: 145                                    |
|                                        | | gbdesHealpix3AstrometricFitSkyWcsCatalog: 72369 | - CholeskyError: 17                                    |
|                                        | |     (5215558 visit/detector dataIds)            | - No work found: 40                                    |
+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+
| - **gaussianProcessesTurbulenceFit**   | | turbulenceCorrectedSkyWcsCatalog: 72115         | - SingularMatrixError: 253                             |
|                                        | |     (5268032 visit/detector dataIds)            | - NotPositiveDefiniteMatrixError: 1                    |
+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+
| - **updateVisitSummary**               | | visit_summary: 28698                            |                                                        |
|                                        | |     (5289060 visit/detector dataIds)            |                                                        |
+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+
|   **Image Reprocessing:**              |                                                   |                                                        |
+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+
| - **reprocessVisitImage**              | | :ref:`images-visit-image`: 4988654              | - TooManyCosmicRays: 31                                |
|                                        | |                                                 | - One or more upstream datasets was incomplete: 115955 |
+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+
| - **standardizeSource**                | | source_detector: 4988623                        |                                                        |
+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+
| - **consolidateSource**                | | source_all: 28589                               |                                                        |
+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+
| - **splitPrimarySource**               | | :ref:`catalogs-source`: 28589                   |                                                        |
+----------------------------------------+---------------------------------------------------+--------------------------------------------------------+

|

.. list-table::
   :header-rows: 1

   * - Tasks
     - Datasets and failures
   * - **Precursor Datasets**
     - raw: 5289060
   * - **Single-frame processing**
     -
   * - - **isr**
     - **Dataset counts**

       | post_isr_image: 5288244

       **Failures**

       - Data too bad to process: 816
   * - - **calibrateImage**
     - **Dataset counts**

       | preliminary_visit_image: 0
       | single_visit_star_footprints: 0
       | preliminary_visit_image_background: 0
       | preliminary_visit_mask: 0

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
   * - **Recalibration**
     -
   * - - **refitPsfModelDetector**
     - **Dataset counts**

       | refit_psf_star_detector: 5218106

       **Failures**

       - No work found: 52075
   * - - **consolidateRefitPsfModelDetector**
     - **Dataset counts**

       | refit_psf_star: 0
       |     (5284048 visit/detector dataIds)
   * - - **fgcmOutputProducts**
     - **Dataset counts**

       | fgcmPhotoCalibCatalog: 0
       |     (5289060 visit/detector dataIds)
   * - - **gbdesHealpix3AstrometricFit**
     - **Dataset counts**

       | gbdesHealpix3AstrometricFit_fitStars: 1619
       | gbdesHealpix3AstrometricFitSkyWcsCatalog: 0
       |     (5289060 visit/detector dataIds)

       **Failures**

       - RuntimeError: 145
       - CholeskyError: 17
       - No work found: 40
   * - - **gaussianProcessesTurbulenceFit**
     - **Dataset counts**

       | turbulenceCorrectedSkyWcsCatalog: 0
       |     (5268032 visit/detector dataIds)

       **Failures**

       - SingularMatrixError: 253
       - NotPositiveDefiniteMatrixError: 1
   * - - **updateVisitSummary**
     - **Dataset counts**

       | visit_summary: 0
       |     (5289060 visit/detector dataIds)
   * - **Image Reprocessing**
     -
   * - - **reprocessVisitImage**
     - **Dataset counts**

       | visit_image: 0

       **Failures**

       - TooManyCosmicRays: 31
       - One or more upstream datasets was incomplete: 115955
   * - - **standardizeSource**
     - **Dataset counts**

       | source_detector: 4988623
   * - - **consolidateSource**
     - **Dataset counts**

       | source_all: 28589
   * - - **splitPrimarySource**
     - **Dataset counts**

       | source: 28589

Image Coaddition Products
=========================

These are products derived from the template or deep coadded images.

- :ref:`images-template-coadd`
- :ref:`images-deep-coadd`
- :ref:`catalogs-object`
- :ref:`object-shear`
- :ref:`object-scarlet-models`

+---------------------------------+------------------------------------------+--------------------------------------+
|   Tasks                         | Dataset counts                           | Failures                             |
+=================================+==========================================+======================================+
|   **Precursor Datasets:**       | See *visit_image* failure tracing        |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
|   **Prepare input images:**     |                                          |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **makeDirectWarp**            | | direct_warp: 7566857                   |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **makePsfMatchedWarp**        | | psf_matched_warp: 7553364              |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
|  **Template Image Stacking:**   |                                          |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **selectTemplateCoaddVisits** | | template_coadd_visit_selection: 915199 | - No work found: 70485               |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **assembleTemplateCoadd**     | | :ref:`images-template-coadd`: 890585   | - TooManyMaskedPixelsError: 198      |
|                                 | |                                        | - No work found: 13270               |
+---------------------------------+------------------------------------------+--------------------------------------+
|  **Deep Coadd Image Stacking:** |                                          |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **selectDeepCoaddVisits**     | | deep_coadd_visit_selection: 945910     | - No work found: 39774               |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **assembleDeepCoadd**         | | compare_warp_artifact_mask: 7542139    | - TooManyMaskedPixelsError: 626      |
|                                 | |                                        | - No work found: 31                  |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **assembleCellCoadd**         | | deep_coadd_cell_predetection: 926939   | - No work found: 2028                |
+---------------------------------+------------------------------------------+--------------------------------------+
|  **Object Processing:**         |                                          |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **detectCoaddPeaks**          | | :ref:`images-deep-coadd`: 926939       | - InsufficientSourcesError: 25478    |
|                                 | | object_detection: 891367               | - ZeroFootprintError: 7              |
|                                 | |                                        | - TooManyMaskedPixelsError: 10087    |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **mergeObjectDetection**      | | object_detection_merged: 195091        |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **deconvolve**                | | deconvolved_deep_coadd: 912642         | - No work found: 10911               |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **deblendCoaddFootprints**    | | object_deblend: 195091                 |                                      |
|                                 | | :ref:`object-scarlet-models`: 195091   |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **measureObjectForced**       | | object_forced_measurement: 912583      |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **measureObjectUnforced**     | | object_unforced_measurement: 912583    | - No work found: 10970               |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **mergeObjectMeasurement**    | | object_ref_measurement: 195091         |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **fitDeepCoaddPsfGaussians**  | | object_psf_multiprofit: 912583         |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **fitDeblendedObjectsExp**    | | object_exp_multiprofit: 195091         |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **rewriteObject**             | | object_unstandardized: 195091          |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **fitDeblendedObjectsSersic** | | object_sersic_multiprofit: 195091      |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **computeObjectEpochs**       | | object_epoch: 195091                   |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **standardizeObject**         | | object_patch: 195091                   |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **consolidateObject**         | | object_all: 2176                       |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **splitPrimaryObject**        | | :ref:`catalogs-object`: 2176           |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
|  **Shear Calculation:**         |                                          |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **metadetectionShear**        | | object_shear_patch: 146879             | - MetadetectionProcessingError: 2064 |
+---------------------------------+------------------------------------------+--------------------------------------+
| - **consolidateShearObject**    | | :ref:`object-shear`: 1706              |                                      |
+---------------------------------+------------------------------------------+--------------------------------------+

|

.. list-table::
   :header-rows: 1

   * - Tasks
     - Datasets and failures
   * - **Precursor Datasets:**
     - See *visit_image* failure tracing
   * - **Prepare input images:**
     -
   * - - **makeDirectWarp**
     - **Dataset counts**

       | direct_warp: 7566857

       **Failures**

       - InsufficientSourcesError: 25478
       - ZeroFootprintError: 7
       - TooManyMaskedPixelsError: 10087
   * - - **makePsfMatchedWarp**
     - **Dataset counts**

       | psf_matched_warp: 7553364

       **Failures**

       - InsufficientSourcesError: 25478
       - ZeroFootprintError: 7
       - TooManyMaskedPixelsError: 10087
   * - **Template Image Stacking:**
     -
   * - - **selectTemplateCoaddVisits**
     - **Dataset counts**

       | template_coadd_visit_selection: 915199

       **Failures**

       - No work found: 70485
   * - - **assembleTemplateCoadd**
     - **Dataset counts**

       | template_coadd: 890585

       **Failures**

       - TooManyMaskedPixelsError: 198
       - No work found: 13270
   * - **Deep Coadd Image Stacking:**
     -
   * - - **selectDeepCoaddVisits**
     - **Dataset counts**

       | deep_coadd_visit_selection: 945910

       **Failures**

       - No work found: 39774
   * - - **assembleDeepCoadd**
     - **Dataset counts**

       | compare_warp_artifact_mask: 7542139

       **Failures**

       - TooManyMaskedPixelsError: 626
       - No work found: 31
   * - - **assembleCellCoadd**
     - **Dataset counts**

       | deep_coadd_cell_predetection: 926939

       **Failures**

       - No work found: 2028
   * - **Object Processing:**
     -
   * - - **detectCoaddPeaks**
     - **Dataset counts**

       | deep_coadd: 926939
       | object_detection: 891367

       **Failures**

       - InsufficientSourcesError: 25478
       - ZeroFootprintError: 7
       - TooManyMaskedPixelsError: 10087
   * - - **mergeObjectDetection**
     - **Dataset counts**

       | object_detection_merged: 195091
   * - - **deconvolve**
     - **Dataset counts**

       | deconvolved_deep_coadd: 912642

       **Failures**

       - No work found: 10911
   * - - **deblendCoaddFootprints**
     - **Dataset counts**

       | object_deblend: 195091
       | object_scarlet_models: 195091
   * - - **measureObjectForced**
     - **Dataset counts**

       | object_forced_measurement: 912583
   * - - **measureObjectUnforced**
     - **Dataset counts**

       | object_unforced_measurement: 912583

       **Failures**

       - No work found: 10970
   * - - **mergeObjectMeasurement**
     - **Dataset counts**

       | object_ref_measurement: 195091
   * - - **fitDeepCoaddPsfGaussians**
     - **Dataset counts**

       | object_psf_multiprofit: 912583
   * - - **fitDeblendedObjectsExp**
     - **Dataset counts**

       | object_exp_multiprofit: 195091
   * - - **rewriteObject**
     - **Dataset counts**

       | object_unstandardized: 195091
   * - - **fitDeblendedObjectsSersic**
     - **Dataset counts**

       | object_sersic_multiprofit: 195091
   * - - **computeObjectEpochs**
     - **Dataset counts**

       | object_epoch: 195091
   * - - **standardizeObject**
     - **Dataset counts**

       | object_patch: 195091
   * - - **consolidateObject**
     - **Dataset counts**

       | object_all: 2176
   * - - **splitPrimaryObject**
     - **Dataset counts**

       | object: 2176
   * - **Shear Calculation:**
     -
   * - - **metadetectionShear**
     - **Dataset counts**

       | object_shear_patch: 146879

       **Failures**

       - MetadetectionProcessingError: 2064
   * - - **consolidateShearObject**
     - **Dataset counts**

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

+----------------------------------------+----------------------------------------------------+---------------------------------------+
|   Tasks                                | Dataset counts                                     | Failures                              |
+========================================+====================================================+=======================================+
|   **Precursor Datasets:**              | See *visit_image* and *template_coadd* failuure    |                                       |
|                                        | tracing                                            |                                       |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
|   **Image Differencing:**              |                                                    |                                       |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
| - **buildTemplate**                    | | template_detector: 3650252                       | - No work found: 12472                |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
| - **subtractImages**                   | | difference_kernel_sources: 3552399               | - ExceedsMaxVarianceScaleError: 88696 |
|                                        | | difference_image_predetection: 3552399           | - InsufficientKernelSourcesError: 71  |
|                                        | | template_matched: 3552399                        | - NoKernelCandidatesError: 104        |
|                                        | |                                                  | - No work found: 8982                 |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
|  **Detection Processing:**             |                                                    |                                       |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
| - **detectAndMeasureDiaSource**        | | :ref:`images-difference-image`: 3552364          | - NoDiaSourcesError: 35326            |
|                                        | | dia_source_unfiltered: 3512643                   | - BadSubtractionError: 4395           |
|                                        | |                                                  | - TooManyCosmicRays: 35               |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
| - **filterDiaSource**                  | | dia_source_unstandardized: 3512643               |                                       |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
| - **computeReliability**               | | dia_source_reliability: 3512643                  |                                       |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
| - **filterDiaSourcePostReliability**   | | dia_source_high_reliability: 3512643             | - NoDiaSourcesError: 35326            |
|                                        | |                                                  | - BadSubtractionError: 4395           |
|                                        | |                                                  | - TooManyCosmicRays: 35               |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
| - **standardizeDiaSource**             | | dia_source_detector: 3512643                     |                                       |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
| - **generateEphemerides**              | | preloaded_ss_object_visit: 28698                 |                                       |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
| - **associateDiaSource**               | | ss_source_associated: 158701                     | - No work found: 4861                 |
|                                        | | dia_source_patch: 184484                         |                                       |
|                                        | | dia_object_pre_calc: 184484                      |                                       |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
| - **consolidateDiaSource**             | | :ref:`catalogs-dia-source`: 2114                 |                                       |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
| - **calculateDiaObject**               | | dia_object_patch: 185377                         |                                       |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
| - **consolidateDiaObject**             | | :ref:`catalogs-dia-object`: 2114                 |                                       |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
|  **Solar System Objects:**             |                                                    |                                       |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
| - **consolidateSsTables**              | | :ref:`catalogs-ss-object`: 1                     |                                       |
|                                        | | :ref:`catalogs-ss-source`: 1                     |                                       |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
|  **DIA Forced Photometry:**            |                                                    |                                       |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
| - **forcedPhotDiaObjectDetector**      | | dia_object_forced_source_unstandardized: 6203513 | - No work found: 2215                 |
+----------------------------------------+----------------------------------------------------+---------------------------------------+
| - **standardizeDiaObjectForcedSource** | | :ref:`catalogs-dia-forced-source`: 183881        | - No work found: 1177                 |
+----------------------------------------+----------------------------------------------------+---------------------------------------+

|

.. list-table::
   :header-rows: 1

   * - Tasks
     - Datasets and failures
   * - **Precursor Datasets**
     - See *visit_image* and *template_coadd* failure tracing
   * - **Image Differencing**
     -
   * - - **buildTemplate**
     - **Dataset counts**

       | template_detector: 3650252

       **Failures**

       - No work found: 12472
   * - - **subtractImages**
     - **Dataset counts**

       | difference_kernel_sources: 3552399
       | difference_image_predetection: 3552399
       | template_matched: 3552399

       **Failures**

       - ExceedsMaxVarianceScaleError: 88696
       - InsufficientKernelSourcesError: 71
       - NoKernelCandidatesError: 104
       - No work found: 8982
   * - **Detection Processing**
     -
   * - - **detectAndMeasureDiaSource**
     - **Dataset counts**

       | difference_image: 3552364
       | dia_source_unfiltered: 3512643

       **Failures**

       - NoDiaSourcesError: 35326
       - BadSubtractionError: 4395
       - TooManyCosmicRays: 35
   * - - **filterDiaSource**
     - **Dataset counts**

       | dia_source_unstandardized: 3512643
   * - - **computeReliability**
     - **Dataset counts**

       | dia_source_reliability: 3512643
   * - - **filterDiaSourcePostReliability**
     - **Dataset counts**

       | dia_source_high_reliability: 3512643

       **Failures**

       - NoDiaSourcesError: 35326
       - BadSubtractionError: 4395
       - TooManyCosmicRays: 35
   * - - **standardizeDiaSource**
     - **Dataset counts**

       | dia_source_detector: 3512643
   * - - **generateEphemerides**
     - **Dataset counts**

       | preloaded_ss_object_visit: 28698
   * - - **associateDiaSource**
     - **Dataset counts**

       | ss_source_associated: 158701
       | dia_source_patch: 184484
       | dia_object_pre_calc: 184484

       **Failures**

       - No work found: 4861
   * - - **consolidateDiaSource**
     - **Dataset counts**

       | dia_source: 2114
   * - - **calculateDiaObject**
     - **Dataset counts**

       | dia_object_patch: 185377
   * - - **consolidateDiaObject**
     - **Dataset counts**

       | dia_object: 2114
   * - **Solar System Objects**
     -
   * - - **consolidateSsTables**
     - **Dataset counts**

       | ss_object: 1
       | ss_source: 1
   * - **DIA Forced Photometry**
     -
   * - - **forcedPhotDiaObjectDetector**
     - **Dataset counts**

       | dia_object_forced_source_unstandardized: 6203513

       **Failures**

       - No work found: 2215
   * - - **standardizeDiaObjectForcedSource**
     - **Dataset counts**

       | dia_object_forced_source: 183881

       **Failures**

       - No work found: 1177



Forced Source
=============

- :ref:`catalogs-forced-source`

.. rst-class:: technote-wide-content

+--------------------------------------+------------------------------------------------+---------------------+
|   Tasks                              | Dataset counts                                 | Failures            |
+======================================+================================================+=====================+
|   **Precursor Datasets:**            | visit_image: 4988654                           |                     |
|                                      | difference_image: 3552364                      |                     |
|                                      | object_patch: 195366                           |                     |
|                                      | See *visit_image*, *difference_image*,         |                     |
|                                      | and *object* failure tracing                   |                     |
+--------------------------------------+------------------------------------------------+---------------------+
|   **Forced Photometry:**             |                                                |                     |
+--------------------------------------+------------------------------------------------+---------------------+
| - **forcedPhotObjectDetector**       | | object_forced_source_unstandardized: 6208791 |                     |
+--------------------------------------+------------------------------------------------+---------------------+
|   **Table Reformatting:**            |                                                |                     |
+--------------------------------------+------------------------------------------------+---------------------+
| - **standardizeObjectForcedSource**  | | object_forced_source_all: 192151             | - No work found: 30 |
+--------------------------------------+------------------------------------------------+---------------------+
| - **splitPrimaryObjectForcedSource** | | :ref:`catalogs-forced-source`: 192151        |                     |
+--------------------------------------+------------------------------------------------+---------------------+

|

.. list-table::
   :header-rows: 1

   * - Tasks
     - Datasets and failures
   * - **Precursor Datasets**
     - visit_image: 4988654
       difference_image: 3552364
       object_patch: 195366
       See *visit_image*, *difference_image*,
       and *object* failure tracing
   * - **Forced Photometry**
     -
   * - - **forcedPhotObjectDetector**
     - **Dataset counts**

       | object_forced_source_unstandardized: 6208791
   * - **Table Reformatting**
     -
   * - - **standardizeObjectForcedSource**
     - **Dataset counts**

       | object_forced_source_all: 192151

       **Failures**

       - No work found: 30
   * - - **splitPrimaryObjectForcedSource**
     - **Dataset counts**

       | object_forced_source: 192151


Stellar Motions Products
========================

- :ref:`isolated-star-stellar-motions`

.. rst-class:: technote-wide-content

+-----------------------------+----------------------------------------------+-------------------+
|   Tasks                     | Dataset counts                               | Failures          |
+=============================+==============================================+===================+
|   **Precursor Datasets:**   | preliminary_visit_summary: 29474             |                   |
|                             | recalibrated_star: 28698                     |                   |
|                             | preliminary_visit_table: 1                   |                   |
|                             | See *visit_image* failure tracing            |                   |
+-----------------------------+----------------------------------------------+-------------------+
|   **Source Association:**   |                                              |                   |
+-----------------------------+----------------------------------------------+-------------------+
| - **associateIsolatedStar** | | isolated_star: 8006                        |                   |
|                             | | isolated_star_association: 8006            |                   |
+-----------------------------+----------------------------------------------+-------------------+
|   **Stellar Motion Fit:**   |                                              |                   |
+-----------------------------+----------------------------------------------+-------------------+
| - **fitStellarMotion**      | | :ref:`isolated-star-stellar-motions`: 7809 | - RuntimeError: 8 |
+-----------------------------+----------------------------------------------+-------------------+

|


.. list-table::
   :header-rows: 1

   * - Tasks
     - Datasets and failures
   * - **Precursor Datasets**
     - preliminary_visit_summary: 0
       recalibrated_star: 28698
       preliminary_visit_table: 1
       See *visit_image* failure tracing
   * - **Source Association**
     -
   * - - **associateIsolatedStar**
     - **Dataset counts**

       | isolated_star: 8006
       | isolated_star_association: 8006
   * - **Stellar Motion Fit**
     -
   * - - **fitStellarMotion**
     - **Dataset counts**

       | isolated_star_stellar_motions: 7809

       **Failures**

       - RuntimeError: 8

