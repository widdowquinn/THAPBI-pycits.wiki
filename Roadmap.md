- [Introduction](#introduction)
- [Versioning](#versioning)
  - [A single version number for the complete classifier](#a-single-version-number-for-the-complete-classifier)
  - [Semantic versioning](#semantic-versioning)
  - [Version definition](#version-definition)
- [Database creation](#database-creation)
  - [Overview](#overview)
- [Data entry/input](#data-entryinput)
  - [Sequence sources](#sequence-sources)
  - [Sequence labelling](#sequence-labelling)
- [Validation](#validation)
  - [Additional columns: taxon IDs](#additional-columns-taxon-ids)
  - [Additional columns: sequence](#additional-columns-sequence)
  - [Additional columns: clades](#additional-columns-clades)
- [`diff` for database input](#diff-for-database-input)
- [Building the database](#building-the-database)

# Introduction

Plans and guidelines for the project will be provided on this page

# Versioning

## A single version number for the complete classifier

We are designing a single tool for classification that comprises a reference database and the software to assign species identities to sequenced reads, on the basis of that database. The classification task is dependent on (and is affected by changes to) both the database and the software, so versioning will be applied collectively to both the database and the software: a single version number for the whole package.

## Semantic versioning

We will use Semantic Versioning 2.0.0, as defined at <https://semver.org/> for versioning this package/database.

We will follow semantic versioning guidelines for when to bump/update version numbers and text. Key points are reproduced below:

* Once a versioned package has been released, the contents of that version MUST NOT be modified. Any modifications MUST be released as a new version.
* Major version zero (0.y.z) is for initial development. Anything may change at any time. The public API should not be considered stable.
* Version 1.0.0 defines the public API. The way in which the version number is incremented after this release is dependent on this public API and how it changes.
* Patch version Z (x.y.Z | x > 0) MUST be incremented if only backwards compatible bug fixes are introduced. A bug fix is defined as an internal change that fixes incorrect behavior.
* Minor version Y (x.Y.z | x > 0) MUST be incremented if new, backwards compatible functionality is introduced to the public API. It MUST be incremented if any public API functionality is marked as deprecated. It MAY be incremented if substantial new functionality or improvements are introduced within the private code. It MAY include patch level changes. Patch version MUST be reset to 0 when minor version is incremented.
* Major version X (X.y.z | X > 0) MUST be incremented if any backwards incompatible changes are introduced to the public API. It MAY include minor and patch level changes. Patch and minor version MUST be reset to 0 when major version is incremented.

## Version definition

The version number will be maintained in the Python package's `__init__.py` file. This single version number will apply to both the database and the package.

# Database creation

## Overview

1. The user defines a set of sequences for incorporation into the database (e.g. GenBank accessions, locally-produced sequences) in a standardised tabular format (e.g. Excel spreadsheet). 
2. The table is *validated* to ensure correctness (can the sequences be acquired, do the species have a Clade assignment, is there an ITS1 sequence in the input sequence, etc.) and a new table generated from which am SQLite database in appropriate form can be produced, along with warning/error output to inform the user that input data needs attention or cannot be processed.
3. The validated table is used to produce a standalone SQLite database.

An example command sequence might be:

```
$ pycits validate -i mytable.xlsx --tree clades.nwk -o mytable.tab -l mytable_validate.log
$ pycits build_db -o mytable.tab -l mytable_build.log -o mytable.sqlite
```

# Data entry/input

This will be managed in part by people who are not familiar with plain text table entry, so we will accommodate creation of tabular data in Excel.

* Python has modules (`pyxl`, `pandas`, etc.) capable of processing Excel spreadsheets natively
* Excel is capable of exporting `.csv` and `.tab` plain text files

We have to define what columns of data are required, and what are acceptable values for each column.

## Sequence sources

We need to allow at least two sources of valid sequences:

* Publicly-available data from standard databases (e.g. GenBank). For such entries we need only the name of the resource and an accession number.
* Locally-produced data, where both the sequence and sequence identification are of local origin (i.e. not accessible in a public database). This is necessary to enable generation of custom databases that may be of temporary utility, and also to allow 'private' use of the package where groups have not yet shared their data in a public database.

This implies that we require two columns in the source table:

* `accession` or `identifier`: this may be, e.g. a GenBank/Ensembl/other accession, or a sequence ID from a FASTA file
* `source`: for a standard, online database this will be one of a restricted set of identifiers (e.g. `genbank`, `ensembl`), and for a local sequence file this will be the path to the file.

One route to processing this data could be (pseudocode):

```
- table <- parse_table()       # load input table
- seqdata <- dict()            # will hold parsed local files
- for accession, source in table:
      if source in list_of_external_sources:
          seq <- get_sequence_from_source(source, accession)
      else:
          if source not in seqdata and is_valid_path(source):
              seqdata[source] = load_sequence_dict(source)
          if source in seqdata:
              seq <- get_sequence_from_source(source, accession)
      if seq:
          do_something_with_seq()
      else:
          warn_or_raise_error()
```

where a local sequence dictionary is produced for each distinct local file in the input table, so that it need only be loaded into memory once, and can be addressed by sequence ID key.

## Sequence labelling

We expect each sequence to be unambiguously associated with an indicator of taxonomic identity. This may be a species/subspecies genus name, but is better as an NCBI taxonomy accession. We may need to provide interconversion between common name and taxonomic ID.

We do not expect all classifications in remote databases to be entirely correct or complete, and it may be that local classifications are preferred in any case. We therefore need to provide a `taxon` or `label` column.

The `taxon` column should be able to take a string (which we will convert to NCBI taxon ID) or an NCBI taxon ID. String comparisons may be ambiguous, so we will prefer taxon IDs.


# Validation

When we validate the input data described above, we wish to check the following and raise errors/warnings as appropriate. Errors should cause validation to fail, and warnings are to draw the user's attention to something that might need to be changed, or is inconsistent, but that does not imply the database cannot be built with that sequence.

* Is the accession available in the named source (**error** if it is not available)
* Does the sequence associated with the accession have a recognisable ITS1 region (**error** if it does not)
* Is the local sequence label/taxonomic ID consistent with the label available from the source? (**warning** if it is not)
* Can the taxonomic ID be obtained from the input `taxon` (**error** if it cannot)
* Can the taxonomic ID be assigned a clade according to the associated tree file? (**warning** if it cannot)

## Additional columns: taxon IDs

When the input data is defined, we expect that a `taxon` column is provided. We want to convert this where possible/necessary to an NCBI taxon ID - this will generate a new column called `local_taxonID` (we do not overwrite the input data).

It is possible that there is a difference between the locally-defined `taxon` and that for a remote source. The remote source's taxon ID will be obtained and placed in a column identified as `remote_taxonID`.

This will permit choices to be made when validating/constructing the database. If only one of the remote/local taxon IDs exists, this will be used for the database entry. If both exist, we will prefer the remote taxon ID by default, but this can be overridden with `--local` at the terminal. If neither exist, an **error** should be raised.

The final choice of taxon ID for each row will be provided in a new `db_taxonID` row.

## Additional columns: sequence

We need sequence information for the database. When a sequence is provided from a source, it is possible that:

1. only the ITS1 region is provided (**continue**)
2. not all the ITS1 region is provided (**error**)
3. more than just the ITS1 region is provided (**warning**, trim sequence and continue)
4. more than one ITS1 region is present (**error** or **warning**, split/trim sequence and continue)

To accommodate (3) and (4), we should permit and parse Stockholm format `accession/mm-nn` identifiers that define both the accession and the region of the sequence we are interested in.

We can also provide an HMM profile representative of the ITS1 region, and query each sequence to identify boundaries, to establish whether each individual sequence falls into class 1-4.

If a sequence is in (4), then we can either raise an error and force the user to intervene by selecting the region (default behaviour), or permit breaking the sequence into multiple ITS1 sequences (`--allow_multiple_ITS` option). 

In all cases, passing sequences will be placed in the `sequence` column.

## Additional columns: clades

We may wish to use the clade/subclade nomenclature popular in the literature. To do this, we can use an appropriate treefile (e.g. Newick) either obtained from the relevant MS or constructed locally, annotated with clade/subclade labels at the appropriate internal nodes, and NCBI taxon IDs at the appropriate leaf nodes. Construction of such a tree might require a new script/subcommand (e.g. `pycits label_tree`).

The tree file can be provided with the `pycits validate` command and a `-t` option (for example), and the preferred taxon ID used to identify the clade/subclade of the relevant sequence.


# `diff` for database input

If the user needs to edit a tabular file to accommodate/offset warnings or errors, then there would normally be no reproducible record of those changes.

We can provide a `--diff` argument that takes two filenames, and runs a local diff on the two tables to identify what has changed between them, and writes that out to a logfile, so the entire process is documented, e.g.:

```
pycits validate --diff1 mytable.tab --diff2 mytable_changed.tab -l mytable_diff.log
```

# Building the database

This should require a validated tabular input identifying the sequences and their classifications, and produce an SQLite output file.