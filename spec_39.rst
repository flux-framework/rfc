.. github display
   GitHub is NOT the preferred viewer for this file. Please visit
   https://flux-framework.rtfd.io/projects/flux-rfc/en/latest/spec_39.html

39/Flux Security Signature
##########################

The Flux Security Signature is a NUL terminated string that represents
content secured with a digital signature.

.. list-table::
  :widths: 25 75

  * - **Name**
    - github.com/flux-framework/rfc/spec_39.rst
  * - **Editor**
    - Jim Garlick <garlick@llnl.gov>
  * - **State**
    - raw

Language
********

.. include:: common/language.rst

Related Standards
*****************

- :doc:`spec_14`
- :doc:`spec_15`
- :doc:`spec_38`
- :doc:`spec_42`
- :doc:`spec_53`

Background
**********

The Flux Security IMP is the privileged component of Flux responsible for
launching tasks in a multi-user Flux installation.  Each job request is
signed by the submitting user and verified by the IMP as a precondition for
performing the user transition and starting tasks.  Signing deters tampering
when the job passes through the unprivileged Flux instance.  This is the
primary use case for the Flux Security Signature.

A job request is expressed as *jobspec* (RFC 14).  Importantly, jobspec
contains the proposed command line to run as well as the current working
directory and environment.  Signing the jobspec ensures that these parameters
are passed to the IMP exactly as specified by the user.

RFC 15 refers to the signed jobspec as *J*.  The content of *J* is thus fully
specified by this document and RFC 14.

The Flux message protocol (RFC 53) also uses the Flux Security Signature.
Each message is signed so that the receiver can authenticate the sender and
detect changes made by brokers on the route.  A request is verified once, by
one receiver, soon after it is sent.  A job request can be pending for *days*
and can be verified by several parties on the same host.  A broadcast, such as
a published event, is verified by many receivers, possibly on the same host.
Thus each signature has a *class* that identifies its purpose and sets the
properties that a verifier can rely on.

Goals
*****

- The signature mechanism SHOULD be configurable so that a site's existing
  security infrastructure can be used, if applicable.

- The signature payload MUST accommodate the maximum size of a serialized
  RFC 14 jobspec.

- The signature MUST be a UTF-8 string that does not contain NUL characters.

- The signature SHOULD support a configurable time-to-live.

- A signature created for one purpose MUST NOT be usable as a signature
  created for another purpose.

Implementation
**************

The Flux Security Signature is structured like the JSON Web Signature
Compact Serialization of `RFC 7515 <https://datatracker.ietf.org/doc/html/rfc7515>`__.
It SHALL contain three components concatenated with period (``.``) delimiters:

HEADER.PAYLOAD.SIGNATURE

- The *header* SHALL be formatted using Flux Security Key Value Encoding
  (RFC 38), then base64 encoded.  The REQUIRED keys are listed below.
  The header is not encrypted.

- The *payload* is an arbitrary sequence of zero or more bytes that
  SHALL be base64 encoded.  The payload is not encrypted.

- The *signature* SHALL be a mechanism-dependent UTF-8 string that represents
  a signature over the other two components including the delimiter.
  The signature string SHALL NOT contain the NUL or period (``.``) characters.

The header and payload SHALL be encoded in the
`RFC 4648 <https://datatracker.ietf.org/doc/html/rfc4648>`__ standard variant of base64.

The header SHALL contain the following keys:

version (integer)
  The Flux Security Signature version, which SHALL be 1 or 2.  See
  `Signature Classes`_.

mechanism (string)
  The mechanism used to create signature component.

userid (integer)
  The claimed userid.

class (string)
  The purpose for which the signature was created.  This key is REQUIRED if
  *version* is 2, and SHALL NOT be present if *version* is 1.  See
  `Signature Classes`_.

Mechanism-specific keys MAY also be included in the header.

A verifier SHALL reject a signature whose *version* it does not support.

Signature Classes
*****************

The verifier SHALL specify the expected class.  It SHALL reject a signature
whose class is different or unknown.

A mechanism SHALL NOT create or verify a signature of a class whose properties
it cannot provide, except for the *none* mechanism, which provides none of
them.

The following classes are defined:

jobspec
  A signed job request (RFC 14).  The time-to-live SHALL be the
  site-configured maximum.  Verification SHALL NOT fail only because the
  mechanism reports a replayed or expired credential.

message
  A signed message (RFC 53).  The time-to-live SHALL be defined by the
  mechanism, as described for each mechanism below.  Verification SHALL fail
  if the mechanism reports a replayed or expired credential.

broadcast
  Signed data that many receivers verify, such as an RFC 53 event.  The
  time-to-live SHALL be defined by the mechanism, as described for each
  mechanism below.  Verification SHALL fail if the mechanism reports an
  expired credential.  It SHALL NOT fail only because the mechanism reports a
  replayed credential.

