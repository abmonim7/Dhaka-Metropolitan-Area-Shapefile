# Dhaka Metropolitan Area — GIS Dataset

![Repository release](https://img.shields.io/badge/release-v1.0.0-blue) ![Formats](https://img.shields.io/badge/formats-File%20Geodatabase%20%7C%20Shapefile-informational) ![Provenance](https://img.shields.io/badge/provenance-unverified-lightgrey)

A third-party geospatial archive for the Dhaka Metropolitan Area, Bangladesh, containing an Esri File Geodatabase and two separately stored polygon shapefiles. The repository documents the archive for discovery and technical assessment in GIS, urban planning and related research. It is an independent repository, not an official publication of a government agency.

> **Source and rights notice:** The archive was not created by the repository maintainer. Rajdhani Unnayan Kartripakkha (RAJUK) is a possible original source, but the attribution, original edition, acquisition date and permission for public redistribution have not been verified. No open-data license is granted by this repository. Public accessibility does not establish permission to reuse or redistribute the files. See [Provenance and rights](PROVENANCE.md) before accessing or using the data.

## Dataset access

[Release v1.0.0](https://github.com/abmonim7/Dhaka-Metropolitan-Area-Shapefile/releases/tag/v1.0.0) · [Archive download — DHAKA.rar](https://github.com/abmonim7/Dhaka-Metropolitan-Area-Shapefile/releases/download/v1.0.0/DHAKA.rar)

The release asset is the original archive as documented by the supplied extraction report. Access is subject to availability and applicable permissions. If the asset is withdrawn pending rights verification, the link may no longer work. The GitHub-generated “Source code” ZIP and TAR files contain repository documentation, not the GIS archive.

| Property | Value |
|---|---|
| Geographic context | Dhaka Metropolitan Area, Bangladesh |
| Archive | `DHAKA.rar` |
| Repository release | `v1.0.0` (not an original dataset edition) |
| Compressed size | 313.22 MiB |
| Extracted size | 1,114.00 MiB (approximately 1.09 GiB) |
| Extracted files | 126 |
| File geodatabase | `DHAKA/Physical_Feature.gdb` |
| Individually stored shapefiles | 2 |
| Original data date | Unknown |
| Metadata inspection | 4 December 2026 (UTC, as reported) |
| Original creator | Unverified; possible RAJUK origin |
| Repository maintainer | Monim Abdullah (`abmonim7`) |

## Archive structure

    DHAKA/
    └── Physical_Feature.gdb/
        ├── gdb
        ├── timestamps
        ├── a000000*.gdbtable, *.gdbtablx, and other internal files
        ├── Ov_Airport_Height_Zone.shp and associated files
        └── Ov_Suitability_GSB_BTM.shp and associated files

The supplied file inventory records 24 `.gdbtable` files, 24 `.gdbtablx` files and additional indexes and supporting files. **These are internal database files, not a count of GIS feature classes.** The complete geodatabase has not been enumerated or independently tested. Keep the entire `.gdb` directory intact; do not rename, remove or separately open its numbered internal files.

## Inspected shapefiles

The following polygon layers were successfully inspected using their shapefile metadata. Their names are preserved exactly as supplied.

| Shapefile | Geometry | Features | Attribute fields | Associated files (MiB) |
|---|---|---:|---:|---:|
| `Ov_Airport_Height_Zone.shp` | Polygon | 1,078 | 6 | 0.930 |
| `Ov_Suitability_GSB_BTM.shp` | Polygon | 2,239 | 14 | 7.982 |
| **Total (shapefiles only)** | | **3,317** | **20** | **8.912** |

The names suggest airport height zoning and a suitability-related overlay, respectively; their definitions, classifications, dates and official status have not been verified. Feature counts are records, not necessarily unique real-world entities. No inspection errors were reported for these two shapefiles. The counts exclude the internal file-geodatabase layers and tables.

## Coordinate reference system

Both inspected shapefiles report a projected CRS named **BTM** with metre units. The supplied definition uses Transverse Mercator and the Everest (1830 Definition) ellipsoid; the datum is unspecified. No EPSG code was resolved for the complete projected CRS. Do not assign a guessed EPSG code, assume equivalence to a different BTM definition or assume WGS 84 accuracy.

| Projection parameter | Value |
|---|---:|
| Latitude of origin | 0° |
| Central meridian | 90° |
| Scale factor | 0.9996 |
| False easting | 500,000 m |
| False northing | −2,000,000 m |

Full CRS definitions and native bounding coordinates are available in [layer_inventory.csv](layer_inventory.csv). Internal geodatabase layers may use other CRSs and have not been inspected.

## Spatial coverage of the inspected shapefiles

![Bounding extents of two inspected polygon shapefiles](spatial_extent_preview.png)

The figure shows approximate geographic bounding rectangles transformed from the recorded BTM definitions. It does not show actual feature geometries, official boundaries or the geographic extent of the entire geodatabase. The unspecified source datum introduces uncertainty in geographic transformations.

| Layer | West (°) | South (°) | East (°) | North (°) |
|---|---:|---:|---:|---:|
| Airport height zone | 90.23767 | 23.63121 | 90.55143 | 23.98593 |
| Suitability overlay | 90.20924 | 23.54410 | 90.61182 | 24.10645 |

See [geographic_extents.csv](geographic_extents.csv) for the recorded values.

## How to open the archive

1. Confirm that access and the intended use are permitted by the original rights holder.
2. Obtain the release archive and extract it using a RAR-compatible utility. Allow sufficient disk space for the compressed archive and extracted data (together approximately 1.39 GiB, excluding temporary files).
3. In ArcGIS Pro, connect to the extracted folder and browse `Physical_Feature.gdb` in the Catalog pane. In QGIS, use the Browser or vector data source interface to open the `.gdb` directory, where supported by the installed GDAL drivers.
4. To open either individually stored shapefile, copy all files with its matching basename (`.shp`, `.shx`, `.dbf`, `.prj`, `.cpg`, `.sbn`, `.sbx`) together to a separate working folder and add the `.shp` file to the map. Do not modify the original geodatabase folder.
5. Verify the layer CRS, source date, attribute definitions and suitability before analysis. Work from a copy to preserve the archive.

In Python, compatible GDAL/Pyogrio installations can enumerate the file geodatabase with `pyogrio.list_layers(path_to_gdb)` and inspect a named layer with `pyogrio.read_info(path_to_gdb, layer=layer_name)`. Actual read compatibility for the archive's internal layers has not been tested here.

## Attribute documentation

[Data dictionary](data_dictionary.csv) lists the 20 fields and detected storage types from the two inspected shapefiles. Descriptions are marked as undocumented rather than inferred from abbreviated field names. Classification codes, measurement units and field meanings require original documentation. No attribute record values have been included in the repository documentation.

## Documentation files

| File | Contents |
|---|---|
| [PROVENANCE.md](PROVENANCE.md) | Attribution, permissions, repository role and correction policy |
| [layer_inventory.csv](layer_inventory.csv) | Technical metadata of the two inspected shapefiles |
| [data_dictionary.csv](data_dictionary.csv) | Shapefile field names and detected types |
| [shapefile_components.csv](shapefile_components.csv) | Associated shapefile components |
| [geographic_extents.csv](geographic_extents.csv) | Approximate geographic bounding coordinates |
| [archive_file_inventory.csv](archive_file_inventory.csv) | All 126 extracted file paths and sizes |
| [inspection_errors.csv](inspection_errors.csv) | Shapefile inspection errors (header only; no errors reported) |
| [spatial_extent_preview.png](spatial_extent_preview.png) | Bounding-rectangle visualization |
| [SHA256SUMS.txt](SHA256SUMS.txt) | Reported checksum for the RAR archive |

## Integrity and quality limitations

The supplied extraction log reports a successful RAR extraction using UnRAR. The supplied metadata reports that the two shapefiles contain their core `.shp`, `.shx` and `.dbf` components, as well as projection, encoding and index files. The geodatabase contents, positional and attribute accuracy, topology, completeness, official zoning status and data currency have not been verified. This archive should not be used as authoritative regulatory or legal planning information without confirmation from the relevant authority.

The SHA-256 digest recorded during the supplied inspection is:

    60ed8f78435faae30e00b6c258b72304996cb0353963af769320be6874ce313d

Compare a downloaded copy against [SHA256SUMS.txt](SHA256SUMS.txt). The digest identifies the inspected byte stream; it does not establish authenticity or ownership.

## Attribution and citation

The repository maintainer is not the creator or copyright holder of the underlying GIS data. Cite the original dataset and agency once verified. When referencing this repository as a location of access, the following provisional reference may be used; it is not a claim of original authorship:

*Dhaka Metropolitan Area GIS dataset* (Repository release v1.0.0) [Data archive; original creator and data date unverified]. (n.d.). GitHub. https://github.com/abmonim7/Dhaka-Metropolitan-Area-Shapefile

Include the access date in your research records. Do not cite RAJUK as the confirmed author until supported by original documentation.

## Rights, corrections and contact

No license for the underlying data has been verified or granted. For source documentation, corrections, attribution or rights concerns, contact the repository maintainer via [GitHub Issues](https://github.com/abmonim7/Dhaka-Metropolitan-Area-Shapefile/issues) or [GitHub profile](https://github.com/abmonim7). The repository is independent and does not imply affiliation with or endorsement by RAJUK.
