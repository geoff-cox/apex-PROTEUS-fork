# APEX Calculus (for MA 124): the `calc2` branch

This branch builds the textbook for **MA 124, Calculus II** at VMI:
chapters 1-9 of *APEX Calculus*, with the PROTEUS questions and without
the videos. Chapter and section numbers are the full book's. Theorem and
example numbers match the PROTEUS edition but not the plain one, because
the PROTEUS questions are numbered along with them. It is published at
<https://geoff-cox.github.io/apex-PROTEUS-fork/>.

What differs from `main`:

- **Chapters.** `ptx/apex.ptx` groups the chapters into parts. Parts I and
  II and chapters 1-9 have `component="calc2"`; Part III and chapters
  10-15 have `component="calc3"`. `publication/publication-calc2.ptx`
  lists `calc2` and not `calc3`, so the later chapters are in the branch
  but not in the book.
- **PROTEUS and videos.** The same version list has `proteus` and
  `novideo`, and neither `video` nor `video-late`.
- **Text.** The title and description, a short "About this Version" note
  in the preface, and one sentence in Section 1.5, which pointed to
  Section 13.8 with a cross-reference and now names it in words. The
  Section 5.5 aside that only links to a video is now tagged `video`.
- **Setup.** `project.ptx` has the one target, `calc2`, and
  `requirements.txt` pins a newer PreTeXt.

To build and publish (needs TeX and Asymptote; the first build is slow):

```
pip install -r requirements.txt
pretext build calc2
pretext deploy
```

`pretext deploy` puts the built book on the `gh-pages` branch, which
GitHub Pages serves (Settings > Pages > Deploy from a branch >
`gh-pages`, `/ (root)`).

*APEX Calculus* is by Gregory Hartman and is licensed under
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). The rest
of this file is the full book's README; its targets are on `main`.

# APEX Calculus, PreTeXt edition

This repository contains the source code for the APEX Calculus textbook.

APEX Calculus was originally [written in LaTeX](https://github.com/APEXCalculus/APEXCalculusV4); this version of the book uses [https://pretextbook.org](PreTeXt).

To build the book, use of the [PreTeXt CLI](https://github.com/PreTeXtBook/pretext-cli) is recommended.
See below for instructions on how to use GitHub Codespaces to contribute to this repository with only a
web browser.

Note that the build time is quite long. 
(If you're building on Windows, make sure your computer is not set to sleep after an hour!)

Preparation for generating APEX Calculus from source:

Software requirements:
- a recent LaTeX distribution that includes Asymptote
- Python (version 3.13 or later)
- the PreTeXt CLI (do `pip install pretext`)

Configuration:

- In `publication/publication.ptx`, change the `baseurl` to the URL where your copy will be hosted, and set the `webwork` server to your local server.
- If you wish to set a custom stylesheet, place it in the `style` folder, and add `<xsl>style/custom-style.xsl</xsl>` tags to the appropriate targets in the `project.ptx` file, where you should of course replace `custom-style.xsl` with whatever you named your style file.
- You can also use `<xsl>...</xsl>` tags in `project.ptx` to point to a newer version of one of the PreTeXt XSL files than the one that ships with the CLI. (This is not officially supported, so use with caution.)

To build HTML, run `pretext build apex-calculus`

To build a version with videos, run `pretext build apex-video`

To build PDF, run `pretext build apex-pdf`.

The following variations are also available:
- `pretext build apex-pdf-video`: include QR code links to videos
- `pretext build apex-print`: black and white, for print on demand
- `pretext build apex-print-video`: black and white, with video links
- `pretext build apex-color-print`: in color, but two-sided layout for printing
- `pretext build latex-color-print-video`: as above, but with QR codes for videos

The PDF should work "out of the box", but in case something doesn't look right, the PDF build includes the `.tex` file.
You can edit this and rebuild as needed.

**Note**: changes to placement of images in the margin are controlled in the PreTeXt source.
Changes to page breaks are controlled in the publisher files.

At this time, EPUB generation is not fully supported.

## GitHub Codespaces support

This repository is configured to support GitHub Codespaces. If you are not an owner
of this repository, first create a fork.

Then to set up a codespace in your browser, click the green `Code` button [on your fork],
click the "Codespaces" tab, and then click "Create codespace on main". After a few
minutes, you'll have a PreTeXt-ready authoring environment, and can use the PreTeXt-tools
extension (automatically installed) at the bottom of the page to manage your project.

Build times are long (one build of the default HTML target took around an hour in testing),
so be sure your codespace is [configured to not go to sleep before it's done][0]. You may also
want to set up your codespace [to not expire so cached assets aren't rebuilt][1].

[0]: https://docs.github.com/en/codespaces/setting-your-user-preferences/setting-your-timeout-period-for-github-codespaces
[1]: https://docs.github.com/en/codespaces/setting-your-user-preferences/configuring-automatic-deletion-of-your-codespaces
