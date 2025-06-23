## Card API
```mermaid
erDiagram
    CARDDETAILS {
        string card_id
        string card_account_reference
        string cardholder_reference
        string card_status
        string product_type
        string expiry_date
    }
    CARDTOKENDETAILS {
        string token_id
        string funding_card_id
        string token_scheme
        string token_status
        string wallet_code
        string device_type
    }
    TRANSACTIONDETAILS {
        string transaction_id
        string card_id
        string transaction_date_time
        string transaction_status
        string original_currency
        number original_amount
    }
    FEES {
        string fee_name
        decimal fee_amount
        decimal fee_percentage
        string fee_currency
    }
    COMMONERRORRESPONSE {
        string type
        string title
        string detail
        string instance
    }

    CARDDETAILS ||--o{ CARDTOKENDETAILS : "funds"
    CARDDETAILS ||--o{ TRANSACTIONDETAILS : "initiates"
    TRANSACTIONDETAILS ||--|| FEES : "has"
```

## Payment API
- paymentAPI

```mermaid
erDiagram
    PAYMENTSUBMISSIONREQUEST {
        string message_id
        string initiating_party_id
        date   requested_execution_date
        string booking_instruction
    }
    PAYMENTINSTRUCTIONITEM {
        string instruction_id
        string end_to_end_id
        decimal amount
        string currency
        string uetr
    }
    PAYMENTCREDITOR {
        string name
        string postal_address
    }
    PAYMENTDEBTOR {
        string name
        string postal_address
    }
    PAYMENTACCOUNT {
        string identification
        string type
    }
    PAYMENTCREDITORAGENT {
        string bic
        string clearing_member_id
    }
    COMMONERRORRESPONSE {
        string type
        string title
        string detail
        string instance
        integer status
    }

    PAYMENTSUBMISSIONREQUEST ||--o{ PAYMENTINSTRUCTIONITEM : "contains"
    PAYMENTSUBMISSIONREQUEST ||--|| PAYMENTDEBTOR : "initiated_by"
    PAYMENTINSTRUCTIONITEM }o--|| PAYMENTCREDITOR : "to"
    PAYMENTINSTRUCTIONITEM }o--|| PAYMENTCREDITORAGENT : "via"
    PAYMENTCREDITOR ||--|| PAYMENTACCOUNT : "uses"
    PAYMENTDEBTOR ||--|| PAYMENTACCOUNT : "uses"
```

-accountAP
I
```mermaid
erDiagram
    ACCOUNT {
        string id
        string account_identification
        string account_type_code
        string currency
        string designation
        string account_owner
    }
    ACCOUNTBALANCE {
        decimal balance_amount
        string balance_currency
        string balance_type
        date   date
    }
    ACCOUNTTRANSACTION {
        string transaction_id
        decimal amount
        string currency
        string transaction_type
        string bank_transaction_code
        string end_to_end_id
        string instruction_id
        decimal total_charges
        string uetr
    }
    COUNTERPARTY {
        string name
        string postal_address
    }
    COUNTERPARTYACCOUNT {
        string identification
        string type
    }
    COUNTERPARTYAGENT {
        string bic
        string clearing_member_id
    }
    CHARGES {
        decimal amount
        string currency
        boolean charges_included_indicator
        string type
    }

    ACCOUNT ||--o{ ACCOUNTBALANCE : "has"
    ACCOUNT ||--o{ ACCOUNTTRANSACTION : "contains"
    ACCOUNTTRANSACTION }o--|| COUNTERPARTY : "counterparty"
    COUNTERPARTY ||--|| COUNTERPARTYACCOUNT : "uses"
    COUNTERPARTY }o--|| COUNTERPARTYAGENT : "via"
    ACCOUNTTRANSACTION }o--|| CHARGES : "costs"
```

## Pension API

