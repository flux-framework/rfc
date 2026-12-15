.. github display
   GitHub is NOT the preferred viewer for this file. Please visit
   https://flux-framework.rtfd.io/projects/flux-rfc/en/latest/spec_54.html

54/Command Line Option Discovery Protocol
#########################################

This specification describes a protocol that a program uses to get a
description of the options, arguments, and subcommands of a Flux command.
Shell tab completion is the main use.

.. list-table::
  :widths: 25 75

  * - **Name**
    - github.com/flux-framework/rfc/spec_54.rst
  * - **Editor**
    - Mark A. Grondona <mark.grondona@gmail.com>
  * - **State**
    - raw

Language
********

.. include:: common/language.rst

Related Standards
*****************

- :doc:`spec_19`

- `POSIX Utility Syntax Guidelines <https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap12.html#tag_12_02>`__

- `GNU Coding Standards: Standards for Command Line Interfaces <https://www.gnu.org/prep/standards/html_node/Command_002dLine-Interfaces.html>`__

Background
**********

Shell tab completion must know the options, arguments, and subcommands of
each command. Hand-written completion code repeats this information and
becomes incorrect when a command changes. With this protocol, the command
itself supplies the information, and one completion program serves all
commands.

Goals
*****

- Let a command describe its command line without side effects.
- Let a consumer read a command line correctly, including hidden options
  that take a value.
- Let a consumer find the candidate values for an option or argument
  from a short type description.
- Let new record kinds, fields, flags, and option kinds be added without
  a new version.

Terminology
***********

Flux command
  A builtin command of the ``flux`` front end, or an executable that the
  ``flux`` front end finds on its command search path. The search path is
  defined by the ``flux`` front end, not by this document.

producer
  A Flux command that implements this protocol.

consumer
  A program that runs a producer and reads its output.

parser level
  The ``flux`` front end, a command, or a subcommand: the part of a command
  line whose options one parser reads. ``flux CMD`` is one parser level.
  ``flux CMD SUB`` is the parser level below it.

probe
  One run of a parser level with the ``--_list_options`` option, done by a
  consumer.

description
  The output of a producer for one parser level.

record
  One line of a description.

field
  One part of a record. The first field of each record is the record kind.

option string
  One name of an option, with its leading dashes, for example ``-q`` or
  ``--queue``. A short option string is one dash and one character that is
  not a dash. A long option string is two dashes and one or more
  characters. An option string of another form, for example ``-nodes`` or
  ``+x``, is neither: this protocol does not describe it. The short form is
  that of the POSIX Utility Syntax Guidelines, by which ``-nodes`` is the
  group of short options ``-n -o -d -e -s``. The long form is the GNU
  convention.

value description
  A string that describes one value of an option or a positional argument,
  for example ``QUEUE,...`` or ``always|never|auto``. The `Type Grammar`_
  interprets it.

type name
  A word in a value description that names a set of values, for example
  ``QUEUE``.

hidden item
  An option or subcommand that the Flux command does not show in its help
  output.

Producer Requirements
*********************

When a consumer probes a parser level, as described in `Probes`_, the
producer MUST:

- Write the description of that parser level to standard output.
- Exit with status 0, without delay.

The producer MUST do this even if options or arguments that the parser
level requires are missing. This document does not define what a producer
does when ``--_list_options`` appears with other options or arguments.

The producer MUST NOT do anything else. Specifically, it MUST NOT
connect to a Flux broker, read standard input, write anything other than
the description to standard output, or change any state.

The option applies to the parser level where it appears.
``flux CMD SUB --_list_options`` describes ``SUB``, not ``CMD``.

The producer MUST NOT show ``--_list_options`` in its help output.

A producer MUST implement this protocol at each parser level below it,
except at a subcommand that has the ``noopts`` flag. A consumer that may
probe a command may also probe its subcommands.

Output Encoding
===============

The description MUST be encoded in UTF-8.

Each record MUST be one line, and MUST end with a newline character.

Fields MUST be separated by exactly one tab character.

Each record kind has a fixed number of fields in each revision of this
document. The producer MUST write exactly the number of fields that the
revision it implements defines.

The producer MUST write an empty field as a single ``-`` character.

