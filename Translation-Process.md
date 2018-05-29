## The general process pgRouting used for documentation:
* The developer use [ReStructuredText](http://docutils.sourceforge.net/docs/user/rst/quickstart.html) syntax to write the documentation.
* That documentation is then used with [Sphinx](http://sphinx-doc.org/contents.html) to generate the html, man, pdf, 
* Also using [Sphinx-intl](http://sphinx-doc.org/latest/intl.html) the ``*.pot`` files are generated.
* Those ``*.pot`` files are used by [Transifex](https://www.transifex.com/projects/p/pgrouting/) and they contain only the strings that need to be translated.
* Translator works with those strings using the process bellow.
* When the translator finishes a language, the git hub mantainers proceed to download the generated ``*.po`` files that contain the translated strings and commit them in git hub and update the documentation page.
* Users can create their translation using:

    tools/transifex/create_translation.sh jp

Translations to japanese are going to be used as examples along this wiki, I decided on japanese because  that way you can focus on what is being translated and what is not.

## Translation menu

* [[Translation Process]]
* [[Tools for the Translator]]
* [[Translation Before you start]]
* [[Translations Working with small strings]]
* [[Translation Check your work]]
* [[Translations Which file is next]]
* [[Translation Troubleshooting]]

## Automaticly update source files in transifex


https://docs.transifex.com/projects/updating-content/#automatically-updating-source-files

# Main wiki page
 * [pgRouting Wiki](https://github.com/pgRouting/pgrouting/wiki)

