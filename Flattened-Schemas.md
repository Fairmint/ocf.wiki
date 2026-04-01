# Flattened Schemas (rag/)

The `rag/` directory contains AI-optimized versions of OCF schemas. Standard OCF schemas use `$ref` and `allOf` for composition and inheritance, which forces AI agents to chase reference chains across dozens of files. The flattened schemas resolve all references into single self-contained JSON files -- one per object type -- so an agent can load exactly the schema it needs with zero indirection.

## Directory Structure

```
rag/
├── schema/      # 180 flattened .schema.optimized.json files
├── template/    # 10 empty OCF file templates (one per file type)
├── archive/     # ocf_files.optimized.json (file type → object type mapping)
└── doc/         # (reserved for future documentation)
```

## schema/ -- Flattened Schemas (180 files)

### Base Schemas (48 files)

These cover every non-transaction object and simple transaction type. Each file is a fully resolved JSON Schema with no external references.

Examples:
- `stakeholder.schema.optimized.json` -- complete Stakeholder schema with all nested types (Name, Address, ContactInfo, enums) inlined
- `stock-issuance.schema.optimized.json` -- StockIssuance transaction with all inherited fields resolved
- `documentsfile.schema.optimized.json` -- OCF Documents file container schema
- `vesting-start.schema.optimized.json` -- VestingStart transaction

### Transaction Variant Schemas (132 files)

Convertible and warrant issuances have combinatorial complexity: each can have different conversion triggers, conversion rights, and conversion mechanisms. Rather than forcing agents to compose these at runtime, every valid combination is pre-flattened into its own file.

**Naming convention:** `tx-{issuance-type}_{trigger}_{conversion-right}_{conversion-mechanism}.schema.optimized.json`

| Segment | Possible Values |
|---------|----------------|
| **Issuance type** | `convertible-issuance`, `warrant-issuance` |
| **Trigger** | `automatic-on-condition`, `automatic-on-date`, `elective-at-will`, `elective-in-range`, `elective-on-condition`, `unspecified` |
| **Conversion right** | `convertible-conversion-right`, `stock-class-conversion-right`, `warrant-conversion-right` |
| **Conversion mechanism** | `convertible-note-conversion`, `custom-conversion`, `fixed-amount-conversion`, `fixed-percent-of-capitalization-conversion`, `pps-based-conversion`, `ratio-conversion`, `safe-conversion`, `valuation-based-conversion` |

Example: `tx-convertible-issuance_elective-at-will_convertible-conversion-right_safe-conversion.schema.optimized.json` is a convertible issuance with an elective-at-will trigger, using a convertible conversion right with SAFE conversion mechanics.

## template/ -- Empty OCF File Templates (10 files)

One template per OCF file type, pre-populated with the correct `$schema` reference and `file_type` constant. Use these as starting points when generating OCF packages:

- `Manifest.ocf.json`
- `Stakeholders.ocf.json`
- `StockClasses.ocf.json`
- `StockPlans.ocf.json`
- `VestingTerms.ocf.json`
- `Financings.ocf.json`
- `Transactions.ocf.json`
- `Valuations.ocf.json`
- `Documents.ocf.json`
- `StockLegendTemplates.ocf.json`

Each has an empty `items` array ready to fill:
```json
{
  "$schema": "https://raw.githubusercontent.com/.../StakeholdersFile.schema.json",
  "file_type": "OCF_STAKEHOLDERS_FILE",
  "items": []
}
```

## archive/ -- File Type Mapping

`ocf_files.optimized.json` maps each OCF file type to its valid object types. Use this to determine which objects belong in which file:

```json
{
  "TransactionsFile": {
    "items": ["ConvertibleAcceptance", "StockIssuance", "VestingStart", ...],
    "file_type": "OCF_TRANSACTIONS_FILE"
  },
  "StakeholdersFile": {
    "items": ["Stakeholder"],
    "file_type": "OCF_STAKEHOLDERS_FILE"
  }
}
```

## Usage

When an AI agent needs to generate or validate a specific OCF object:

1. Look up which file type the object belongs to using `rag/archive/ocf_files.optimized.json`
2. Load the corresponding flattened schema from `rag/schema/` for the exact object type
3. For convertible/warrant issuances, pick the variant file matching the specific trigger + conversion right + mechanism combination
4. Use the template from `rag/template/` as the output file skeleton
