# Beatrina Cite (BeCite)

Citations and a reference list in Google Docs, from your own library of references. A Chrome extension.

- Search Crossref, OpenAlex, Europe PMC and DataCite, or paste a DOI, an ISBN, a PubMed number or BibTeX.
- Cite at the cursor. Click a citation to add or remove references, or to add a page.
- Any journal's citation style: seven ship with the extension and about 10,000 more can be fetched by name.
- The reference list follows the text when you choose Update references.
- Your library stays in your browser, and can be synced to a file in your own Google Drive.

This repository holds the released versions only.

## Install

1. Download `Beatrina-Cite-<version>.zip` from the [newest release](https://github.com/mohsaqr/BeCite/releases/latest) and unzip it. You get a folder named **Beatrina Cite** and a guide, **Install Beatrina Cite.pdf**.
2. Move the **Beatrina Cite** folder to a place where it can stay, for example your Documents folder. Chrome runs the extension from this folder.
3. In Chrome, open `chrome://extensions` and turn on **Developer mode** (top right).
4. Press **Load unpacked** and choose the **Beatrina Cite** folder.
5. Open a Google Doc (reload one that was already open). **BeCite** is in the menu bar, after Help.

The guide in the zip has the same steps with a picture, and a first citation step by step.

## Update

Chrome does not update an extension that was loaded from a folder. BeCite looks once a day and tells you when a newer version is out: a line at the foot of the **BeCite** menu, and **About BeCite**, where **Download** fetches the new zip.

1. Unzip the new file.
2. Open the **Beatrina Cite** folder you installed from, delete everything inside it, and copy in everything from inside the new folder. The folder stays where it is, with the same name.
3. Open `chrome://extensions` and press the round reload arrow on the Beatrina Cite card.
4. Reload the Google Docs you have open.

Do not press **Remove** to update: it deletes the library kept in this browser. Your library and your documents are kept when you update as above.

## What the update check sends

One request to GitHub for the newest release of this repository. Nothing about you, your library or your documents.

## Licence

Carm License 1.4. Beatrina Cite carries citeproc-js (CPAL 1.0) and citation styles of the Citation Style Language project (CC BY-SA 3.0); `NOTICES.txt` in the extension's folder names them and their terms.
