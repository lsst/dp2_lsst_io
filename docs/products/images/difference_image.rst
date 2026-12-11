.. _images-difference-image:

################
Difference image
################

The result of subtracting a template coadd from a direct visit image.

|difference_image_doi|


.. important::

   Early Data Preview 2 (EDP2) has limited image data products, deep coadd images only. The raw, visit, difference, and template images will be added in the "Full" Data Preview 2 release expected Oct-Dec 2026. The metadata and source measurements for the deep coadd, visit, and difference images are available in the catalogs. See `RTN-011 <https://rtn-011.lsst.io/>`_ for details.


Access
======

The difference images are accessible via the Butler, SIA, and TAP services.

Butler
------

* Dataset type: ('difference_image', {band, **instrument**, day_obs, **detector**, physical_filter, **visit**}, DifferenceImage)
* Format: FITS
* Number of Butler datasets: |difference_image_butler_count|

SIA and TAP
-----------

Schema: `ObsCore table <https://sdm-schemas.lsst.io/ivoa_obscore.html>`_

IVOA calibration level: 3

Dataproduct subtype: ``lsst.difference_image``


Description
===========

Difference images are created by taking template coadd images, then resizing, warping, PSF-matching, and scaling them to a given visit image, and subtracting the result from the direct visit image.
Each individual difference image contains data from one of the camera's detectors.

Difference images contain sources of residual flux from the subtraction, both positive and negative.
Real astrophysical transients, variables, and moving objects appear as sources with a flux that is equal to the difference between their flux in the template and visit images.

For *future* data releases, to save space, the difference images will not be stored.
Instead, a tool for on-the-fly difference image recreation will be provided to users.

Processing
----------

The difference images are the result of :doc:`/processing/dia/index`.

Pixel data
----------

The difference images have three planes of pixel data.

Image: sky pixel data in flux units of nJy.

Variance: uncertainty (noise) in the flux in units of nJy^2.

Mask: an integer bitmask of representative flag values that indicate processing status or issues.
See :doc:`/products/masks/visit_image_mask_planes`.


Metadata
--------

The metadata for difference images retrieved from the Butler include the derived PSF and the WCS.


Tutorials
---------

See the 200-level catalog :doc:`/tutorials/index` for a notebook on difference images.

