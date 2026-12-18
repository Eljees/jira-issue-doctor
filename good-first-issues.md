# Good first issues

Seeded issues for new contributors. File each one on GitHub with
the `good first issue` and `help wanted` labels.

## 1. Add a second-file diff mode

Title: Add a diff mode comparing two issues exports

Description: Add a `--diff OLD.csv` flag that compares two
exports by issue key and reports issues added, issues
removed, and issues whose status, assignee, priority,
story points, or sprint changed since the old export. A
weekly backlog clean then answers "what got done, what
went stale, and what did the cleanup actually close"
without a spreadsheet VLOOKUP session. The normal audit
of the new file still runs.

Difficulty: Medium

Acceptance criteria: diffing the sample against the clean
file lists the added and removed issue keys; a status or
assignee change on a shared key is reported with old and
new values; JSON gains a `diff` block; running without
`--diff` is byte-identical to today; tests cover added,
removed, changed and unchanged.

## 2. Report hygiene by component and by sprint

Title: Break stale, overdue and unassigned counts down by component and sprint

Description: The summary counts issues by status, type,
and priority, and counts stale, overdue, and unassigned
issues overall, but not where they live, so one neglected
component or one overloaded sprint hides inside the
total. Report per component and per sprint: open issues,
stale, overdue, unassigned, and missing story points, in
the text and JSON reports. That is the table that decides
which component owner or sprint plan to fix first.

Difficulty: Easy

Acceptance criteria: a fixture with two components
reports the exact per-component counts; files without the
columns report exactly as before; JSON gains
`by_component_hygiene` and `by_sprint_hygiene` blocks only
when the columns exist; tests cover the two-component
fixture and the absent columns.

## 3. Accept a custom status mapping file

Title: Load open and done status names from a mapping file

Description: Statuses are classified by the words they
carry, which covers most workflows, but some teams use
names no word list can read, such as "Frobnicate" for
done or a local-language status. Add a `--status-map
FILE` flag reading a plain text file with one
`Status Name = open` or `Status Name = done` per line,
checked before the built-in word lists. No network
fetching: the file is local, like everything else in this
tool.

Difficulty: Easy

Acceptance criteria: a fixture with a mapped custom
status classifies it as mapped and the status-dependent
checks apply; a malformed line is reported with exit 2
and the line number; running without `--status-map` is
byte-identical to today; README and CHANGELOG note the
flag; tests cover the mapping, the override of a built-in
word, and the malformed line.

## 4. Warn on fields the export cannot support

Title: Flag column gaps that break common Jira reports

Description: The audit flags missing story points, due
dates, and descriptions one issue at a time, but not the
backlog-level consequence: a velocity chart built on
points missing for 40 percent of open stories, or a
release report where half the done issues have no fix
version. Add a backlog-level warning when a present
optional column is blank for at least a quarter of the
issues its report depends on, naming the column, the
blank share, and the report it undermines.

Difficulty: Medium

Acceptance criteria: a fixture with a quarter of open
stories missing points warns once at backlog level with
the exact share; a fully populated column stays quiet;
the three bundled samples report exactly as before unless
a sample crosses the threshold, in which case README
numbers are updated in the same change; tests cover the
threshold boundary and the absent-column case.
