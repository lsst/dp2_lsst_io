.. _products_known_issues:

############
Known issues
############


For questions related to any of the issues listed on this page, please ask in the `Support category on community.lsst.org <https://community.lsst.org/c/support>`_, where Rubin staff will follow up.

.. _issues_processing_failures:

Processing Failures
===================

Full tracing from raw images to final dataset counts for all DP2 output
products, with details of failure counts at each processing step.

.. toctree::
    :maxdepth: 1
    :glob:

    processing_failures


.. _issues_crowded_fields:

Crowded fields
==============

Deblending quality
------------------

Poor deconvolution in crowded fields leaves rings that connect large regions, resulting in blends that take up most or all of a patch.
There are missing measurements for several patches in dense stellar fields.

PSF modeling in crowded fields is also affected; see :ref:`issues_psf`.


.. _issues_psf:

PSF modeling
============

A complete analysis of the DP2 PSF characterization will be presented in a forthcoming technote ("PSF Characterization using DP2", in preparation); see also the DP2 paper (`RTN-115 <https://rtn-115.lsst.io/>`__).
The key findings are:

- The PSF shape correlates with height variations across the focal plane (`RTN-108 <https://rtn-108.lsst.io/>`__).
  This is why ITL sensors are harder to model than E2V sensors, and why a fourth-order model is warranted.
- The LSSTCam PSF is chromatic, in a way that appears consistent with differential chromatic refraction (`SITCOMTN-174 <https://sitcomtn-174.lsst.io/>`__).
  This can be modeled, following the approach of the DES Y6 PSF analysis, but the modeling was not enabled for DP2 processing.
- With an order of magnitude more visits than previous campaigns, DP2 reveals new PSF-related artifacts, including annealing patterns in E2V sensors (visible in the u- and g-band stacks) and fringing in the z and y bands, all expected to arise from background subtraction.
- PSF residuals show structure that correlates with stellar density, with the largest biases in the Milky Way, the LMC, and the SMC.
  This also explains the band-to-band differences in the residuals, since more crowded bands show larger residuals.
  The underlying cause is again believed to be related to background subtraction in dense fields.


.. _issues_astrometry:

Astrometry
==========

Visit-level astrometry
----------------------

Known visit-level astrometric effects include:

- Not yet understood behavior in the per-visit median offset from Gaia (the ``AA1`` metric).
- Stacking residuals in focal plane coordinates reveals unmodeled camera behavior, including tree ring signatures and other small-scale effects.

These effects are all on the scale of approximately 1-2 mas, and are illustrated in the figures below.
This part of the analysis is expected to improve in future releases (for a description of the astrometric calibration, see the DP2 paper, `RTN-115 <https://rtn-115.lsst.io/>`__).
In addition, differential chromatic refraction (DCR) is not yet corrected for in the astrometric calibration.

.. figure:: images/astrometry-aa1.png
   :alt: Sky map of the per-visit median astrometric offset from Gaia in Right Ascension for the i band.

   The ``AA1`` metric (per-visit median astrometric offset relative to Gaia) in Right Ascension, in mas, for the i band across the DP2 footprint.

.. list-table::
   :widths: 50 50

   * - .. figure:: images/astrometry-focal-plane-x.png
          :alt: Focal plane map of stacked astrometric residuals in x.

          Stacked astrometric residuals in focal plane coordinates (x component, in mas), revealing unmodeled camera behavior such as tree ring signatures.
     - .. figure:: images/astrometry-focal-plane-y.png
          :alt: Focal plane map of stacked astrometric residuals in y.

          Stacked astrometric residuals in focal plane coordinates (y component, in mas).

Coadd astrometry: galaxy RA bias
--------------------------------

Galaxy Right Ascension (but not Declination) has a magnitude-dependent bias, seen when compared to external catalogs (Euclid, DES, and others) and confirmed in injection runs.
We do not have an explanation for this effect.
Exponential and Sersic model centroids, which have a free centroid parameter, are generally more accurate and have a smaller bias.