The producer MUST replace each tab character, carriage return character,
and newline character in a field with one space character.

In this document, ``<TAB>`` represents one tab character.

Records
=======

This version defines six record kinds:

.. code-block:: none

  version<TAB>1
  usage<TAB>USAGE
  opt<TAB>NAMES<TAB>KIND<TAB>TYPE<TAB>FLAGS<TAB>HELP
  arg<TAB>TYPE<TAB>COUNT<TAB>FLAGS<TAB>HELP
  subcmd<TAB>NAME<TAB>FLAGS<TAB>HELP
  undescribed<TAB>NAME

The first record MUST be the ``version`` record. The ``arg`` records MUST
appear in the order of the positional arguments. Other records MAY appear
in any order.

In each record kind that has a ``FLAGS`` field, the field is ``-`` or a
comma-separated list of flags. In each record kind that has a ``HELP``
field, the field is the short help text of the item, or ``-``.

In each record kind that has a ``TYPE`` field, the field is the value
description of one value, or ``-``. It MUST NOT repeat the value to show a
count, as in ``JOBID [JOBID ...]``. The ``,...`` and ``...`` suffixes of
the `Type Grammar`_ are allowed.

``version``
-----------

The ``version`` record identifies the version of this protocol. Its
second field MUST be ``1``.

``usage``
---------

The ``usage`` record contains the usage string of the parser level, for
example ``[OPTIONS] JOBID...``. The record is OPTIONAL. A description MUST
NOT contain more than one ``usage`` record. The record is for display
only. A consumer MUST NOT use it to read a command line or to find
candidate values.

``opt``
-------

The producer MUST write ``opt`` records for all options of the parser level
that have a short or a long option string, including hidden options. The
producer MUST NOT write an ``opt`` record for ``--_list_options``. Each
option string MUST appear in at most one ``opt`` record.

NAMES
  The short and long option strings of the option, separated by one space,
  for example ``-q --queue``. This field MUST NOT be empty, and MUST NOT
  contain an option string of another form (see `undescribed`_).

KIND
  One of these values:

  ``noarg``
    The option takes no value.

  ``arg``
    The option requires a value.

  ``optarg``
    The option takes an optional value. The value can only be in the same
    word as the option string, for example ``--color=auto``, or ``-cVALUE``
    for a short option.

  ``optnext``
    The option takes an optional value. The value is in the same word, as
    for ``optarg``, or it is the next word if that word does not start
    with a dash or is the word ``-``.

  ``other``
    The option takes a value in a form that no other value of this field
    describes, for example a value of more than one word. The producer MUST
    write ``other`` for such an option.

  A later revision of this document MAY add values.

TYPE
  The value description of the option, or ``-``. If ``KIND`` is
  ``noarg``, the consumer MUST ignore this field. If the option accepts
  only a fixed set of two or more values, and each value matches
  ``^[A-Za-z0-9][A-Za-z0-9._-]*$``, the producer SHOULD write them as a
  ``|``-separated list. It SHOULD write a value that matches
  ``^[a-z0-9][a-z0-9._-]*$`` as it is, and put any other value in double
  quotes, for example ``always|never|auto`` or ``"CPX"|"TPX"|"SPX"``.

FLAGS
  This version defines one flag:

  ``hidden``
    The option is a hidden item.

HELP
  The help text of the option.

A hidden alias is an option string that the command accepts for a
visible option, but does not show in its help output. The producer MUST
NOT include hidden aliases in the ``NAMES`` field of the visible option.
The producer MUST write the hidden aliases in one or more other ``opt``
records. Each of these records MUST have the same ``KIND`` and ``TYPE`` as
the record of the visible option, and MUST have the ``hidden`` flag.

``arg``
-------

The producer MUST write one ``arg`` record for each positional argument of
the parser level. The producer MUST NOT write an ``arg`` record for the
word that selects a subcommand. If the producer does not know the
positional arguments of the parser level, it SHOULD write one ``arg``
record with the ``TYPE`` value ``-`` and the ``COUNT`` value ``many``.

TYPE
  The value description of the argument, or ``-``. If the argument
  accepts only a fixed set of two or more values, the producer SHOULD
  write them as for the ``TYPE`` field of an ``opt`` record.

