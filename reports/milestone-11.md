# Milestone report: Notifications Re-haul (M11)

This report covers the work carried out for Milestone M11 of the OCM-STA
project.

[Milestone M11][milestone-11] is tracked in [#52][sta-52],
[#53][sta-53] and [#54][sta-54]. The [contractual deadline][deadline]
was 30 November 2026.

## Executive summary

For M11 we added OCM notifications to CERNBox and adapted Nextcloud
and OpenCloud to distinguish standard notifications from their legacy
formats. We tested which files recipients could read and edit after
permission changes, withdrawals and contact removal.

The supporting specification changes are tracked separately under
[Milestone M13][sta-57]. They guided the M11 implementation and tests.

## Contractual milestone definition

[M11][milestones] calls for interoperable OCM notifications.

- **1.1** Provide the foundation for OCM notifications and integrate
  them with CERNBox's revamped notification system.
- **1.2** Send and receive file permission updates in CERNBox.
- **1.3** Send and receive notifications for removing users in CERNBox.
- **2.1** Distinguish legacy Nextcloud and standard OCM notifications by payload.
- **2.2** Let Nextcloud administrators disable third-party sharing and
  the corresponding legacy notifications.
- **3.1** Distinguish legacy OpenCloud and standard OCM notifications by payload.
- **3.2** Reuse CERNBox patterns in OpenCloud where appropriate.

## Specification context

The [M13 amendments][notes-57] to the Internet-Draft and OpenAPI build
on the [notification payloads][api-400] from [M10][m10]. Giuseppe Lo
Presti proposed the name [`CONTACT_REMOVED`][api-421]. [#426][api-426]
distinguishes contact removal from account departure. [#433][api-433]
identifies a share by issuer and share ID and distinguishes decline
from withdrawal. In our test, removing a contact left two shared
files readable. Withdrawing one share left only the other file readable.

Under [#428][api-428] and [#434][api-434], receivers reject malformed known
payloads and accept and ignore valid unknown types. [#430][api-430] specifies
an empty HTTP 201. Any 2xx acknowledges receipt. We checked the resulting
events and access separately.

Micke Nordin's [OCM-API #445][api-445], cited by [Nextcloud #67826][nc-67826]
and [OpenCloud Reva #1116][ocr-1116], added `create`, `update` and `delete`
while retaining `write` for all three.

## Work performed

### 1. CERNBox and Reva

Reva merged [discovery][reva-6012], [validation][reva-6014] and
[receipt of signed notifications][reva-6017]. We tested the proposed
[sender][reva-6020], which [notifies peers after commit][reva-6056],
and [SQL handling of permission changes and withdrawals][reva-6057].

Giuseppe Lo Presti's [CS3 notification interface][cs3-288] includes the
[share ID][cs3-290]. We updated
[Reva #6058][reva-6058] to use the [published Go bindings][bindings].

With Nextcloud we tested [signed withdrawals][nc-67824] and the draft
[permission changes][nc-67826] for direct file shares in both directions.

### 2. Nextcloud

Micke met with Nextcloud and [reviewed][micke-review] Cristian Scheid's
[event-only proposal][nc-66049]. Cristian's [#66628][nc-66628] added
provider routing and kept the event. Micke [questioned routing by an
optional resource type][micke-routing] and used his existing OCM-MLS
prototype to send notifications when [testing #66628][micke-test].

Micke also pointed us to Cristian's Circles proposals [#3070][circles-3070]
and [#3165][circles-3165]. Both closed. Circles merged
[#3189][circles-3189], which [superseded #3165][circles-closure].

### 3. OpenCloud

[OpenCloud #4071][oc-4071] already notified users of new federated shares
and withdrawals. A user could lose the right to edit a file and still
have the share. Neither notification covered this change.

In [OpenCloud Reva][ocr-1104] we adapted [CERNBox's signing and verification
pattern][reva-5968] and kept a separate path for legacy notifications.
We made [signing configurable in OpenCloud][oc-4222]. After saving a change,
[Reva tells OpenCloud which local user to notify][ocr-1122] and OpenCloud
[shows the change in that user's feed][oc-4250].

We [tested two OpenCloud instances][notes-54]. With share notifications
muted, the recipient's access to the folder changed to Viewer without a
new entry. When we re-enabled notifications and changed the recipient's
access back to Editor, the new entry had the same ID in the live feed
and history.

Separately, contact removal kept the Viewer share and added one entry.
A repeat added none.

Our Go 1.27.3 build used a local Reva checkout, [Graph fix #4260][oc-4260]
and a fix to skip repeat deliveries while the event ID is still in the
recipient's history. Both main branches use Go 1.26. [httpsign v0.6.3][httpsign]
requires Go 1.27. OpenCloud maintainers decide whether and when to upgrade.

### 4. Nextcloud compatibility tests

Nextcloud 35.0.2 [previously withdrew a share][files-nc] as owner.
In new tests it accepted the [corrected address][nc-67823] CERNBox needs.
As intermediary it sent a [legacy undo request][nc-67825]. The owner's
response changed from 404 to 200. The recipient lost access both times.

Carol could read the file in both [OCS tests][nc-67821]. Only the
patched server returned the reshare token and remote ID.

Between Nextcloud servers, the first Editor overwrite with [#67826][nc-67826]
returned 500. Two repeats and the [#67824][nc-67824] control returned 204.
The receiver logged two notification POSTs returning 201 per repeat
and no corresponding 201s in the control.

## Results vs milestone goals

### Goal 1: OCM notifications in CERNBox

**1.1 Notification foundation and integration.** The [CERNBox worker][notes-52]
using JetStream recorded a permission change, withdrawal and contact
removal for the intended user.

**1.2 File permissions.** CERNBox and OpenCloud exchanged [updates both
ways][series]. On [pending shares][notes-52], WebDAV overwrites returned
403 as Viewer, 204 as Editor and 403 again as Viewer.

**1.3 Removing users.** Contact removal [worked both ways][series] and
[left both files readable][notes-52]. After withdrawal, the CERNBox file returned
401 and the other 200. Whether contact removal satisfies [#52][sta-52]
remains open. [Account departure][departure-test] returned 501.

### Goal 2: OCM notifications in Nextcloud

**2.1 Payload routing.** [#66628][nc-66628] routes notifications with
`senderDomain` to the standard handler and those without it to the legacy
handler. When the change merged, Nextcloud still returned 501 for standard
notifications addressed to Files.

**2.2 Third-party sharing.** With the [proposed option][nc-67822] off on Bob's
server, resharing Alice's folder or a file inside returned 403. The
[provider test][switch-tests] confirms neither sends a legacy notice.
Bob could share his own file. With [only Alice's switch off][notes-53],
Bob could share a file inside the folder as a new share.

### Goal 3: OCM notifications in OpenCloud

**3.1 Payload recognition.** OpenCloud classifies a payload as legacy
when it has `providerId` and `notification.grantee` but lacks standard
fields such as `senderDomain`. [Strict mode rejected it][oc-legacy].
[Retesting with CERNBox][notes-54] recorded four standard notifications,
four 201s and four matching events.

**3.2 Reuse of CERNBox signing.** [OpenCloud Reva #1104][ocr-1104] extended
the [CERNBox #5968][reva-5968] pattern for signing and verifying shares to
notifications. [Signed invite callbacks][series] worked both ways. An
unsigned callback failed without changing contacts.

[milestone-11]: https://github.com/cs3org/OCM-STA/milestone/11
[sta-52]: https://github.com/cs3org/OCM-STA/issues/52
[sta-53]: https://github.com/cs3org/OCM-STA/issues/53
[sta-54]: https://github.com/cs3org/OCM-STA/issues/54
[deadline]: https://github.com/cs3org/OCM-STA/blob/edb9aa73fdc3cdb2e54b5a368168ce8463be8cbb/milestones.md#L140
[sta-57]: https://github.com/cs3org/OCM-STA/issues/57
[milestones]: https://github.com/cs3org/OCM-STA/blob/edb9aa73fdc3cdb2e54b5a368168ce8463be8cbb/milestones.md#L76-L95
[notes-57]: https://github.com/cs3org/OCM-STA/issues/57#issuecomment-6831264962
[api-400]: https://github.com/cs3org/OCM-API/pull/400
[m10]: milestone-10.md
[api-421]: https://github.com/cs3org/OCM-API/pull/421
[api-426]: https://github.com/cs3org/OCM-API/pull/426
[api-433]: https://github.com/cs3org/OCM-API/pull/433
[api-428]: https://github.com/cs3org/OCM-API/pull/428
[api-434]: https://github.com/cs3org/OCM-API/pull/434
[api-430]: https://github.com/cs3org/OCM-API/pull/430
[api-445]: https://github.com/cs3org/OCM-API/pull/445
[nc-67826]: https://github.com/nextcloud/server/pull/67826
[ocr-1116]: https://github.com/opencloud-eu/reva/pull/1116
[reva-6012]: https://github.com/cs3org/reva/pull/6012
[reva-6014]: https://github.com/cs3org/reva/pull/6014
[reva-6017]: https://github.com/cs3org/reva/pull/6017
[reva-6020]: https://github.com/cs3org/reva/pull/6020
[reva-6056]: https://github.com/cs3org/reva/pull/6056
[reva-6057]: https://github.com/cs3org/reva/pull/6057
[cs3-288]: https://github.com/cs3org/cs3apis/pull/288
[cs3-290]: https://github.com/cs3org/cs3apis/pull/290
[reva-6058]: https://github.com/cs3org/reva/pull/6058
[bindings]: https://github.com/cs3org/go-cs3apis/commit/8b0b19792b0b51c971f8ce2bafad4b301cff716d
[nc-67824]: https://github.com/nextcloud/server/pull/67824
[micke-review]: https://github.com/nextcloud/server/pull/66049#pullrequestreview-5737062746
[nc-66049]: https://github.com/nextcloud/server/pull/66049
[nc-66628]: https://github.com/nextcloud/server/pull/66628
[micke-routing]: https://github.com/nextcloud/server/pull/66628#issuecomment-6915265892
[micke-test]: https://github.com/nextcloud/server/pull/66628#pullrequestreview-5989001227
[circles-3070]: https://github.com/nextcloud/circles/pull/3070
[circles-3165]: https://github.com/nextcloud/circles/pull/3165
[circles-3189]: https://github.com/nextcloud/circles/pull/3189
[circles-closure]: https://github.com/nextcloud/circles/pull/3165#issuecomment-7617855468
[oc-4071]: https://github.com/opencloud-eu/opencloud/pull/4071
[ocr-1122]: https://github.com/opencloud-eu/reva/pull/1122
[notes-54]: https://github.com/cs3org/OCM-STA/issues/54#issuecomment-7681040887
[oc-4222]: https://github.com/opencloud-eu/opencloud/pull/4222
[oc-4250]: https://github.com/opencloud-eu/opencloud/pull/4250
[oc-4260]: https://github.com/opencloud-eu/opencloud/pull/4260
[httpsign]: https://github.com/yaronf/httpsign/blob/v0.6.3/go.mod#L3
[files-nc]: https://github.com/cs3org/OCM-STA/issues/53#issuecomment-7461084951
[nc-67823]: https://github.com/nextcloud/server/pull/67823
[nc-67825]: https://github.com/nextcloud/server/pull/67825
[nc-67821]: https://github.com/nextcloud/server/pull/67821
[notes-52]: https://github.com/cs3org/OCM-STA/issues/52#issuecomment-7681012884
[series]: https://github.com/cs3org/OCM-STA/issues/54#issuecomment-7405778186
[departure-test]: https://github.com/cs3org/reva/blob/a245879246786b74e26d569d1c6202d097ee36f8/internal/http/services/opencloudmesh/ocmd/contact_integration_test.go#L165-L169
[nc-67822]: https://github.com/nextcloud/server/pull/67822
[switch-tests]: https://github.com/nextcloud/server/blob/8478984e3f23745b5184fb5b76713c25b8485df7/apps/federatedfilesharing/tests/ThirdPartySharingTest.php#L88-L107
[notes-53]: https://github.com/cs3org/OCM-STA/issues/53#issuecomment-7681014142
[oc-legacy]: https://github.com/opencloud-eu/reva/blob/166af5ed751f84be10fcf395265e11ddd08b5299/internal/http/services/ocmd/standard_notification_test.go#L324-L355
[ocr-1104]: https://github.com/opencloud-eu/reva/pull/1104
[reva-5968]: https://github.com/cs3org/reva/pull/5968
