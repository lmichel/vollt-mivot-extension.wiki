# Enabling the mapping for a table

Let's suppose we are working with MANGO

- Create the following folders
  - `WEB-INF/mapping_resources ` 
  - `WEB-INF/mapping_resources/profiles`
  - `WEB-INF/mapping_resources/components`
- Put all XML snippets you may need in `WEB-INF/mapping_resources/components`
  - can be taken from this repository
  - can be built with `mivot-validator`
- Create a json profile for each table you want to annotate: `schema.table.mango.profile.json` 
  - put the mapping rules in that file
  - store it in `WEB-INF/mapping_resources/profiles`
- run a query on that table
  - `QUERY=SELECT TOP 1 * FROM schema.table` 
  - `FORMAT=application/mango`
- enjoy the annotated VOTable
