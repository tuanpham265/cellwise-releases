<div align="center">

# Cellwise

**A free spreadsheet for Windows and Linux, built for people who work with data.**

Tables of millions of rows · SQL on any sheet · data quality checks · more than 550 functions

[**⬇ Download the latest version**](https://github.com/tuanpham265/cellwise-releases/releases/latest)
&nbsp;&nbsp;·&nbsp;&nbsp;
[Release notes](https://github.com/tuanpham265/cellwise-releases/releases)
&nbsp;&nbsp;·&nbsp;&nbsp;
[License agreement](EULA.txt)

![The Cellwise dashboard](images/01-dashboard.png)

</div>

Cellwise looks like a spreadsheet you already know — a grid, formulas, charts — but it is made for real data. Open an
`.xlsx`, `.csv`, `.parquet` or `.json` file and start working; save back to `.xlsx` or `.csv`. Its one rule is
**no hidden tools**: every command has a place where it shows, with a label and a description, and every command and
function can be found by search.

## Download

Open the [latest release](https://github.com/tuanpham265/cellwise-releases/releases/latest) and pick the file for your
system. Cellwise installs for your account only and needs no administrator rights.

### Windows

**`Cellwise-Setup-<version>.exe`** — for Windows 10 and 11. Download it and run it.

> This release is not yet signed with a paid certificate, so Windows SmartScreen may show "Windows protected your PC".
> Click **More info → Run anyway**.

### Linux

- **`Cellwise-<version>-x86_64.AppImage`** — runs on most Linux desktops. Make it runnable with `chmod +x`, then open
  it. Ubuntu 24.04 also needs `sudo apt install libfuse2t64`.
- **`cellwise_<version>_amd64.deb`** — for Debian and Ubuntu: `sudo apt install ./cellwise_<version>_amd64.deb`.

Once installed, Cellwise checks for new versions itself and offers to update.

## What it does

### Millions of rows, and SQL on any sheet

Open CSV, Parquet or JSON files of millions of rows as **data tables**, and query across your sheets and tables in
plain SQL. The query window sits under the sheet or at the right edge, and can be dragged over the whole grid.

![SQL over a sheet](images/06-sql.png)

### More than 550 functions, and dynamic arrays

Modern Excel functions work as they should — `GROUPBY`, `TAKE`, `BYROW`, `LAMBDA`, `LET` and the rest — with results
that spill into the cells beside them. There is symbolic math, linear algebra and number theory too.

![Dynamic arrays: GROUPBY, TAKE, BYROW with LAMBDA, LET](images/03-dynamic-arrays.png)

### Charts of every kind

Eleven kinds of chart — column, bar, line, area, pie, doughnut, scatter with a trend line, histogram, box plot,
heatmap, and a column-and-line combo — each one quiet and clean by default.

![Six kinds of chart on one sheet](images/12-chart-gallery.png)

### PivotTables

Summarize a table by rows and columns in a few clicks.

![A PivotTable of revenue by category and channel](images/05-pivottable.png)

### Data quality checks

Profile a column, add rules that catch its problems — duplicates, blanks, values outside a set — and see the rows that
break them marked on the sheet.

![Data Quality finds the problems in the data](images/07-data-quality.png)

### What-if and Goal Seek

Ask what price reaches a goal, and Cellwise finds it.

![Goal Seek finds the price change that reaches the goal](images/08-goal-seek.png)

### Help that understands what you mean

Press **F1** and describe what you want to do, in your own words. Cellwise finds the function or tool that fits.

![F1 help: search by what you want to do](images/09-help.png)

## Your files stay on your computer

Cellwise does not send your workbooks or their contents anywhere. It only reaches the internet when you ask it to: to
check for updates, or to load data, links or pictures from a web address you give it.

## License

Cellwise is free. By using it you accept its [license agreement](EULA.txt). The open-source software it builds on is
listed in `THIRD_PARTY_NOTICES.txt` in the installation folder.

Found a problem, or have an idea? Please [open an issue](https://github.com/tuanpham265/cellwise-releases/issues).
