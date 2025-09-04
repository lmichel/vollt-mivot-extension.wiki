# Annotation Process

## At a Glance

When a query is submitted with `RESPONSEFORMAT=application/x-votable+xml;content=mivot`:
- The ADQL query is executed in a regular way
- The VOTable formatting is delegated to `vollt_tuning.CustomVOTableFormator`
- This class extends the regular formator:
  - The method `writeHeader` calls a new method named `writeAnnotations` once the regular header has been written.
  - That way, the MIVOT annotations will be placed just before the TABLE block.

## `writeAnnotations` In Detail

- Ask the ADQL parser if the query is mappable
  - only native table columns
  - no data aggregation
  - no computed columns
  - _WATCHOUT_: In the current version, this feature is not implemented 
- Get all the queried columns as  `adql.db.DBColumn` instances (VOLLT)
- For each supported model (MANGO) class, looks for at least one column with a UType (a mapping rule) referring to that class
- Build the MIVOT instance with all columns referring to this particular class
- Pack everything in a MIVOT blocks
- Insert this block as a string in the VOTable stream. 

## Ad-hoc UTypes Setup and Processing

- The annotation process is led by UTypes stored in the `TAP_SCHEMA.columns.utype`
- The syntax of those Utypes is not part of any standard, it is  specific to this implementation.

### Simplest case:
```
mango:EpochPosition.radialVelocity
```

The column maps the `radialVelocity`  field of the `EpochPosition` quantity if the model `mango`.

### With a coordinate system reference

```
mango:EpochPosition.latitude[CS.spaceSys=ICRS]
```

The column maps the `latitude`  field of the `EpochPosition` quantity if the model `mango` which is expressed in the `ICRS`coordinate system. 
- The API must able to interpret what `ICRS` means and which GLOALS identifier it refers to.
- In the case of SIMBAD, the space coordinate system is hard coded since it is the same for the whole database.


### Sub Component

```
mango:EpochPosition.errors.properMotion/mango:error.PErrorEllipse.majorAxis
```
The column maps the `majorAxis`  field of the error on the `properMotion` component of the `EpochPosition` quantity if the model `mango` and the `properMotion` error is of type `mango:error.PErrorEllipse`

The current implementation does not support more than one sub-component level (enough for MANGO).


