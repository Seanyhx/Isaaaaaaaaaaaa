GitHub Pages website package

This is a multi-file version of your website. It keeps the original photos and audio as separate files.

HOW TO UPLOAD (no terminal commands):
1. Extract this ZIP file on your Mac.
2. Open your GitHub repository in a browser.
3. Choose Add file -> Upload files.
4. Drag the extracted folder's contents (index.html, memories/, tracks/, README.txt) into the upload area.
5. Commit the changes.

Keep this structure together at the repository root:
- index.html
- memories/ (68 original WebP photos)
- tracks/ (2 original M4A audio files)

The HTML uses relative resource paths, so it works under a GitHub Pages project URL as well as a user-site URL.
The WebP photos and M4A audio were copied without re-encoding. No image or audio quality was reduced.
The page uses the original photos for thumbnail previews too, avoiding missing thumbnail files.
