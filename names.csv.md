## Required: blank fields are invalid

### nameid ###

*A name identifier for this row of information.*

If the information in this row is meant to create a new name entry in Pleiades, then:

 - Insert an alphanumeric string, unique in this column, that will be used in the [[names_references.csv]] and [[names_time_periods.csv]] files in order to match up their entries with this name. Note that this value is a temporary mechanism to facilitate relational data integrity, and will not appear in Pleiades. 

Otherwise:

 - Insert the URI slug of the existing name resource in Pleiades that you wish to update. E.g., "https://pleiades.stoa.org/places/557821256/tromentina".

### pid ###

*The Pleiades URI corresponding to the place resource whose name you are creating or modifying.*

If the name defined in this row is to be added to a new place that is being created via [[places.csv]], then:

 - Use the temporary "pid" value you have assigned to the place resource in that file, preceded by an octothorpe character. E.g., "#place73" or "#5". 

Otherwise:

 - Use the full Pleiades URI for the corresponding place, e.g., "https://pleiades.stoa.org/places/557821256". 

### language ###

## Required in combination

One or both of the following fields must be populated. Editorial preference is both fields:

### attested

### romanized

## Required: defaults will be used automatically if blank fields encountered

### summary

### association_certainty

### name_type

### transcription_accuracy

### transcription_completeness

## Optional

### details

### slug

### creators

### contributors

