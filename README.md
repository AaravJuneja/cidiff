# CiDiff

Compare CI build logs while accounting for lines that move or change. This fork of [labri-progress/cidiff](https://github.com/labri-progress/cidiff) adds a versioned JSON report and an OpenCode skill for base-versus-PR triage.

## Installation

### From source

Install JDK 27, then clone and build the fork. The launcher and JAR require Java 27 or newer.

```bash
git clone https://github.com/AaravJuneja/cidiff.git
cd cidiff
./gradlew build
```

The launcher is at `build/install/cidiff-shadow/bin/cidiff`. Run it directly or add its directory to `PATH`.

## Usage

The command line is defined as such:

```bash
cidiff LEFT_LOG_FILE RIGHT_LOG_FILE -o KEY VALUE -o KEY VALUE
```

With `LEFT_LOG_FILE` the path the original log file and `RIGHT_LOG_FILE` the path to the modified log file.

Options can be provided after these two mandatory arguments using the following syntax: `-o KEY VALUE`.

Available options are described when you run the program without any arguments

### JSON report for automation

```bash
cidiff base.log pr.log -o client JSON_V1
```

The command writes one JSON object to stdout:

```json
{"schema_version":1,"changes":[{"type":"DELETED","old_line":3,"new_line":null},{"type":"ADDED","old_line":null,"new_line":7}]}
```

Line numbers are 1-based positions in the original files, even when the parser skips blank lines. Each change appears once, and a missing side is `null`. Change types are `ADDED`, `DELETED`, `UPDATED`, `MOVED_UNCHANGED`, and `MOVED_UPDATED`. The report sorts by old line (or new line for additions), then by old line, new line, and type. Missing lines sort last when breaking ties.

A successful comparison exits with status 0 even when there are changes. Use structured test reports for test verdicts. If a comparison takes too long, strip timestamps and ANSI color codes without removing lines, then run `diff -a -U0` on the normalized logs as a faster fallback.

### OpenCode skill

The bundled [`cidiff` skill](.opencode/skills/cidiff/SKILL.md) uses `JSON_V1` to triage base-versus-PR CI failures and cite the original log lines. Mention `@cidiff` in OpenCode. To use it from other repositories, copy the `cidiff` skill directory into `~/.config/opencode/skills/` and put the fork's `cidiff` launcher on `PATH`.

# Citation

If you CiDiff in an academic work, we would love if you cite the following article:

```bibtex
@article{10.1145/3728966,
author = {Hubner, Nicolas and Falleri, Jean-R{\'e}my and Uricaru, Raluca and Degueule, Thomas and Durieux, Thomas},
title = {What Happened in This Pipeline? Diffing Build Logs with CiDiff},
year = {2025},
issue_date = {July 2025},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
volume = {2},
number = {ISSTA},
url = {https://doi.org/10.1145/3728966},
doi = {10.1145/3728966},
journal = {Proc. ACM Softw. Eng.},
month = jun,
articleno = {ISSTA089},
numpages = {22},
keywords = {Continuous integration, Build logs, Log differencing}
}
```

