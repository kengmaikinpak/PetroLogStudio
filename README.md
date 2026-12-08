# PetroLogStudio

A C# and .NET desktop application for streaming, conditioning, and visualizing petrophysical well log data (CWLS LAS 2.0 / 3.0) as industry-standard 3-track composite log plots.

## Key Features & Architecture

The solution is structured into a core processing engine and a WPF desktop client to separate parsing, data sanitization, and plotting logic from the presentation layer:

### 1. Core Engine (`src/PetroLogStudio`)
- **Streaming LAS Parser (`LasParser.cs`)**: Custom zero-dependency parser built with `StreamReader` and `ReadOnlySpan<char>` for low-allocation line processing. Supports LAS 2.0 and 3.0 headers, whitespace and comma delimiters (`DLM . Comma`), binary/control character filtering, incomplete trailing row recovery, and secondary data section detection (stopping after the primary logging run to prevent column misalignment).
- **Data Conditioning Pipeline (`Conditioning/DataConditioner.cs`)**: Normalizes curve mnemonics, sorts scrambled depth indices, and sanitizes sensor artifacts before rendering.
- **Composite Log Plotter (`Plotting/LogPlotter.cs`)**: Generates 1200x1600 PNG 3-track composite well logs using `ScottPlot.Multiplot`.
- **Fault-Isolated Batch Processor (`BatchProcessor.cs`)**: Iterates over all `*.las` files in a target directory with per-file exception isolation, real-time `IProgress` reporting, and Markdown summary generation (`batch_report.md`).

### 2. WPF Desktop Application (`src/PetroLogStudio.UI`)
- **Asynchronous Batch Execution**: Select any directory containing `.las` files and run the full parse, condition, and plot pipeline in the background (`Task.Run`) with a live progress bar.
- **Well Overview Card**: Displays well name, depth interval and step, sample row count, discovered curve mnemonics, and parse/conditioning status for the selected well.
- **Interactive Composite Plot Viewer**: Supports zoom slider/buttons, `Ctrl + Scroll` zooming, Fit Width, Fit Window, and 100% native resolution modes.
- **Diagnostic Report Tab**: Inspects per-well parser errors, parser notices, and step-by-step conditioning logs.

## Data Conditioning & Validation Pipeline

Real-world well log files frequently contain inconsistent mnemonics, unsorted depths, and tool artifacts. `DataConditioner` applies the following ordered stages:

1. **Curve Aliasing & Heuristic Resolution**: Maps vendor-specific mnemonics to standard keys (`DEPT`, `GR`, `RES`, `RHOB`, `NPHI`) using a curated alias dictionary, with a fallback heuristic that inspects curve mnemonics, units, and descriptions.
2. **Depth Normalization**: Detects non-monotonic or descending depth arrays and re-indexes all curves in ascending (shallow-to-deep) order.
3. **Null Value Handling**: Replaces LAS header null sentinels (such as `-999.25` or `-9999`) with `null` during parsing so missing intervals do not distort curve scales.
4. **Physical Bounds & Artifact Sanitization**:
   - **Resistivity (`RES`)**: Nullifies values below `0.2` ohm.m or `>= 40,000` ohm.m for safe logarithmic plotting.
   - **Bulk Density (`RHOB`)**: Enforces physical rock bounds (`1.0` to `2.95` g/cm3) to filter casing/steel readings and extreme tool noise.
   - **Gamma Ray (`GR`)**: Removes non-positive values (`<= 0`).
   - **Neutron Porosity (`NPHI`)**: Automatically detects decimal vs. percentage scale (via the 75th percentile) and filters values outside `-0.15` to `1.00` (or `-15` to `100` in percent).
   - **Flatline & Spike Filtering**: Removes frozen sensor runs (`>= 50` consecutive identical values on `RHOB` and `RES`), casing boundary edge spikes on `RHOB` adjacent to large null gaps, and isolated noise clusters (`< 3` continuous samples surrounded by nulls on `RES`, `RHOB`, and `NPHI`).

## Visualization Standards (3-Track Composite Log Plot)

Each well plot is rendered as a 3-column `ScottPlot.Multiplot` with a shared inverted depth Y-axis (shallow at top, deep at bottom):

- **Track 1 (Gamma Ray)**: Linear scale from `0` to `150` GAPI for lithology identification.
- **Track 2 (Resistivity)**: Logarithmic (`Log10`) scale from `0.2` to `2000` ohm.m with custom tick marks (`0.2`, `1`, `10`, `100`, `1k`, `2k`).
- **Track 3 (Density / Porosity)**: Dual-axis overlay pairing `RHOB` (red, `1.95` to `2.95` g/cm3 on the bottom axis) with `NPHI` (royal blue, inverted `0.45` to `-0.15` on the top axis) to highlight gas crossover zones. If a well declares `NPHI` in percentage units, values are automatically normalized to decimal scale, and casing intervals are synchronized with `RHOB` when both curves are present.

## Tech Stack & Prerequisites

- **Language & Runtime**: C#, .NET 10.0 (`net10.0` for `PetroLogStudio`; `net10.0-windows` with WPF enabled for `PetroLogStudio.UI`)
- **Visualization**: ScottPlot `5.1.59`
- **Prerequisites**:
  - [.NET 10.0 SDK](https://dotnet.microsoft.com/download)
  - Windows OS (required to build and run the WPF desktop UI)

## Quick Start Guide

### Run the WPF Desktop Application

From the repository root:

```bash
dotnet run --project src/PetroLogStudio.UI
```

1. Click **Select LAS Folder** and choose a directory containing `.las` files.
2. Monitor batch progress in the bottom-left status bar. Generated PNGs are saved under `output/plots/` in the application's runtime directory.
3. Select any well from the list to inspect its **Well Overview**, preview the **Composite Plot**, or review the **Diagnostic Report** tab.

### Run the Core Engine CLI

To run the standalone console entry point (which parses a sample file from `TestData` and writes a plot to `output_plots/`):

```bash
dotnet run --project src/PetroLogStudio
```

## Validation & Robustness

`BatchProcessor` isolates exceptions per file so malformed headers, binary/control characters, missing curves, or truncated trailing data rows are logged as diagnostics rather than terminating a batch run.

The engine was verified against a 203-well LAS dataset (`src/output_plot/batch_report.md`), completing all 203 files with 0 unhandled exceptions or fatal failures (`203/203` processed).