.. _issues_photometry:

Photometry
==========

Aperture corrections
--------------------

The aperture correction scheme used in Rubin processing (see :doc:`/processing/calibration/photometric`) has several known problems:

- These aperture corrections are well-defined for point sources only, but they are still applied for most of the galaxy-focused photometry algorithms (the ``sersic_*`` fluxes are the sole exception), since this at least makes them well-calibrated for poorly-resolved galaxies.

- Ratios of fluxes on even bright stars can be very noisy, and in some cases the aperture correction is a significant fraction of the error budget.

- Coadding apertures with the same weights as the images is only correct in the limit that the images have the same PSF.
  For fixed-aperture photometry a different combination should be used (and will be used in future data releases, if this scheme is used at all), and for PSF-dependent photometry no formally correct coaddition scheme is possible.

The impact of the last bullet is much more severe than we expected in DP2, with the GAaP and Kron photometry suffering biases of ~2% in some parts of the sky.
The PSF and CModel fluxes are mostly unaffected, though we have seen some issues with CModel aperture corrections in the y band.

Photometric calibration: background oversubtraction
----------------------------------------------------

Photometrically-derived background offset QA plots reveal systematic oversubtraction in all bands, worsening toward redder bands and in the densest regions.
DP2 includes many dense regions, making this effect more pronounced.
This oversubtraction can affect photometry and PSF estimation in crowded fields.

Some amount of oversubtraction is a deliberate choice, as a way to mitigate challenging deblending scenarios and/or biases in the measurements of the neighbors of large objects (especially bright stars).
But we believe the current level of oversubtraction is more than we actually need for our current deblender.

Absolute calibration: AB offsets
--------------------------------

DP2 provides photometry that is spatially and temporally uniform to an exceedingly high degree (< 2 milli-mags RMS) across the DP2 footprint, meeting the primary calibration goals for this release.
The DP2 photometric system is defined by the relative passbands derived from FGCM fits to DP2 observations.
These passbands ensure internal consistency but are not yet the final Rubin standard passbands that will be adopted for Data Release 1 (DR1).
As a result, synthetic photometry generated using spectrophotometry and the DP2 relative passbands will not perfectly match the observed DP2 magnitudes.

A small but measurable offset remains between the DP2 photometric system and the AB magnitude system.
These AB magnitude offsets are derived from DP2 observations of the HST CalSpec standard star C26202 (see the `CalSpec archive <https://www.stsci.edu/hst/instrumentation/reference-data-for-calibration-and-tools/astronomical-catalogs/calspec>`_), which lies in the ECDFS field and is unsaturated in LSST images.
The offsets are generally modest, ranging from 0.001 to 0.023 mag in grizy, but reach 0.071 mag in the u band (see table below).
These offsets are smaller than those discovered and corrected prior to DP1, but there was insufficient time to update the absolute calibration before DP2 was released.

Users who compute synthetic photometry using the DP2 relative passbands should therefore expect the resulting synthetic magnitudes to differ from observed DP2 photometry by the offsets listed below.

The offset is defined as

.. math::

   m_{offset} = m_{obs} - m_{AB}

Thus, to place observed DP2 photometry onto the AB system, subtract the offsets:

.. math::

   m_{AB} = m_{obs} - m_{offset}.

These offsets will be removed for Rubin DR1, when the final standard passbands, constrained by LSSTCam in-situ throughput measurements and an updated absolute calibration of The Monster reference catalog, are adopted.


AB Magnitude Offsets for the LSST DP2 Photometric System
--------------------------------------------------------

