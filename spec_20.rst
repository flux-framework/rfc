.. github display
   GitHub is NOT the preferred viewer for this file. Please visit
   https://flux-framework.rtfd.io/projects/flux-rfc/en/latest/spec_20.html

.. default-domain:: js

20/Resource Set Specification Version 1
#######################################

This specification defines the version 1 format of the resource-set
representation or *R* in short.

.. list-table::
  :widths: 25 75

  * - **Name**
    - github.com/flux-framework/rfc/spec_20.rst
  * - **Editor**
    - Jim Garlick <garlick@llnl.gov>
  * - **State**
    - raw

Language
********

.. include:: common/language.rst

Related Standards
*****************

- :doc:`spec_4`
- :doc:`spec_14`
- :doc:`spec_15`
- :doc:`spec_16`
- :doc:`spec_22`
- :doc:`spec_29`
- :doc:`spec_31`

Overview
********

This specification describes a JSON object *R* used to represents sets of
specific resources.  *R* is for representing concrete resources like "cores
2-5 of node 9".  It is distinct from the *jobspec* resources section (RFC 14)
which is for abstract resource requirements like "one node with four cores".

The following Flux subsystems must handle *R*:

resource module
  A Flux instance has a resource inventory which it obtains from configuration,
  through allocation from the enclosing instance, or via dynamic probing.
  The end result is expressed as *R*.  The resources in *R* are also monitored
  at the rank level for availability.

scheduler
  The scheduler obtains the resource inventory at initialization and fulfills
  job requests by allocating *R* subsets to them.  When jobs terminate their
  *R* subsets are returned to the scheduler and become available for
  fulfilling other job requests.

job manager
  The job manager tracks *R* so it can pass it to the scheduler and execution
  subsystems as the job transitions through job states.  In addition, *R* is
  made available to jobtap plugins which extend the job manager's function.
  Finally, when *R* is updated, for example to extend the duration of a
  running job, the job manager coordinates *R* updates across subsystems.

execution
  The job execution system uses *R* to determine where to launch Flux shells.

shell
  The job shell uses *R* to determine where to launch tasks.  Shell plugins
  may use *R* for various purposes such setting core and GPU affinity.

Design Goals
************

*R* is designed with the following goals:

-  Identify the specific resources where a job's tasks are to be launched.

-  Identify the specific resources managed by a Flux instance.

-  Be suitable for inclusion in a job's post-mortem record, and useful for
   answering forensic questions like "did my job run on the node that failed?".

-  Handle nodes, cores, and GPUs simply to ease the initial Flux implementation.

-  Allow schedulers to add proprietary enhancements that are ignored by
   the rest of Flux.

-  Don't explode in size on large clusters/jobs.

-  Handle resource properties as described in RFC 31

-  Build towards the general resource model of RFC 4.

Implementation
**************

.. note::

  In Flux documentation, the terms "node rank" and "execution target" are
  sometimes used interchangeably to refer to the Flux broker rank used to
  launch tasks on a given resource set.  When Flux launches a new Flux
  instance on a subset of resources, the new broker ranks do not match those
  of the the enclosing instance and the inherited *R* must be re-ranked
  before it can be brought into inventory.  Therefore, to avoid implying
  that a node rank uniquely identifies a physical node across instances,
  execution target is preferred in this document.

R Format
========

*R* SHALL be defined as a JSON dictionary with the following keys:

.. data:: version

  (*integer*, REQUIRED) The *R* specification version.

  For this specification the value is always 1.

