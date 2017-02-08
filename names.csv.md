When preparing data to submit to *Pleiades* in bulk, the "names.csv" file must be structured and populated as outlined in this document. 

## Table of Contents:

 - [When creating a new name resource](#when-creating-a-new-name-resource)
   - [Required fields (blanks are invalid)](#required-fields-blanks-are-invalid)
   - [Required in combination](#required-in-combination)
   - [Required (defaults will automatically replace blank values)](#required-defaults-will-automatically-replace-blank-values)
   - [Optional (blanks are ok)](#optional-blanks-are-ok)
 - [When updating an existing name resource](#when-updating-an-existing-name-resource)
   - [Required fields (blanks are invalid)](#required-fields-blanks-are-invalid-1)
   - [Optional fields (if blank, existing values will be left untouched)](#optional-fields-if-blank-existing-values-will-be-left-untouched)
   - [Disallowed fields](#disallowed-fields)


## When creating a new name resource:

### Required fields (blanks are invalid)

#### nameid

*A name identifier for this row of information.*

A UTF8-encoded alphanumeric string, unique in this column, that will be used in the [[names_references.csv]] and [[names_time_periods.csv]] files in order to match up their entries with this name. Note that this value is a temporary mechanism to facilitate relational data integrity during batch operations, and will not appear in *Pleiades*. 

#### pid

*The Pleiades URI corresponding to the place resource whose name you are creating or modifying.*

A UTF8-encoded string.

When adding a name to an existing Pleiades place resource, use the full [Pleiades Uniform Resource Identifier](https://pleiades.stoa.org/help/what-are-pleiades-uris) for the corresponding place, e.g., ```https://pleiades.stoa.org/places/557821256```.

When adding a name to a new place that is being created via [[places.csv]], use the temporary "pid" value you assigned to the place resource in that file, preceded by an octothorpe (#). E.g., "#place73" or "#5". 

#### language

*A standard identifier (language tag) that accurately describes the language and script of this name as found in the witness(es).* 

A UTF8-encoded string conforming to expectations set out in [the "Language and writing system of name" section of the *Editorial Guidelines*](https://pleiades.stoa.org/help/editorial-guidelines#names-language).

Valid values are terms (keys) drawn from the [*Pleiades* "Language and Script" vocabulary](https://pleiades.stoa.org/vocabularies/ancient-name-languages) (e.g.: "grc" for Ancient Greek, "grc-Latn" for Ancient Greek in Roman Characters).

### Required in combination

One or both of the following fields must be populated. Editorial preference is both fields.

#### attested

*The form of the toponym in its original language and script.* 

A UTF8-encoded string conforming to expectations set out in [the "Attested form of name" section of the *Editorial Guidelines*](https://pleiades.stoa.org/help/editorial-guidelines#names-attested).

#### romanized

*Romanized form(s) of the attested name.* 

A UTF8-encoded string conforming to expectations set out in [the "Romanized forms of name" section of the *Editorial Guidelines*](https://pleiades.stoa.org/help/editorial-guidelines#names-romanized). Additional information regarding Romanization schemes for some languages and writing systems may be found in [the *Pleiades* Name Romanization Guide](https://pleiades.stoa.org/help/name-romanization-guide).

### Required (defaults will automatically replace blank values)

#### summary

*A concise description of the name resource.* 

A UTF8-encoded string conforming to expectations set out in [the "About Descriptions" section of the Editorial Guidelines](https://pleiades.stoa.org/help/editorial-guidelines#about-descriptions).

#### association_certainty

*Level of certainty in association between this name and the associated place.*

A string conforming to expectations set out in [the "Certainty of names" section of the Editorial Guidelines](https://pleiades.stoa.org/help/editorial-guidelines#names-certainty). Valid values are: 

 * "certain"
 * "less-certain"
 * "uncertain"

#### name_type

*The sort of name being recorded.*

A string containing one of the following values:

 * "geographic"
 * "ethnic"
 * "undefined"

The value "undefined" may only be used in the case of legacy data drawn from a dataset in which both geographic and ethnic names occur indiscriminately.

#### transcription_accuracy

*The degree to which extant witnesses are thought to have communicated the attested form of the name correctly and without corruption or interpolation.*

A string containing one of the following values:

 * "accurate"
 * "false"
 * "inaccurate"

The meaning of these terms is defined in [the Pleiades "Name Accuracy" vocabulary](https://pleiades.stoa.org/vocabularies/name-accuracy).

#### transcription_completeness

*The degree to which surviving witness(es) preserve the complete form of the name.*

A string containing one of the following values:

 * "complete"
 * "reconstructable"
 * "non-reconstructable"

The meaning of these terms is defined in [the Pleiades "Name Completeness" vocabulary](https://pleiades.stoa.org/vocabularies/name-completeness).

### Optional (blanks are ok)

#### details

*Optional field for extended description, argument, linguistic discussion, etc.*

A UTF8-encoded string, which may be either plain text or an XHTML ```<div>``` element containing markup. Note that CSS style, JavaScript, or multimedia embeds are not allowed.

#### slug

A UTF8-encoded, lower-case string that will function as the final component for the URI of the name resource being created. Only the characters "a" through "z", the hyphen ("-"), and Arabic numerals are permitted. The slug must be unique in the context of the parent place resource. If left blank, an appropriate slug will be generated from the first Romanized form of the name. 

#### creators

A UTF8-encoded string containing a comma-delimited list of Pleiades usernames and/or plain-text names to whom the creation of the name resource is to be attributed. Plain-text names should only be included for individuals who have co-authored the resource, but who cannot for some reason get a Pleiades account. Note that if commas are used in this field, the full string must be surrounded with double quotes.

#### contributors

A UTF8-encoded string containing a comma-delimited list of Pleiades usernames and/or plain-text names to whom credit for assisting in the creation of the name resource is to be attributed. Individuals listed in the "creators" field must not be listed in the "contributors" field.

## When updating an existing name resource:

### Required fields (blanks are invalid)

#### nameid

Insert the full URI of the existing name resource in Pleiades that you wish to update. E.g., ```https://pleiades.stoa.org/places/557821256/tromentina```.

#### pid

[As above](#pid).

### Optional fields (if blank, existing values will be left untouched)

All other fields as specified above.

### Disallowed fields

#### slug 

Must be left blank.
