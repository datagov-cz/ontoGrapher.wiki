The files located in src/config are intended for customization of the component. Their structure is as follows:

## /locale
In this folder are files that control the strings displayed throughout the component. In other words, you can rename the values in these files (but not change keys or the structure) in order to translate the component to another language.

## defaults
This file contains default settings for the component. There are several entries:
* selectedLink: which relationship is to be selected at component start.
* language: the selected language with which the component starts.
* classSourceIRI, classIRI, relationshipSourceIRI, relationshipIRI: same as loadClasses, classIRI, loadRelationships, relationshipIRI in [Starting options](Starting%20options.md).
* offset: at which coordinates does the canvas viewport start.
* defaultVocabularies: URL of the [vocabulary JSON file](Vocabulary%20JSON.md).

## variables
Describes the various pools of objects (attribute types, stereotypes, relationships, languages, cardinalities, relationship arrows...) available throughout the app. These pools are described within the file itself.