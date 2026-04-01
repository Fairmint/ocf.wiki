# Object Types Reference

## Foundational Objects (Non-Transactional)

[ISSUER](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/Issuer.schema.json): Company whose cap table this represents. Required fields: `legal_name`, `formation_date`, `country_of_formation`, `initial_shares_authorized`

[STAKEHOLDER](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/Stakeholder.schema.json): Any person or entity with relationship to the issuer. Required fields: `name`, `stakeholder_type` (INDIVIDUAL or INSTITUTION)

[STOCK_CLASS](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/StockClass.schema.json): Class of stock (Common, Preferred). Required fields: `name`, `class_type`, `default_id_prefix`, `initial_shares_authorized`, `votes_per_share`, `seniority`

[STOCK_PLAN](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/StockPlan.schema.json): Equity compensation plan. Required fields: `plan_name`, `stock_class_id`, `initial_shares_reserved`

[VESTING_TERMS](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/VestingTerms.schema.json): Vesting schedule definition. Required fields: `name`, `vesting_conditions` (array of vesting milestones)

[FINANCING](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/Financing.schema.json): Groups related issuances into financing rounds

[VALUATION](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/Valuation.schema.json): Company valuation at specific date

[DOCUMENT](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/Document.schema.json): Reference to source legal document

## Transaction Types

All transactions inherit from [Transaction](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/primitives/objects/transactions/Transaction.schema.json) primitive and include `date` field.

### Issuance Transactions

[TX_STOCK_ISSUANCE](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/issuance/StockIssuance.schema.json): Issue stock to stakeholder. Required: `stock_class_id`, `share_price`, `quantity`, `stock_legend_ids`. Use for: founder shares, investor purchases, exercise of options/warrants

[TX_CONVERTIBLE_ISSUANCE](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/issuance/ConvertibleIssuance.schema.json): Issue convertible instrument (note or SAFE). Required: `convertible_type` (NOTE or SAFE), `investment_amount`, `conversion_triggers`. Use for: convertible notes, SAFEs

[TX_EQUITY_COMPENSATION_ISSUANCE](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/issuance/EquityCompensationIssuance.schema.json): Issue equity compensation (stock options, RSUs). Required: `stock_class_id`, `compensation_type`, `quantity`. Use for: option grants, RSU grants

[TX_WARRANT_ISSUANCE](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/issuance/WarrantIssuance.schema.json): Issue warrant. Required: `quantity`, `exercise_price`. Use for: warrant agreements

### Conversion Transactions

[TX_CONVERTIBLE_CONVERSION](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/conversion/ConvertibleConversion.schema.json): Convert note/SAFE to equity. Required: `security_id`, `resulting_security_ids`. Use for: qualified financing triggers, maturity conversions

[TX_STOCK_CONVERSION](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/conversion/StockConversion.schema.json): Convert stock to different class. Required: `security_id`, `resulting_security_ids`. Use for: voluntary conversions, automatic conversions

### Exercise Transactions

[TX_EQUITY_COMPENSATION_EXERCISE](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/exercise/EquityCompensationExercise.schema.json): Exercise option/RSU. Required: `security_id`, `resulting_security_ids`. Use for: option exercises, RSU settlements

[TX_WARRANT_EXERCISE](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/exercise/WarrantExercise.schema.json): Exercise warrant. Required: `security_id`, `resulting_security_ids`

### Transfer Transactions

[TX_STOCK_TRANSFER](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/transfer/StockTransfer.schema.json): Transfer shares between stakeholders. Required: `security_id`, `quantity`, `resulting_security_ids`. Use for: secondary sales, gifts

### Adjustment Transactions

[TX_ISSUER_AUTHORIZED_SHARES_ADJUSTMENT](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/adjustment/IssuerAuthorizedSharesAdjustment.schema.json): Adjust total authorized shares. Required: `new_shares_authorized`. Use for: charter amendments

[TX_STOCK_CLASS_AUTHORIZED_SHARES_ADJUSTMENT](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/adjustment/StockClassAuthorizedSharesAdjustment.schema.json): Adjust authorized shares for stock class. Required: `stock_class_id`, `new_shares_authorized`

[TX_STOCK_PLAN_POOL_ADJUSTMENT](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/adjustment/StockPlanPoolAdjustment.schema.json): Adjust option pool size. Required: `stock_plan_id`, `new_shares_reserved`

### Vesting Transactions

[TX_VESTING_START](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/vesting/VestingStart.schema.json): Start vesting clock. Required: `security_id`, `vesting_condition_id`. Use for: employment start date

[TX_VESTING_ACCELERATION](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/vesting/VestingAcceleration.schema.json): Accelerate vesting. Required: `security_id`. Use for: change of control, termination without cause

[TX_VESTING_EVENT](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/vesting/VestingEvent.schema.json): Milestone vesting event. Required: `security_id`, `vesting_condition_id`

### Other Transactions

[TX_STOCK_CANCELLATION](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/cancellation/StockCancellation.schema.json): Cancel stock. Required: `security_id`, `quantity`, `reason_text`

[TX_STOCK_REPURCHASE](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/repurchase/StockRepurchase.schema.json): Repurchase stock. Required: `security_id`, `quantity`, `price`

[TX_STOCK_ACCEPTANCE](https://raw.githubusercontent.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF/main/schema/objects/transactions/acceptance/StockAcceptance.schema.json): Accept previously issued stock. Required: `security_id`
