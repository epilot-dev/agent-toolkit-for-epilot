# Journey block catalog

Verified block shapes, as the Journey Builder emits them. Every block lives
in a step's `uischema` with `type`, `scope`, a UUID `id`, and `options`, plus
a matching key in the step's `schema.properties`.

**The copy-from-existing rule:** this catalog covers the scaffold blocks.
For every other block type (products, addresses, uploads, payment, meter
readings, consents, availability checks, custom App blocks …) read a journey
that already uses it — `search_configuration` with `type: journey`, then
`get_journey` — and adapt the real options object. Block options
are rich and version-dependent; inventing them produces journeys that render
wrong even when the API accepts them.

The rule is for copying the *options* of a block type you have already
chosen, never for choosing the block type. An existing journey is not proof
that a block type is current: older journeys often contain the legacy blocks
below. Choose the block type first (from this catalog and the legacy table),
then look for a journey that uses that type. If the only example you find is
a legacy block, do not copy it.

## Legacy blocks

These block types still render in journeys that already have them, but must
not be added to a new journey or to a new step, and must not be copied from
an existing journey:

| Legacy block (uischema `type`) | Build instead |
| --- | --- |
| Personal Information (`PersonalInformationControl`) | `ContactControl` for the person's details, plus `AccountControl` for company details. When the journey serves both private and business customers, add a journey logic that shows the Account block only for business customers. |
| Entity Finder (`EntityLookupControl`) | An entity datasource for the journey, listed in a Cards block (`CardsControl`) that references it. |
| Attribute editor (`EntityAttributeControl`) | An entity datasource for the journey, used as a prefill variable in a regular input block's `options.defaultValue`. |

In an existing journey that already contains a legacy block, leave the block
as it is unless the user asks you to replace it — replacing it changes the
submission data and the mapping. Do not add another one next to it, and
mention it to the user when it is relevant to their request. When you do
replace one, re-check the mapping afterwards (journey-mappings.md).

### Datasource replacements

A datasource (in the Journey Builder: an **Entity context**, Context tab,
Entities) is a stored query of entities of one schema with its fields and
filters. It belongs to one journey but is not part of the journey document,
so `create_journey` and `update_journey` cannot create it. Until the tools
you have can create datasources, hand that part to the user: ask them to add
the entity context in the Journey Builder and connect it to the block there,
and say why. Reuse a datasource that another block of the same journey
already references, if it fits. Never write a reference to a datasource id
that does not exist — it saves without an error and the block shows nothing.

How a block uses an existing datasource:

- **Cards block lists it:** an entry in the block's
  `uischema.options.references`, keyed by its own new UUID:
  `{ "<refId>": { "id": "<refId>", "referenceType": "datasource",
  "referenceId": "<datasourceId>", "meaning": "datasource" } }`. Copy the
  rest of the Cards options (such as its single- or multi-select mode) from
  a journey that already has a Cards block.
- **Input block prefills from it:** set the block's `options.defaultValue`
  to the variable `{{datasources.<datasourceId>.results[*].<attribute>}}`.
  A prefill variable needs no reference entry on the block.

## ContactControl

Collects customer identity. Typical options:

```json
{
  "mode": "private",
  "requireAge18": false,
  "purposeLabels": ["customer"],
  "fields": {
    "salutation": { "options": ["Mr.", "Ms. / Mrs.", "Other"] },
    "title": { "options": ["Dr.", "Prof.", "Prof. Dr."] },
    "firstName": {},
    "lastName": {},
    "birthDate": {},
    "email": {},
    "telephone": {}
  }
}
```

Only fields present in `fields` render. `purposeLabels` tags the created
contact for GDPR purposes. Use `ContactControl` for every person's details;
never `PersonalInformationControl` (see Legacy blocks).

## AccountControl

Collects company details for business customers, next to a
`ContactControl` for the person. The Journey Builder's new block starts with:

```json
{
  "fields": {
    "companyName": {},
    "email": {},
    "telephone": {},
    "registryCourt": {},
    "registerNumber": {}
  }
}
```

