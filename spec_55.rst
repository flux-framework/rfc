.. github display
   GitHub is NOT the preferred viewer for this file. Please visit
   https://flux-framework.rtfd.io/projects/flux-rfc/en/latest/spec_55.html

:smartquotes: false

55/Job Shell GDB/MI Service
###########################

.. highlight:: c

.. default-domain:: c

This specification describes a service of a job shell plugin that attaches
the GNU debugger to the tasks of a running job and lets a remote tool control
it via Machine Interface (MI) commands.

.. list-table::
  :widths: 25 75

  * - **Name**
    - github.com/flux-framework/rfc/spec_55.rst
  * - **Editor**
    - Jim Garlick <garlick@llnl.gov>
  * - **State**
    - raw

Language
********

.. include:: common/language.rst

Related Standards
*****************

- :doc:`spec_6`
- :doc:`spec_12`
- :doc:`spec_20`
- :doc:`spec_22`
- :doc:`spec_34`
- :doc:`spec_39`
- :doc:`spec_41`
- :doc:`spec_50`

Background
**********

Parallel debuggers such as TotalView [#totalview]_ and Linaro DDT [#ddt]_,
and tools such as STAT [#stat]_, run a front end outside the job and a
daemon on each node of the job.  On Flux, the front end gets a table of the
hosts and pids of the job's tasks through the MPIR process acquisition
interface [#mpir]_, and its daemons are started on each node through the
job shell's remote execution service.  Each daemon attaches to the tasks
on its node with ptrace, and talks to the front end over a network of its
own.

The job shell already runs on each node of a job as the job user, knows
the pids of its tasks, and receives requests from tools through a service
that it registers with its broker.  It can take the place of the tool
daemons: it runs a debugger for each task on request, and a tool controls
them with Flux messages, with no process table, daemon launch, or network
of its own.  Like the daemons of STAT, the job shell can also combine
identical results, such as stacks, before they reach the tool.

This specification defines the communication protocol used between tools
and a job shell plugin that attaches GDB to tasks and uses its Machine
Interface (MI) protocol [#gdbmi]_ to control it.

Goals
*****

- Enable front end tool innovation that leverages Flux's overlay network
  and GDB's debugging capability.

- Bridge GDB/MI to Flux RPCs, each sent to one job shell.

- Let a front end tool obtain and track the state of tasks.

- Let a front end tool issue arbitrary GDB commands on a task or set of tasks.

- Let a front end tool obtain the stacks of tasks, with identical stacks
  combined by each job shell, so that results from many job shells can be
  combined in any order.

- Detach all targets before the job shell signals its tasks, so that a
  job can end while they are attached.

- Restrict debugger access to the job owner.

Terminology
***********

task rank
  The global rank of a task in the job.

job shell rank
  The rank of a job shell in the job, from 0 to N-1, where N is the number
  of job shells.

sender
  The origin of a request, as identified by the first source-address
  routing identity of the request, as described in :doc:`RFC 6 <spec_6>`.
  Requests that a client sends on one connection have the same sender.

target
  A task to which the job shell has attached a debugger.

session
  A :program:`gdbmi.attach` request that the job shell has accepted.  A
  sender MAY have more than one session.

owning session
  The session that controls a target.  Each target has exactly one owning
  session.

pending command
  A debugger command that the job shell has written to the debugger, and
  whose result record the debugger has not yet written.

Implementation
**************

Service
=======

Each job shell registers a job-specific service with its broker.  The
methods of this specification SHALL be offered under that service, with
the topic {service}.gdbmi.{method}, where {service} is the job-specific
service name and {method} is attach, command, backtrace, detach, or
disconnect.  This document names each method gdbmi.{method}.  By the rule
of :doc:`RFC 6 <spec_6>`, a disconnect for the other methods has the topic
{service}.gdbmi.disconnect.

A tool finds the job-specific service name and the location of each task
in the shell.init and shell.start events of the job's execution eventlog,
as defined in :doc:`RFC 50 <spec_50>`.

To use the service, a tool SHALL:

#. Watch the execution eventlog with the :program:`job-info.eventlog-watch`
   RPC of :doc:`RFC 41 <spec_41>`, until it gets the shell.init and
   shell.start events.  If the complete event is posted before shell.start,
   the job has no running tasks.

#. Find the job shell rank of each task from the :var:`taskmap` of the
   shell.start event, as described in :doc:`RFC 34 <spec_34>`.

#. Fetch the job's :doc:`RFC 20 <spec_20>` resource set R with the
   :program:`job-info.lookup` RPC of :doc:`RFC 41 <spec_41>`, with the key
   R and no flags.  Collect the execution targets of all R_lite entries,
   and sort them in ascending order.  Element :math:`i` of the sorted list
   is the broker rank of job shell rank :math:`i`.  The number of elements
   equals the :var:`size` key of the shell.init event.

#. Send each request to the broker rank of the job shell that runs the
   selected tasks.  A tool MAY select tasks that the job shell does not
   run, for example with all.  As described in `Task Selection`_, the job
   shell ignores them.

Errors
------

A request that fails as a whole SHALL receive an error response with one
of the following error numbers, unless it has the FLUX_MSGFLAG_NORESPONSE
flag.  The job shell SHALL NOT respond to a request that has this flag.
Failures that affect only some tasks are reported in the response, as
described in `Task Result Object`_.

EPERM
  The request is not authorized.  See `Authorization`_.

ENOSYS
  The method is not known.

EPROTO
  The payload is not a JSON object, a REQUIRED key is missing, a key has
  the wrong type, a key has a value that this specification does not
  allow, a :program:`gdbmi.attach` request does not have the
  FLUX_MSGFLAG_STREAMING flag, or a :program:`gdbmi.detach` request does
  not have the FLUX_MSGFLAG_NORESPONSE flag.

ENOENT
  A :program:`gdbmi.attach` request selects no tasks.  See `Task
  Selection`_.

ENODATA
  A :program:`gdbmi.attach` stream has ended normally.

A tool SHOULD treat any other error on a :program:`gdbmi.attach` stream,
such as EHOSTUNREACH, as the loss of the job shell.

Authorization
=============

The job shell SHALL service requests only when the job runs as the
instance owner of :doc:`RFC 12 <spec_12>`, that is, when the userid of the
job shell is that of the instance owner.  In that case only the instance
owner can reach the job shell's service, so the job shell does not check
the credentials of each request.

The job shell SHALL respond to every request with EPERM if it does not
service requests, except as described in `Errors`_.  It SHALL do this
before it checks the method or the payload.

.. note::
  A future version of this specification could let the job owner sign
  requests, as described in :doc:`RFC 39 <spec_39>`, so that the service
  can be used in a multi-user instance.  Until then, a user who wants to
  debug a job runs it in a Flux instance that the user owns.

Targets
=======

Target States
-------------

A task result SHALL report the state of a target with one of the following
values:

stopped
  The debugger is attached.  All threads of the task are stopped.

running
  The debugger is attached.  The task is running.

exited
  The task exited while the debugger was attached.  The debugger is still
  running, so the task is still a target, and the tool can read the
  :var:`reason` for the exit.

detached
  The task is not a target.

failed
  The debugger failed.  The task is not a target.

A target that becomes detached or failed SHALL stop being a target, and
its debugger SHALL exit.  A later :program:`gdbmi.attach` request starts a
new debugger, with no breakpoints or other state of the old one.

Ownership
---------

A session SHALL own each target that it attaches.  It SHALL own the target
until the target becomes detached or failed, including after the task
exits.

A sender MAY command and detach the targets of all of its sessions.  It
SHALL NOT command or detach other targets.  A :program:`gdbmi.command` or
:program:`gdbmi.backtrace` request that selects a task that is not a
target of a session of the sender SHALL fail for that task, with
:var:`error` set to "not attached".  A :program:`gdbmi.detach` request
SHALL ignore such a task.

Concurrency
-----------

The job shell SHALL run the commands of a target one at a time, in the
order it receives them.  A detach SHALL take effect after the commands
that the job shell received before it.

An attach of a task whose target is detaching SHALL wait until the target
is detached or failed, and then attach the task.  A detach of a target
with an attach in progress SHALL take effect when the attach completes.  A
detach of a target that is detaching SHALL be ignored.  Any other request
that selects a target with an attach or detach in progress SHALL fail for
that task, with :var:`error` set to "operation in progress".

Job Termination
---------------

Before the job shell sends its tasks a signal, it SHALL detach all targets,
unless the signal is SIGSTOP, SIGTSTP, SIGTTIN, SIGTTOU, SIGCONT, SIGCHLD,
SIGURG, or SIGWINCH.  Requests in progress SHALL complete as the targets
detach.  The detached result of each target SHALL have a :var:`reason`
that names the signal.

Requests in progress SHALL NOT delay the job shell from exiting when the
tasks are sent SIGKILL.  The job shell SHALL still try to detach all
targets before it exits.

Common Keys
===========

Task Selection
--------------

Each request except :program:`gdbmi.disconnect` SHALL have the following
key:

.. object:: ranks

  (*string*, REQUIRED) The task ranks to select, as the string all or an
  :doc:`RFC 22 <spec_22>` idset.  Any other value SHALL cause the request
  to fail with EPROTO.  The job shell SHALL select the members that are its
  tasks and have started, and SHALL ignore the other members.  A task that
  has exited is still selected.  The selection is fixed when the job shell
  receives the request.

Task Result Object
------------------

The response to :program:`gdbmi.command`, and the first response of
:program:`gdbmi.attach`, SHALL have exactly one task
result for each selected task, in any order, except as described for
:var:`combine` in `gdbmi.attach`_ and `gdbmi.command`_.  A failure for one
task SHALL NOT cause the request to fail.  A :program:`gdbmi.command`
request that selects no tasks SHALL receive an empty array.

.. object:: task result

  A task result SHALL be a JSON object with the following keys, and the
  additional keys of the method:

  .. object:: rank

    (*integer*, OPTIONAL) The task rank.  REQUIRED unless :var:`ranks` is
    present.

  .. object:: ranks

    (*string*, OPTIONAL) An :doc:`RFC 22 <spec_22>` idset of task ranks,
    in place of :var:`rank` in a combined result.  See :var:`combine` in
    `gdbmi.command`_.  A result SHALL have exactly one of :var:`rank` and
    :var:`ranks`.

  .. object:: state

    (*string*, REQUIRED) The state of the target.  See `Target States`_.
    If the task is not a target, the state SHALL be detached.  If the
    request failed for the task and the debugger did not fail, the state
    SHALL be detached, whatever the state of the target.

  .. object:: error

    (*string*, OPTIONAL) A human-readable description of why the request
    failed for the task.  If the state is failed, it describes why the
    debugger failed.  The job shell SHALL use the exact strings "not
    attached", "owned by another", and "operation in progress" in the cases
    that this specification gives.  Other strings are not specified.

  .. object:: reason

    (*string*, OPTIONAL) A human-readable description of why the target
    stopped or exited, for example "SIGSEGV in foo () at foo.c:42" or "exit
    code 3", or why the job shell detached it without a request, for
    example "tasks are being sent SIGTERM".  It SHALL be present only if
    the state is stopped, exited, or detached.  It SHALL be absent if the
    target stopped because it was attached or interrupted.

Methods
=======

gdbmi.attach
------------

The :program:`gdbmi.attach` streaming RPC opens a session, attaches a
debugger to the selected tasks, and stops them.  Then it reports changes in
the state of the session's targets.

The request SHALL have the FLUX_MSGFLAG_STREAMING flag, or else fail with
EPROTO.  If it selects no tasks, it SHALL fail with ENOENT.  Each request
opens a new session.

For each selected task that is not a target, the job shell SHALL start a
debugger, which attaches to the task and stops it.  The debugger reads the
symbols of the task's program and libraries as it attaches.  This can take
a long time for a large program, so a tool SHOULD allow for a delay before
the first response.

A selected task that is a target of another session, including another
session of the same sender, SHALL fail with :var:`error` set to "owned by
another".

.. object:: gdbmi.attach request

  The request SHALL consist of a JSON object with the following keys:

  .. object:: ranks

    (*string*, REQUIRED) The selected tasks.  See `Task Selection`_.

  .. object:: combine

    (*boolean*, OPTIONAL) If true, combine equal results in each response
    of the session.  The default is false.

.. object:: gdbmi.attach response

  The job shell SHALL send the first response when it has a result for each
  selected task.  The result of a task SHALL give the state of the task
  when its attach completes, or the error if it failed.

  The job shell SHALL send a later response when a target of the session
  becomes stopped, running, exited, detached, or failed.  It SHALL also
  send one when the debugger of a target writes text while no command is
  pending.  See `Debugger Output`_.

  If :var:`combine` is true, the job shell SHALL combine equal results of
  each response as described for :var:`combine` in `gdbmi.command`_.  It
  MAY delay a later response, to send several changes in one response.  A
  response can have more than one result for a target.  The results of a
  target SHALL be in the order of the changes they report, within a
  response and across responses.  The job shell SHALL send any results it
  is delaying before it responds to another request from the same sender,
  and before the stream ends.

  The stream SHALL end with ENODATA when the session owns no targets,
  unless the sender has disconnected.  This happens after the first
  response if the session attached no targets, and after its last target
  is detached or failed.  A tool ends a session with
  :program:`gdbmi.detach` or :program:`gdbmi.disconnect`.

  Each response SHALL consist of a JSON object with the following key:

  .. object:: results

    (*array*, REQUIRED) Task results.  See `Task Result Object`_.  The
    first response has one for each selected task.  A later response has
    one for the target that changed or that wrote text, with its current
    state, or with :var:`combine`, one or more.  A result in a later
    response MAY have the following additional key:

    .. object:: output

      (*string*, OPTIONAL) Text that the debugger wrote while no command
      was pending.  See `Debugger Output`_.

Example request:

.. code:: json

  {
    "ranks": "0-3"
  }

Example response:

.. code:: json

  {
    "results": [
      {"rank": 0, "state": "stopped"},
      {"rank": 1, "state": "detached", "error": "owned by another"}
    ]
  }

gdbmi.command
-------------

The :program:`gdbmi.command` RPC runs one debugger command on the selected
targets.

The job shell SHALL run the command on each selected target, and SHALL
respond when it has a result from each one.

If :var:`combine` is true, the job shell SHALL replace the task results
that are equal except for :var:`rank` with one result that has
:var:`ranks` in place of :var:`rank`.  :var:`ranks` SHALL be an idset of
the ranks of the replaced results.  A result that is not equal to any
other SHALL also have :var:`ranks` in place of :var:`rank`.  A tool MAY
combine the results of several job shells in the same way, in any order.

Two results are equal if they have the same keys with equal JSON values.

Combining keeps the size of the response in proportion to the number of
different results, not the number of tasks.

.. object:: gdbmi.command request

  The request SHALL consist of a JSON object with the following keys:

  .. object:: ranks

    (*string*, REQUIRED) The selected tasks.  See `Task Selection`_.

  .. object:: mi

    (*string*, REQUIRED) The command.  See `Commands`_.

  .. object:: combine

    (*boolean*, OPTIONAL) If true, combine equal results.  The default is
    false.

.. object:: gdbmi.command response

  The response SHALL consist of a JSON object with the following key:

  .. object:: results

    (*array*, REQUIRED) Task results.  See `Task Result Object`_.  If the
    debugger returned a result record, a result SHALL have the following
    additional keys, and SHALL NOT have :var:`error`.  An MI error is
    returned this way, with :var:`class` set to error.  :var:`error` is
    set only if the command could not be run.

    .. object:: class

      (*string*, REQUIRED) The class of the result record, for example
      done, running, or error.

    .. object:: result

      (*object*, REQUIRED) The results of the result record.  See
      `Result Conversion`_.

    .. object:: output

      (*string*, OPTIONAL) Text that the debugger wrote while the command
      was pending.  See `Debugger Output`_.

Example request:

.. code:: json

  {
    "ranks": "1",
    "mi": "-data-evaluate-expression 6*7"
  }

Example response:

.. code:: json

  {
    "results": [
      {
        "rank": 1,
        "state": "stopped",
        "class": "done",
        "result": {"value": "42"}
      }
    ]
  }

Example response with :var:`combine` true, for ranks 0-3:

.. code:: json

  {
    "results": [
      {
        "ranks": "0-2",
        "state": "stopped",
        "class": "done",
        "result": {"value": "42"}
      },
      {
        "ranks": "3",
        "state": "detached",
        "error": "not attached"
      }
    ]
  }

gdbmi.backtrace
---------------

The :program:`gdbmi.backtrace` RPC gets the stacks of the threads of the
selected targets.  The job shell combines identical stacks, so that the
size of the response depends on the number of different stacks, not on the
number of tasks.

For each selected target, the job shell SHALL list its threads with
-thread-info, then get the stack of each selected thread with
-stack-list-frames.  It SHALL respond when it has every stack.  A request
that selects no tasks SHALL receive an empty array.

.. object:: gdbmi.backtrace request

  The request SHALL consist of a JSON object with the following keys:

  .. object:: ranks

    (*string*, REQUIRED) The selected tasks.  See `Task Selection`_.

  .. object:: threads

    (*string*, OPTIONAL) The threads to select, as a list of items
    separated by commas.  Each item SHALL be an :doc:`RFC 22 <spec_22>`
    idset of GDB thread IDs without brackets, or a glob pattern that is
    matched against thread names as by fnmatch(3).  An item that is a
    valid idset SHALL be interpreted as an idset.  A thread with no name
    matches no pattern.  A thread SHALL be selected if any item matches
    it.  If the key is absent, all threads SHALL be selected.

    For example, 1 selects thread 1, worker* selects the threads whose
    names begin with worker, and 1,worker* selects both.

.. object:: gdbmi.backtrace response

  The response SHALL consist of a JSON object with the following key:

  .. object:: stacks

    (*array*, REQUIRED) Stack entries.  Each entry SHALL be a JSON object
    with the following keys.  An entry SHALL have either :var:`stack` or
    :var:`error`.

    .. object:: ranks

      (*string*, REQUIRED) An idset of the task ranks that the entry
      stands for.

    .. object:: stack

      (*array*, OPTIONAL) The frames of the stack, innermost first.  Each
      frame SHALL be an object.  It SHALL have the keys level, func, file,
      line, and from that are in the MI frame tuple, with the values of
      the tuple, and no other keys.

    .. object:: error

      (*string*, OPTIONAL) A human-readable description of why the stack
      could not be obtained.

    .. object:: threads

      (*string*, OPTIONAL) An idset of the GDB thread IDs that the entry
      stands for.  The job shell SHALL give one ID.  A tool that combines
      entries across thread IDs can give more.  REQUIRED if the entry is
      for one thread, whether it has :var:`stack` or :var:`error`.

    .. object:: name

      (*string*, OPTIONAL) The name of the thread.  It SHALL be present
      only if :var:`stack` is present, and no other thread of the task has
      the same name.

A selected task that is not a target of a session of the sender SHALL have
an entry with :var:`error` set to "not attached".  A task whose threads
could not be listed SHALL have an entry with :var:`error` set.  A thread
whose stack could not be obtained SHALL have an entry with :var:`error`
set.

The job shell SHALL combine entries that are equal except for their
:var:`ranks` and the :var:`line` keys of their frames.  The combined entry
SHALL have the union of their :var:`ranks`.  A frame of the combined entry
SHALL have a :var:`line` key only if all of the combined frames have the
same line.  A tool MAY combine the entries of responses from several job
shells in the same way, in any order.

Entries for threads with different IDs or names are not equal, so they
are not combined.  A tool that combines the stacks of a whole job MAY
combine them further, for example across thread IDs if every entry that
has a stack has a name.

Example request:

.. code:: json

  {
    "ranks": "0-1",
    "threads": "1"
  }

Example response:

.. code:: json

  {
    "stacks": [
      {
        "ranks": "0-1",
        "threads": "1",
        "name": "app",
        "stack": [
          {"level": "0", "func": "poll", "from": "/lib64/libc.so.6"},
          {"level": "1", "func": "main", "file": "app.c", "line": "42"}
        ]
      }
    ]
  }

gdbmi.detach
------------

The :program:`gdbmi.detach` RPC detaches the debugger from the selected
targets.

The tool SHALL set the FLUX_MSGFLAG_NORESPONSE message flag in the
request, and the job shell SHALL NOT respond to it.  A request without the
flag SHALL fail with EPROTO.

For each selected target, the job shell SHALL detach the debugger and let
the task run, then exit the debugger, as by -target-detach and -gdb-exit.
The stream of the owning session gets a task result for each target that
becomes detached or failed, and ends when the session owns no targets.

.. object:: gdbmi.detach request

  The request SHALL consist of a JSON object with the following key:

  .. object:: ranks

    (*string*, REQUIRED) The selected tasks.  See `Task Selection`_.

gdbmi.disconnect
----------------

The job shell SHALL implement the disconnect method of :doc:`RFC 6
<spec_6>`.  A tool does not send this request.  The broker sends it for a
client whose connection closes.

When it receives a disconnect message, the job shell SHALL end the
sender's sessions, and SHALL NOT respond to them again.  It SHALL detach
the targets of those sessions.  It SHALL NOT detach the targets of other
senders.  If an attach of the sender is in progress, the job shell SHALL
detach its targets when the attach completes.

Debugger
========

.. spelling:word-list::

   async
   bkpt
   BreakpointTable
   gdb
   nopass
   noprint
   nostop
   ufffd
   ufffdA

Requirements
------------

The job shell SHALL run GDB with MI version 3, in all-stop mode, with
asynchronous execution enabled, as by "set mi-async on".

The job shell SHALL configure GDB so that a task that has a pending SIGSTOP
can be continued, as by "handle SIGSTOP nostop noprint nopass".

MI Overview
-----------

This section is informative.

GDB reads one command per line, and writes output records.  A result
record (^) completes each command.  It has a class of done, running, error,
connected, or exit, and a list of results.  Stream records carry text: ~
for console output, @ for target output, and & for log output.
Asynchronous records report events: * for changes of execution state, +
for progress, and = for other notifications.

In all-stop mode with asynchronous execution, a command that resumes the
target, such as -exec-continue, completes at once with class running, and
acts on every thread.  When the target stops again, the job shell reports
the state and the stop reason on the :program:`gdbmi.attach` stream.

Commands
--------

The :var:`mi` key SHALL contain one MI command, or one CLI command, without
a token, on one line.  A request whose :var:`mi` contains a newline or
begins with a digit SHALL fail with EPROTO.

A tool SHALL NOT send -target-attach, -target-detach, -exec-run, or
-gdb-exit, or the CLI commands that do the same.  The job shell attaches
and detaches the debugger.  The job shell MAY pass these commands to the
debugger unchecked.  If a tool sends one, the state of the target is
undefined.

Result Conversion
-----------------

The job shell SHALL return the class of the result record as :var:`class`,
and its results as :var:`result`.  :var:`result` SHALL have one key for
each result in the record.  It SHALL be an empty object if the record has
no results.  If :var:`class` is error, :var:`result` has the key
:var:`msg`, and can have the key :var:`code`.

The job shell SHALL convert MI values to JSON as follows:

- A string SHALL become a string.  C escapes, including octal escapes,
  SHALL be decoded.  Each byte that is not part of a valid UTF-8 sequence
  SHALL be replaced with U+FFFD.

- A tuple SHALL become an object.  If a name repeats, the last value SHALL
  be used.

- A list of values SHALL become an array of values.

- A list of results SHALL become an array of objects with one key each.
  This keeps the order and the repeated names.

All MI values are strings, including numbers.  See `Test Vectors`_.

Debugger Output
---------------

GDB does not associate stream records with commands.  The job shell SHALL
return the text of console and log stream records, in the order GDB wrote
them, in the :var:`output` key of a task result, as follows:

- Text written while a command is pending SHALL be returned in that
  command's result.

- Text written while no command is pending SHALL be returned in a task
  result on the :program:`gdbmi.attach` stream of the target's owning
  session.

- Text written while a target is attaching or detaching MAY be discarded.

The job shell MAY combine the text of several records in one result, and
MAY truncate it.  It SHALL send text that was written before a change of
state before it reports the change.  It SHALL NOT return target stream
records or asynchronous records.

Common MI Commands
------------------

This section is informative.  The following MI commands are available in
GDB 9.1 and later, the first release with MI version 3, and meet the needs
of most tools.
Commands that act on a thread or a frame accept the --thread and --frame
options, which do not change the selected thread and frame of GDB.

.. list-table::
  :header-rows: 1
  :widths: 45 55

  * - command
    - response
  * - -thread-info
    - done, with threads, a list of the task's threads, and
      current-thread-id
  * - -stack-list-frames
    - done, with stack, a list of frame tuples, innermost first
  * - -stack-list-variables --simple-values
    - done, with variables, the arguments and locals of a frame
  * - -data-evaluate-expression EXPR
    - done, with value, the value of EXPR in a frame
  * - -break-insert LOCATION
    - done, with bkpt, a tuple that describes the new breakpoint
  * - -break-delete N
    - done
  * - -break-list
    - done, with BreakpointTable, whose body lists the breakpoints
  * - -data-read-memory-bytes ADDR COUNT
    - done, with memory, a list of blocks whose contents are hex digits
  * - -exec-continue
    - running; the next stop is reported on the attach stream
  * - -exec-next, -exec-step, -exec-finish
    - running; the stop that ends the step is reported on the attach
      stream
  * - -exec-interrupt
    - done; the stop is reported on the attach stream
  * - -interpreter-exec console CMD
    - done; the job shell returns the console output of CMD in
      :var:`output`

A command that fails completes with class error, and a :var:`msg` result
that describes the failure.

Test Vectors
************

Each result record SHALL be converted to the :var:`class` and
:var:`result` shown.

.. list-table::
  :header-rows: 1
  :widths: 50 15 35

  * - MI result record
    - class
    - result
  * - ^done
    - done
    - {}
  * - ^running
    - running
    - {}
  * - ^done,value="42"
    - done
    - {"value":"42"}
  * - ^done,bkpt={number="1",enabled="y"}
    - done
    - {"bkpt":{"number":"1","enabled":"y"}}
  * - ^done,groups=["i1","i2"]
    - done
    - {"groups":["i1","i2"]}
  * - ^done,stack=[frame={level="0"},frame={level="1"}]
    - done
    - {"stack":[{"frame":{"level":"0"}},{"frame":{"level":"1"}}]}
  * - ^done,a=[b="1",c={d="2"}]
    - done
    - {"a":[{"b":"1"},{"c":{"d":"2"}}]}
  * - ^done,threads=[]
    - done
    - {"threads":[]}
  * - ^done,a={}
    - done
    - {"a":{}}
  * - ^done,a=[[],["1"]]
    - done
    - {"a":[[],["1"]]}
  * - ^done,a={x="1",x="2"}
    - done
    - {"a":{"x":"2"}}
  * - ^done,value="a\\"b\\\\c\\n"
    - done
    - {"value":"a\\"b\\\\c\\n"}
  * - ^done,value="\\101"
    - done
    - {"value":"A"}
  * - ^done,value="\\303\\251"
    - done
    - {"value":"\\u00e9"}
  * - ^done,value="\\377"
    - done
    - {"value":"\\ufffd"}
  * - ^done,value="\\303\\101"
    - done
    - {"value":"\\ufffdA"}
  * - ^done,value="a\\tb"
    - done
    - {"value":"a\\tb"}
  * - | ^error,msg="Undefined MI command: foo",
      | code="undefined-command"
    - error
    - | {"msg":"Undefined MI command: foo",
      | "code":"undefined-command"}

References
**********

.. [#totalview] `TotalView Documentation <https://help.totalview.io/>`__, Perforce Software.

.. [#ddt] `Linaro DDT <https://docs.linaroforge.com/26.0/html/forge/ddt/index.html>`__, Linaro Forge documentation.

.. [#stat] `Stack Trace Analysis for Large Scale Debugging <https://www.paradyn.org/papers/Arnold06STAT.pdf>`__, D. C. Arnold et al, IPDPS, 2007.

.. [#mpir] `The MPIR Process Acquisition Interface <https://www.mpi-forum.org/docs/mpir-specification-03-01-2018.pdf>`__, MPI Forum, 2018.

.. [#gdbmi] `The GDB/MI Interface <https://sourceware.org/gdb/current/onlinedocs/gdb.html/GDB_002fMI.html>`__, Debugging with GDB, Free Software Foundation.
