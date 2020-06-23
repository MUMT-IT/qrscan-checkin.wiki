# Pyinstaller fix

Add hidden import to fix no module error.

Add a path to additional hook files to collect all static files.

```
pyinstaller --add-data="templates;templates" --add-data="static;static" -F --hidden-import="pkg_resources.py2_warn" --additional-hooks="." app.py
```