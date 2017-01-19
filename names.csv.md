## When creating a new name resource:

### Required fields: blanks are invalid

#### nameid

*A name identifier for this row of information.*

Insert an alphanumeric string, unique in this column, that will be used in the [[names_references.csv]] and [[names_time_periods.csv]] files in order to match up their entries with this name. Note that this value is a temporary mechanism to facilitate relational data integrity, and will not appear in Pleiades. 

#### pid

*The Pleiades URI corresponding to the place resource whose name you are creating or modifying.*

When adding a name to an existing Pleiades place resource, use the full Pleiades URI for the corresponding place, e.g., "https://pleiades.stoa.org/places/557821256". 

When adding a name to a new place that is being created via [[places.csv]], use the temporary "pid" value you assigned to the place resource in that file, preceded by an octothorpe. E.g., "#place73" or "#5". 

#### language

### Required in combination

One or both of the following fields must be populated. Editorial preference is both fields:

#### attested

#### romanized

### Required, but defaults will automatically replace blank values

#### summary

#### association_certainty

#### name_type

#### transcription_accuracy

#### transcription_completeness

### Optional

#### details

#### slug

#### creators

#### contributors

## When updating an existing name resource:

### Required fields: blanks are invalid

#### nameid

Insert the URI slug of the existing name resource in Pleiades that you wish to update. E.g., "https://pleiades.stoa.org/places/557821256/tromentina".

#### pid

As above.
