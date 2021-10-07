Creating a standalone indicator page is mostly the same as creating an NSDP indicator page. So, follow [these instructions](https://github.com/Vanuatu-National-Statistics-Office/vnso-nsdp-platform/wiki/Adding-an-NSDP-indicator-page). However there are two exceptions:

## File names

Standalone indicators do not have the NSDP indicator IDs. Instead, using simple lowercase labels. For example, `census`. When creating files, the filenames should be this label plus the file extension. For example, `census.yml` or `census.csv`.

## Standalone mode

When you are editing the indicator configuration ("Edit Configuration") make sure to check the "Standalone indicator" box, before clicking "Download configuration".
