# Pyinstaller fix

Add hidden import to fix no module error.

Add a path to additional hook files to collect all static files.

```
pyinstaller --add-data="templates;templates" --add-data="static;static" -F --hidden-import="pkg_resources.py2_warn" --hidden-import="xlrd" --hidden-import="openpyxl" --additional-hooks="." app.py
```

### Hook file

Name the file as hook-flask_admin.py, for example.

```Python
from PyInstaller.utils.hooks import collect_data_files
datas = collect_data_files('flask_admin')
```

### Fix folders not found when distribute as a single file

Add this code when building the app instance.

```Python
import os
import sys

if getattr(sys, 'frozen', False):
    template_folder = os.path.join(sys._MEIPASS, 'templates')
    static_folder = os.path.join(sys._MEIPASS, 'static')
    app = Flask(__name__, template_folder=template_folder, static_folder=static_folder)
else:
    app = Flask(__name__)
```

