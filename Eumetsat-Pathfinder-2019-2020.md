# Eumetsat Pathfinder 2019-2020 Work
This page contains pointers on how to manage work we are doing for EUMETSAT under contracts **_C068-EUMETSAT-CGI-2019-WP1_** and **C068-EUMETSAT-CGI-2019-WP2**.

The tasklists with are as follows:
* [WP1](https://docs.google.com/spreadsheets/d/1g2DKoaGchksyhuo-jyccbthnztiy3khUCsQKFs3gr4c/edit#gid=1608704931)
* [WP2](https://docs.google.com/spreadsheets/d/1V6g7VumTAo0AZqgdq7nMYKw98yiF9OILIblPbfa6dsw/edit?usp=drive_web&ouid=100272321481446580202)

We are pointing at GeoServer 2.16 for which we are keeping around a branch on our GeoServer repo available [here](https://github.com/geosolutions-it/geoserver/tree/EOWS-158) where we cherry picking changes we make to GeoServer since we can't wait for the community time to backport.

Changes made so far and backported to our branch are as follows (**please, keep this list updated**):
* [GEOS-8648](https://github.com/geosolutions-it/geoserver/commit/65affbdb08c4c4d74300d708ee4d8f4a8943fb02) Importer concurrent jobs are not limited.  THIS IS STILL TO BE BACKPORTED ON OFFICIAL 2.16.
* [GEOS-9398](https://github.com/geoserver/geoserver/pull/3873) New community module: importer database context storage. THIS IS STILL TO BE BACKPORTED ON OFFICIAL 2.16.