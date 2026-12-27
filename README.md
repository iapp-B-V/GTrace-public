# GTrace tracks

The track database of GTrace, a data logger and iPhone and iPad app for track days with cars and motorbikes. The app downloads new versions from the [releases](https://github.com/iapp-B-V/GTrace-public/releases) of this repository.

## What a track contains

Each track is a plain-text `.gtrack` file with:

- the start/finish line and sector lines
- the centreline of the circuit
- the left and right edge of the track
- the corners
- heights, where available

The `EDGES` and `ELEVATION` lines in a file name the source of its edges and heights. Where the edges say `ESTIMATED`, the width is a default value and not a measurement.

The data can be wrong or out of date. Do not use it for navigation or safety.

## License

The track database is available under the [Open Database License (ODbL) 1.0](LICENSE). You may use, share and change it, also commercially. If you publish a changed version of the database, offer it under the ODbL too, and keep the credits in [CREDITS.md](CREDITS.md).

Rights in individual contents of the database are licensed under the [Database Contents License (DbCL) 1.0](https://opendatacommons.org/licenses/dbcl/1-0/), as far as we hold them.

The license covers the track data only. It does not cover the GTrace app, name and logo, or the [privacy policy](PRIVACY.md).

## Corrections and new tracks

Send a track from the GTrace app with "Submit to the track database", or email <info@gtrace.nl>.

GTrace is made by iapp B.V. and is not affiliated with the circuits named in the database.