.. data:: execution

  (*dictionary*, REQUIRED) The resource set.  It SHALL have following keys:

  .. data:: R_lite

    (*array of dictionary*, REQUIRED) A list that identifies one or more
    execution targets and the specific cores and GPUs they control.
    The list entries need not appear in any particular order.  An execution
    target MUST NOT appear in more than one entry. Each entry SHALL have the
    following keys:

    .. data:: rank

      (*string*, REQUIRED) An RFC 22 idset representing one or more execution
      targets.

    .. data:: children

      (*dictionary*, REQUIRED) The specific resources controlled by the
      execution targets in :data:`rank`.  It SHALL have the following keys:

      .. data:: core

        (*string*, REQUIRED) An RFC 22 idset representing one or more
	logical CPU cores IDs.

      .. data:: gpu

        (*string*, OPTIONAL) An RFC 22 idset representing one or more
	logical GPU IDs.

    .. data:: slots

      (*array of dictionary*, OPTIONAL) The task slot groups assigned by the
      scheduler to each execution target in :data:`rank`. If :data:`rank`
      has more than one execution target, each execution target has all of
      the groups. The list MAY be empty for execution targets with no task
      slots, e.g. targets with only resources that tasks do not use, or
      targets allocated to the job on which no task runs. Each group SHALL
      have the following keys:

      .. data:: label

        (*string*, REQUIRED) The ``slot`` of the jobspec task (RFC 14) that
        runs in the group. It SHALL equal the ``slot`` of exactly one jobspec
        task. For example, if a jobspec offers alternative task slots, each
        named by its own task, the scheduler labels each group with the
        ``slot`` of the task whose alternative it chose.

      .. data:: count

        (*integer*, REQUIRED) The number of task slots in the group on each
        execution target in :data:`rank`, not the total over all execution
        targets. It MUST be greater than ``0``.

      Remaining keys SHALL be resource types from :data:`children`, each an
      RFC 22 idset of the resources of that type in the group on each
      execution target. A group SHOULD have the ``core`` key, since a task
      needs a core to run. An execution system MAY reject a group without
      the ``core`` key.

      More than one group MAY have the same label. The resources of a group
      SHALL be in :data:`children`. A resource SHALL NOT be in more than one
      group. The task slots of a group have the same shape, so :data:`count`
      MUST divide the number of resources of each type in the group. For
      example, a group with :data:`count` ``2``, cores 0-7, and gpus 0-1 has
      two task slots, each with 4 cores and 1 GPU.

      Only task slots are listed, i.e. slots that a jobspec task names. A
      slot that encloses task slots and that no task names is not listed,
      so its resources are those of its task slots and of no group. Since
      tasks do not span execution targets, a task slot SHALL NOT span
      execution targets, and a jobspec task slot that does cannot be listed.

      The execution system SHALL associate each task with a group, e.g. to
      select the command of the task by its label. The execution system MAY
      bind tasks to separate resources, e.g. depending on its configuration.
      If it does, it SHALL bind each task within the resources of its group,
      and MAY divide the resources of a group among its task slots, e.g.
      using the node topology. A scheduler that chooses the resources of
      each task slot MAY list one group per task slot, so that its choice is
      used when tasks are bound to separate resources.

      If :data:`slots` is present, the execution system SHOULD use only the
      resources in groups. A scheduler that lists only some resources of
      :data:`children` in groups thus limits the resources that tasks use.
      :data:`slots` SHALL NOT alter the resource set allocated to the job,
      which is described by :data:`children`.

      If there are more tasks than task slots, tasks SHALL share task slots.

      The order of groups has no meaning.

      If :data:`slots` is present in one :data:`R_lite` entry, it MUST be
      present in every entry. If :data:`nslots` is also present, the sum
      over all :data:`R_lite` entries of :data:`count` times the number of
      execution targets in :data:`rank` MUST equal :data:`nslots`.
      Components that use *R* only for resource accounting or set operations
      MAY drop :data:`slots`, but SHALL drop it from every entry.

      The scheduler MUST include :data:`slots` if the jobspec has more than
      one task slot label, and MAY omit it otherwise. If :data:`slots` is
      not present, the execution system SHALL determine task placement from
      the jobspec and :data:`nslots`.

  .. data:: nodelist

    (*array of string*, REQUIRED) A list of hostnames corresponding
    to the execution targets in :data:`R_lite`.

    Each entry SHALL be either a single hostname or an RFC 29 hostlist.

    The order of hostnames MUST correspond to the sorted list of execution
    targets ranks in :data:`R_lite` so that they can be mapped one to one.
    However, the number of entries in each array need not be
    the same.  For example, :data:`nodelist` MAY contain one hostlist entry
    for all the execution targets spread over multiple :data:`R_lite` entries.

  .. data:: nslots

    (*integer*, OPTIONAL) The total number of task slots in an allocation
    from the scheduler, i.e. slots that a jobspec task names (RFC 14). Slots
    that enclose task slots and that no task names are not counted.

    This will not be present if R is not such an allocation, e.g. for an
    instance resource inventory. A conforming scheduler SHALL include this in
    its allocations and if present it MUST be greater than ``0``.

  .. data:: properties

    (*dictionary of string*, OPTIONAL) Each key
    maps a single property name to a RFC 22 idset string. The idset string
    SHALL represent a set of execution targets. A given target MAY appear in
    multiple property mappings. Property names SHALL be valid UTF-8, and MUST
    NOT contain the following illegal characters::

      ! & ' " ^ ` | ( )

    Additionally, the ``@`` character is reserved for scheduler specific
    property use. In this case, the literal property SHALL still apply
    to the defined execution target ranks, but the scheduler MAY use the
    suffix after ``@`` to apply the property to children resources of the
    execution target or for another scheduler specific purpose. For example,
    the property ``amd-mi50@gpu`` SHALL apply to the defined execution
    target ranks, but a scheduler MAY use the ``gpu`` suffix to perform
    scheduling optimization for gpus of the corresponding ranks. This MAY
    result in both ``amd-mi50@gpu`` and ``amd-mi50`` being valid properties
    for resources in the instance.

    A leading ``+`` character marks an *instance-local* property: one that
    describes the containing instance rather than an attribute of the
    hardware, for example a property derived from queue membership. The
    literal property SHALL apply to the defined execution target ranks as
    usual. Because instance-local properties describe the instance and not
    the resources themselves, a scheduler SHALL omit them from the *R* it
    generates to allocate resources to a job. Other components that
    generate an *R* subset MAY likewise omit them.

    A key of the form *NAME=VALUE* assigns *VALUE* to property *NAME* on
    the listed targets, where *NAME* is the portion of the key before the
    first ``=``.  *NAME* and *VALUE* SHALL NOT be empty, and the illegal
    characters listed above SHALL NOT appear in *VALUE*.  It SHALL be an
    error to specify more than one value for a property on the same
    execution target.  The ``@`` and ``+`` conventions apply to *NAME*, so
    ``@`` precedes ``=``, e.g. ``tdp_power@gpu=300``.  A *VALUE* that
    conforms to the RFC 8259 number grammar SHALL be interpreted as a
    number by RFC 31 comparison operators.

  .. data:: starttime

    (*number*, OPTIONAL) The start time at which the resource set is valid.

    A value of ``0.`` SHALL be interpreted as "unset".

    The value SHALL be expressed as the number of seconds elapsed since the
    Unix Epoch (1970-01-01 00:00:00 UTC) with optional microsecond precision.

    If :data:`starttime` is unset, then the resource set has no specified
    start time and is valid beginning at any time up to :data:`expiration`.

  .. data:: expiration

    (*number*, OPTIONAL) The end or expiration time of the resource set,
    after which it becomes invalid.

    A value of ``0.`` SHALL be interpreted as "unset".

    The value SHALL be expressed as the number of seconds elapsed since the
    Unix Epoch (1970-01-01 00:00:00 UTC) with optional microsecond precision.

    If :data:`starttime` is also set, :data:`expiration` MUST be greater than
    :data:`starttime`.

    If :data:`expiration` is unset, the resource set has no specified end time.

