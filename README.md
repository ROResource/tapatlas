# TapAtlas · The Radiotherapy Contour Atlas Generator

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24943045.svg)](https://doi.org/10.5281/zenodo.24943045)

Create radiotherapy contour atlases from reference contours: navigable PDF and PowerPoint atlases built from DICOM planning CT + RTSTRUCT, registered MR/CT scans (REG), and RTDOSE/RTPLAN. Designed for clinical-trial protocol packs and trainee education.

**Open the app:** https://roresource.github.io/tapatlas/

Version 1.1.0 (7 December 2026) · [MIT licence](LICENSE) · [How to cite](CITATION.cff) · [Report a problem](https://github.com/ROResource/tapatlas/issues)

## Intended use

TapAtlas is for **education and reference only**. It is **not a medical device**, has not been certified or validated for clinical use, and must not be used for treatment planning, contouring patients for treatment, or any clinical decision. Check every atlas against the source images before distributing it. The software is provided "as is", without warranty (see [LICENSE](LICENSE)).

## Privacy

- Everything runs in the browser (Pyodide + pydicom). No files are uploaded.
- The Content-Security-Policy restricts the page to its own origin (`connect-src 'self'`), so DICOM data cannot be sent elsewhere.
- No third-party requests: all scripts, fonts and the DICOM engine (about 15 MB, downloaded once and cached) are served from this site. No analytics, cookies or trackers.
- Closing the tab clears all data. Saved session files contain notes, names, colours and settings only, never images.
- **Anonymise on import** (on by default) removes names, IDs, dates, institution and private tags and remaps UIDs. It does **not** remove text burned into image pixels; structure names and notes may also identify a patient. Users remain responsible for data protection under their own organisation's GDPR and governance rules.

Please do not attach patient data to GitHub issues.

## How to cite

Joyce R. TapAtlas: the radiotherapy contour atlas generator. Version 1.1.0. Zenodo; 2026. doi:10.5281/zenodo.24943045

To refer to TapAtlas in general rather than a specific version, use the concept DOI [10.5281/zenodo.24943045](https://doi.org/10.5281/zenodo.24943045), which always resolves to the latest release.

GitHub's "Cite this repository" button uses [CITATION.cff](CITATION.cff).

## Licence

TapAtlas is released under the [MIT licence](LICENSE). Bundled libraries and fonts in `vendor/` keep their own licences; see [vendor/README.md](vendor/README.md).

*TapAtlas: from the Irish* tapa*, "quick".*

The earlier prototype is kept at https://github.com/ROResource/rt-dicom-pyodide-test.
