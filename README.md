# PHB Historical Data Batch Processor

Python script for processing the historical PHB inverter reports available in the dataset.

The script reads the files from a selected folder, consolidates the measurements into 15-minute intervals, and generates processed files in Excel and CSV formats.

## Features

- Processes reports with 1-minute sampling intervals;
- Organizes the measurements available in the files by inverter and timestamp;
- Converts active power from kilowatts to watts;
- Consolidates the measurements into 15-minute intervals;
- Calculates the energy corresponding to each interval;
- Indicates the number of active inverters;
- Converts timestamps from UTC-3 to UTC;
- Exports the results in Excel and CSV formats.

## Requirements

The following components are required to run the script:

- Python 3.10 or later;
- pandas;
- openpyxl;
- xlrd, if `.xls` files are used;
- Tkinter, used for folder selection.

## Installation

### 1. Install Python

Install Python 3.10 or a later version.

On Windows, select the following option during installation:

**Add Python to PATH**

After installation, open Command Prompt or PowerShell and check the installed version:

```bash
python --version
```

If the `python` command is not recognized on Windows, try:

```bash
py --version
```

On Linux or macOS, the command may be:

```bash
python3 --version
```

### 2. Download the script

Download the Python script provided with the project and save it in a folder.

Suggested structure:

```text
PHB_Historical_Data_Processor/
├── phb_historical_data_processor.py
└── README.md
```

The script may have a different name. If so, use the corresponding file name when running it from the terminal.

### 3. Install the libraries

Open a terminal in the folder where the script was saved.

Install the required libraries with:

```bash
python -m pip install pandas openpyxl xlrd
```

On Windows, if you use the `py` command, run:

```bash
py -m pip install pandas openpyxl xlrd
```

On Linux or macOS, you may need to use:

```bash
python3 -m pip install pandas openpyxl xlrd
```

`openpyxl` is used to read and create `.xlsx` files.

`xlrd` is used to read older `.xls` files. If the dataset contains only `.xlsx` files, installing `xlrd` is optional.

### 4. Check Tkinter

Tkinter is used by the script to open the folder selection windows.

Check whether it is available by running:

```bash
python -m tkinter
```

If a small window opens, Tkinter is installed correctly.

On Windows, Tkinter is normally included with the official Python installation.

On Ubuntu- or Debian-based Linux distributions, install it with:

```bash
sudo apt update
sudo apt install python3-tk
```

## Data Organization

The files to be processed must be organized into folders by year and month.

Example:

```text
data/
├── 2025/
│   ├── 01/
│   ├── 02/
│   ├── 03/
│   └── ...
└── 2026/
    ├── 01/
    ├── 02/
    ├── 03/
    └── ...
```

Each monthly folder must contain only the files corresponding to that month.

The script does not search through subfolders. Therefore, each monthly folder must be selected and processed individually.

For example, to process the files for March 2025, select:

```text
data/2025/03
```

Do not select only the year folder because the files inside the monthly folders will not be found automatically.

## Running the Script

Open a terminal in the folder where the script was saved.

Run the script with:

```bash
python phb_historical_data_processor.py
```

On Windows, you can also use:

```bash
py phb_historical_data_processor.py
```

On Linux or macOS, you may need to use:

```bash
python3 phb_historical_data_processor.py
```

After the script starts, two windows will open:

1. In the first window, select the monthly folder containing the files to be processed;
2. In the second window, select the folder where the results will be saved.

Processing progress and any errors will be displayed in the terminal.

To process another month, run the script again and select the corresponding monthly folder.

## Processed Files

The script searches for files with the following extensions:

- `.xlsx`;
- `.xls`.

The following files are ignored:

- Temporary Excel files beginning with `~$`;
- Files beginning with `TRATADO_`;
- Files beginning with `PROCESSED_`.

Only files located directly in the selected folder are processed.

## How the Script Works

For each file found, the script:

1. Reads the first worksheet;
2. Identifies the report date;
3. Locates the columns containing the timestamps;
4. Organizes the data by timestamp and inverter;
5. Converts active power from kW to W;
6. Groups each inverter's measurements into 15-minute intervals;
7. Consolidates the inverter values;
8. Calculates the energy corresponding to each interval;
9. Creates the UTC-3 and UTC timestamp columns;
10. Exports the results in Excel and CSV formats.

