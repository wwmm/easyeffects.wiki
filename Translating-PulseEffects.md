# Translating PulseEffects

## Adding a New Language

Base the new language on the `pulseeffects.pot` file. Substitute "`langcode`" with your [language code](https://www.gnu.org/software/gettext/manual/html_node/Language-Codes.html). For more information about the preferred language code format see: [ISO 639](https://en.wikipedia.org/wiki/ISO_639).

### More specific language codes

There are situation when a more specific language code can be used; that is for subsets of languages. For example, there is a locale for [Swedish-speaking Finns](https://en.wikipedia.org/wiki/Swedish-speaking_population_of_Finland): `sv_FI`.

In this example the regular Swedish translation would most likely be be sufficient. It does not matter that there is no `sv_FI` translation available, because the system will fallback to the main one: `sv`.

When should I use it? Simple, when you know there are strings that differ with your subset language, compared to the main one.

## Download

Clone the git repository, then create a new branch for the pull request. One suggestion is to call it `add-langcode` and substitute `langcode` with your language code.

```
git clone https://github.com/wwmm/pulseeffects.git
cd pulseeffects
git checkout -b add-langcode
```

## Translate PulseEffects

### Using Poedit

You can use a program such as [poedit](https://poedit.net/), which is most likely available in your distribution repositories.

The application should be pretty straight forward to use. Simply choose to add a new translation, based on the pot template file provided as `po/pulseeffects.pot` in the git repository.

### Manually

Alternatively, if you know what you are doing, you could just copy the template, open it in your editor of choice and fill in all lines with `msgstr` in them.

```
cp po/pulseeffects.pot po/langcode.po
vim po/langcode.po
```

## Add copyright (Optional)

If you open the file in your text editor of choice you will find a copyright template at the top:

```
# SOME DESCRIPTIVE TITLE.
# Copyright (C) YEAR THE PACKAGE'S COPYRIGHT HOLDER
# This file is distributed under the same license as the PACKAGE package.
# FIRST AUTHOR <EMAIL@ADDRESS>, YEAR.
#
```

Simply substitute all of the CAPITALIZED letters with the relevant data. If you don't want to expose your email address, a common anti-spam method is to used `_AT_` instead of `@`

## Translate The Desktop Entry File

Don't forget the [desktop entry file](https://standards.freedesktop.org/desktop-entry-spec/desktop-entry-spec-latest.html)! This should be translated as well. You can find it in the git repository under: `share/applications/pulseeffects.desktop`

Copy and translate the following lines:
```
GenericName=Audio Enhancer
Comment=Audio Effects for Pulseaudio Applications
Keywords=limiter;compressor;reverberation;equalizer;autovolume;
```

See the existing translations for where to put the language code.

**Some tips**

- Some keywords may not be translatable. In those cases re-use the English string.
- In some cases it is just as common for people to use the English keyword, as the native one. In those cases both re-use the English one and add the native one.
- There is nothing that stops a specific translation from having more keywords.

## Do a Pull Request on Github

This is outside the scope of this guide. Here are some links to GitHub documentation:

- https://help.github.com/articles/about-pull-requests/