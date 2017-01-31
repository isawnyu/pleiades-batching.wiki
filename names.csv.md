When preparing data to submit to *Pleiades* in bulk, the "names.csv" file must be structured and populated as outlined in this document. 

The information icon ( :information_source: ) is used below to provide links to relevant documentation on the *Pleiades* website. Please consult these links to ensure the data you encode in this file is ready to pass pre-upload validation tests.

## When creating a new name resource:

### Required fields (blanks are invalid)

#### nameid

*A name identifier for this row of information.*

Insert an alphanumeric string, unique in this column, that will be used in the [[names_references.csv]] and [[names_time_periods.csv]] files in order to match up their entries with this name. Note that this value is a temporary mechanism to facilitate relational data integrity, and will not appear in Pleiades. 

#### pid

*The Pleiades URI corresponding to the place resource whose name you are creating or modifying.*

When adding a name to an existing Pleiades place resource, use the full Pleiades URI for the corresponding place, e.g., "https://pleiades.stoa.org/places/557821256". [:information_source:](https://pleiades.stoa.org/help/what-are-pleiades-uris "More information about Pleiades URIs from the online help")

When adding a name to a new place that is being created via [[places.csv]], use the temporary "pid" value you assigned to the place resource in that file, preceded by an octothorpe. E.g., "#place73" or "#5". 

#### language

*A standard identifier (language tag) that accurately describes the language and script of this name as found in the witness(es).* [:information_source:](https://pleiades.stoa.org/help/editorial-guidelines#names-language)

### Required in combination

One or both of the following fields must be populated. Editorial preference is both fields.

#### attested

*The form of the toponym in its original language and script.* [:information_source:](https://pleiades.stoa.org/help/editorial-guidelines#names-attested "More information about the attested name form in the Editorial Guidelines")

#### romanized

*Romanized form(s) of the attested name.* [:information_source:](https://pleiades.stoa.org/help/name-romanization-guide) 

### Required (defaults will automatically replace blank values)

#### summary

*A concise description of the name resource.* [:information_source:](https://pleiades.stoa.org/help/editorial-guidelines#about-descriptions)

#### association_certainty

*Level of certainty in association between this name and the associated place.* [:information_source:](https://pleiades.stoa.org/help/editorial-guidelines#names-certainty)

#### name_type

*The sort of name 
#### transcription_accuracy

#### transcription_completeness

### Optional (blanks are ok)

#### details

#### slug

#### creators

#### contributors

## When updating an existing name resource:

### Required fields (blanks are invalid)

#### nameid

Insert the URI slug of the existing name resource in Pleiades that you wish to update. E.g., "https://pleiades.stoa.org/places/557821256/tromentina".

#### pid

[As above](#pid).

### Optional fields (if blank, existing values will be left untouched)

All other fields as specified above.

