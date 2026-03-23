# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

plotcli is a terminal plotting library for Python using Unicode Braille characters, block elements, or ASCII. It has zero dependencies and is designed for CLI workflows.

## Commands

```bash
# Run the CLI directly
python plotcli.py line -e "[x**2 for x in range(20)]"
python plotcli.py fn "sin(x)" 0 6.28

# Install globally with uv
uv tool install .

# Run without installing
uvx plotcli fn "sin(x)" 0 6.28

# Build distribution
uv build
```

## Architecture

Single-file architecture (`plotcli.py`) with these main components:

- **Canvas Classes** (lines 86-222): Three rendering backends
  - `BrailleCanvas`: High-resolution (2x4 dots per cell, 8x effective resolution)
  - `BlockCanvas`: Medium-resolution (half-block chars, 2x vertical resolution)
  - `AsciiCanvas`: Maximum compatibility (1x1, uses `*`)

- **Plot Class** (lines 283-520): Main plotting interface
  - Manages series data, axis bounds, rendering
  - Uses Bresenham's algorithm for line drawing
  - Auto-detects terminal size

- **Convenience Functions** (lines 525-599): `scatter()`, `line()`, `bar()`, `histogram()`, `density()`, `boxplot()`, `function_plot()`

- **Data Parsing** (lines 649-756): Handles piped data, CSV files, JSON, Python expressions

- **CLI** (lines 761-978): argparse-based interface with multiple data input methods

## Key Patterns

- Color handling uses ANSI escape codes via `colorize()` function
- All plots normalize data to pixel coordinates via `normalize()` function
- The `Plot` class supports multiple series with different types
- Boxplot uses `compute_boxplot_stats()` for IQR-based statistics
