# Pyinstaller fix

Add hidden import to fix no module error.

```
--hidden-import="pkg_resources.py2_warn"
```