.. data:: scheduling

  (*dictionary*, OPTIONAL) Scheduler-specific resource data with the
  following keys:

  .. data:: writer

    (*string*, OPTIONAL) If provided, a URI whose scheme identifies the
    scheduler that produced the :data:`scheduling` key.  Remaining URI
    components SHALL be interpreted by the named scheduler.  If not
    provided, a value of ``fluxion`` SHALL be assumed.  A scheduler that
    does not recognize the :data:`writer` SHALL ignore the
    :data:`scheduling` key.

  Remaining scheduler-specific keys SHOULD be ignored by other Flux components.

  When used, :data:`scheduling` SHALL ride along on the
  resource acquisition protocol (RFC 28) and resource allocation protocol
  (RFC 27) so that it may be included in static configuration, allocated to
  jobs, and passed down a Flux instance hierarchy.

  Linkage to specific resources in :data:`R_lite` SHOULD use hostnames rather
  than execution targets since the scheduler-agnostic re-ranking of *R* that
  occurs when a new Flux instance is started cannot do the same for the opaque
  :data:`scheduling` key.


Example R
=========

The following is an example of a version 1 resource specification. The example
below indicates a resource set with the ranks 19 through 22.  These ranks
correspond to the nodes node186 through node189.  Each of the nodes contains
48 cores (0-47) and 8 gpus (0-7). There are 32 slots in total, giving 8 slots
per node, which results in 1 gpu and 6 cores per slot. The :data:`starttime`
and :data:`expiration` indicate the resources were valid for about 30 minutes
on February 16, 2023.

.. literalinclude:: data/spec_20/example1.json
   :language: json

The following example indicates a resource set with ranks 0 through 3,
corresponding to nodes host0 through host3. The scheduler has assigned
a ``cpu`` task slot consisting of cores 0-3 to every node, and a ``gpu``
task slot consisting of cores 4-7 and gpu 0 to host0 and host1. Each node
of rank 0-1 has 2 slots, and each node of rank 2-3 has 1, for a total of
2 times 2 plus 2 times 1, or 6 slots.

.. literalinclude:: data/spec_20/example2.json
   :language: json

The following example indicates a resource set with rank 0, corresponding
to host0, with cores 0-3 on two sockets: cores 0-1 and cores 2-3. The
scheduler has chosen two ``task`` slots, cores 0,2 and cores 1,3, that each
span both sockets, so it lists one group per task slot.

.. literalinclude:: data/spec_20/example3.json
   :language: json

The following example assigns the same resources as a single group with
:data:`count` ``2``. It differs from the previous example only in that the
scheduler does not choose the cores of each task slot. An execution system
that binds tasks to separate resources may divide cores 0-3 into two task
slots by the node topology, e.g. cores 0-1 and cores 2-3, one socket each.

.. literalinclude:: data/spec_20/example4.json
   :language: json
