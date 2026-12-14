.. _catalogs:

########
Catalogs
########

Tables of measurements made on sources and objects detected in the processed images,
and tables of survey metadata for the observations.

The `schema browser <https://sdm-schemas.lsst.io/>`_ includes column descriptions for all tables.

Catalog data products are available via TAP, and most are also available with the Butler.
See the :doc:`/access/index` and the :doc:`/tutorials/index` pages to get started with these services.


Object
======

Measurements on the deep coadd images at the locations of all detected objects.

.. toctree::
    :maxdepth: 1
    :titlesonly:
    :glob:

    object
    object_shear


Source and forced source
========================

Measurements on the visit images at the locations of detected sources or objects.

.. toctree::
    :maxdepth: 1
    :titlesonly:
    :glob:

    source
    forced_source
    isolated_star_stellar_motions


Difference image analysis (DIA)
===============================

Measurements on the difference and visit images at the locations of all variable or moving objects.

.. toctree::
    :maxdepth: 1
    :titlesonly:
    :glob:

    dia_object
    dia_source
    dia_forced_source


Solar system (SS)
=================

Associations and derived properties for previously known small bodies detected in difference images, together with auxiliary MPC orbit and identification tables.

.. toctree::
    :maxdepth: 1
    :titlesonly:
    :glob:

    ss_object
    ss_source
    mpc_orbits
    current_identifications
    numbered_identifications



Observational metadata
======================

Metadata for observations (visits and detectors), the sky map (tracts and patches), and the deep coadd images.

.. toctree::
    :maxdepth: 1
    :titlesonly:
    :glob:

    visit
    visit_detector
    visit_summary
    coadd_patches
    deep_coadd_input_summary