COUNT
  One of these values:

  ``one``
    The argument occurs exactly one time.

  ``optional``
    The argument occurs zero or one time.

  ``many``
    The argument can occur more than one time. This value does not say
    if the argument is required.

FLAGS
  This version defines one flag:

  ``stopopts``
    The options end at the first word that this argument matches. That
    word and all later words are positional words. The producer MUST set
    this flag on the first ``arg`` record if the parser level stops reading
    options at the first positional word. It MUST set it on an argument
    that takes all remaining words, options included. If the ``TYPE`` of
    the argument is ``COMMAND``, the later words are the command line of
    that command.

HELP
  The help text of the argument.

``subcmd``
----------

The producer MUST write one ``subcmd`` record for each subcommand of the
parser level, including hidden subcommands. The producer MUST write one
``subcmd`` record with the ``hidden`` flag for each alias of a
subcommand. A probe of an alias describes the subcommand.

The description of the ``flux`` front end lists only its builtin
commands. A consumer finds the other Flux commands on the command search
path.

NAME
  The name of the subcommand.

FLAGS
  This version defines two flags:

  ``noopts``
    The subcommand does not parse options. A consumer MUST NOT probe it.

  ``hidden``
    The subcommand is a hidden item.

HELP
  The help text of the subcommand.

``undescribed``
---------------

The producer SHOULD write one ``undescribed`` record for each option string
of the parser level that is neither a short nor a long option string. The
record tells a program that checks descriptions that the command accepts an
option string that this protocol does not describe. An option string MUST
NOT appear in more than one ``undescribed`` record, or in both an
``undescribed`` record and an ``opt`` record.

NAME
  The option string, for example ``-nodes``.

A consumer MUST NOT use an ``undescribed`` record to read a command line,
and MUST NOT offer its option string as a candidate.

Consumer Requirements
*********************

Probes
======

To probe the parser level ``flux W1 ... Wn``, where ``W1`` is a command
and ``W2`` to ``Wn`` are subcommands, a consumer runs
``flux W1 ... Wn --_list_options``. The words ``W1`` to ``Wn`` MUST be only
the command and subcommand names, without options or arguments. To probe
the ``flux`` front end, a consumer runs ``flux --_list_options``. The
consumer SHOULD give the probe an empty standard input.

A consumer MUST NOT probe a Flux command unless it knows that the command
is a producer. A command that is not a producer can do its normal work
when it is run with ``--_list_options``. This document does not define how
a consumer knows. For example, a consumer can probe the commands of its
own project, and the commands that another project declares to be
producers in a way that the consumer defines.

A consumer MUST treat a probe as "no description" if the first line of
the output is not exactly ``version<TAB>1``. A consumer MUST NOT parse the
standard error output of a probe. A consumer MAY ignore the exit status
of a probe.

A consumer MAY decline to probe any Flux command, and MAY stop a probe
that does not finish in a short time.

A consumer MUST NOT run a Flux command with arguments other than a probe
to find candidate values, unless it knows that the command has no side
effects with those arguments.

Reading Records
===============

A consumer MUST ignore a record of a kind that it does not know.

A consumer MUST ignore fields beyond the fields that it knows.

A consumer MUST ignore a record that has fewer fields than this document
defines for its kind.

A consumer MUST ignore flags that it does not know.

A consumer MUST treat a field that contains only ``-`` as empty.

A consumer MUST use ``opt`` records of hidden options to read a command
line, the same as the records of visible options. A consumer SHOULD NOT
offer hidden items as candidates unless no visible item starts with the
partial word that the user typed.

Reading a Command Line
======================

A consumer reads the words after ``flux``, in order, starting at the
``flux`` front end, with these rules:

- The word ``--`` ends the options. All later words are positional words.
- A word ``--NAME=VALUE`` is the long option ``--NAME`` with the value
  ``VALUE``.
- A long option string of an ``arg`` option takes the next word as its
  value.
- A word that starts with one dash and is not a long option string is a
  group of short options. Each character after the dash is a short
  option. The first option of the group that takes a value takes the rest
  of the word as its value. If the rest of the word is empty, the option
  takes the next word if it is an ``arg`` option, or as ``optnext``
  allows.
