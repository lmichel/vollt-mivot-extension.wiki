# Annotation Process

When a query is submitted with `RESPONSEFORMAT=application/x-votable+xml;content=mivot`:
- The ADQL query is executed in a regular way
- The VOTable formatting is delegated to `vollt_tuning.CustomVOTableFormator`
- This class extends the regular formator:
  - The method `writeHeader` calls a new method named `writeAnnotations` once the regular header is written.
  - That way, the MIVOT annotations will be placed just before the TABLE block.