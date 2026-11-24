# SharePoint Embedded V1 onboarding playground

A dependency-free, browser-only learning app: understand how one contract matter
maps to one SharePoint Embedded container, try the local Demo, and follow a
real-app build roadmap. Original application code is governed by the repository's
[MIT license](../../LICENSE).

**Sample scope:** This is a static learning sample, not a Microsoft-supported
tool, deployed service, or tenant-connected client. The walkthrough and build
guidance live beside the code in this README and the included guide; no separate
Learn article is required to use it.

## Run locally

Use Node.js 22 or later. From the repository root, enter the sample directory:

```sh
cd "Custom Apps/spe-playground"
node server.mjs
```

Open `http://127.0.0.1:4173`. An optional port argument selects another local port,
for example `node server.mjs 4174`. The server binds only to
loopback and serves an allowlist of frontend assets with GET/HEAD. It has no API
endpoints, simulated backend, credentials, or write operations. Opening
`index.html` directly as a file is not supported because browser ES modules
require an HTTP origin.

No install, build, external dependency, CDN, font request, app registration, Graph
traffic, tenant operation, assistant/model call, or deployment is involved. No
hosted URL is provided. Publishing Learn documentation does not deploy this
application.

## Choose your learning path

- **Understand the model:** Start with the [storage model](index.html#understand).
  One matter maps to one container; real documents would be DriveItems.
- **Try without tenant setup:** Follow [Try the example](#try-the-example) to
  prepare a request, explicitly Run, inspect its state effect, and reset.
- **Plan a real app:** Use [From this sample to a real app](#from-this-sample-to-a-real-app)
  and the [in-place build guide](guide.html#build-sequence). These are planning
  checkpoints, not actions performed by the static sample.
- **Prepare customer onboarding:** Use
  [Customer handoff and validation](#customer-handoff-and-validation) to separate
  developer responsibilities from customer-admin work.

After starting the local server, use its header and section links to read the
rendered Demo and guide. Opening either HTML file directly is unsupported.

## Try the example

The page uses an original documentation-style layout:
an article column with breadcrumbs, desktop documentation navigation, an "In this
article" table of contents, neutral light/dark surfaces, and restrained callouts.
It uses original local markup and CSS, not copied site assets or a dependency on
Learn's runtime. The header identifies it as a local static example; it doesn't
imitate sign-in, Ask Learn, or an official hosted page.

The [Demo page](index.html) and [in-place build guide](guide.html) are included
with their assets and tests in this contribution. Every application learning link
is a relative page or section link on the same origin; no link sends the learner
to Learn, GitHub, a prototype, or another site. Serve this directory to use both
pages; opening HTML directly as files is unsupported.

The Demo page has four native-anchor milestones: understand the model, try the example,
build your app, and validate/customer handoff. The article navigation moves above
the content on smaller screens; the related documentation remains reachable
through the header, breadcrumbs, and local guide links. The guide provides
read-only procedures for app/tenant planning, billing, registration,
authentication, containers/files, expansion, customer handoff, and troubleshooting.
It has no scripts or storage access, and links back to the Demo.
Returning to the Demo, including a browser Back restoration from the page cache,
reloads saved synthetic matters with a fresh unexecuted list draft and no old
success response. It does not reset saved matters or write execution history.
Guide content is semantic HTML
and remains readable without JavaScript. Only the local Demo requires JavaScript.

The matter workspace cards come directly from `DemoEngine.getState().containers`,
including the unchanged known seed. No separate sample-record array, workflow
state, or fake setup is maintained. All contract examples are invented synthetic
text. Contract status, approvals, signatures, and due dates are app-owned
concerns, not SPE business-process capabilities.

1. Select **Prepare read request** on the seed card. Inspect the bodyless GET
   draft, then select **Run Demo request**.
2. Select **Prepare new contract workspace**. Edit the invented matter's
   `displayName` and `description` in the JSON body; the draft changes but the
   cards and saved state do not.
3. Select **Run Demo request** to create synthetic browser state. Only a
   successful storage write adds the new card and displays illustrative 201.
4. Select the new card's **Prepare read request**, inspect its exact returned
   Demo ID, then Run. Reset restores the seed and cards; Retry storage reloads
   saved state.

The compact request recipe is also available:

1. Choose **List containers**, inspect the editable method/path/body, then select
   **Run Demo request**. The seed is `demo-container-1`.
2. Choose **Prepare a workspace**, edit its name/description if desired, then
   **Run Demo request**. The first create after Reset produces
   `demo-container-2`.
3. Choose **List again**, then **Run Demo request** to see both synthetic containers.
4. Choose **Read the new container**, then **Run Demo request**. This example
   fills `demo-container-2`; edit the ID to read a different existing Demo
   container.

Cards and examples only fill drafts and move focus to the request editor. Editing
or submitting the draft form does not execute it. Run is the only control that
executes an operation. Initialization/retry can save the known seed when this
app's storage key is absent; Reset explicitly saves that seed. They do not
execute requests. The UI separates the actual parsed request, synthetic response,
illustrative status, state effect, and current synthetic state. An empty body is
displayed as `null` in the parsed request, meaning no request body, not a sent
JSON `null`.

## Supported Demo contract

- **List.** Exact method and relative path:
  `GET /storage/fileStorage/containers?$filter=containerTypeId eq demo-container-type`.
  Body: None. Illustrative status / effect: 200; `{ "value": [...] }`; unchanged
  state.
- **Create.** Exact method and relative path:
  `POST /storage/fileStorage/containers`.
  Body: JSON below. Illustrative status / effect: 201; synthetic container;
  persists one new container.
- **Read.** Exact method and relative path:
  `GET /storage/fileStorage/containers/demo-container-1`
  (or another existing synthetic ID).
  Body: None. Illustrative status / effect: 200; synthetic container; unchanged
  state.

```json
{
  "displayName": "Synthetic services agreement",
  "description":
    "A fictional contract matter for learning. No real documents or parties.",
  "containerTypeId": "demo-container-type"
}
```

The Demo requires exactly these three create properties. `displayName` must be a
nonblank string of at most 100 characters; `description` must be a string of at
most 500 characters and can be empty. These are Demo limits, not a complete Graph
validation specification. Text is preserved, including leading/trailing whitespace
when the name is not blank. URL-encoded equivalents of the one supported list
filter are accepted.

Bare collection GET is **not** a valid list shape here: actual Microsoft Graph
v1.0 list requires a `containerTypeId` filter. All IDs and the type are visibly
synthetic `demo-` strings, not GUIDs, and are **invalid for Live use**. Actual Graph
creation uses a confidential client; Demo creation is only a synthetic
browser-state change.

Other APIs, hosts/absolute URLs, `/v1.0` prefixes, trailing slashes, fragments,
encoded IDs, methods, query options, duplicate filters, other filters/types,
missing containers, Live IDs, malformed JSON, extra/missing create fields, and
bodies on reads are rejected with labelled Demo errors. No error produces a
success-shaped response or commits a state change. A parsed request is shown
when parsing succeeded; invalid JSON has no parsed request. Error labels are
local Demo diagnostics, not Graph error contracts or HTTP responses.

## Storage and safety

Only the synthetic versioned state is saved in `localStorage`, under
**`spe-playground.demo.v1`**. The app does not persist drafts, responses, request
history, tokens, or credentials. Do not paste secrets or personal data. Learner
content is rendered as text, never HTML.

Missing state initializes the known seed. Corrupt or incompatible saved state is
explicitly reported and is not silently reset. Storage read/access/write failures
are explicit, with no in-memory-only success fallback. Create and Reset write
successfully before committing state in memory. Reads do not write. **Reset
Demo** overwrites only this app's key with the known seed, repeatably; it never
clears all storage, touches another app's keys, or calls a Live API. **Retry
storage** explicitly reloads saved state. Another tab's storage-change
notification removes stale cards/results and disables execution until Retry; this
is a single-page learning app, not an atomic multi-tab database.
The engine tracks the exact saved value it consumed or successfully wrote.
Notifications queued while a page was cached are ignored only when current
storage still matches that consumed value. A later unconsumed change or clear, or
an unreadable value, still blocks execution. This does not turn cross-tab operations
into an atomic transaction.

## From this sample to a real app

The [included build sequence](guide.html#build-sequence) expands these checkpoints.
They describe work to implement and authorize outside V1, not setup completed by
reading this README or running a synthetic request.

1. **Plan tenants, ownership, and payer.** The developer or architect chooses an
   internal single-tenant app or a multitenant customer app, identifies the
   owning/developer and consuming/customer tenants, and maps each business matter
   to a container. **Evidence:** A tenant diagram, app/data ownership decision,
   named admins, and billing owner. See [Plan ownership](guide.html#app-model)
   and [Choose billing](guide.html#billing-model).
2. **Register the owning app and create its type.** The developer creates the
   owning Entra application and one container type. Choose its immutable
   `trial`, `standard`, or `directToCustomer` classification before creation.
   Trial is single-tenant evaluation, cannot convert in place to production,
   and still needs registration. **Evidence:** Actual app/type IDs, type owner,
   access design, and selected classification. See
   [Create the app and type](guide.html#container-type).
3. **Attach standard billing when the developer pays.** The type owner or
   authorized administrator attaches the developer tenant's Azure subscription
   and resource group, with the required Azure access, before use. Skip this
   step for trial and pass-through. **Evidence:** Valid saved billing and a named
   cost owner. See [Standard billing](guide.html#standard-billing).
4. **Register and authorize each consuming tenant.** The developer and customer
   administrator establish the correct service principal, required Graph consent,
   type registration, and least-privilege app grants. Delegated content access
   also needs the user's container membership and role. **Evidence:** The exact
   tenant/app/type, grants, and test-user role; sign-in alone is insufficient.
   Use bounded propagation retries, not endless retries or fake success. See
   [Registration](guide.html#registration) and
   [Authentication and authorization](guide.html#authentication).
5. **Activate customer billing only for pass-through.** After registration and
   before access, the consuming tenant's Billing or Global Administrator
   completes pay-as-you-go activation with the required Azure access. Standard
   customers skip this step. **Evidence:** Active customer billing, the payer,
   and cost ownership. See [Customer billing](guide.html#customer-billing).
6. **Build the confidential backend and first document flow.** The application
   team creates a real test container, then a folder, a small file upload, a
   metadata read, and a download. Real container creation needs a confidential
   client even for delegated access; credentials and token acquisition never
   belong in static JavaScript or browser storage. Save returned container and
   DriveItem IDs; the container ID is its Graph drive ID. **Evidence:** Genuine
   responses, downloaded bytes, allowed/denied access, and approved cleanup.
   See [Containers](guide.html#containers) and [Files](guide.html#files).
7. **Add only the product capabilities you can validate.** The application team
   owns matter stages, approvals, signatures, due dates, and notifications.
   Membership, Office, preview/search, metadata, governance, and monitoring each
   need their own integration and validation. **Evidence:** Real feature behavior,
   actionable errors, diagnostics without secrets, and operational/cost ownership.
   See [Expand the application](guide.html#expansion).

Application permissions require administrator consent. Delegated
`FileStorageContainer.Selected` is not inherently admin-consent-only and follows
tenant policy; delegated registration requires the appropriate consuming-tenant
administrator. Graph consent, type-level grants, and the delegated user's
container role are separate access gates.

Real administration and service operations require the organization's separately
authorized tools. The local guide provides learning context, not a replacement
for operation-specific product requirements or permission to change a tenant.

## Customer handoff and validation

The **developer/application team** supplies the exact publisher, owning and guest
app IDs, type ID/name, target tenant model, redirect/sign-in locations, requested
permissions and their purposes, billing ownership, support contact, data-handling
boundaries, validation plan, and rollback/test-data cleanup instructions. Never
include credentials or tokens. See [Prepare the handoff](guide.html#developer-handoff).

The **customer administrator** checks those identities before consent, confirms
the target tenant, registration, grants, and test-user roles, and activates
pass-through billing only when applicable. Review sharing, Conditional Access,
retention, sensitivity, audit, cost, and support expectations with the appropriate
owners. See [Customer setup](guide.html#customer-setup).

Together, validate the actual customer-tenant path: create/upload/read/download,
a nonmember's denied access, and a read-only user's forbidden write. Record real
status/error codes, request or correlation IDs when available, time, operation,
and expected state effects in secure support records without tokens or document
content. Confirm admin visibility and approved cleanup. A developer-tenant pass,
successful sign-in, or synthetic result does not prove customer readiness. See
[Validation evidence](guide.html#validation) and
[Troubleshooting](guide.html#troubleshooting).

## V1 now, V2 later

The build roadmap, feature map, and handoff are educational guidance only. File
operations, membership, Office, preview/search, workflow integrations, governance,
and monitoring are not enabled controls. Customer validation requires real
success, forbidden-operation, and error evidence in the authorized target tenant,
not a sign-in or local completion badge. No guide progress/configuration is
persisted.

All responses are synthetic. 200/201 are illustrative status values, not evidence
that an HTTP request occurred. The app proves nothing about Graph service
behavior, authentication, authorization, tenant configuration, paging,
concurrency, quotas, or real resource lifecycle.

V1 has no tenant connection, real documents, login, credential input, billing
setup, or model calls. V2 is a future explicitly authorized test-tenant integration
with an owned confidential backend and no synthetic fallback. There is no Live
toggle, Connect action, automatic transfer of Demo IDs/data, or deployed URL. Real
container creation requires a confidential client even for delegated access;
credentials and token acquisition must never live in browser JavaScript/local
storage. This slice adds no hosting/deployment changes and no assistant, SDK,
model, or runner dependency. Application navigation is internal-only; external
runtime assets and service calls remain blocked. The source, local preview, and
sample walkthrough remain separate from any future hosting deployment.

## Validate

Run the native Node test runner directly from the sample directory:

```sh
node --test test/*.test.mjs
```

The repository-standard validator runs the same complete suite, including actual
browser and HTTP smoke checks, without installing dependencies:

```powershell
./validate-sample.ps1
```

It requires PowerShell, Node.js 22 or later, and the native Chrome described below.
`VALIDATION_NODE_COMMAND` can select an existing compatible Node executable.
An unsupported Node version is reported as `SKIP_ENV`, not a passing validation.
Missing tools or failed tests produce `FAIL`; no tests or browser checks are
silently skipped.

The tests execute the real engine using a small Web Storage fixture, including
injected storage failures, and the real static HTTP server on loopback with an
ephemeral port. HTTP assertions use independent connections (`agent: false`),
avoiding stale pooled sockets after synchronous CLI checks; failures are not
retried. Controller integration tests load the actual `app.mjs` with a narrow
DOM/event fixture, exercise prepare/edit/Run/reset/retry boundaries, and compare
cards with committed engine state.

Guide tests also require an already-installed native Chrome (`google-chrome` on
PATH, or an explicit `CHROME_BIN` executable). They use Node's child-process
capabilities and Chrome's DevTools pipe, with an isolated browser context per
scenario and a temporary profile inside the test directory that is removed on
exit. They exercise native mouse/keyboard preparation, editing, submission, Run
and reset; literal learner-text rendering; scoped storage and injected
storage-error recovery; observed frontend-only network traffic;
accessibility-tree labels/live regions; JavaScript-disabled guide reading; and
desktop/mobile layout. Real browser navigation checks every learning destination
against the served local pages and section targets, including the return to saved
Demo state and JavaScript-disabled guide reading. These checks cover consumed
content and behavior, not source-token presence or external availability.
Native history coverage observes a genuine trusted, persisted `pageshow` event
after browser Back; it is not just a manually dispatched lifecycle event.
No package installation, external service, or
simulated API server is needed. These checks do not replace assistive-technology
or real-tenant integration review.
