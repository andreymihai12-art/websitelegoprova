# Local copy of the site

This folder contains a static snapshot of the site. Use one of the methods below to serve it locally.

- Serve with Python 3 (recommended):

  Open PowerShell in the `www.lego.com` folder and run:

  ```powershell
  python -m http.server 8000
  ```

- Use the included PowerShell script (allows double-click or run from PowerShell):

  ```powershell
  powershell -ExecutionPolicy Bypass -File .\serve.ps1
  ```

- Or run the batch script on Windows:

  ```bat
  start.bat
  ```

Open http://localhost:8000 in your browser.
