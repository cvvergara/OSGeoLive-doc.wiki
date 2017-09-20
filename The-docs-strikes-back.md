Part 2 of building the docs, this will be about .po files generation and the Transifex workflow.

# Logs
* http://irclogs.geoapt.com/osgeolive/%23osgeolive.2017-09-19.log

# Installing Transifex client

```bash
sudo pip install transifex-client

# check it is working
tx --version # 0.12.4 when writing this documentation

```

If you followed the previous part [Building the docs](https://github.com/cvvergara/OSGeoLive-doc/wiki/Building-the-docs), the pot files are already made.

```bash 
# pot files of the source language (english)
ls -R locale/pot

# po file for the locales (e.g. Spanish)
ls -R locale/es
```

The pot files are pushes to the repository (see this file for change it).


# Updating the files

If you now add *new strings* to excisting files

```bash

 make gettext
 tx push -s

```


**BUT** if you add a **new** rst file or resource

```bash

 make gettext
 sphinx-intl update-txconfig-resources --pot-dir build/en/gettext/ --transifex-project-name test_osgeolive
 tx push -s

```