+------+--------+-----------------+----------------+-------------+
| band | n_band |m_obs\*          |m_AB\*\*        |m_offset     |
+======+========+=================+================+=============+
| u    | 9      | 17.649          | 17.578         | 0.071       |
+------+--------+-----------------+----------------+-------------+
| g    | 40     | 16.712          | 16.689         | 0.023       |
+------+--------+-----------------+----------------+-------------+
| r    | 43     | 16.363          | 16.362         | 0.001       |
+------+--------+-----------------+----------------+-------------+
| i    | 82     | 16.249          | 16.260         | -0.011      |
+------+--------+-----------------+----------------+-------------+
| z    | 53     | 16.242          | 16.244         | -0.001      |
+------+--------+-----------------+----------------+-------------+
| y    | 10     | 16.237          | 16.238         | -0.002      |
+------+--------+-----------------+----------------+-------------+

\* Observed LSST DP2 magnitude for the HST spectrophotometric standard
C26202, computed as the median of all source-table magnitude measurements
in the corresponding band.

\*\* Synthetic AB magnitude derived from the HST/STIS reference spectrum
``c26202_stiswfcnic_007`` of C26202 and integrated through the DP2 relative bandpass for the corresponding filter provided by FGCM.

Aperture flux uncertainties
---------------------------

The ``{band}_ap12FluxErr`` column in the Object table is sometimes NaN even when the uncertainty for larger apertures (e.g., ``{band}_ap17FluxErr``) is finite.
This is likely a problem with the sinc interpolation used for smaller apertures, and may also affect ``apFlux_12_0_instFluxErr`` in the Source table.

Sersic and Exponential model outputs
------------------------------------

Due to a data entry error in the MultiProFit code that produced them, all ``exponential_reff_*`` and ``sersic_reff_*`` size columns and corresponding error values are too small by a factor of 2ln(2), or about 1.3863.
These values must be multiplied by this factor to yield the correct sizes.
This bug also affects DP1 in the same way.
It will be fixed for future releases.

Improvements to the Sersic and Exponential model outputs are also planned for future data releases.
A full description of the ellipse parameterizations and units will be provided on the :doc:`/products/catalogs/object` page.

Photometric zeropoints in non-photometric conditions
----------------------------------------------------

FGCM derives per-visit photometric zeropoints by fitting a model of atmospheric and instrumental throughput to stellar observations distributed across the focal plane.
This approach works reliably when observing conditions are photometric — that is, when the atmosphere is stable and spatially uniform across the field of view.
However, some visits included in DP2 coadds were taken under non-photometric conditions, where clouds introduce spatially variable throughput losses across the field of view.

In such cases, the zeropoint derived from the cloud-free portion of the focal plane cannot be reliably extrapolated to the cloud-affected portion.
This is particularly relevant for LSSTCam data: cloud structure in LSSTCam images tends to be spatially complex and variable, making interpolation or extrapolation of zeropoints across the focal plane less reliable than in previous surveys.
As a result, objects located in cloud-affected regions of an exposure may carry an inaccurate photometric zeropoint.
Since these visits are combined into coadds, the impact is most visible as spatially correlated photometric offsets, which can vary from coadd cell to coadd cell.

Users performing precision photometry — especially on faint or extended sources — should be aware that the photometric uniformity of DP2 may be locally degraded in regions observed predominantly under non-photometric conditions.

Incorrect reference band used in forced photometry on coadds
------------------------------------------------------------
Forced photometry measurements on coadds use a single position and shape obtained from unforced measurements on a reference band which is chosen based on a configurable priority list (i, r, z, y, g, u).
A very recent bug was discovered, showing that during deblending the per-band detection flags were mangled.
This caused the brightest source (parent) in a blend to overwrite the detection flags for all of its children with its own values, resulting in the wrong reference band being used for objects when the parent was missing a detection in the default reference band (i), usually due to saturation at the core of the parent.
This bug does not affect isolated objects at all.
It predominantly affects crowded fields, where the i-, r-, and z-band coadds are more likely to have a saturated source, causing all of the sources in the blend to have their reference band set to one of g, y, or u.

This affects the reference quantities:

