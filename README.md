# Galatia SIL

Galatia SIL is a typeface for the polytonic Greek of the Bible, by SIL International.

Scripts: Greek, Latin.

| Folder | Styles | Version | In texish |
|---|---|---|---|
| `fonts/GalSIL21` | Regular, Bold | 2.1 | by its file |

## Where it is from

It is from [SIL](https://software.sil.org/galatia/), whose `FONTLOG.txt` is here.

These are the unmodified files of their makers and publishers, collected for [texish](https://github.com/texish/texish).

## In texish

texish has no name for it, so a document loads the file, and names it:

    \loadfont{galatia}{fonts/GalSIL21/GalSILR.ttf}
    {\typeface{galatia} …}

Each other file that is loaded under the same name adds its style to it.

## License

Galatia SIL is under the SIL Open Font License 1.1. The text is in `LICENSE`, and beside the fonts in each folder.

> This Font Software is Copyright (c) 1995-2009, SIL International (http://scripts.sil.org/) with Reserved Font Names "Galatia" and "SIL".

“Galatia” and “SIL” are Reserved Font Names: a changed version of these fonts may not bear them without the permission of the copyright holder.