.. note::
  Because a replayed credential is accepted, a broadcast class signature
  does not show that the signed data was received only once.  A protocol
  that must detect a repeated broadcast can include a sequence number or
  similar value in the signed data.

A version 1 signature SHALL be treated as the jobspec class.  This includes
signatures that other protocols, such as RFC 42, created before classes were
defined.  To get the properties of another class, such a protocol must change
to use that class.

Until older verifiers are no longer deployed, a signer that creates a
jobspec class signature SHOULD set *version* to 1 and omit the *class* key.

.. note::
  An older verifier rejects a version 2 signature as an unsupported version.
  Thus it cannot verify a signature of a newer class as a job request.  The
  class is in the signed header, so it cannot be changed without invalidating
  the signature.

Mechanisms
**********

Signing mechanisms include:

MUNGE
=====

The *munge* mechanism uses the `MUNGE <https://github.com/dun/munge/wiki>`__,
authentication service, which is simple to set up, and is often already
present on HPC clusters.

The header *mechanism* key SHALL be set to the string ``munge``.  No
mechanism-specific header keys are required.

Signing SHALL consist of the following steps:

#. Compute the 32 byte SHA-256 hash digest over HEADER.PAYLOAD

#. Construct a 33 byte MUNGE payload by concatenating a single byte *hash type*
   field of ``0x01`` (indicating SHA-256) and the hash digest computed above.

#. Encode the payload with ``munge_encode(3)`` to obtain the MUNGE credential
   which becomes the signature component.  For the message and broadcast
   classes, the credential SHALL be encoded with the MUNGE default
   time-to-live.

.. note::
  MUNGE credentials conform to the signature component requirement of being a
  UTF-8 string without embedded NUL characters or periods.  See also: MUNGE
  `Credential Format <https://github.com/dun/munge/wiki/Credential-Format>`__.

Verification SHALL consist of the following steps:

#. Decode the MUNGE credential with ``munge_decode(3)`` to obtain the MUNGE
   payload and the MUNGE-authenticated userid.  A return value of
   EMUNGE_SUCCESS SHALL be treated as success.  EMUNGE_CRED_REPLAYED and
   EMUNGE_CRED_EXPIRED SHALL be treated as success only if the signature class
   so provides, as described in `Signature Classes`_.

#. Re-compute the 32 byte SHA-256 hash digest over HEADER.PAYLOAD

#. Check that the MUNGE payload consists of 33 bytes: a single byte *hash type*
   field of ``0x01`` followed by the same 32 byte SHA-256 hash digest computed
   above.

#. Check that the MUNGE-authenticated userid matches the header *userid* field.

#. For the jobspec class, call ``munge_ctx_get(3)`` on MUNGE_OPT_ENCODE_TIME
   to obtain the wall clock time that the credential was encoded, and check
   that the time elapsed since then does not exceed the site-configured
   time-to-live.

.. note::
  MUNGE rejects a credential that is older than its time-to-live (5 minutes
  by default) or that was already decoded on the same host.  For the jobspec
  class, these errors are ignored and the site-configured time-to-live is
  checked instead, because a job request can be pending for days and verified
  by several parties on the same host.  For the broadcast class, a replayed
  credential is accepted and the MUNGE time-to-live applies.  For the message
  class, the MUNGE checks apply unchanged.  Replay detection requires that
  each message is signed separately (RFC 53).

  The time-to-live of a message or broadcast class signature is thus defined
  entirely by MUNGE.  A site that requires a different value configures it in
  MUNGE, subject to MUNGE's own constraints.

NONE
====

The *none* mechanism is useful for testing and for situations where the
signature format is needed for consistency but the veracity of the signature
is not important, such as in a single-user Flux instance.

The header *mechanism* key SHALL be set to the string ``none``.  No
mechanism-specific keys are required.  The *none* mechanism does not support
a time-to-live.

Signing SHALL consist of the following steps:

#. Set the signature component to the string ``none``.

Verification SHALL consist of the following steps:

#. Check that the signature component is the string ``none``.

#. Check that the real user id matches the header userid.

.. note::
  Requiring that the header userid matches the real user id deters use of
  the *none* mechanism in inappropriate situations, e.g. as a precondition
  to performing a user transition in the IMP.

.. note::
  The *none* mechanism provides none of the properties of any signature
  class: its signatures do not expire and may be replayed.  It may be used
  with any class so that a signer need not determine whether its receiver
  requires authentication.  A verifier that does require authentication
  rejects it, for example by omitting it from the allowed mechanisms.

.. note::
  As a reminder, the payload and header components are simply base64 encoded
  and may be read or written in a mechanism independent manner.
