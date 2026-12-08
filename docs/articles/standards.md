# Standards and Best Practices

Aside from the stricter standards that are established and checked by
the package, there are many soft standards to try to align with as part
of building up a source project.

## New Project Decisions

When adding a new source project, these are some things to decide on
beforehand.

### How should the data be collected?

A given source of data may have multiple means of collection, such as a
static archive, an API which may have multiple endpoints (e.g., for
single observation versus bulk requests), or rendered web pages.

In these cases, you should use the means of collection that is most
efficiently served and that requires least post-processing. Generally,
this will mean preferring static archives (where you’re downloading
files directly) to bulk requests to single requests to extracting from a
web page. Often data that are presented on a web page are served either
from separate files or from an API; these should be looked for before
ever scraping data from the HTML.

Even if there is only one means of collection, you will need to decide
whether to automate collection or do it manually. Automating collection
is generally best, but if collection is infrequent (e.g., for sources
that only update yearly) or complicated (e.g., if data are inconsistent
and need to be checked and cleaned), it may not be worthwhile to
automate. In this case, the project should be marked as manual in its
`process.json` file.

``` text
{
  ...
  "scripts": [
    {
      ...
      "manual": true
    }
  ]
}
```

### How should the raw data be stored?

Only necessary data should be retained, and ideally, all data should be
stored in portable, compressed formats.

If the original data can be fully recreated from the standardized data,
it may not even be necessary to retain a separate raw copy.

If raw data are retained, their format should rarely be decided by the
format they happen to be in originally. At a minimum, original files can
likely be compressed if they are not already, but it may make sense to
further standardize or simplify the raw data, as long as long as this is
not destructive in relevant ways.

These are some questions you might ask when assessing a new source:

1.  Is a raw file needed? (i.e., Would a raw file be meaningfully
    distinct from its standard form?)
2.  Can any non-CSV or Parquet files be converted to CSV or Parquet?
3.  Can multiple small files be combined?
4.  Can any rows or columns be safely dropped?

