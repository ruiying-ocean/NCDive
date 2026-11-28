<p align="center">
  <img src="assets/icon.png" width="112" alt="NCDive icon: a magnifier over a stack of gridded arrays">
</p>

<h1 align="center">NCDive</h1>

<p align="center">A fast, lightweight desktop viewer for NetCDF files, inspired by NASA Panoply.<br>
Open a file, pick a variable, and see it as a map or a section in seconds.</p>

![NCDive interface with the air-temperature variable selected in the sidebar, time and projection selectors, colour controls, and a global temperature map.](docs/images/ncdive-interface.png)

## Gallery

Every figure below was exported by NCDive (**File → Export PNG…**) from the World Ocean Atlas 2018 annual climatology.

<table>
  <tr>
    <td width="50%"><img src="docs/images/woa-sst.png" alt="Global sea surface temperature map in Equal Earth projection with Viridis filled contours and coastlines."></td>
    <td width="50%"><img src="docs/images/woa-oxygen-section.png" alt="Latitude–depth section of dissolved oxygen along 24.5°W in the Atlantic, showing the low-oxygen zone off West Africa."></td>
  </tr>
  <tr>
    <td><b>Maps with filled contours.</b> Sea surface temperature, Equal Earth projection, Viridis, present-day coastlines.</td>
    <td><b>Vertical sections.</b> Dissolved oxygen through the Atlantic at 24.5°W, from the surface to 5500 m.</td>
  </tr>
  <tr>
    <td><img src="docs/images/woa-difference.png" alt="Mollweide map of surface minus 1000 m sea temperature with a blue–white–red palette centred on zero."></td>
    <td><img src="docs/images/woa-orca-nitrate.png" alt="Robinson map of surface nitrate on the curvilinear NEMO ORCA2 grid with a log-scale Cividis palette."></td>
  </tr>
  <tr>
    <td><b>Differences.</b> Surface minus 1000 m temperature, two slices of one file, Mollweide, Blue–white–red centred on zero.</td>
    <td><b>Curvilinear grids and log scales.</b> Surface nitrate on the NEMO ORCA2 grid, Robinson, Log₁₀ Cividis.</td>
  </tr>
</table>

## Features

- **Browse** NetCDF classic and NetCDF-4 files: searchable variables (including nested groups), dimensions, units and attributes. Open by drag and drop; files load in the background and are never modified.
- **Map** regular, unevenly spaced (cGENIE) and curvilinear (NEMO, CF) grids in Equal Earth, Equirectangular, Mollweide or Robinson, with optional coastlines.
- **Slice** through depth, height or pressure as latitude–depth or longitude–depth sections, with time and depth selectors. CF time units and calendars are decoded to dates.
- **Style** with Viridis, Plasma, Cividis or Blue–white–red; linear or Log₁₀ scales; cells or filled contours; adjustable colour limits.
- **Compare** two runs, variables or slices as *current − reference* on matching grids.
- **Inspect** exact cell values by pointing, or with keyboard row and column controls.
- **Mask** extra missing values that a file doesn't declare, on top of its fill values and valid range.
- **Export** figures as PNG or vector PDF, with units, slice coordinates, sources and missing-value notes.

See the [full guide](docs/guide.md) for supported conventions and limits.

## Download

**macOS (Apple Silicon):** download `NCDive-0.1.0-macos-arm64.zip` from [Releases](https://github.com/ruiying-ocean/NCDive/releases), unzip it, and move **NCDive.app** to Applications. The app is signed but not notarized, so on first launch macOS will ask you to allow it in **System Settings → Privacy & Security**.

Windows and Linux builds are not yet available; build from source below.

## Build from source

Requires [Rust](https://rust-lang.org/tools/install/), the NetCDF C library and PROJ 9.6 or newer. On macOS:

```sh
brew install netcdf proj pkg-config
cargo run --release -- samples/temperature.nc
```

Open your own file with **File → Open NetCDF file…**, or drag it into the window. Tested on macOS; Windows and Linux builds are not yet verified.

[Build and packaging](docs/guide.md#run) · [Development checks](docs/guide.md#check)

## License

MIT. See [LICENSE](LICENSE). Bundled fonts and colour maps keep their own licenses in [assets](assets).

Gallery data: [World Ocean Atlas 2018](https://www.ncei.noaa.gov/products/world-ocean-atlas), NOAA National Centers for Environmental Information, annual 1° climatologies of temperature, dissolved oxygen and nitrate; the nitrate map uses the same data regridded to NEMO ORCA2.
