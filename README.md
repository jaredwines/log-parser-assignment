# Log-Parser-Assignment

A Node.js command-line log parser that converts access logs into CSV records and enriches them with browser, device type, country, and state information using user-agent parsing and a local GeoLite2 City database.

## Repository Structure

| Source | Responsibility |
| --- | --- |
| [`log-parser.js`](log-parser.js) | Log parsing, IP geolocation, user-agent parsing, and CSV output |
| [`cli.js`](cli.js) | Command-line entry point |
| [`index.js`](index.js) | Additional command-line entry point |
| [`package.json`](package.json) | Package metadata, dependencies, and test command |
| [`test/`](test/) | Existing test sources and fixtures |
| `GeoLite2-City.mmdb` | Local geolocation database used by the parser |

## Installation

For a local checkout, use Node.js and npm to install the project's declared dependencies:

```sh
npm ci
```

The original package installation instructions are also retained:

```sh
npm install log-parser-assignment
```

The current npm publication and compatibility with modern Node.js versions have not been verified.

## Usage

From the repository root, run the CLI with paths to an input log and output CSV:

```sh
node cli.js /path/to/access.log /path/to/output.csv
```

For programmatic use from the repository root, import the module that actually exports the parser:

```javascript
const logParser = require('./log-parser');
logParser.parseLogFileToCSV(pathToLogFile, pathToCSVFile);
```

The original README used `require('log-parser-assignment')`. The current package manifest points to `index.js`, which executes CLI logic rather than exporting that function. The local module example above reflects the checked-in implementation.

## Command Line Usage

The package manifest declares a CLI entry point. The original global npm installation and invocation are:

```sh
npm install -g log-parser-assignment
log-parser-assignment /path/to/access.log /path/to/output.csv
```

The parser expects a particular access-log format and uses the bundled geolocation database. Malformed records, unsupported addresses, or missing database files may cause errors. Geolocation is approximate and depends on the database's age.

## Data Handling

Access logs and generated CSV files can contain personal information, including IP addresses. Handle these files appropriately, avoid publishing private logs or credentials, and review the applicable data and database licensing requirements before redistribution.

## Validation Status

The documented entry points, output fields, dependencies, and package configuration were reviewed against the repository sources. The declared test command is `npm test`. Installation, tests, npm publication, live geolocation accuracy, and runtime compatibility were not verified during this documentation review.
