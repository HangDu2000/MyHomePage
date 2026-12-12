# Hang Du's academic homepage

Single-page academic website hosted at <https://hangdu2000.github.io/MyHomePage/>.

- Edit biography, publications, talks, notes, and seminars in `index.html`.
- Change layout and colors in `site.css`.
- The mobile menu and active navigation item are handled by `site.js`.
- Replace `mit-great-dome.jpg` to change the campus banner; update the photo credit in the footer as needed.
- The portrait remains `me-year-2.jpeg`. Existing PDFs keep their original paths.
- No build step is required. GitHub Pages can serve these files directly from the current publishing branch.

To preview locally, run `python -m http.server 8000` in this directory and open <http://localhost:8000/>.

## Credits

The layout is adapted from [Sen Li's academic homepage template](https://github.com/senli1073/academic-homepage-template), licensed under the MIT license. Its license notice is preserved in `TEMPLATE-LICENSE.txt`.

The campus photograph is [Great Dome, MIT - IMG 8390.JPG](https://commons.wikimedia.org/wiki/File:Great_Dome,_MIT_-_IMG_8390.JPG), photographed by Daderot and released into the public domain. The image is served locally without alteration; the compact banner uses CSS cropping and contains no overlaid text.

Body text and black headings use STIX Two Text, a serif family designed for scientific publishing, with Times New Roman / Times fallbacks. Navigation uses Mulish. Fonts are loaded from Google Fonts. Content and layout remain available when JavaScript or external fonts are unavailable.