The script only reads and processes the selected files. The original files are not modified.

## Data Consolidation

The input reports use 1-minute sampling intervals.

First, the script calculates the average measurements for each inverter over 15-minute intervals.

After this grouping:

- Inverter currents are added together;
- Inverter power values are added together;
- Inverter temperature values are averaged;
- The number of active inverters is recorded.

An inverter is considered active when its power is greater than zero during the analyzed interval.

## Energy Calculation

The energy corresponding to each 15-minute interval is calculated as follows:

```text
Energy (kWh) = Power (W) × 0.25 ÷ 1000
```

The value `0.25` represents 15 minutes converted into hours:

```text
15 ÷ 60 = 0.25 hour
```

## Output Files

The script automatically creates two folders inside the selected destination folder:

```text
destination/
├── spreadsheets/
└── csv/
```

The `spreadsheets` folder stores the processed Excel files.

The `csv` folder stores the processed CSV files.

The generated files follow this naming convention:

```text
PROCESSED_IFES_SOLAR_PHB_YYYYMMDD.xlsx
PROCESSED_IFES_SOLAR_PHB_YYYYMMDD.csv
```

The `YYYYMMDD` section represents the date identified in the report.

Example:

```text
PROCESSED_IFES_SOLAR_PHB_20260115.xlsx
PROCESSED_IFES_SOLAR_PHB_20260115.csv
```

The Excel file contains a worksheet named:

```text
Combined Inverter Results
```

## Generated Columns

The processed files may contain the following columns:

| Column | Description |
|---|---|
| `UTC -3` | Local report date and time |
| `UTC` | Date and time converted to UTC |
| `Operating Mode` | Number of active inverters relative to the total number of inverters |
| `AC Current 1 (A)` | Consolidated phase A current |
| `AC Current 2 (A)` | Consolidated phase B current |
| `AC Current 3 (A)` | Consolidated phase C current |
| `Energy (kWh)` | Energy calculated for the 15-minute interval |
| `Power (W)` | Total active power |
| `Temperature (C)` | Average inverter temperature |

## Recommended Organization

The script, original data, and processed results can be organized as follows:

```text
project/
├── phb_historical_data_processor.py
├── README.md
├── data/
│   ├── 2025/
│   │   ├── 01/
│   │   ├── 02/
│   │   └── 03/
│   └── 2026/
│       ├── 01/
│       ├── 02/
│       └── 03/
└── processed/
    ├── 2025/
    │   ├── 01/
    │   ├── 02/
    │   └── 03/
    └── 2026/
        ├── 01/
        ├── 02/
        └── 03/
```

For example, when running the script for March 2025:

```text
Source folder: data/2025/03
Destination folder: processed/2025/03
```

The script will automatically create the `spreadsheets` and `csv` folders inside the destination folder:

```text
processed/
└── 2025/
    └── 03/
        ├── spreadsheets/
        └── csv/
```

## Troubleshooting

### The `python` command is not recognized

Check whether Python is installed and added to `PATH`.

On Windows, try:

```bash
py phb_historical_data_processor.py
```

### No files were found

Check whether:

- The correct monthly folder was selected;
- The files are located directly inside the selected folder;
- The files use the `.xls` or `.xlsx` extension;
- The file names do not begin with `TRATADO_` or `PROCESSED_`.

### The folder selection window did not open

Check whether Tkinter is installed:

```bash
python -m tkinter
```

### Error opening an `.xlsx` file

Install or update `openpyxl`:

```bash
python -m pip install --upgrade openpyxl
```

### Error opening an `.xls` file

Install or update `xlrd`:

```bash
python -m pip install --upgrade xlrd
```

### The output file was not created

Check whether:

- The destination folder allows files to be created;
- The output file is not open in Excel;
- The storage device has enough free space;
- The selected path is valid.

## Notes

- Files must be organized into folders by year and month;
- Each monthly folder must be processed separately;
- The script does not search through subfolders;
- Only the first worksheet of each spreadsheet is read;
- The original report structure must be preserved;
- The spreadsheets must remain closed during processing;
- Files with the same date produce the same output file name;
- An existing file with the same name may be overwritten;
- The original files are not modified.