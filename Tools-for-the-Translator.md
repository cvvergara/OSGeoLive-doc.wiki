## tools/transifex/download_translation.sh

Use to update the *.po files that are in your system wuth the latest translation stored in Transifex.
Languages available:
* es  - Spanish
* fr  - French
* ja  - Japanese
* de  - German

tools/transifex/download_translation.sh [es|ja|fr|de] [pgrouting.\<filename>]

To download all language translations:

    tools/transifex/download_translation.sh

To download all the translations of a particular language:

    tools/transifex/download_translation.sh [es|ja|fr|de]

To download the translation of a specific file you need to state the language also

    tools/transifex/download_translation.sh [es|ja|fr|de] [pgrouting.<filename>]

## tools/transifex/create_translations.sh

Use to create: html, man, pdf  documentation of the languages based on the *.po files stored in your system. Languages available:
* es  - Spanish
* fr  - French
* ja  - Japanese
* de  - German

To create the documentation of all the languages

    tools/transifex/create_translations.sh

To create the documentation of a particular language:

    tools/transifex/create_translations.sh [es|ja|fr|de]

The main index.html of the documentation will be located at:

    build/doc/html/[es|ja|fr|de]/doc/index.html

## Translation menu

* [[Translation Process]]
* [[Tools for the Translator]]
* [[Translation Before you start]]
* [[Translations Working with small strings]]
* [[Translation Check your work]]
* [[Translations Which file is next]]
* [[Translation Troubleshooting]]

# Main wiki page
 * [pgRouting Wiki](https://github.com/pgRouting/pgrouting/wiki)