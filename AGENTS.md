# AGENTS.md

Guidance for coding agents working in this repo, written from the **appverifier**
app's perspective (the mDL/mdoc reader app under `appverifier/`). Other modules are
noted only where appverifier depends on them.

## What this repo is

Multi-module Kotlin (mostly Kotlin Multiplatform) monorepo, Gradle-built, root
project name `MultipazProject`. `appverifier` is a plain Android app
(`com.android.mdl.appreader`) that acts as an mdoc/mDL **reader/verifier**: it
builds a request for a set of credential fields, sends it over BLE/NFC to a
holder device (via the `multipaz` library), and displays the response.

There is a sibling app, `wallet/`, which is the **holder** side — don't confuse
the two when grepping for "credential".

## Module map (appverifier's dependency slice)

- `appverifier/` — the reader app itself. All app-level code below.
- `multipaz/` — core mdoc/CBOR/crypto/transport library (`org.multipaz.*`).
  Defines `DocumentTypeRepository`, transport, engagement, session code.
- `multipaz-doctypes/` — **canonical credential type definitions** live here
  (see below). appverifier depends on this but does not define its own field
  lists from scratch.
- `multipaz-compose/` — shared Compose UI helpers used across apps.
- `wallet/` — the holder/issuance app (not used by appverifier, but useful for
  understanding the other end of a transfer if you need to test end-to-end).

## Where credential types & fields are defined

Two layers — don't edit the wrong one.

### 1. Canonical field definitions — `multipaz-doctypes`

Every credential type's docType/namespace, and its full list of data elements
(identifier, display name, description, mandatory/optional, `DocumentAttributeType`,
sample value) is defined as a Kotlin `object` in:

```
multipaz-doctypes/src/commonMain/kotlin/org/multipaz/documenttype/knowntypes/
    DrivingLicense.kt          # mDL, org.iso.18013.5.1.mDL
    EUPersonalID.kt            # EU PID, eu.europa.ec.eudi.pid.1
    VehicleRegistration.kt     # mVR, nl.rdw.mekb.1
    VaccinationDocument.kt     # miCOV, org.micov.1
    PhotoID.kt
    GermanPersonalID.kt
    EUCertificateOfResidence.kt
    UtopiaMovieTicket.kt / UtopiaNaturalization.kt  # test/sample types
```

Each object exposes a `getDocumentType(): DocumentType` built from a list of
`DocumentAttribute`s. This is the single source of truth for "what fields does
credential X have" — appverifier never hardcodes a field's metadata, only which
*subset* of identifiers to request (see layer 2).

**To add a brand-new credential type**: create a new object here following the
`EUPersonalID.kt` pattern (docType/namespace consts, list of `DocumentAttribute`,
`DocumentType.Builder` wiring). This is shared library code — per `CONTRIBUTING.md`,
public API here needs KDoc and should be treated as something 3rd parties depend on.

### 2. Runtime registration — `appverifier/.../VerifierApp.kt`

The reader app only knows about types that are explicitly registered into its
`DocumentTypeRepository` instance:

```
appverifier/src/main/java/com/android/mdl/appreader/VerifierApp.kt:44-85
```

```kotlin
documentTypeRepositoryInstance = documentTypeRepository
documentTypeRepositoryInstance.addDocumentType(EUPersonalID.getDocumentType())
// DrivingLicense / VehicleRegistration / VaccinationDocument are currently
// commented out here — see "known gap" below.
```

**To make a new (or currently-disabled) type available in the app, add a line
here.** If it's not registered, `CreateRequestViewModel.getRequestDocument()`
will `!!`-crash with an NPE when a user selects a preset that needs it.

> ⚠️ Known gap (as of this writing): only `EUPersonalID` is registered.
> `DrivingLicense`, `VehicleRegistration`, and `VaccinationDocument` are
> commented out even though the UI still offers mDL/mVR/miCOV presets that
> depend on them — selecting those presets currently NPEs. If you're asked to
> "fix the mDL request crash," this is almost certainly it.

### 3. docType/namespace string constants — `RequestDocument.kt`

```
appverifier/src/main/java/com/android/mdl/appreader/document/RequestDocument.kt
```

