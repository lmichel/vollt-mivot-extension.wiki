# In a few steps

- deploy your service with VOLLT as usual (https://github.com/gmantele/vollt)
- copy vollt-mivot-extension.jar in WEB-APPS/lib
- update the following statement in WEB-APPS/tap.properties: `output_formats={vollt_tuning.MangoFormat}, fits, csv, tsv, text, html, json`
- restart the service: it must be working as before
- run a query with `FORMAT=application/mango`: Returned VOTABLEs should contain an empty annotation block
`