# LLM Workbench UI

Author: kongbai0123

Static UI prototypes for an LLM workbench interface. This repository contains several exported `.dc.html` versions plus a local runtime helper used to render the prototypes in a browser.

## Files

| File | Description |
| --- | --- |
| `LLM Workbench.dc.html` | Original LLM Workbench UI prototype |
| `LLM Workbench v2.dc.html` | Version 2 prototype |
| `LLM Workbench v3.dc.html` | Version 3 prototype |
| `LLM Workbench v4.dc.html` | Version 4 prototype |
| `support.js` | Runtime helper for loading React, ReactDOM, Babel, and rendering the `x-dc` prototype payload |

## Usage

Open any `.dc.html` file directly in a browser from this folder. The HTML files load `support.js` from the same directory, so keep the files together when moving or hosting the prototypes.

For local static hosting, run a simple web server from the project directory:

```powershell
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/
```

## Notes

- The `.dc.html` files are standalone UI prototype exports.
- `support.js` injects the required browser runtime dependencies when they are not already present.
- `.thumbnail` and source `.zip` files are intentionally ignored by Git.
