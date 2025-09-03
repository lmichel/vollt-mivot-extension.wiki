# Annotation Process

## At a Glance

When a query is submitted with `RESPONSEFORMAT=application/x-votable+xml;content=mivot`:
- The ADQL query is executed in a regular way
- The VOTable formatting is delegated to `vollt_tuning.CustomVOTableFormator`
- This class extends the regular formator:
  - The method `writeHeader` calls a new method named `writeAnnotations` once the regular header has been written.
  - That way, the MIVOT annotations will be placed just before the TABLE block.

## `writeAnnotations` In Detail

- Ask the ADQL parser id the query is mappable
  - only native table columns
  - no data aggregation
  - no computed columns
  - _WATCHOUT_: In the current version, this feature is not implemented 
- Get all the queried columns as  ``adql.db.DBColumn` instances (VOLLT)
- For each supported model class, looks for at least one column with a UType (a mapping rule) referring to that class
- Build the MIVOT instance with all columns referring the this particular class
- Pack everything in a MIVOT blocks
- Insert this block as a string in the VOTable stream. 