- ``coord_ra``/``coord_dec``
- ``shape_xx``/``shape_yy``/``shape_xy``
- ``refExtendedness``
- ``refSizeExtendedness``
- ``griz_model_extendedness``

as well as the forced measurements:

- ``psfFlux``
- ``cModelFlux``
- GAaP aperture fluxes (``gaap*``)
- aperture fluxes (``ap03``-``ap70``)

For bright stars the observed effect is an approximately 5 mmag shift in i-band PSF - CModel measurements, while fainter sources (roughly 21-24 mag) see PSF magnitudes with wider scatter by as much as 0.5 mag.

Multi-band ``exponentialFlux`` and ``sersicFlux`` appear to be unaffected by this error, as they only use the reference band quantities for initialization.
Unforced measurements (``free_psfFlux``, ``free_cModelFlux``, etc.) are also unaffected.

Users should check the reference band.
Objects with ``refBand = 'i'`` are likely to be unaffected, as they are correctly using the highest priority band.
A ``refBand`` of ``g``, ``y`` or ``u`` is a warning sign, especially in crowded fields.
However, there will certainly be cases where objects will appropriately only be detected in the lower-priority bands (e.g. objects with extreme colors).
Looking at the ``{band}_free_psfFlux/{band}_free_psfFluxErr`` for the higher priority bands than the reference band is useful to find outliers.

Users who are concerned that inclusion of forced measurements for objects for which the reference band was mangled in their catalog selection will have an effect on their science can assess/mitigate the issue considering the following:
- Use ``free_psfFlux`` for point sources, bearing in mind that unforced fluxes are biased near the detection limit and won't result in matched aperture colors.
- Use the Sersic fluxes for galaxy colors.
- Use per-band ``ra``/``dec`` in well-detected bands as opposed to ``coord_ra``/``coord_dec``.
- Do not cut on ``refBand = 'i'`` alone for population studies. It preferentially removes objects in crowded fields and i-band dropouts.

.. _issues_backgrounds:

Background subtraction
=======================

The ``SkyCorrectionTask`` that performs full-focal-plane background correction (which feeds the "pretty" backgrounds attached to the ``deep_coadd`` products, not our default backgrounds) is not designed to accommodate detector-to-detector offsets in the input data.
These offsets arise from several sources, including E2V/ITL sensor differences, offset detectors, and offset REBs, and are more pronounced in the u and y bands.

Incorrect background marked in visit image
------------------------------------------

By default, visit images are returned to the user with the ``subtracted`` background subtracted.
However, in the visit image metadata, the ``skyCorr`` background has been accidentally marked as "subtracted".
A fix is being devised, and once it has been implemented and validated the 202-series :doc:`/tutorials/notebook/index` on visit images, and the 105-series tutorial on background subtraction, will be updated to demonstrate how to work with the subtracted backgrounds.


.. _issues_coadds:

Coadds
======

Empty cells
-----------

Coadd cells will have no data if none of the input warps is below the masked-pixel threshold, even though a fallback (such as including the warp with the largest mask fraction) could have been implemented.
This is not so much a bug as a case where the best solution has not yet been chosen.

Bad input visits
----------------

There are 15 visits included in coadd assembly that ran through the Science Pipelines despite being visually obviously bad.
These include images that are very out of focus or had the shutter open while the telescope was in motion.
The affected visits are listed below.
These are a subset of the visits listed in ``bad.ecsv`` for LSSTCam in `excluded_visits <https://github.com/lsst-dm/excluded_visits>`__ , and were identified after DP2 processing had already begun.
They are also a subset of the visits listed in :ref:`Bad visits <issues_badvisits>`. The following code block lists these 15 visits.

.. code-block::

    bad_input_visits = [2025060400117, 2025062000652, 2025062900348, 2025070300278,
    2025070300493, 2025070400108, 2025070400290, 2025070400291, 2025071100194,
    2025071700678, 2025071800299, 2025071800360, 2025071800368, 2025071800445, 2025071800518]


