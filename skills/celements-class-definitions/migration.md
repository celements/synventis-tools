# Migrate An Existing XClass

Use the [creation guide](SKILL.md) for the definition, fields, and Spring wiring.
This guide covers what to preserve when replacing a legacy writer or refactoring
an existing `ClassDefinition`.

## Inventory The Existing Schema

For an imperative writer, start with `initClasses()` or the equivalent
initializer. Follow the methods that modify and save a `BaseClass`, often named
`get...Class()`. A getter that only returns a class reference is not another
schema. Check `*ClassConfig` interfaces, constants, and the persisted XClass for
the exact class and property names, including case. Search queries, scripts,
templates, and mappings for callers and references. Check whether the writer
does other work, such as initializing documents or migrating data.

For an existing `ClassDefinition`, start from its declared fields. If it uses
the old no-arg superclass constructor or strings in field builders, convert to
the `ClassReference` pattern. Move any XWiki registration on the refactored
definition to Spring as described in the creation guide. Preserve the expected
lookup name or update its callers; see `celements-component`.

## Preserve The Schema

- **Names and field settings:** Keep the persisted `Space.Document` and
  property names even if Java names change. Compare the generated XWiki
  property types and settings, including labels, sizes, defaults, validation,
  date formats, list options, display settings, cardinality, and separators.
- **Mapping:** Set `isInternalMapping()` to `true` for a class whose old writer
  called `setCustomMapping("internal")`. In `ImageMapClasses` in
  `celements-core`, `Classes.ImageMapConfigClass` sets this mapping;
  `Classes.ImageMapClass` does not. Check each XClass separately. Other custom
  mappings need separate handling; the flag does not create a Hibernate mapping.
- **Booleans:** The old `BooleanField.Builder.displayType(...)` sets a
  dictionary key, not the widget type. Use `dictionaryKey(...)` for non-default
  labels and `displayFormType(...)` for the widget. Omit the dictionary key for
  the default `yesno`. See [CELDEV-1250](https://synjira.atlassian.net/browse/CELDEV-1250).
- **Value representation:** `StaticListField` with `multiSelect(false)` still
  exposes a `List<T>`. Verify existing values and queries before switching to
  a scalar field or changing how a value, such as a reference, is serialized.

## Hand Over Schema Creation

1. Check [who owns schema creation](SKILL.md#wire-schema-creation) before adding
   a writer. When replacing a `ClassCollection` with a package, use the old
   `getConfigName()` as the starting point for the package name, not the
   component hint. Preserve a package name that is already deployed. The two
   activation names can differ: PageType uses `pagetype` for the package and
   `celPageTypeClasses` for the legacy collection.
2. If deployments still use `celements.classcollections` or
   `XWikiPreferences.activated_classcollections`, migrate that configuration or
   use `AbstractLegacyClassPackage`. Its `getLegacyName()` must match the old
   `getConfigName()`. The fallback requires that the matching
   `IClassCollectionRole` remain registered and throws if it is missing. See
   [CELDEV-516](https://synjira.atlassian.net/browse/CELDEV-516).
3. Once the new path covers the intended wikis, remove calls that write the
   migrated schemas from `initClasses()` and any other old writer paths. Keep
   non-migrated classes working. The **separate legacy collection** can stay
   registered while activation or callers still need it. That is not an exception
   to Spring registration for the new or refactored definitions.

## Verify The Handover

- **Schema:** Compare `generateXClass(definition)` with the old generated schema
  or a persisted schema fixture. Check for wiki-local fields or overrides before
  enabling the writer: when the creator detects a change, it replaces the
  `BaseClass` rather than merging it. Dropping a declared field or changing only
  the order may not trigger a save by itself.
- **Wiring:** Use the [automated checks](SKILL.md#automated-checks) where
  applicable. Verify package membership, one writer per XClass, and a repeat run
  without unintended saves. If retaining legacy activation, test with only the
  legacy setting present; modern activation skips the fallback. For deployment
  configuration, see [live-wiki verification](SKILL.md#optional-verify-on-a-running-wiki).
- **Consumers and data:** Use typed field constants at read/write sites and keep
  missing-value, translation, and selection behavior. Where a caller needs the
  class document reference, bind the local class reference to the intended wiki
  with `getLocalClassRef().getDocRef(wikiRef)`. Check existing objects and queries.
  A rename or incompatible type, cardinality, or serialization change needs an
  explicit data migration; updating the schema does not convert XObject values.

## Migration Examples

- [Blog PR #70](https://github.com/celements/celements-blog/pull/70) /
  [CELDEV-512](https://synjira.atlassian.net/browse/CELDEV-512): six schemas move
  to Spring definitions in `BlogClassPackage`, with `blog` retained for
  activation. `ReceiverEmailClass` keeps `Celements2.ReceiverEMail` as its
  persisted name. This is a staged migration: some callers still use the old
  reference helpers and constants.
- [Cells migration](https://github.com/celements/celements-core/commit/ecfcb32dfcbae60ca97e4aea4e764df7bfe540c3):
  `PageDepCellConfigClassTest` compares the old schema to the one generated from
  the new definition. Reuse the comparison, not the historical test setup.
- [Course migration](https://github.com/celements/celements-course/commit/100d339b15b22478177cca96b0dcd780445323af)
  and [follow-up](https://github.com/celements/celements-course/commit/491b697a31f14f4994abaa657e4c479a849a2f8f):
  the participant definition gains a scalar status field and typed callers; the
  follow-up fixes list queries and a date default. Treat the scalar change as
  behavior to verify, not a default migration step.
