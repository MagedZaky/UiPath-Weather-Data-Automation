# UiPath Weather Data Automation

A UiPath Studio project that searches Google for current temperatures in four Egyptian governorates and writes the extracted values to an Excel workbook.

## At a glance

| Item | Details |
|---|---|
| Entry point | `Main.xaml` |
| Locations | Alexandria, Cairo, Luxor, and Port Said |
| Output workbook | `Temp.xlsx` |
| Output worksheet | `Sheet 1` |
| Data source | Google Search weather results |

## Workflow structure

`Main.xaml` invokes one workflow for each location:

| Workflow | Location |
|---|---|
| `GetAlexandriaWeather.xaml` | Alexandria |
| `GetCairoWeather.xaml` | Cairo |
| `GetLuxorWeather.xaml` | Luxor |
| `GetPortSaidWeather.xaml` | Port Said |

Each child workflow opens Google, searches for the location's temperature, reads the value from the weather result, and writes it to the workbook. The child workflows return their values to the main workflow through UiPath arguments.

## Requirements

The project metadata lists these versions:

| Component | Version |
|---|---|
| UiPath Studio | 26.0.200.0 |
| UiPath.Excel.Activities | 3.6.0-preview |
| UiPath.System.Activities | 26.6.3 |
| UiPath.UIAutomation.Activities | 26.10.3 |

The workflow also requires internet access, Google Chrome, and the UiPath browser extension enabled in Chrome. Restore the project dependencies in Studio before running.

## Run locally

1. Clone or download this repository and open it in UiPath Studio using `project.json`.
2. Restore the listed packages and confirm the UiPath Chrome extension is enabled.
3. Keep `Temp.xlsx` in the project and confirm that it contains the expected `Sheet 1` worksheet.
4. Before running on another computer, update the workbook path in each of the four location workflows. The current XAML files use the original machine's absolute path:
   `C:\Users\maged\Documents\UiPath\Weather\Temp.xlsx`
5. Run `Main.xaml`, then inspect the temperature values in `Temp.xlsx`.

## Output

The workbook has one row for each location. The repository does not include fixed sample temperatures because the values are collected when the automation runs and can change.

| Governorate | Temperature |
|---|---|
| Alexandria | — |
| Cairo | — |
| Luxor | — |
| Port Said | — |

## Known limitations

- **Machine-specific workbook path:** each child workflow currently points to an absolute path on the original machine. Update all four paths before running elsewhere. A configurable path or a path relative to the project would make the workflow easier to move.
- **Web-page dependency:** Google may change its layout, selectors, language, or weather-result availability. Recheck the selectors if extraction stops working.
- **Live data:** temperatures reflect the search result at run time and are not a historical or forecast dataset.

No license file is currently included. Add a license if you want to state explicit reuse terms.