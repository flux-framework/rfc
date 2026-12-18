.. github display
   GitHub is NOT the preferred viewer for this file. Please visit
   https://flux-framework.rtfd.io/projects/flux-rfc/en/latest/spec_56.html

56/Job Manager Journal
######################

The job manager journal is a streaming RPC that provides the job events
of all jobs in a single stream.

.. list-table::
  :widths: 25 75

  * - **Name**
    - github.com/flux-framework/rfc/spec_56.rst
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
- :doc:`spec_14`
- :doc:`spec_18`
- :doc:`spec_20`
- :doc:`spec_21`
- :doc:`spec_27`
- :doc:`spec_44`

Background
**********

Each job has an RFC 21 eventlog in the KVS. A service that tracks all
jobs, such as a job listing service, an accounting system, or a
simulator, would have to watch every job eventlog separately. The job
manager journal provides the events of all jobs in one stream, in the
order that the job manager processes them.

Some events are sent to the journal but are not committed to the job
eventlog in the KVS. A consumer of the journal receives those events,
which it would not see by watching the KVS.

Goals
*****

- Provide the events of all jobs to a consumer in one stream.

- Let a consumer get the events that occurred before it connected,
  then continue with current events without a gap.

- Provide the jobspec and R of a job, so that a consumer need not
  fetch them from the KVS.

- Let a consumer request only events with certain names.

- Allow multiple consumers, each with its own stream and filters.

Implementation
**************

journal request
===============

The ``job-manager.events-journal`` request SHALL have the
FLUX_MSGFLAG_STREAMING flag set, as described in RFC 6. If it does not,
the job manager SHALL respond with an EPROTO error.

The request payload SHALL be a JSON object with the following OPTIONAL
keys:

.. data:: full

  (*boolean*) If true, the backlog SHALL include inactive jobs.
  If false or missing, the backlog SHALL include only active jobs.

.. data:: allow

  (*object*) If set, only events whose names are keys of this object
  SHALL be sent. The values are ignored.

.. data:: deny

  (*object*) If set, events whose names are keys of this object SHALL NOT
  be sent. The values are ignored. This filter is applied after the
  allow filter.

If allow or deny is set but is not an object, the job
manager SHALL respond with an EPROTO error.

Only the instance owner MAY make this request.

Example:

.. code:: json

  {"full":true,"deny":{"memo":1}}

journal response
================

Each response SHALL have a JSON payload with the following keys:

.. data:: id

  (*integer*, REQUIRED) The job ID, or -1 for the sentinel described below.

.. data:: events
  :no-index:

  (*array*, REQUIRED) A list of RFC 18 events in object format.

.. data:: jobspec

  (*object*, OPTIONAL) The job's RFC 14 jobspec, with
  ``attributes.system.environment`` removed. See `Jobspec and R`_.

.. data:: R
  :no-index:

  (*object*, OPTIONAL) The job's RFC 20 resource set, with the
  ``scheduling`` key removed. See `Jobspec and R`_.

Backlog
-------

The job manager SHALL first send the backlog. The backlog consists of one
response for each job that the job manager holds in memory: active jobs,
and if full is true, inactive jobs that have not been purged.
The responses are not in a defined order.

In a backlog response, the events array SHALL contain the job's eventlog,
with events removed according to the allow and deny filters. It MAY be
empty, in which case the response SHALL still be sent, so that a consumer
can learn the IDs of all jobs. The response SHALL include the jobspec
if the job has one, and R if the job has one, regardless of the filters.

The backlog SHALL be followed by a sentinel response, with the ID set
to -1 and an empty events array. The sentinel SHALL be sent even if
the backlog is empty.

Current events
--------------

After the sentinel, the job manager SHALL send each event that passes
the allow and deny filters, in the order that it processes the events.
A response MAY contain more than one event for the same job.

Example of a sentinel followed by a validate event:

.. code:: json

  {"id":-1,"events":[]}

.. code:: json

  {"id":4011524161536,"events":[{"timestamp":1765930000.2,"name":"validate"}]}

Jobspec and R
-------------

After the sentinel, the jobspec SHALL be sent in the same response as the
submit event, and R in the same response as the alloc event. These are the
originals, as submitted and allocated, since no jobspec-update or
resource-update event can precede them.

In the backlog, the jobspec and R are the job manager's current copies,
with any jobspec-update and resource-update events in the job's eventlog
already applied.

A consumer that keeps the jobspec or R applies the jobspec-update and
resource-update events to it in order. In the backlog, some of those
events may already be reflected in the copy it received. For that reason,
the jobspec-update and resource-update events SHALL be idempotent: the
event context SHALL contain the complete new value of each key it names,
such that applying the event to a jobspec or R that already reflects it
has no effect.

Events
------

The events SHALL be defined by RFC 21 or by this document.

A consumer SHALL ignore events with names that it does not recognize.
This allows events to be added without breaking existing consumers.

Events MAY follow the clean event. RFC 21 defines the job as inactive
after clean and its KVS eventlog as read-only, but the journal MAY carry
later events about the job. A consumer SHALL NOT assume that clean is
the last event for a job. The journal does not indicate when the last
event for a job has been sent.

Journal-only events
^^^^^^^^^^^^^^^^^^^

Some events are sent to the journal without being committed to the job
eventlog in the KVS. The backlog does not include them, since it is built
from the eventlog. A consumer that connects after such an event was sent
does not receive it. Journal-only events SHALL therefore carry only
information that a consumer can afford to miss, such as a current value
that a later event refreshes.

The following events are journal-only:

invalidate
  Defined in RFC 21. The job did not pass validation. It is sent so that
  a consumer that received the submit event can discard the job.

memo
  Defined in RFC 21. It is journal-only when the memo request sets the
  volatile flag. Otherwise it is committed to the eventlog.

annotations
  Defined below. It is always journal-only.

Annotations Event
^^^^^^^^^^^^^^^^^

The job's annotations have changed. Annotations are scheduler-dependent
key-value pairs as described in RFC 27. They are set by the scheduler in
the alloc event and MAY be updated by the scheduler while the job awaits
resources, or by a jobtap plugin.

The context object SHALL contain the key ``annotations``. Its value SHALL
be the job's complete set of annotations after the change, or JSON
``null`` if all annotations have been removed. A consumer SHALL replace
any annotations it holds for the job with the new value.

Example:

.. code:: json

  {"timestamp":1765930001.5,"name":"annotations","context":{"annotations":{"sched.reason_pending":"insufficient resources"}}}

Cancellation
============

A ``job-manager.events-journal-cancel`` request MAY be sent to stop the
stream, as described in RFC 6. A consumer MAY also disconnect, which has
the same effect.

If the job manager is unloaded, it SHALL end each stream with an ENODATA
error response.

Limitations
***********

The journal is not persistent. The backlog contains only the jobs that the
job manager holds in memory. Events of jobs that were purged, and
journal-only events, are not available to a consumer that connects later.

The journal contains only job events. It does not report the return of
resources to the scheduler after a job becomes inactive, for example by
housekeeping. Because journal-only events are not in the backlog, they
are not suitable for a record that must be complete.