After answering these questions, if any raw files are over 50 MB, these
can be split to make smaller files. Ideally, these would be split along
some meaningful dimension (such as time or location) such that they
could be stored as a Parquet dataset (e.g., in [Hive
partitions](https://duckdb.org/docs/2.0/data/partitioning/hive_partitioning#hive-partitioning)).

### Where does the project belong?

By default, new source projects can be added to the main collection
project, but it may make sense to put a source project in a new
repository.

There are two stricter reasons to make a new repository for a source
project:

1.  If the project is particularly large. Usually the raw data will be
    the biggest part of a project. If you are having to partition the
    raw data to store it, that might be a sign that it should be
    separate.
2.  If the project’s non-manual scripts take a long time to run. It may
    be worth looking into any script that takes more than 1 minute to
    run. The build time of the full collection project should stay under
    1 hour, so the limit on any sub-project will depend on how many
    projects there are and how long the others take.

Outside of those limitations, there could be several reasons to put a
project in its own repository:

- It adds new dependencies.
- It adds new resource files.
- It has a lot of custom code that only it uses.
- It runs on a different frequency than other projects.
- It is not used by any of the existing bundle projects.

In some cases, it may also make sense to make separate collection
projects that contain multiple source and bundle projects:

- If there are independent clusters of sub-projects. For instance, if
  you have a few source projects feeding into one bundle project, and a
  few other sources feeding into another, and there is no overlap
  between sources, these may make sense as two collection projects.
- If there are independent sets of dependencies or common resources. For
  instance, if multiple source projects use a special software package
  or pull from a source that requires authentication, and a new bundle
  project draws on only those source projects.
- If multiple projects run on a distinct frequency. For instance, if
  some projects are weekly, while others are daily, it might make sense
  to have separate daily and weekly collection projects.
- If there are distinct conceptual clusters. This likely also translates
  to distinct source to bundle project clusters, but it could make sense
  to make separate conceptual projects even if the same sources are
  being used in each project, as long as this doesn’t result in much
  duplicated code. Though if there is special source-specific code being
  used across projects, it might make sense to package it separately
  anyway.

The decision to make separate repositories is mostly a matter of
organization, so outside of the stricter reasons, you should think about
what might make things easier to maintain or use.

## Naming

There are a few general guidelines for naming files:

1.  Only use portable characters: Best to stick to `a-z0-9_-`, but
    certainly never use `:`.
2.  Keep names short: There is a total path length limit on Windows, so
    avoid long files names especially when deeply nested within
    directories. Avoid duplicating information in the path (e.g.,
    instead of `category/category_data.csv` use `category/data.csv`).
3.  Avoid new files: When a file represents the same thing (e.g., result
    of a download from a given source), it should keep the same name, as
    opposed to having dates or version numbers appended to the name. New
    versions of files should overwrite previous versions, potentially
    after being merged, deepening on the data source. Versions of files
    are retained in the git tree, rather than in separate files.

And there are similar considerations when naming variables:

1.  Best to stick to a limited set of characters (`a-z0-9_`).
2.  Keep lengths minimal, while still being identifiable – you should be
    able to tell what the variable means from the name, but complete
    information should be stored in the measure info entry. For
    instance, only include subset or value-related information if there
    are multiple variants (e.g., `value_count` and `value_percent`).
3.  Make names unique across source projects. This means including
    enough relevant source information. The source may implicitly
    include information about the value, so this should be kept out of
    the name, and only made explicit in the measure info.

## Compression

Almost any data files that can be compressed should be compressed.

The main reason not to compress a file is if it is meant for viewing,
rather than being read in.

Gzip is the most portable type of compression, and files that are
gzip-compressed can be read in from a URL, rather than needing to be
downloaded and read in separately. This makes gzip good for the standard
output files.

LZMA (xz) generally results in smaller files, so it may be best for raw
files.

Parquet files default to snappy compression, but can also use gzip. Gzip
generally results in smaller files, but is slightly less readily usable
in browsers, so it may be best to use snappy if files are meant for the
web, and use gzip otherwise.

The `vroom` package, among others, automatically compresses when
writing, and decompresses when reading, based on the file name:

``` r

data <- vroom::vroom("data.csv.xz")
vroom::vroom_write(data, "data.csv.xz", ",")
```

The some standard functions (like `read.csv`) now automatically
decompress, but do not automatically compress, so a connection must be
used when writing:

``` r

data <- read.csv("data.csv.xz")
write.csv(data, xzfile("data.csv.xz"), row.names = FALSE)
```

If a function doesn’t automatically handle compression extensions, but
does accept a connection, you can use the `gzfile` function across
compression types to read:

``` r

data <- arrow::read_csv_arrow(gzfile("data.csv.xz"))
```

## Scripts

All automated scripts must run within a fresh remote machine. Packages
used within the script should be available, depending on the project’s
`renv.lock` file being up to date (potentially updated with
`dcf_update_lock`). But no absolute file paths, and no relative local
paths outside of the project should be used.

Scripts are run separately in their own environment, so no information
will be passed between them. If you need to pass information between
scripts, write it to a file both scripts can access (that is within the
project).

### Regulating Runs

#### Within Scripts

Within scripts, you might want to make complete re-running depend on the
state of the original data (e.g., the date that data were last update).
The state you have available will depend on the source, but once you
have a state value, you can store it in the project’s file to refer to
between runs.

The most general state would be the hash of the raw files, so an
`ingest.R` file might look like this:

``` r

# calculate the raw state
raw_state <- as.list(tools::md5sum(list.files(
  "raw",
  recursive = TRUE,
  full.names = TRUE
)))

# read the project's process file
process <- dcf::dcf_process_record()

# process raw only if state has changed
if (!identical(process$raw_state, raw_state)) {

  # some code to read raw files and write standard files
  
  # write the new raw state to the project's process file
  process$raw_state <- raw_state
  dcf::dcf_process_record(updated = process)
}
```

This state value isn’t ideal since you would need to re-download files
to calculate it. Better to use some form of state ID provided from the
source (such as a file hash or update data).

#### Within Source Projects

In [source
projects](https://dissc-yale.github.io/dcf/reference/dcf_add_source.html),
the `process.json` has 2 fields that can be used to control when a
script is run:

- If `manual` is true, the script will be skipped when run from
  `dcf_built` – it will only run from `dcf_process`. This may be useful
  if the script depend on local resources or a manual process, so you
  only want it to run locally.
- If `frequency` is not 0, the script will only run every `frequency`
  days. This may be useful if your build process is run frequently, but
  you know a particular script will need to be run less frequently
  (e.g., if the data source only updates once a year).

### Checking Data

The ingestion or build scripts are ultimately responsible for producing
valid output files. Ideally, invalid outputs are caught somewhere in the
process, but where and how strictly this happens may depend on the type
of issue, how scripts are written, and the general workflow.

#### Weak Checks

The `dcf_check` function is run as part of the build process, and will
flag some data issues, which are included in later reports, but this is
late in the process, after data are already in place.

When you are first setting up an ingestion/build process, or if you are
making changes to one, you should run `dcf_process` and `dcf_check`
locally to ensure everything works at a baseline.

The issues flagged by `dcf_check` are very general, and are not strongly
enforced. If you are processing locally, and checking before pushing to
a remote repository, this can be a way to catch issues before changes
are made to the remote repository. Otherwise, this is a way to flag
issues for correction after changes have been made.

#### Strong Checks

It may be useful to make stronger demands of the data, such as in cases
where the data structure or value formats are liable to change from the
source. In cases like this, if you need to ensure the standardized or
distribution data stay consistent, scripts should be written in a way
that is sensitive to relevant changes such that they fail if breaking
changes are made.

This can be done explicitly, which can make it easier to see what went
wrong:

``` r

# check if the format is as expected
if (!all(grepl("^\\d{4}-\\d{2}-\\d{2}$", data$time))) {
  stop("time is not in the expected format")
}
```

Though it may also be possibly to handle some variation from the source.
For instance, this would accept alternate incoming formats but produce a
consistent output format:

``` r

# standardize time format
data$time <- format(
  as.Date(data$time, tryFormats = c("%Y-%m-%d", "%m/%d/%Y")),
  "%Y-%m-%d"
)
if (anyNA(data$time)) {
  stop("time has invalid values")
}
```

## Git Best Practices

### Takeaway Rules

#### 1. Review what is being committed before committing.

- Do not commit anything unless you know why it was added or changed,
  and you have reviewed its current state.
- It is generally best to push with every commit, but if multiple
  commits are being pushed, review all changes since the last push
  before pushing.

#### 2. Check everything affected by your changes before pushing.

- Ideally this would be done with a complete test.
- A complete test covers anything your changes or additions might
  affect.
- Complete tests are easier to define if your changes are narrow.

#### 3. Do not add to the main branch until it is necessary.

- The changes or additions made in branches should be thoroughly vetted
  before being merged.
- Vetting may involve both looking for errors and making broader design
  decisions (such as what to store and how).
- Ultimately, branches should generally be squash-merged, and only
  merged when the changes are needed.

### Commits

Commits in git are points in a file’s history that can be recovered, so
they should be meaningful. Commits are part of a broader hierarchy of
recording mechanisms:

1.  Input recording in software (to undo or redo every key press)
2.  Writing to disk (to close and reopen a file with the latest changes)
3.  Git commits (to switch between versions of a file)
4.  Git push (to backup remotely, and use the latest file between
    systems)
5.  Git branch (to keep file versions separate until they can be
    resolved)
6.  Main Git branch (to keep the latest stable version of files)
7.  Git tags / releases (to denote a large meaningful point in history)
8.  External archive (to preserve a particular point in history
    independently)

A commit is meaningful if anyone might want to revert to it
specifically, or associate the state of one file with that of another at
that point in history.

Some commits may be necessary but not very meaningful, such as if
something is overlooked in one commit, and immediately addressed in the
next commit. Ideally these would be avoided, and a checking and testing
process before commits can help with that.

### Branches

Branches are means of maintaining separate streams of work, which might
be useful when working incrementally, or when multiple people are
working on the same files.

Branches can vary in lifespan. The main branch represents the
longest-living stream, with other branches ranging from very short-lived
(e.g., if branches are being used mostly to coordinate work on the main
branch, but contain smaller changes), to longer-lived (e.g., if a larger
change is being built up in a branch, to be applied to the main branch
once completed), to living alongside the main branch (e.g., if a branch
is being used to maintain distinct states of the content, such as
development versus production versions).

What makes for meaningful commits might differ between a temporary and
main branch.

- Within a temporary branch, commits might represent work that is
  incomplete but needs to be preserved while the work is ongoing. These
  should generally be discarded when the branch is merged.
- Within the main branch, commits should be complete, and represent work
  that might be useful to revert to in the long term.

### Commit History

Commit histories generally serve two roles:

1.  To record changes such that issues can be traced, and changes can be
    reverted.
2.  To lock external uses of the repository content to a specific
    version.

These roles apply to both code and data, but for data in particular,
commit histories also work to more efficiently store multiple versions
of the same file.

Storing multiple versions of a file in a commit history is more
efficient than storing versions independently, but each version still
requires some storage.

When a repository is being used to store data, only necessary data
should be retained, and those should be stored as efficiently as
possible.
