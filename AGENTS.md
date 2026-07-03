# test-cursor

## Cursor Cloud specific instructions

### Repository shape (non-obvious)
- The `main` branch currently contains only `README.md`. There is **no build system, package manager, or dependencies** to install — `python3` and `node` are already available in the environment, and nothing needs to be installed for development.
- The actual product lives on unmerged `cursor/define-newsbreak-media-account-opening-form-requirements-*` branches. It is a **single self-contained static HTML file** (`newsbreak_account_form.html`) — a Chinese-language "Newsbreak 媒体开户表单" (media account opening form) with all CSS/JS inline. There is no backend.

### Running / testing the product
- To run the static form, serve the directory containing the HTML file and open it in a browser, e.g. `python3 -m http.server 8000` then visit `http://localhost:8000/newsbreak_account_form.html`. Opening the file directly (`file://`) also works.
- Form submission is **mocked** on the client (the JS shows a native `alert()` success dialog and resets the form). There is no API call or server-side persistence, so no service/database is required to exercise it end to end.
- There are no automated tests, lint config, or build step. "Testing" means manually filling and submitting the form in a browser.