Available fields: `companyName`, `taxId`, `registryCourt`, `registerNumber`,
`email`, `confirmationEmail`, `telephone`. As with `ContactControl`, only
fields present in `fields` render, and a field is mandatory with
`{ "required": true }`. `purposeLabels` works as on `ContactControl`. The
step's `schema.properties` needs `"<block name>": { "type": "object" }`.

For a journey that serves private and business customers, ask which kind of
customer it is first (for example a single-choice block) and show the Account
block only for business customers with a journey logic; copy the logic shape
from an existing journey (journey-anatomy.md, "Logics, rules, context").

## AuthControl

The Login & Registration block: customers sign in to (or register for) a
customer portal inside the journey. A journey has at most one, and with
`settings.authGate` it makes the steps after its step private (SKILL.md,
"Login and private steps"):

```json
{
  "type": "AuthControl",
  "scope": "#/properties/Anmeldung",
  "id": "<new UUID>",
  "options": {
    "portalId": "<portal id>",
    "origin": "END_CUSTOMER_PORTAL",
    "loginMethods": ["sso", "identifiers"]
  }
}
```

The step's `schema.properties` needs `"Anmeldung": { "type": "object" }`.
`portalId` and `origin` identify the portal customers log in to: take them
from that portal's configuration, from an existing journey's Login &
Registration block, or ask the user — never invent them. Which login methods
customers actually see depends on that portal's and the organization's
setup, not on the journey alone.

## ActionBarControl

The step's navigation. One per step, with `hideNextButton: true` on the step
so default navigation does not double up:

```json
{
  "ctaButton": {
    "label": "Absenden",
    "isVisible": true,
    "actionType": "SubmitAndGoNext",
    "targetStepId": "<stepId of the next step>"
  },
  "goBackButton": { "label": "Zurück", "isVisible": false, "actionType": "GoBack" },
  "showPaper": false,
  "stickyOnMobile": true,
  "stickyOnMobileIndex": 1,
  "halfWidth": false
}
```

`actionType` values seen in production journeys: `SubmitAndGoNext` (submits
the journey and moves on — use on the final data step), `GoNext`, `GoBack`.
Keep `stickyOnMobile: true` so the CTA stays reachable on phones.

## ConfirmationMessageControl

The closing message on the confirmation step:

```json
{
  "icon": "check-circle-fill",
  "showCloseButton": true,
  "title": "Vielen Dank!",
  "text": "Wir haben Ihre Anfrage erhalten. Wir werden uns schnellstmöglich bei Ihnen melden.",
  "closeButtonText": "Zurück zur Website"
}
```

The confirmation step usually hides the stepper entirely:
`showStepper: false`, `showStepperLabels: false`, `showStepName: false`,
`showStepSubtitle: false`, `hideNextButton: true`.

## AppBlockControl

A custom journey block from an installed App. Journey Builder emits one
element per block instance; the App must already be installed in the
organisation (`build-epilot-app`), and the values come from its component
(`listInstallations` → `components[]`, or the App's `manifest.json`):

```json
{
  "type": "AppBlockControl",
  "scope": "#/properties/Wallbox Intro",
  "id": "<new UUID>",
  "options": {
    "appId": "<app_id>",
    "componentId": "<component id>",
    "bundleURL": "<configuration.component_url>",
    "tagName": "<configuration.component_tag>",
    "name": "<App name>",
    "showPaper": false,
    "stickyOnMobile": false,
    "stickyOnMobileIndex": 1
  }
}
```

The step's `schema.properties` needs `"Wallbox Intro": { "type": "object" }`
(the block name, as with every other block). If the component declares
`component_args`, copy how their values are stored from a journey that
already configures that block (copy-from-existing rule) rather than guessing
the key. A display-only block should not be `required`; the component itself
decides whether it reports a value through `setValue`.

`bundleURL` is pinned to an App version, so after a new App version is
deployed every journey that embeds the block needs this element updated —
`get_config_impact` on the App (type `app`) lists them.
