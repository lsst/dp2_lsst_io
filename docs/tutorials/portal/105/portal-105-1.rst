.. _portal-105-1:

###########################################
105.1. Navigate the image results interface
###########################################

For the Portal Aspect of the Rubin Science Platform at data.lsst.cloud.

**Data Release:** DP2

**Last verified to run:** 2026-10-06

**Learning objective:** Navigate the multi-panel interface for image data results.

**LSST data products:** ``deep_coadd``

**Credit:** Originally developed by the Rubin Community Science team.
Please consider acknowledging them if this tutorial is used for the preparation of journal articles, software releases, or other tutorials.
DOI: `10.11578/rubin/dc.20250909.20 <https://doi.org/10.11578/rubin/dc.20250909.20>`_

**Get Support:** Everyone is encouraged to ask questions or raise issues in the `Support Category <https://www.rubin.community/c/support/6>`_ of the Rubin Community Forum.
Rubin staff will respond to all questions posted there.

----

**1. Execute an ADQL query for deep coadd images.**
Log in to the Portal Aspect, select the "DP1 & DP2 Images" tab and click on "Edit ADQL" at upper right.
Enter the following ADQL statement and click "Search" at lower left.
This query will return all deep coadd images that overlap coordinates RA, Dec = 53.0, -28.0 degrees.

.. code-block:: SQL

  SELECT dataproduct_type,dataproduct_subtype,calib_level,
           lsst_band,em_min,em_max,lsst_tract,lsst_patch,
           lsst_filter,lsst_visit,lsst_detector,t_exptime,
           t_min,t_max,s_ra,s_dec,s_fov,obs_id,obs_collection,
           o_ucd,facility_name,instrument_name,obs_title,
           s_region,access_url,access_format
  FROM ivoa.ObsCore
  WHERE obs_collection = 'LSST.DP2'
        AND dataproduct_subtype = 'lsst.deep_coadd'
        AND CONTAINS(POINT('ICRS', 53.0, -28.0), s_region)=1


**2. Review the results interface for images.**
As shown in Figure 1, the default layout displays the selected image at upper left,
a default plot of RA vs. Dec at upper right, and the table with image metadata at the bottom.

.. figure:: images/portal-105-1-1.png
    :name: portal-105-1-1
    :alt: The Results tab after a query has been executed.

    Figure 1: The results of the query above, which defaults to the screen split three ways: the selected image is in the upper left panel, a plot of RA, Dec positions of the images is shown in the upper right, and the bottom portion of the screen contains a table with information about the query results.


**3. Select a different image to display.**
Click on another row of the table so that it is highlighted in orange, and it will display at upper left.

**4. Subset images by filtering the table.**
In the table column for ``lsst_band``, use the drop-down table in the header (labeled "A" in Figure 1) to select only *r*-band images.
This will filter the table down to a single *r*-band image.

**5. Display multiple images.**
To display images side-by-side, each image must first be pinned.
Clear the filter from step 4 so that all bands are showing.
Click on a row of the table to display its image, then click the pin icon above the image (labeled "B" in Figure 1).
Pinned images are collected, in the order they were pinned, in a new "Pinned Images" tab at upper left (labeled "C" in Figure 2), which shows the number of images pinned.
Pinning an image switches the view to this tab, and selecting a row of the table does not change the images shown there.
To pin the next image, click on the tab labeled "Data Product: ivoa.ObsCore - data" at upper left, click on the next row of the table to display its image, and click the pin icon again.
Repeat this for each row of the table.
Once at least two images have been pinned, buttons appear in this tab to switch between viewing a single image or multiple images side-by-side (labeled "D" in Figure 2).

.. figure:: images/portal-105-1-2.png
    :name: portal-105-1-2
    :alt: The Pinned Images tab displaying multiple images.

    Figure 2: The "Pinned Images" tab (C), displaying multiple images corresponding to deep coadds in each of the six bands listed in the table. The buttons at upper left (D) switch between single and multiple image views.


**6. Hide the active chart (plot).**
Open the left sidebar using the menu icon at upper left.
Under "Results Layout," select a side-by-side view of the coverage/images panel and the tables panel, as in Figure 3.
The layout should now resemble Figure 4.
Note that if a different tab is selected at the upper left, the images may not appear.
Click on the tab labeled "Pinned Images" to change the view to the pinned images.

.. figure:: images/portal-105-1-3.png
    :name: portal-105-1-3
    :alt: Sidebar of appearance options.

    Figure 3: The Portal sidebar, under "Results Layout."


.. figure:: images/portal-105-1-4.png
    :name: portal-105-1-4
    :alt: Side-by-side view of images and the table.

    Figure 4: A side-by-side view of images and the table.