- An ``optarg`` option never takes the next word.
- A consumer MUST stop reading the command line at an option whose
  ``KIND`` is ``other``, or is a value that it does not know.
- A consumer SHOULD read a word that starts with a dash, but does not
  match an option string, as an option that takes no value.
- The word ``-`` is a positional word.
- At the ``flux`` front end, the first positional word selects the
  command with that name: a builtin command, or a command on the command
  search path. The words after it belong to the parser level of the
  command. Options of the front end, and their values, can come before
  it.
- If the parser level has ``subcmd`` records, the first positional word
  selects the subcommand with that ``NAME``. The words after it belong to
  the parser level of the subcommand. Options of the upper parser level
  do not apply to them.
- Other positional words match the ``arg`` records in order. If the last
  ``arg`` record has the ``COUNT`` value ``many``, it also matches all
  later positional words. A ``many`` record that is not the last record
  matches one word.
- After a word that matches an ``arg`` record with the ``stopopts`` flag,
  all words are positional words.

A consumer is not required to read abbreviated long options.

A consumer has no description for the words after a subcommand that has
the ``noopts`` flag.

Forward Compatibility
=====================

A later revision of this document MAY add record kinds, flags, and
values of the ``KIND`` field. It MAY also add fields at the end of the
records defined here, except the ``version`` record. These changes do not
change the version. A new flag MUST be safe for a consumer to ignore.

A later revision MAY also give a meaning to alternatives that the
`Type Grammar`_ ignores, without a new version, since a consumer that
follows an earlier revision ignores them. Such an alternative MUST NOT
contain ``|``, and MUST NOT change how the other steps of the grammar
read the rest of the value description.

A new value for the ``COUNT`` field requires a new version.

Commands That Do Not Implement This Protocol
********************************************

A Flux command that does not implement this protocol SHOULD reject
``--_list_options`` as an unknown option and exit without delay and
without side effects, in case a consumer probes it by mistake. It MUST NOT
write ``version<TAB>1`` as the first line of its standard output.

Type Grammar
************

A consumer applies these steps to a ``TYPE`` field to get the candidate
values:

#. ``-`` means no type. There are no candidates.

#. If the first character is ``[`` and the last character is ``]``, or
   the first character is ``{`` and the last character is ``}``, remove
   the first and last characters.

#. If the string ends in ``,...``, remove that suffix. The value is a
   comma-separated list, and the consumer completes the text after the
   last comma. Otherwise, if the string ends in ``...``, remove that
   suffix.

#. Split the string on ``|`` into alternatives.

#. An alternative that matches ``^[A-Z][A-Z0-9_]*$`` is a type name.

#. An alternative that matches ``^[a-z0-9][a-z0-9._-]*$`` is a literal
   word, but only if step 4 gave two or more alternatives. One lowercase
   word alone, for example ``pattern`` or ``id``, is a placeholder, not a
   literal word.

#. An alternative that matches ``^"[A-Za-z0-9][A-Za-z0-9._-]*"$`` is a
   quoted word. The text between its quotes is a literal word, whatever
   its case, even if the quoted word is the only alternative.

#. The consumer ignores all other alternatives.

#. The candidates are the literal words, plus the values of each type
   name. A type name that the consumer does not know has no values.

A consumer MAY offer file names for an ``arg`` record whose ``TYPE`` is
``-``. Otherwise, it SHOULD NOT offer file names, unless a type name in
the ``TYPE`` field names a file path.

.. list-table::
  :header-rows: 1
  :widths: 40 60

  * - TYPE
    - Result
  * - ``QUEUE,...``
    - type name ``QUEUE``, comma-separated list
  * - ``[LEVEL]``
    - type name ``LEVEL``
  * - ``on|off``
    - literal words ``on`` and ``off``
  * - ``"CPX"|"TPX"|"SPX"``
    - literal words ``CPX``, ``TPX`` and ``SPX``
  * - ``PATH|system|security|imp``
    - type name ``PATH``, plus three literal words
  * - ``{IDSET|all}``
    - type name ``IDSET``, plus literal word ``all``
  * - ``PATH|"NONE"``
    - type name ``PATH``, plus literal word ``NONE``
  * - ``ATTR=VAL``, ``N[KMG]``, ``[SIG][@TIME]``
    - no candidates
  * - ``pattern``
    - no candidates

