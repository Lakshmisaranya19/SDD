# Element Types in prooph board — Summary

**Source:** [prooph board Docs – Element Types](https://flow.prooph-board.com/docs/element-types#see-also)

---

## Overview

In **prooph board**, an **Element Type** is a TypeScript type definition declared in an element's **Type** tab (in the Right Sidebar) that describes the structure of data associated with that element.

- **Typechecking in Play Functions:** Enables compile-time validation and intelligent autocomplete inside **Exploration Mode** play functions.
- **Implementation Blueprint:** Acts as an executable contract for developers and AI build agents when generating APIs, services, and database schemas.

---

## 1. Declaring & Structuring Element Types

Standard TypeScript syntax is used to define a `Payload` type:

```ts
type Payload = {
  name: string;
  email: string;
  age: number;
};
```

### Common Type Patterns
- **Enums for Status Values:** Use string union types for constrained values (e.g., `'new' | 'in_progress' | 'completed' | 'cancelled'`).
- **Nested Objects:** Support complex hierarchies and optional fields (`phone?: string`).
- **Arrays and Collections:** Use `T[]` or `Array<T>` syntax for lists of primitives or structured objects.

---

## 2. JSON Schema Validation Annotations

You can attach JSON Schema validation constraints to fields using **JSDoc comments** (`/** @tag value */`) so the definition remains valid TypeScript with live type-checking and editor autocomplete (type `@` inside a JSDoc comment to view supported tags):

| Annotation | Applies To | Purpose |
| :--- | :--- | :--- |
| `@format` | `string` | Named format (`uuid`, `date-time`, `email`, `uri`, etc.) |
| `@pattern` | `string` | Regular expression pattern constraint |
| `@minLength` / `@maxLength` | `string` | Minimum / maximum character length |
| `@minimum` / `@maximum` | `number` | Inclusive lower / upper numeric bound |
| `@exclusiveMinimum` / `@exclusiveMaximum` | `number` | Exclusive lower / upper numeric bound |
| `@multipleOf` | `number` | Value must be a multiple of the specified number |
| `@minItems` / `@maxItems` | `array` | Minimum / maximum item count |
| `@uniqueItems` | `array` | Enforces unique elements in an array |
| `@default` | `any` | Default value when none is provided |
| `@title` / `@description` | `any` | Human-readable label / field documentation |

> **Note:** Annotations currently serve as documentation and editor autocomplete rather than runtime enforcement in Exploration Mode.

---

## 3. Referencing Other Types & `RuntimeState`

All **Information** elements in a chapter are automatically aggregated into a global `RuntimeState` type structured by context and element name (`RuntimeState['Context']['Element']`).

- **Reusing Information Types:** Reference existing Information elements via index types and TypeScript utility helpers (`Partial`, `Omit`, `Pick`) instead of duplicating definitions across Commands and Events:
  ```ts
  type Payload = Omit<RuntimeState['Leads']['Lead'], 'id' | 'createdAt' | 'updatedAt'>;
  ```
- **Cross-Context & Chapter Scope:**
  - *Exploration Mode:* Type references only resolve across Information elements within the **same chapter**.
  - *Implementation Mode:* Production code generation resolves cross-chapter references via module imports/exports.

---

## 4. Typechecking in Play Functions & Best Practices

- **Compile-Time Safety:** Play functions (`play('Add Lead', async ({ payload }) => { ... })`) automatically infer the element's `Payload` structure and flag property mismatches at compile time.
- **Best Practices:**
  - Define specific types instead of `any` or generic objects.
  - Prefer union types over plain `string` for fixed status values.
  - Mark optional fields with `?`.
  - Reference `RuntimeState['Context']['Element']` rather than duplicating structures.
  - Add JSDoc comments to document complex fields and keep payloads focused on the element's specific purpose.

---

## 5. Type Availability by Element Type

| Element Type | Type Support | Notes |
| :--- | :--- | :--- |
| **Command** | Payload type | Defines the input data structure |
| **Event** | Payload type | Defines the data structure of the fact |
| **Information** | Payload type | Defines the data structure stored |
| **UI** | Payload type | Defines form data or page state |
| **Automation** | No play type | Automation elements have no dedicated play type |
| **Hot Spot** | No play type | Hot Spot elements have no dedicated play type |
