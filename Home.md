# Welcome to the MPUTESTER wiki!

## The required version of python used is 3.12.x

```
| Package         | Versions Supported     | 3.8 | 3.9  | 3.10 | 3.11  | 3.12 | 3.13  |
|-----------------|------------------------|-----|------|------|-------|------|-------|
| Python          | 3.8–3.13               | ✅  | ✅  | ✅   | ✅   | ✅   | ✅   |
| Pandas=2.2.3    | 3.9–3.12               | ❌  | ✅  | ✅   | ✅   | ✅   | ❌   |
| NumPy=2.2.4     | 3.10–3.12              | ❌  | ❌  | ✅   | ✅   | ✅   | ❌   |
| openpyxl=3.1.x  | 3.6–3.13               | ✅  | ✅  | ✅   | ✅   | ✅   | ✅   |
| pycups=2.0.4    | 3.6–3.12               | ✅  | ✅  | ✅   | ✅   | ✅   | ❌   |
| qrcode=8.0      | 3.9–3.12               | ❌  | ✅  | ✅   | ✅   | ✅   | ❌   |
| PySide6=6.8.2.1 | 3.9–3.13               | ❌  | ✅  | ✅   | ✅   | ✅   | ✅   |
| PyQt5=5.15.11   | 3.8–3.13               | ✅  | ✅  | ✅   | ✅   | ✅   | ✅   |


├── MPUTESTER/
│   ├── __init__.py
│   ├── main.py                    # From app.py
│   ├── gui/                       # GUI, UI, resources
│   │   ├── __init__.py
│   │   ├── frontend.py
│   │   ├── v1.ui
│   │   ├── assets.qrc
│   │   ├── resources.py
│   │   └── assets/
│   ├── hardware/
│   │   ├── __init__.py
│   │   └── serial_handler.py      # from hardware.py
│   ├── database/
│   │   ├── __init__.py
│   │   ├── party_master.py
│   │   ├── result_master.py
│   │   └── unit_master.py
│   ├── certificates/
│   │   ├── __init__.py
│   │   └── generator.py
│   ├── qr/
│   │   ├── __init__.py
│   │   └── qr_generator.py
│   └── utils/
│       ├── __init__.py
│       ├── path_conf.py
│       ├── json_handler.py
│       ├── printer_config.py
│       └── uuid_gen.py
│
├── resources/
│   ├── certificate/
│   │   ├── Helvetica.ttf
│   │   └── certificate.png
│   ├── sql/
│   │   ├── dataabaseBlueprint.sql
│   │   ├── database.sql
│   │   ├── partyMaster.sql
│   │   └── unitMaster.sql
│   ├── excel/
│   │   ├── partyMaster.xlsx
│   │   └── unitMaster.xlsx
│   └── firmware/
│       └── MPU.ino
│
├── tests/
│   ├── __init__.py
│   ├── createDatabase.py
│   ├── hardwareTest.py
│   └── lastTCNumber.py
│
├── .gitignore
├── README.md
├── requirements.txt
├── MPUTester.spec
```