Reserved Type Names
*******************

A type name MUST have the same meaning in every Flux command that uses it.
A Flux command MUST NOT use a type name from this table for a value with
a different meaning.

.. list-table::
  :header-rows: 1
  :widths: 35 65

  * - Type names
    - Meaning
  * - ``JOBID``, ``JOBIDS``
    - A Flux job ID, as described in RFC 19.
  * - ``QUEUE``
    - The name of a Flux queue.
  * - ``USER``, ``USERNAME``
    - A user name.
  * - ``FILE``, ``FILENAME``, ``INFILE``, ``OUTFILE``, ``PATH``
    - A file path.
  * - ``DIR``, ``DIRECTORY``
    - A directory path.
  * - ``COMMAND``
    - A command name or an executable file.
  * - ``SIG``, ``SIGNAL``
    - A signal name or number.
  * - ``NAMESPACE``
    - A KVS namespace name.
  * - ``ATTR``
    - A broker attribute name.
  * - ``FORMAT``
    - The name of a predefined output format for a ``--format`` option.

The names in one row are synonyms. Each names one value. For example,
``JOBIDS`` is one job ID, the same as ``JOBID``. Other type names MAY be
used. This document does not define them.

This document defines the meaning of a type name, not the values that a
consumer offers for it. A consumer MAY offer a subset of the values. For
example, it can offer only the active jobs of the user for ``JOBID``.

Example
*******

This is the description of an imaginary ``flux demo`` command:

.. code-block:: none

  version<TAB>1
  usage<TAB>[OPTIONS] SUBCMD
  opt<TAB>-h --help<TAB>noarg<TAB>-<TAB>-<TAB>Display this message.
  opt<TAB>-q --queue<TAB>arg<TAB>QUEUE,...<TAB>-<TAB>Limit to queues
  opt<TAB>--color<TAB>optarg<TAB>always|never|auto<TAB>-<TAB>Colorize output
  opt<TAB>--colour<TAB>optarg<TAB>always|never|auto<TAB>hidden<TAB>-
  opt<TAB>--test-mode<TAB>arg<TAB>N<TAB>hidden<TAB>-
  subcmd<TAB>list<TAB>-<TAB>List things
  subcmd<TAB>ls<TAB>hidden<TAB>-
  subcmd<TAB>exec<TAB>noopts<TAB>Run a command
  subcmd<TAB>selftest<TAB>hidden<TAB>-

This is the description of its ``list`` subcommand, from
``flux demo list --_list_options``:

.. code-block:: none

  version<TAB>1
  usage<TAB>[OPTIONS] [JOBID...]
  opt<TAB>-h --help<TAB>noarg<TAB>-<TAB>-<TAB>Display this message.
  opt<TAB>-a --all<TAB>noarg<TAB>-<TAB>-<TAB>List all
  arg<TAB>JOBID<TAB>many<TAB>stopopts<TAB>-

In this example:

- ``--queue`` requires a value. The value is a comma-separated list of
  ``QUEUE`` values.
- ``--color`` takes an optional value. The candidates are the literal
  words ``always``, ``never``, and ``auto``. ``--colour`` is a hidden
  alias of ``--color``.
- ``--test-mode`` is a hidden option. It requires a value. ``N`` is not a
  reserved type name, so a consumer usually has no candidates for it.
- ``flux demo`` has no ``arg`` record. The word after its options selects
  a subcommand. ``ls`` is a hidden alias of ``list``.
- A consumer can probe ``flux demo list``. It does not probe
  ``flux demo exec``.
- In ``flux demo -q batch list -a``, ``batch`` is the value of ``-q``,
  ``list`` selects the subcommand, and ``-a`` is an option of ``list``.
- ``flux demo list`` takes a list of ``JOBID`` arguments. Its only ``arg``
  record has the ``COUNT`` value ``many``, so it matches all positional
  words. It has the ``stopopts`` flag, so in ``flux demo list f1 -a``,
  ``-a`` is a positional word.
