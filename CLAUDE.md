# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Java library implementing the Peppol ViDA (VAT in the Digital Age) Tax Data Document (TDD) specification. Provides builders, marshallers, and validators for creating TDD XML documents for the ViDA pilot program.

Minimum Java version: **17**

## Build Commands

```bash
# Build everything (runs tests)
mvn clean install

# Build without tests
mvn clean install -DskipTests

# Run tests for a single module
mvn test -pl peppol-vida-tdd

# Run a single test class
mvn test -pl peppol-vida-tdd -Dtest=PeppolViDATDD110BuilderTest

# Run a single test method
mvn test -pl peppol-vida-tdd -Dtest=PeppolViDATDD110BuilderTest#testBasicMinimal
```

## Module Structure

`peppol-vida-bom` is a BOM (`dependencyManagement` only) listing all artifacts below with `${project.version}`; it has no dependencies of its own. Any new artifact module must be added to it.

Three Maven modules with strict build order (each depends on the previous):

1. **`peppol-vida-testfiles`** — Bundles test XML files as classpath resources. `PeppolViDATestFiles` provides programmatic access to valid UBL invoices, credit notes, and TDD documents, as well as to a subset of the official OpenPeppol ViDA Pilot Testing data packages (`PeppolViDAPilotTestData`).

2. **`peppol-vida-tdd-datatypes`** — JAXB-generated data model from `external/schemas/2026-09-14/Peppol-ViDA-TDD.xsd`. Contains `CPeppolViDATDD` (schema constants/resources) and `PeppolViDATDD110Marshaller` (XML serialization). The deprecated TDD v1.0.0 model is generated in parallel from `external/schemas/2026-03-18/` into `…tdd.v2026_03_18` and served by `PeppolViDATDD100Marshaller`.

3. **`peppol-vida-tdd`** — Main business logic. Key entry points:
   - `PeppolViDATDD110Builder` — builds TDD documents from scratch using fluent API; the deprecated `v100.PeppolViDATDD100Builder` still creates TDD v1.0.0 documents
   - `PeppolViDATDDValidator` — Schematron validation using XSLTs in `external/schematron/2026-09-14/`; the deprecated TDD v1.0.0 rules in `external/schematron/2026-06-02/` are kept for legacy documents
   - `PeppolViDATDD110Marshaller` — read/write TDD XML

The library version is available at runtime via `com.helger.peppol.vida.tdd.CPeppolVidaVersion.BUILD_VERSION` (and `BUILD_TIMESTAMP`), read via `BuildVersionInfo` (ph-commons 12.9.2+) from `peppol-vida-tdd-datatypes/src/main/resources/peppol-vida-version.properties`. That file is filtered by Maven (`${project.version}`, `${maven.build.timestamp}`); the `peppol-vida-tdd-datatypes` POM filters `*.properties` resources only.

## Architecture

**Builder pattern** is used throughout with fluent APIs:
```java
new PeppolViDATDD110Builder()
    .taxDataTypeCode(EViDATDDTaxDataTypeCode.SUBMIT)
    .documentScope(EViDATDDDocumentScope.DOMESTIC)
    .reporterRole(EViDATDDReporterRole.SENDER)
    .reportedTransaction(rt -> rt.customizationID(...).profileID(...))
    .build();
```

`build()` returns `null` (not an exception) if required fields are missing.

**UUID v5 generation:** Transaction and document UUIDs are derived from the Peppol ViDA namespace UUID defined in `CViDATDD`.

## Code Conventions

This codebase follows the [Helger framework](https://github.com/phax) conventions:

- **Annotations:** `@NonNull`/`@Nullable` (JSpecify), `@Immutable` for thread-safe classes
- **Preconditions:** `ValueEnforcer.notNull()` — not standard Java assertions
- **Validation:** `_isEveryRequiredFieldSet()` (private check), `isEveryRequiredFieldSet(ErrorList)` (public)
- **Enums** implement `IHasID<String>` for serialization: `EViDATDDTaxDataTypeCode`, `EViDATDDDocumentScope`, `EViDATDDReporterRole`
- **Resources:** `ClassPathResource` for schema/schematron files, accessed via static `_getCL()` method
- **Logging:** `ConditionalLogger` for optional debug/error messages

## JAXB Code Generation

The classes in `peppol-vida-tdd-datatypes/src/main/java/.../jaxb/` are **auto-generated** from the XSD schema using the JAXB Maven plugin. Do not edit them manually — edit the XSD instead and regenerate with `mvn generate-sources`.

## Test Files

Test XML resources live in `peppol-vida-testfiles/src/main/resources/external/`:
- `invoice/good/` — Valid UBL 2.1 invoices
- `creditnote/good/` — Valid UBL 2.1 credit notes
- `tdd/1.1.0/good/` — Valid TDD v1.1.0 documents
- `tdd/1.0.0/good/` — Valid TDD v1.0.0 documents (deprecated, for the legacy validation rules)
- `vida-pilot-testing/` — Unmodified copies from https://github.com/OpenPEPPOL/vida-pilot-testing/ - per test scenario the source Peppol BIS document and the matching non-normative sample TDD

`PeppolViDATestFiles` exposes these as `IReadableResource` collections.
