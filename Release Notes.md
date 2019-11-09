This page lists changes included in the software releases.
For more details, see the project git history.


# [Release 2.0](https://github.com/BenjaminHamon/Overmind.ImageManager/releases/tag/release_2.0)

_Revision 141d4b953cd11075e6e3ab5f260e74c7bb59f05f (9 November 2019)_

This release includes changes to the application appearance aimed for Windows 10, changes to the autocompletion behavior and various fixes.

- Update menu appearance (8c858511ca)
- Update button appearance (f236556c96)
- Update autocomplete textbox appearance (b2730c756a)
- Rework autocompletion behavior (3ea12c0aed, 659066c8f7, ac2f43e07c)
- Allow most unicode characters for file names (e03301f153)
- Add random as a order by option (7dfd7b871c)
- Focus search textbox after loading the collection (fd98142082)
- Close collection after open collection dialog rather than before (b68f7ac734)
- Clean leftover image after download restart (8f71a3967c)
- Fix image property changes being sometimes discarded (8288400d5b)
- Fix crash from save error when closing the collection (e8d29125cf)
- Fix crash from loading image data (7e7a5b40dc)
- Fix save failing if there were leftover files (7466d638c4)
- Fix load and close failing if clearing unsaved files fails (5981d75665)
- Fix encoding for log files (30850ce135)

The following dependencies were upgraded:

- ICSharpCode.SharpZipLib (1.0.0.999 => 1.1.0.145, fde2047e73)
- Newtonsoft.Json (12.0.1 => 12.0.2, fde2047e73)
- NLog (4.5.11 => 4.6.6, fde2047e73)


# [Release 1.0](https://github.com/BenjaminHamon/Overmind.ImageManager/releases/tag/release_1.0)

_Revision 5ba656b8b639b4eceeaf8b6f06a283077f8bb540 (1 January 2019)_

This is the first release for the project, so the release notes list features rather than changes.

- Image collection storage
- Image downloads from URIs
- Image search based on Lucene, with grouping and ordering
- Image properties edition (title, subjects, artists, tags, score, source)
- Autocompletion for image properties
- Slide show
- Image collection export
- File naming based on properties
- Standalone wallpaper service