```mermaid
erDiagram
    INSUREDPERSON {
        string birthDate
        string firstName
        string lastName
        string maritalStatus
        PersonId personId
        string sex
    }
    EMPLOYER {
        string employerName
        string employerId
        Industry industry
    }
    PENSIONPROVIDER {
        string providerName
        string portalName
        string portalUrl
        Address providerAddress
        string providerId
    }
    PENSIONPLAN {
        string contractType
        string planName
        string optionalSavingsPlanName
        string planId
    }
    PENSIONSTATEMENT {
        Employer employer
        array pensionPlans
        PensionProvider pensionProvider
        PensionStatementType pensionStatementType
        PersonId personId
        PersonalPensionDetails personalPensionDetails
    }
    PERSONALPENSIONDETAILS {
        integer earliestRetirementAge
        Financing financing
        RetirementCapital retirementCapital
        RiskBenefits riskBenefits
        SalaryData salaryData
        VestedBenefits vestedBenefits
    }
    RETIREMENTCAPITAL {
        CapitalBalance balanceReferenceDate
        CapitalBalanceMandatory balanceMandatoryReferenceDate
        InterestRates interestRates
        RetirementBenefits projectedRetirementBenefits
        LastYearDevelopment lastYearDevelopment
    }
    RISKBENEFITS {
        ChildPensionDisability childPensionDisability
        LumpSumWithoutPensionBenefits lumpSumWithoutPensionBenefits
        MinimalLumpSumWithPensionBenefits minimalLumpSumWithPensionBenefits
        OrphanPensionDeath orphanPensionDeath
        PartnerPensionDeath partnerPensionDeath
        PensionDisability pensionDisability
    }
    SALARYDATA {
        decimal declaredSalary
        EmploymentLevel employmentLevel
        InsuredSalaryMandatory insuredSalaryMandatory
        InsuredSalaryRetirement insuredSalaryRetirement
        InsuredSalaryRisk insuredSalaryRisk
        AdditionalSalary additionalSalary
    }
    VESTEDBENEFITS {
        decimal capitalAt50
        decimal capitalAt50Mandatory
        decimal capitalAtReferenceDate
        decimal capitalAtReferenceDateMandatory
        array divorceWithdrawals
        array homeOwnerhsipWithdrawals
        array voluntaryPurchases
        array pledges
    }
    CAPITALTRANSACTION {
        decimal amount
        date date
        decimal amountMandatory
    }
    PLEDGE {
        decimal amount
        decimal amountMandatory
        string pledgee
        Address pledgeeAddress
    }
    INTERESTRATES {
        decimal interestRateEnvelopingProjection
        decimal interestRateMandatory
        decimal interestRateSupplementaryPurchase
        decimal interestRateSupplementarySaving
    }
    POLICY {
        string contractNo
        date entryDate
        PensionPlan pensionPlan
        PensionProvider pensionProvider
        PersonalPensionDetails personalPensionDetails
        string policyId
        string policyNo
        date referenceDate
        Employer employer
    }

    PENSIONSTATEMENT ||--o{ PENSIONPLAN : "pensionPlans"
    PENSIONSTATEMENT ||--|| EMPLOYER : "employer"
    PENSIONSTATEMENT ||--|| PENSIONPROVIDER : "pensionProvider"
    PENSIONSTATEMENT ||--|| PERSONALPENSIONDETAILS : "personalPensionDetails"

    PERSONALPENSIONDETAILS ||--|| RETIREMENTCAPITAL : "retirementCapital"
    PERSONALPENSIONDETAILS ||--|| RISKBENEFITS : "riskBenefits"
    PERSONALPENSIONDETAILS ||--|| SALARYDATA : "salaryData"
    PERSONALPENSIONDETAILS ||--|| VESTEDBENEFITS : "vestedBenefits"

    POLICY ||--|| EMPLOYER : "employer"
    POLICY ||--|| PENSIONPLAN : "pensionPlan"
    POLICY ||--|| PENSIONPROVIDER : "pensionProvider"
    POLICY ||--|| PERSONALPENSIONDETAILS : "personalPensionDetails"

    RETIREMENTCAPITAL ||--|| INTERESTRATES : "interestRates"

    VESTEDBENEFITS ||--o{ CAPITALTRANSACTION : "divorceWithdrawals"
    VESTEDBENEFITS ||--o{ CAPITALTRANSACTION : "homeOwnerhsipWithdrawals"
    VESTEDBENEFITS ||--o{ CAPITALTRANSACTION : "voluntaryPurchases"
    VESTEDBENEFITS ||--o{ PLEDGE : "pledges"
```

## Mortgage API

```mermaid
erDiagram
    MORTGAGECASE ||--|| APPLICATION : "application"
    MORTGAGECASE ||--|| FINANCING : "financing"
    APPLICATION ||--|| PARTY : "requesting"
    PARTY ||--o{ APPLICANT : "members"
    APPLICATION ||--|| PROPERTYOBJECT : "property"
    FINANCING ||--o{ FINANCINGTRANCHE : "tranches"
    FINANCINGREQUEST }o--|| APPLICATION : "for"
    OFFER ||--|| FINANCINGREQUEST : "based_on"
    OFFER ||--o{ OFFERITEM : "items"
    OFFERITEM }o--|| PRODUCT : "product"
    OFFERITEM }o--|| FINANCINGTRANCHE : "tranche"
    ORDER ||--|| OFFER : "orders"
    ORDER }o--|| MORTGAGE : "creates"
    MORTGAGE ||--|| PRODUCT : "product"
    MORTGAGE ||--o{ PROPERTYOBJECT : "secured_by"
    APPLICANT ||--o{ USEDASSET : "owns"
    USEDASSET }o--|| ASSET : "asset"
    ORDER ||--o{ DOCUMENT : "documents"
```

## Wealth API

- custodyServicesAPI

```mermaid
erDiagram
    CUSTODYACCOUNT ||--|| CLIENT : "owned_by"
    CUSTODYACCOUNT ||--o{ ASSETPOSITION : "holds"
    ASSETPOSITION }o--|| SECURITY : "for"
    CUSTODYACCOUNT ||--o{ CASHBALANCE : "balances"
    ASSETPOSITION ||--o{ TRANSACTION : "transactions"
    TRANSACTION }o--|| COUNTERPARTY : "counterparty"
    TRANSACTION }o--|| SETTLEMENTINSTRUCTION : "settles_via"
    CORPORATEACTIONEVENT ||--o{ TRANSACTION : "results_in"

    STATEMENT ||--|| CUSTODYACCOUNT : "for"
    STATEMENT ||--o{ FEE : "includes"
    TAXWITHHOLDING ||--|| TRANSACTION : "derived_from"
    MARKET ||--o{ SECURITY : "lists"
    CLIENT ||--o{ ACCOUNTBENEFICIARY : "beneficiaries"
```

- tradingAPI

```mermaid
erDiagram
    TRADINGACCOUNT ||--|| CLIENT : "owned_by"
    TRADINGACCOUNT ||--o{ POSITION : "positions"
    POSITION }o--|| INSTRUMENT : "in"
    TRADINGACCOUNT ||--o{ ORDER : "orders"
    ORDER ||--o{ EXECUTIONREPORT : "reports"
    EXECUTIONREPORT }o--|| FILL : "generates"
    FILL }o--|| INSTRUMENT : "of"
    EXECUTIONREPORT }o--|| RISKLIMITCHECK : "risk_checks"

    ORDER }o--|| ALLOCATION : "allocates_to"
    ALLOCATION }o--|| COUNTERPARTY : "counterparty"
    FEE ||--|| FILL : "charged_on"
    MARKET ||--o{ INSTRUMENT : "lists"
```