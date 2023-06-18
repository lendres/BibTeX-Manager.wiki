# Features
_BibTeX Manager_ features include:
* Bibliography entry cleaning.
* Automatic generation of cite keys.
* Handles string constants.
* Allows string constants to be defined in a separate file.
* Remapping of bibliography type and tag names.
* Organizing bibliography tags in a set order.
* Sort bibliography entries by cite key or author's name.
* Search for bibliography entries.

## Tag Cleaning Capabilities and Examples
* Cleaning can be applied to specified tags or all tags.
* Add brackets to keep text from having the case changed, e.g. replace "HTML" with "{HTML}".
* Fix end-of-sentence errors, e.g. replace "end.New" with "end. New".
* Change months for numbers to strings or vice versa, e.g. replace "3" with "March".
* Convert text to LaTeX format, e.g. replace "&" with "\&".
* Convert international unicode characters to LaTeX format.
* Convert quotes to LaTeX format, e.g. replace "text" with ``text''.
* Change the case of text, e.g. replace "THIS IS A TITLE OF A BOOK" with "This is a Title of a Book".
* Removal of internal braces/external quotes, e.g. replace "title = "{This is a Title}"" with "title = {This is a Title}".