Noise realizations bug
----------------------

The artifact masks from the ``CompareWarp`` stage of :doc:`/processing/coaddition/index` were not used when rejecting pixels from the deep coadd image, and as a result the noise realizations are inaccurate.
As of mid-September 2026, tests were still underway to understand the full impact, but this effect should be limited to regions :doc:`masked </products/masks/index>` on the deep coadd image as ``CLIPPED``.


.. _issues_object_catalog:

Object catalog
==============

Objects spanning multiple cell footprints
-----------------------------------------

There is no column to identify objects whose footprints span multiple cells with different visits contributing, and which therefore effectively have ``INEXACT_PSF`` for their measurements.
In future releases we will either mark these objects with ``INEXACT_PSF`` or define a new flag of them.

Duplicate or missing objects near patch boundaries
--------------------------------------------------

A tiny fraction of objects, of the order of 10 per tract, with centroids near patch boundaries may appear in the Object table zero times (if their reference-band centroids happen to shift outside the inner area of every patch) or multiple times (up to four).

Similarly, the ``exponential_ra``/``exponential_dec`` and ``sersic_ra``/``sersic_dec`` centroids may not correspond to the same patch/tract as ``coord_ra``/``coord_dec``.

Matching to the object_shear_all table
--------------------------------------

The ``object_shear_all`` table has a completely different set of rows from the Object table.
This is intentional: matching the shear table to any set of detections sabotages its ability to calibrate detection biases.

Users applying similar code to both tables (even when not matching them) should also be aware that ``object_shear_all`` also contains ``tract``-overlap deduplicates, while Object does not.

Bug in calculation of blendedness parameter
-------------------------------------------

A bug in the science pipelines that generated the DP2 ``object`` table results in some objects having negative ``<f>_blendedness`` values (where ``<f>`` corresponds to the LSST filter). Other impacted parameters that do not currently contain meaningful values in DP2 are ``<f>_deblend_blendedness``, ``<f>_blendedness_flag``, ``<f>_deblend_fluxOverlap``, and ``<f>_deblend_fluxOverlapFraction``. To select objects that are not heavily blended, the ``deblend_blendNChild`` parameter (which indicates how many children were deblended with the object in the catalog) can be used instead, selecting for ``(deblend_blendNChild == 1)  | detect_isIsolated`` in place of ``<f>_blendedness < 0.1``.

The ``inputCount`` column is incorrect
--------------------------------------

In the ``Object`` table, the ``<f>_inputCount`` column is the sum of *all* visits that overlap the object's coordinates, not the sum of the visits that actually contributed to the deep coadd cell in which that object is located.
Instead of  ``<f>_inputCount``, use the deep coadd image provenance data to get the contributing visits at a given location, as demonstrated in the :doc:`Tutorial </tutorials/index>` notebook for the deep coadd images (see the 202-series of tutorials on images).

Unintentionally low detection thresholds
----------------------------------------

The detection algorithm we run on coadds includes a self-calibration step, in which measurements are performed on nominally empty areas of sky and used to adjust the detection threshold and background level to correct for correlated noise and overall offsets.
This behavior was added in 2018 to push our detections fainter in HSC deep fields, where visually-apparent faint galaxies were previously being missed, and by that measure, it seemed to work.
But the threshold correction was always the reciprocal of what it should have been, and our assumption that the noise correlations cause the missing detections was backward.
The net effect in DP2 is that our effective coadd detection threshold is often closer to 4-sigma than 5-sigma, and hence false detection rates are higher than they should be.

Users are advised to always filter objects by the most relevant flux S/N for their science cases to mitigate this (this is always a good idea, even in the absence of thresholding bugs).

The actual cause of missing detections in HSC deep fields is not currently understood, and we have not yet investigated LSST data (which is far more heterogeneous in depth, PSF size, and crowding) to see if the same issue is present in the absence of this incorrect "correction".
Our suspicion is that background and blending effects are often much more important than these changes in threshold.

