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
When we build the `locale` with CMakeLists.txt, the gettext command is called, so all the po files are updated at the same time.

see the [locale command](https://github.com/cvvergara/OSGeoLive-doc/blob/cm_fix_header/doc/CMakeLists.txt#L101)


```bash
sphinx-intl update-txconfig-resources --pot-dir locales/pot --transifex-project-name test_osgeolive

```
# Pushing to Transifex
The configuration for Transifec (`.tx/config`) should have been done automaticly.
So We only need to push the updates to the Transifex plateform

```bash
 tx push -s
```
