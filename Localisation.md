Since the cycle of v0.11.0, the WCM is localised using gettext and can display localised metadata info for the plugins which provide suitable gettext catalogues. Translation catalogues are installed in `<PREFIX>/locale` and the WCM looks for a catalogue/domain named `wf-plugin-PLUGINNAME` for each plugin, which will provide translations for the option names, description and enum value names in the XML file; these can be extracted to a pot file with [itstool](//itstool.org) using the following ITS schema:

~~~xml
<?xml version="1.0" encoding="UTF-8"?>
<its:rules xmlns:its="http://www.w3.org/2005/11/its"
           version="2.0">
    <its:translateRule translate="no" selector="//*"/>
    <its:translateRule translate="yes" selector="//_short"/>
    <its:translateRule translate="yes" selector="//_long"/>
    <its:translateRule translate="yes" selector="//_name"/>
</its:rules>
~~~

Example command:

~~~
itstool --its=SCHEMA-FILE.xml METADATA-FILE.xml -o OUTPUT.pot
~~~

## Translator's workflow

1. Extract your pot file as mentioned above
2. Merge the pot into your po (mandatory, so you're aware of any new or changed strings
3. Edit your po
4. Remove path comments (`#:` lines) from the po files; you can use `msgcat --no-location POFILE -o POFILE` or the script included in large repositories (`util/strip_po_comments.py`)

To merge a pot with a po, try:

~~~
msgmerge -o YOUR_PO.po YOUR_PO.po YOUR_POT.pot
~~~

*It is mandatory to make a fresh POT and merge it into your PO whenever you update translations.* Otherwise the messages you translate won't be up to date and you might end up missing new messages or translating ones that are no longer used.

Note to use the correct format as the basename of the catalogue files, so `pixdecor` has, for instance, `pixdecor/locale/ro_RO/LC_MESSAGES/wf-plugin-pixdecor.po`, which gets compiled to `/usr/share/locale/ro_RO/LC_MESSAGES/wf-plugin-pixdecor.mo`.

Don't generate a mo because they will be made at build time and also don't commit the pot. You can use the usual gettext commands or a graphical editor such as [Poedit](//poedit.org) which will greatly simplify navigating the po files.

To translate wcm, do a similar process but use xgettext normally, extracting from all cpp and hpp files in the source directory.

Command to extract a pot from WCM's own UI:

~~~
xgettext --language=C++ --verbose -k_ -o locale/messages.pot src/*.cpp src/*.hpp
~~~

For repositories of many plugins, the Wayfire repository provides an example python script (`util/make_pots.py`) that can be used to extract each XML file to a POT and then you can use them normally, but remember not to commit them.

## For plugin authors

You don't need to do anything, the catalogues will be added for each translation as they appear, and the XML files are implicitly translatable. That is, unless your plugin displays user-visible messages somewhere else in which case it is recommended to use the same catalogue (with dgettext!) and instruct translators to also merge the translations from xgettext.

If you want to prepare locale installation, you have to install the catalogues (compiled to mo) in `<PREFIX>/locale/<LANGUAGE>/LC_MESSAGES` together with whatever is already there. See the `locale/meson.build` in the Wayfire repository for an example.