.. _issues_dia:

Difference imaging
===================

DIA source reliability
----------------------

The machine-learned reliability ("real/bogus") model for DIA sources shows improved performance relative to DP1, but does not perform well on bad stellar subtractions: detections matched to Gaia stars, both real variables and subtraction artifacts, receive characteristically low reliability scores.

Other known weaknesses of the model are:

- A spurious peak in the reliability distribution at approximately 0.3, produced when the science or difference image cutouts contain rows or columns of NaN values.
- A bias against low signal-to-noise sources: detections with ``|psfFlux/psfFluxErr|`` below approximately 5 are unlikely to receive a reliability above 0.6.
- An excess of reliability scores above 0.5 for negative-flux detections.

On test data, a purity and completeness of 93.1% are both achieved at a reliability threshold of 0.596 (97.5% at a threshold of 0.301 for injected point sources); users can adjust the threshold to trade purity against completeness.
See `DMTN-337 <https://dmtn-337.lsst.io/>`__ for a full description of the model, its training data, and its performance.

**DP2 reliability scores were accidentally calculated with the v0.1 model.** This is the same model as used for DP1.

Diffraction spike masks and bright-star halos
---------------------------------------------

The ``SPIKE`` masks are excessively wide at the bases.
In practice, where the bases intersect they mask out a polygon that is typically (possibly always) larger than the saturated (``SAT``) mask.

Despite the large spike masks, there is usually some residual flux from the halos of bright stars, beyond where the ``SPIKE`` masks end, that is not subtracted off.
Detections in these regions are more likely to be bogus, and even if real, the measurements are likely unreliable.
In the simplest case, where the diffraction spikes all line up, these detections are clustered around the four points where the spike-mask triangles intersect, making a square/diamond shape around the center of the star.

PSF discontinuities in the chip gaps between detectors
------------------------------------------------------

Since DP2 is derived from LSSTCam commissioning data, standard dithering routines were deliberately reduced or omitted during certain visits to evaluate system performance. The lack of dithering in these regions propagates into template generation, resulting in PSF discontinuities across detector chip gaps. Consequently, PSF mismatches between the template and direct images artificially inflate the number of detections in the difference images. As shown below, these artifacts manifest as grid-like or striped patterns in the ``DiaObject`` density map. This PSF discontinuity issue will be mitigated in DR1.

.. figure:: images/diaObj_grid_pattern.png
   :alt: ``DiaObject`` density map of an example sky region. The visible grid-like overdensity pattern is an artifact resulting from PSF discontinuities across the detector chip gaps.
   :width: 70%

   ``DiaObject`` density map of an example sky region. The visible grid-like overdensity pattern is an artifact resulting from PSF discontinuities across the detector chip gaps.

.. _issues_solarsystem:

Solar system
============

Astrometry
----------

Astrometric comparisons show different behavior for different object samples in DP2.
For long-observed objects discovered before 2000, median measured-minus-predicted coordinate residuals are below 1 mas, with approximately 13--14 mas scatter.
For objects discovered during 2000--2020, offsets relative to JPL Horizons are spatially coherent across the DP2 footprint: in 5 by 5 degree sky cells, the median offset-vector length is approximately 19 mas, the 95th percentile is approximately 30 mas, and the largest values approach 42 mas.
The current hypothesis is that orbit catalogs can retain 20--40 mas systematic errors in predicted positions, especially for objects constrained primarily by northern, pre-Gaia astrometry.
This interpretation remains under investigation and will be discussed in detail in a subsequent paper.

Rubin First Look Solar System objects
-------------------------------------

The DP2 release includes the M49 and Trifid-Lagoon fields (see :doc:`small fields </overview/observations>`), which produced the Rubin First Look (RFL) images in June 2025. However, not all of the >2,000 Solar System objects detected/discovered and released via the `Minor Planet Center <https://minorplanetcenter.net/>`_ (MPC) as part of the RFL media event are included in the DP2 release due to differences in quality cuts between the RFL and DP2 datasets. For more information on accessing the RFL Solar System objects through the MPC, see the tutorial on `Rubin First Look Solar System object discoveries <https://prompt-products.lsst.io/tutorials/notebook/400/notebook-403.html>`_.

