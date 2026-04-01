# Schema Patterns and Types

## Object References

Objects link via `id` fields:
- `stakeholder_id` → STAKEHOLDER.id
- `stock_class_id` → STOCK_CLASS.id
- `security_id` → Transaction that created the security (TX_*_ISSUANCE.id)
- `vesting_terms_id` → VESTING_TERMS.id
- `stock_plan_id` → STOCK_PLAN.id

## Security Lifecycle Tracking

Each issuance transaction creates a security with unique `security_id`. Subsequent transactions reference this `security_id`:
- Exercise: `security_id` points to option/warrant, `resulting_security_ids` points to new stock
- Conversion: `security_id` points to convertible, `resulting_security_ids` points to new stock
- Transfer: `security_id` points to transferred security, `resulting_security_ids` points to recipient's new holding
- Cancellation: `security_id` points to cancelled security

## Vesting Conditions Structure

VESTING_TERMS contains `vesting_conditions` array. Each condition has:
- `id`: Unique condition identifier
- `trigger`: Trigger type (VESTING_START_DATE, VESTING_SCHEDULE_RELATIVE, VESTING_EVENT, etc.)
- `portion`: Fraction vesting (numerator/denominator)
- `next_condition_ids`: Links to subsequent conditions

Example 4-year/1-year cliff:
```json
{
  "vesting_conditions": [
    {
      "id": "start",
      "trigger": {"type": "VESTING_START_DATE"},
      "next_condition_ids": ["cliff"]
    },
    {
      "id": "cliff",
      "portion": {"numerator": "12", "denominator": "48"},
      "trigger": {
        "type": "VESTING_SCHEDULE_RELATIVE",
        "period": {"length": 12, "type": "MONTHS"},
        "relative_to_condition_id": "start"
      },
      "next_condition_ids": ["monthly"]
    },
    {
      "id": "monthly",
      "portion": {"numerator": "1", "denominator": "48"},
      "trigger": {
        "type": "VESTING_SCHEDULE_RELATIVE",
        "period": {"length": 1, "type": "MONTHS", "occurrences": 36},
        "relative_to_condition_id": "cliff"
      }
    }
  ]
}
```

## Conversion Mechanisms

Different convertible types use specific conversion mechanisms:

**SAFE:** SAFEConversionMechanism
- `conversion_discount`: Discount percentage (e.g., 0.20 for 20%)
- `conversion_valuation_cap`: Cap amount in Monetary type
- `conversion_mfn`: Boolean for Most Favored Nation
- `conversion_timing`: PRE_MONEY or POST_MONEY

**Note:** NoteConversionMechanism
- `interest_rates`: Array of interest rate terms
- `day_count_convention`: 30/360, ACTUAL/360, ACTUAL/365, etc.
- `interest_payout`: ACCRUED or PAID_IN_KIND
- `conversion_discount`: Discount percentage
- `conversion_valuation_cap`: Cap amount

## Core Data Types

### Monetary Type

All money amounts use Monetary type:
```json
{
  "amount": "1000000.00",
  "currency": "USD"
}
```

### Numeric Type

Share counts, ratios, decimals use Numeric type (string to preserve precision):
```json
"quantity": "100000.00"
```

### Date Type

Dates use ISO 8601 format (YYYY-MM-DD):
```json
"date": "2024-01-15"
```

## Common Enumerations

### StakeholderType
- INDIVIDUAL
- INSTITUTION

### StakeholderRelationshipType
- FOUNDER
- EMPLOYEE
- ADVISOR
- CONSULTANT
- INVESTOR
- DIRECTOR
- OFFICER
- PARTNER

### StockClassType
- COMMON
- PREFERRED

### ConvertibleType
- NOTE
- SAFE

### CompensationType
- OPTION
- OPTION_NSO (Non-Qualified)
- OPTION_ISO (Incentive)
- RSU (Restricted Stock Unit)
- RSA (Restricted Stock Award)
- STOCK_APPRECIATION_RIGHT

### VestingTriggerType
- VESTING_START_DATE
- VESTING_SCHEDULE_RELATIVE
- VESTING_SCHEDULE_ABSOLUTE
- VESTING_EVENT

## Validation Requirements

AI agents must ensure:

1. **Unique IDs:** Every object has unique `id`
2. **Valid References:** All `*_id` fields reference existing objects
3. **Chronological Consistency:** Transaction dates follow logical order (issuance before exercise/conversion)
4. **Required Fields:** All schema-required fields populated
5. **Enum Values:** Use exact enum values from schema
6. **Numeric Precision:** Use string format for Numeric type to avoid floating point errors
7. **Security Tracking:** Conversions/exercises link via `security_id` and `resulting_security_ids`
8. **Balance Consistency:** Partial transfers create `balance_security_id` for remainder

## Schema Documentation

### Primary Schemas

[File Schemas](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/tree/main/schema/files): Container schemas for each OCF file type

[Object Schemas](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/tree/main/schema/objects): Non-transactional objects (Issuer, Stakeholder, StockClass, etc.)

[Transaction Schemas](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/tree/main/schema/objects/transactions): All transaction types organized by category

[Type Schemas](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/tree/main/schema/types): Reusable type definitions (Monetary, Date, Address, etc.)

[Enum Schemas](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/tree/main/schema/enums): Enumeration definitions

[Primitive Schemas](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/tree/main/schema/primitives): Base classes for inheritance

### Key Type Definitions

[Monetary](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/types/Monetary.schema.json): Money amounts with currency

[Numeric](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/types/Numeric.schema.json): Precise decimal numbers as strings

[Date](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/types/Date.schema.json): ISO 8601 dates

[Address](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/types/Address.schema.json): Structured addresses

[ContactInfo](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/types/ContactInfo.schema.json): Contact information

[Name](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/types/Name.schema.json): Person or entity names

### Conversion-Related Types

[Conversion Mechanisms](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/tree/main/schema/types/conversion_mechanisms): Conversion formula types

[Conversion Rights](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/tree/main/schema/types/conversion_rights): Stock class conversion rights

[Conversion Triggers](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/tree/main/schema/types/conversion_triggers): Conversion trigger types

### Vesting-Related Types

[Vesting Types](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/tree/main/schema/types/vesting): Vesting condition and trigger types

## Sample Files

[Sample Transactions](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/samples/Transactions.ocf.json): Complete examples of all transaction types

[Sample Stakeholders](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/samples/Stakeholders.ocf.json): Individual and institutional stakeholder examples

[Sample Stock Classes](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/samples/StockClasses.ocf.json): Common and preferred stock examples

[Sample Vesting Terms](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/samples/VestingTerms.ocf.json): Various vesting schedule examples

[Sample Manifest](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/samples/Manifest.ocf.json): Root manifest file example

## External Resources

[OCF Documentation](https://open-cap-table-coalition.github.io/Open-Cap-Format-OCF/): Auto-generated comprehensive documentation

[Coalition Website](https://www.opencaptablecoalition.com/): Open Cap Table Coalition information

[GitHub Repository](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF): Source repository with schemas and tools

[JSON Schema Specification](https://json-schema.org/): Understanding JSON Schema validation
