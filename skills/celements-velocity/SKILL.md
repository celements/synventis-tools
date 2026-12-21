---
name: celements-velocity
description: Use for Apache Velocity templates in Celements or Progon projects.
---

# Celements Velocity

## Choose the Technology

Use Velocity for server-rendered markup, template composition, configuration, and small orchestration tasks. Prefer Java and Spring MVC for request handling, domain logic, or complex server behavior. Prefer Vue.js or an existing frontend component for substantial client interaction. Do not rewrite a working template solely because it uses Velocity. Assess older templates critically because historical usage was broader.

## Use Velocity 1.7

Write VTL compatible with Apache Velocity 1.7 and consult its official [VTL reference](https://velocity.apache.org/engine/1.7/vtl-reference.html) and [user guide](https://velocity.apache.org/engine/1.7/user-guide.html). Verify any newer Velocity example before use. Current XWiki documentation is not authoritative for Celements, which forked XWiki long ago.

## Runtime Configuration

Shared defaults are defined in `org.xwiki.velocity.internal.DefaultVelocityConfiguration` in the `celements-base/celements-xwiki-velocity` module. Applications can override properties and tools through `velocity.properties` and `velocity.tools` in `WEB-INF/xwiki.properties`. Check the target application's overrides when behavior differs from the shared defaults.

- **Null assignment:** With the Celements default `directive.set.null.allowed=true`, `#set($value = ...)` removes the local binding for a simple variable when the result is null. Assign directly without an empty-string initializer. In a chained context, removing the local binding can reveal an inherited value with the same name. If the result must render blank instead, assign `''` explicitly on the null path.
- **Inline macros:** `velocimacro.permissions.allow.inline.local.scope=true` makes inline macro definitions local to the defining template. Do not assume another template can call them. This setting controls macro visibility, not the scope of variables assigned inside a macro.
- **Java access:** Celements uses secure introspection and deprecated API checks. A public Java method is not necessarily callable from VTL; prefer the exposed ScriptServices and verify their template usage.

## Keep Templates on Disk

Store substantial VTL in version-controlled `.vm` files and compose it with `#parse('path/to/template.vm')`. Keep Wiki or XAR content limited to integration, reuse shared templates, and do not use `#evaluate` as a substitute for disk templates. Move complex logic to Java when practical; otherwise split it into focused templates.

## Verify ScriptServices

Prefer Celements ScriptServices exposed as `$services.<name>` over new `$xwiki.xxx` calls. Before using a service, inspect current `.vm` usages, its Java `ScriptService` implementation, and focused tests. Services commonly include `reference`, `modelAccess`, `url`, `rightsAccess`, `date`, `json`, and `celementsweb`; this is not a complete API list. Do not mechanically replace legacy calls or invent an unverified service contract.

Resolve and serialize document references through `$services.reference` when the target service supports reference objects. Do not manually assemble or split document names without first checking the service API.

## Render Safely

Use `$!value` (or `$!{value}` next to adjacent text) when a missing value should render as blank. Use `#if` only when absence should change the markup or behavior.

Encode every dynamic value for its destination:

- HTML text or attributes: `$escapetool.html(...)` or the surrounding template's established XML convention.
- JavaScript: `$escapetool.javascript(...)`.
- URLs: `$escapetool.url(...)`; also HTML/XML-encode a URL rendered in an attribute.
- JSON: `$services.json.newBuilder()`, not string concatenation.

## Protect Mutations

Before any request-triggered save, delete, or other mutation, check authorization with `$services.rightsAccess` and validate CSRF with `$services.csrf.isTokenValid(...)`. Hiding UI controls is not authorization. Delegate complex mutations to secured Java controllers or services.

## Review Flow

1. Confirm that Velocity fits the responsibility and that substantial VTL resides on disk.
2. Check syntax against Velocity 1.7 sources. For runtime behavior, check the Celements configuration and application overrides rather than assuming upstream defaults.
3. Trace changed service calls to local implementations and tests.
4. Classify each dynamic output context and each request-triggered mutation.
5. Verify quiet references, encoding, authorization, and CSRF handling from those classifications.
