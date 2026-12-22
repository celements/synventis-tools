---
name: celements-class-definitions
description: Use when creating Celements or Progon ClassDefinitions, ClassFields, or ClassPackages, or migrating an existing XClass from a ClassCollection, BaseClass writer, or older ClassDefinition.
---

# Celements Class Definitions

Use one Java `ClassDefinition` per XClass. The definition declares the class's
wiki-local name and typed fields. The XClass is the schema stored on the XWiki
class document; XObjects hold the values. Registering a bean makes the definition
discoverable but does not create the XClass.

For an existing XClass, read [the migration guide](migration.md) before changing
its definition or replacing its writer.

## Register With Spring

Register all new and refactored `ClassDefinition`s as Spring components. Do not
use XWiki `@Component` or register the definition in `META-INF/components.txt`.
If a concrete compatibility issue requires an exception, explain it and get
explicit user approval first. See `celements-component` for bean naming,
lookup, and registration changes.

## Define The Schema

Extend `AbstractClassDefinition` and pass the same `ClassReference` to the
superclass and each field builder. Declare non-null `ClassField<T>` constants
as `public static final` on the concrete class so field discovery can find them.
Give each field a unique persisted name. Field builders live in
`com.celements.model.classes.fields` in `celements-base/celements-model`.

Example: `CelTagClass` in `celements-features/celements-tag` defines
`Celements.CelTagClass`. Imports are omitted below. Its internal mapping is
specific to this XClass, not a default for new definitions.

```java
@Component(CelTagClass.CLASS_DEF_HINT)
public class CelTagClass extends AbstractClassDefinition implements CelTagClassRole {

  public static final String DOC_NAME = "CelTagClass";
  public static final String CLASS_DEF_HINT = CelementsClassDefinition.SPACE_NAME + "." + DOC_NAME;
  public static final ClassReference CLASS_REF = new ClassReference(SPACE_NAME, DOC_NAME);

  public static final ClassField<String> FIELD_TYPE = new StringField.Builder(
      CLASS_REF, "type").build();

  public static final ClassField<List<String>> FIELD_TAGS = new StringListField.Builder<>(
      CLASS_REF, "tags")
          .multiSelect(true)
          .build();

  public CelTagClass() {
    super(CLASS_REF);
  }

  @Override
  public boolean isInternalMapping() {
    return true;
  }
}
```

## Wire Schema Creation

Choose the creation path based on who owns the XClass, not on which module
contains the definition:

- **An existing package owns it.** Add the definition to that package. For
  example, `KeyValueClass` in `celements-core` belongs to `CelementsClassPackage`
  (named `celements`). It does not need a package of its own.
- **The feature needs its own package.** Create a Spring component extending
  `AbstractClassPackage`. To group beans by type, use a package-specific marker
  interface extending `ClassDefinition`, and return only its members from
  `getClassDefinitions()`. See `CelTagClassRole` and `CelTagClassPackage` in
  `celements-features/celements-tag`.
- **An initializer owns it.** No package is needed. In
  `celements-base/celements-wiki-manager`, `XWikiServerClassInitializer` calls
  `createXClass(serverClass)` during main-wiki initialization.
- **XWiki owns it.** Do not add a package writer. For example, `XWikiGroupsClass`
  provides typed fields for Java, but XWiki creates the schema itself. See
  `IOldCoreClassDef` in `celements-base/celements-model`.

The creator and class lifecycle code are in `com.celements.common.classes` in
`celements-base/celements-model`.

## Automated Checks

- **Schema:** In a JUnit test, call `generateXClass(definition)` on the
  `XClassCreator` bean and assert the expected field names, types, and settings.
  This builds a `BaseClass` without saving it or checking activation. No running
  wiki is needed. For component test setup, see `celements-testing`.
- **Activation:** Test this when changing activation or handover behavior, not
  for every definition. `DefaultXClassCreatorTest` in `celements-model` uses test
  configuration and a mocked store: call the no-argument `createXClasses()` in a
  test wiki context and assert that the class document is saved when active and
  not saved when inactive. Calling `createXClasses(package)` or
  `createXClass(definition)` directly bypasses activation.

## Optional: Verify On A Running Wiki

Use a development or test wiki with the updated code deployed. These steps are
for package-managed classes. An existing active package does not need a new
configuration entry when you add a definition to it.

1. If needed, add the exact package name from `getName()` to
   `celements.classdefinition.active`. For webapp-wide activation, add a line
   such as `celements.classdefinition.active=celtag` to the deployment's
   `WEB-INF/xwiki.properties` and restart the webapp. For wiki-local activation,
   edit the `XWiki.XWikiPreferences` object on that wiki and add the package to
   the property if it is offered by the editor. If the editor does not offer
   that package, use the test webapp configuration instead.
2. On the target wiki, run **Maintenance Helper > Check Celements Classes** as
   a superadmin. If the helper is not linked, open a page's view URL with
   `xpage=overlay&conf=MaintenanceHelper`. The action checks all active packages
   on that wiki; it does not activate them. The check can run asynchronously.
3. Open the expected class document in the class editor (`editor=class` on its
   edit URL) and verify the persisted fields. To confirm creation, start with a
   class document that does not exist on the test wiki. If nothing is created,
   check the server log, package membership and activation, and whether the
   class is listed in `celements.classdefinition.blacklist`.

See the [Class Definitions developer notes](https://synjira.atlassian.net/wiki/spaces/CELDEV/pages/1661173761/Class+Definitions)
for background on definitions, marker interfaces, and packages.
