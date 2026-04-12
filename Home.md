Welcome to the CS690-FinalProject wiki!

## Scenario: Financial Control for Daniel

Daniel often makes small daily purchases, like coffee and breakfast, without tracking the costs. He realizes his bank balance is lower than expected and wishes he had a clearer breakdown of his transactions. While he wants to set budget limits and track upcoming bills like rent and utilities, he feels overwhelmed by traditional spreadsheets.

---

## Business Requirements (BR)
* **BR1:** Provide a simplified, non-spreadsheet interface for expense tracking to avoid user overwhelm.
* **BR2:** Enable users to understand spending habits through clear transaction histories and category-based breakdowns.
* **BR3:** Allow users to set spending limits for categories so they can manage habits intentionally.
* **BR4:** Ensure users stay informed of upcoming financial obligations through bill tracking and timely in-app reminders.

---

## Constraints
* **C1:** The UI will be console-based.
* **C2:** You have to use dotnet latest version (10 currently)
* **C3:** Spending summaries and reminders must be presented in a text-based format suitable for a console application.

---

## Use Cases
### **UC1: Log Daily Expense**
* **Description:** The user records a transaction to track spending on items like morning coffee.
* **Related Requirements:**
    * [FR1: Manual Transaction Entry](https://github.com/zhuyie/CS690-FinalProject/issues/1)
    * [FR2: Category Selection](https://github.com/zhuyie/CS690-FinalProject/issues/2)

### **UC2: View Spending Breakdown**
* **Description:** The user views a categorized summary of their monthly spending.
* **Related Requirements:**
    * [FR3: Transaction History List](https://github.com/zhuyie/CS690-FinalProject/issues/3)
    * [FR4: Spending Summary by Category](https://github.com/zhuyie/CS690-FinalProject/issues/4)

### **UC3: Manage Category Budgets**
* **Description:** The user sets spending limits for specific categories to manage their habits.
* **Related Requirements:**
    * [FR5: Monthly Limit Setting](https://github.com/zhuyie/CS690-FinalProject/issues/5)
    * [FR6: Budget Progress Indicator](https://github.com/zhuyie/CS690-FinalProject/issues/6)

### **UC4: Track Upcoming Bills**
* **Description:** The user inputs and views upcoming payments like rent and utilities.
* **Related Requirements:**
    * [FR7: Bill Entry System](https://github.com/zhuyie/CS690-FinalProject/issues/7)
    * [FR8: Upcoming Bills Ledger](https://github.com/zhuyie/CS690-FinalProject/issues/8)

### **UC5: View Critical Alerts**
* **Description:** Upon launching the application, the user is presented with a summary of upcoming bills, due-soon items, and budget warnings.
* **Related Requirements:**
    * [FR9: Due Date Flags](https://github.com/zhuyie/CS690-FinalProject/issues/9)
    * [FR10: Liquidity Warning](https://github.com/zhuyie/CS690-FinalProject/issues/10)
    * [FR11: Budget Status Indicators](https://github.com/zhuyie/CS690-FinalProject/issues/11)

---

## Requirement Notes
* **Assumption A1:** Transactions, budgets, and bills are stored between application runs so Daniel can review spending over time.
* **Assumption A2:** Reminders are in-app alerts shown when the user opens the application, not external notifications such as email or SMS.
* **NFR1:** The interface should remain simple and menu-driven so a user can log a daily expense with minimal steps.
* **NFR2:** Financial summaries should be understandable in plain text without requiring charts or spreadsheet-style tables.

## Prioritization

This prioritization follows a **MoSCoW** (Must have, Should have, Could have, Won't have) approach, focusing on delivering a Minimum Viable Product (MVP) that addresses Daniel’s core pain point: tracking small, daily expenses without a spreadsheet.

| Priority | Item | Type | Reasoning |
| :--- | :--- | :--- | :--- |
| **P0 (Critical)** | **UC1: Log Daily Expense** | Use Case | The foundation of the app. Without data entry, no other feature functions. |
| **P0 (Critical)** | **FR1, FR2** | Functional | Core mechanics for manual entry and categorization required for BR1. |
| **P0 (Critical)** | **UC2: View Spending Breakdown**| Use Case | Daniel's main pain point is not understanding where his money went after many small purchases. |
| **P1 (High)** | **FR3, FR4** | Functional | Necessary logic for listing history and calculating category totals. |
| **P1 (High)** | **NFR1, NFR2** | Non-Functional | Simplicity and readability are essential to meeting the non-spreadsheet goal. |
| **P2 (Medium)** | **UC4: Track Upcoming Bills** | Use Case | Supports Daniel's need to prepare for rent and utilities after basic tracking is in place. |
| **P2 (Medium)** | **FR7, FR8** | Functional | Logic for bill entry and a ledger of upcoming obligations is needed before reminders are meaningful. |
| **P2 (Medium)** | **UC3: Manage Category Budgets**| Use Case | Daniel explicitly wants to set limits, so budgeting should follow once tracking data exists. |
| **P2 (Medium)** | **FR5, FR6** | Functional | Budget setup and progress indicators depend on categorized spending data. |
| **P3 (Low)** | **UC5: View Critical Alerts** | Use Case | Alerts add value, but they depend on bill and budget data being available first. |
| **P3 (Low)** | **FR9, FR10, FR11** | Functional | Due-date flags, liquidity checks, and budget warnings are derivative features built on earlier requirements. |

---

## Prototype

* [See Prototype](https://github.com/zhuyie/CS690-FinalProject/wiki/Prototype)

## Domain Model

* [See Domain-Model](https://github.com/zhuyie/CS690-FinalProject/wiki/Domain‐Model)

## Architecture

* [See Architecture](https://github.com/zhuyie/CS690-FinalProject/wiki/Architecture)

## Activity Diagrams

* [See Activity Diagrams](https://github.com/zhuyie/CS690-FinalProject/wiki/Activity%E2%80%90Diagrams)

## UI Designs

* [See UI Designs](https://github.com/zhuyie/CS690-FinalProject/wiki/UI%E2%80%90Design)