MPC_orbits table
----------------

The contents of the DP2 ``mpc_orbits`` table were copied without modification from the `Minor Planet Center <https://minorplanetcenter.net/>`_ (MPC) as a snapshot of the MPC's orbital element catalog from 2026 March 13 and inherited any issues that the table may have had at the time. A few known issues include:

- Missing semimajor axes
- Incorrect number of oppositions
- Incorrect number of observations
- Incorrect arc lengths
- Missing orbit type integers

Current_identifications table
-----------------------------

Similarly, the contents of the DP2 ``current_identifications`` table were copied from the `Minor Planet Center <https://minorplanetcenter.net/>`_  without modification and inherited any issues from that table at the time, including many missing object type integers.


.. _issues_badvisits:

Bad visits
==========

There are 39 visits in DP2 that processed through at least some stages of the Science Pipelines despite being visually obviously bad.
As described in :ref:`Coadds <issues_coadds>`, only 15 of these were used as inputs to coadds.
They include images that are very out of focus or had the shutter open while the telescope was in motion.
The affected visits are listed below.
These are a subset of the visits listed in ``bad.ecsv`` for LSSTCam in `excluded_visits <https://github.com/lsst-dm/excluded_visits>`__ , and were identified after DP2 processing had already begun. The following code block lists these 39 visits.

.. code-block::

    bad_visits_list = [2025050600762, 2025052500596, 2025052900166, 2025060100605,
    2025060400085, 2025060400117, 2025061900271, 2025062000652, 2025062900348,
    2025063000597, 2025070300278, 2025070300493, 2025070400108, 2025070400290,
    2025070400291, 2025070400293, 2025070800409, 2025071100194, 2025071100273,
    2025071100319, 2025071100365, 2025071100501, 2025071100819, 2025071300612,
    2025071600479, 2025071700678, 2025071800104, 2025071800110, 2025071800129,
    2025071800151, 2025071800299, 2025071800360, 2025071800368, 2025071800382,
    2025071800445, 2025071800518, 2025072000352, 2025072200096, 2025072200207]

.. _issues_forcephotometry:

Force Photometry
================

Missing ForcedSources
---------------------

Approximately 3% of visit images in the coadded area that were processed successfully and included in coadd construction were not measured during force photometry and did not generate ``ForcedSources``.
The affected images had failed image differencing, and because force photometry is normally performed on both the visit image and its corresponding difference image by the same task, the pipeline skipped both types of force photometry since the required inputs were not all available.
In some areas where very few visits were obtained, this means there may be ``Objects`` that have no corresponding ``ForcedSources`` at all.


.. _issues_productdifferences:

Data Product Differences
========================

Differences between Butler tables and TAP
-----------------------------------------

A small number of changes have been made to the tables presented in TAP (Table Access Protocol) which cause them to differ from the tables available in parquet format via the Butler:

- ``coord_ra`` and ``coord_dec`` are omitted from ``ForcedSource`` and ``ForcedSourceOnDiaObject``, as it is more efficient to perform spatial queries by joining to ``Object`` or ``DiaObject`` and spatially restricting on the ``Object``/``DiaObject`` coordinates.
- ``ra`` in the ``isolated_star_stellar_motions`` Butler dataset ranges from -180 to +180; in TAP this has been corrected to run from 0 to 360.
- ``coord_ra`` and ``coord_dec`` are empty in the ``dia_source`` Butler dataset and omitted from TAP; ``ra`` and ``dec`` are the correct columns to use.
- ``coord_ra`` and ``coord_dec`` are duplicates of ``ra`` and ``dec`` in ``source``, and are omitted from TAP.
