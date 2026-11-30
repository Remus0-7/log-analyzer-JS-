# Log Analyzer

A simple Node.js script for reading and analyzing server log files. I built this project while learning JavaScript and Node.js fundamentals on my own.

## What It Does

- Reads a log file (defaults to `./access.log` or uses a file path passed from the terminal).
- Counts total rows and skips empty lines.
- Counts `404` and `200` occurrences.
- Counts requests per IP address using an object.
- Handles missing or unreadable files with `try...catch`.

## Usage

Run with the default `./access.log` file:

```bash
node analyzer.js
```

Run with a specific log file:

```bash
node analyzer.js server-v2.log
```