Local convenience constants (`MDL_DOCTYPE`, `MDL_NAMESPACE`, `MVR_DOCTYPE`,
`MICOV_DOCTYPE`, `MICOV_VTR_NAMESPACE`, `MICOV_ATT_NAMESPACE`, `EU_PID_DOCTYPE`)
duplicating the strings from the `multipaz-doctypes` objects, used to avoid
importing the doctype objects everywhere in app code. Keep these in sync with
layer 1 if a docType string ever changes.

### 4. UI presets — which fields get requested for which button

```
appverifier/src/main/java/com/android/mdl/appreader/home/RequestingDocumentState.kt   # the list of presets (data class fields)
appverifier/src/main/java/com/android/mdl/appreader/common/CreateRequestDropDown.kt   # renders them as FilterChips
appverifier/src/main/java/com/android/mdl/appreader/home/CreateRequestViewModel.kt    # calculateRequestDocumentList(): preset -> actual element-identifier filter
```

Presets today: Over 18, Over 21, mDL mandatory fields, full mDL, mDL for US
transportation, custom mDL, mVR (full), miCOV (full), EU PID (full), mDL+miCOV
linkage.

`CreateRequestViewModel.calculateRequestDocumentList()` is where preset ->
concrete field list happens. Some presets hardcode an inline `listOf("sex",
"portrait", ...)` of element identifiers; others filter by `el.mandatory`; the
"full"/"custom" presets and EU PID just take everything (or, for EU PID, a
user-toggled subset via `ToggleableFieldList.kt`).

**To add a new preset** (e.g. a new subset of an existing credential type):
1. Add a `DocumentElementsRequest` field to `RequestingDocumentState.kt`.
2. Wire it into the toggle logic in `CreateRequestViewModel.onRequestUpdate()`.
3. Add its filter branch in `calculateRequestDocumentList()`.
4. Add a chip for it in `CreateRequestDropDown.kt` (or `ToggleableFieldList.kt`
   if it needs per-field checkboxes like EU PID does).
5. Add a display string to `currentRequestSelection` in `RequestingDocumentState.kt`.

**To add a new full credential type to the UI** (beyond just registering it,
layer 2): repeat the above, using `mVR`/`micov`/`euPid` as templates — they're
the "request everything, no per-preset filtering" case.

## How a request actually gets sent (for context, not usually where you edit)

`RequestDocumentList` (built by `CreateRequestViewModel`) is handed to
`appverifier/src/main/java/com/android/mdl/appreader/transfer/TransferManager.kt`,
which drives the `multipaz` library's session/transport code (BLE/NFC
engagement, device request/response CBOR) and produces a `TransferStatus` the
UI observes.

## Conventions

- Kotlin style: see `CODING-STYLE.md` — 120-col lines, `UiTest`/`IsoMdocType`
  style capitalization (not `UITest`/`ISOMDocType`).
- PR/commit conventions: see `CONTRIBUTING.md` — small focused commits, no
  drive-by unrelated cleanups, public API needs KDoc, update `CHANGELOG.md`
  for notable changes, code must have unit or manual test coverage
  (`TESTING.md`).
- appverifier module namespace: `com.android.mdl.appreader`. Package layout
  mirrors feature areas: `home/` (request-creation UI + view model), `document/`
  (docType/request models), `transfer/` (BLE/NFC session), `fragment/`
  (legacy-style fragments for transfer/results screens), `settings/`,
  `trustmanagement/`, `readercertgen/` (reader auth cert generation), `util/`.

## Build / test

Standard Gradle multi-module build from repo root:

```
./gradlew :appverifier:assembleDebug
./gradlew :appverifier:testDebugUnitTest
```

Existing appverifier unit tests worth using as a pattern when adding preset
logic: `appverifier/src/test/java/com/android/mdl/appreader/home/RequestCreationTest.kt`
and `RequestingDocumentStateTest.kt`.

## Orientation tips for agents

- If asked "what fields does credential X expose," go straight to
  `multipaz-doctypes/.../knowntypes/X.kt` — don't try to derive it from
  appverifier's filtered request lists, which are subsets.
- If asked "why does requesting mDL/mVR/miCOV crash," check `VerifierApp.kt`
  registration first (see known gap above) before looking anywhere else.
- If asked to add a new selectable request in the app UI, touch all four files
  in "UI presets" above — missing one leaves the feature half-wired (compiles,
  but the chip won't do anything or the toggle won't reset correctly).
- `wallet/` is the counterpart holder app; only look there if you need to
  understand or simulate the other side of a transfer, not for verifier logic.
