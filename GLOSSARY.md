# opencashbook

Accounting software for small companies in Spain. These are the terms the project uses, and what it means by them.

## Language

### People and companies

**Owner**:
The person or business that runs an opencashbook installation on their own server. An owner runs the server, while an **Administrator** manages users and companies inside the app. An owner isn't necessarily a **User**, and the word never means the owner of a **Company**.
_Avoid_: Operator, host, customer

**Company**:
A business whose books are kept in opencashbook. Each company's books are separate from every other company's.
_Avoid_: Organisation, tenant, workspace, account

**User**:
A person who signs in to opencashbook. A user can have access to more than one **Company**.
_Avoid_: Account, member

**Administrator**:
A **User** who manages the installation: its users, its companies, and who has access to which **Company**. An administrator sees a company's books only if they have access to that company.
_Avoid_: Super user, root

**Gestor**:
An outside professional who handles tax or accounting for a **Company**. A gestor may work for many companies.
_Avoid_: Accountant, adviser

### Books

**Chart of accounts**:
The numbered list of **Accounts** a **Company** uses. It follows Spain's official plan for small companies, the *Plan General Contable de Pymes*.
_Avoid_: Category list

**Account**:
One numbered category in the **Chart of accounts**, such as 572 for money in the bank. It is never a login or a **Bank account**.
_Avoid_: Category, ledger

**Opening balance**:
The amount in an **Account** on the day a **Company** starts using opencashbook.
_Avoid_: Starting balance

### Money in and out

**Bank account**:
A real account a **Company** holds at a bank.
_Avoid_: Account (on its own)

**Bank transaction**:
One movement of money in or out of a **Bank account**, as reported by the bank.
_Avoid_: Payment, movement

**Expense**:
Something a **Company** bought, usually backed by a receipt or a supplier's invoice.
_Avoid_: Purchase, bill, cost

**Sales invoice**:
A request for payment that a **Company** sends to its customer.
_Avoid_: Invoice (on its own), bill

**Draft**:
A **Sales invoice** that hasn't been issued yet, so it can still be changed.
_Avoid_: Proforma, quote, unsent invoice

**Issued invoice**:
A **Sales invoice** that has been given its number and can no longer be changed.
_Avoid_: Sent invoice, final invoice, posted invoice

**Corrective invoice**:
A **Sales invoice** that fixes a mistake in an **Issued invoice** by cancelling or adjusting it. In Spain, a *factura rectificativa*.
_Avoid_: Credit note, amended invoice

**Matching**:
Linking a **Bank transaction** to the **Expense** or **Sales invoice** it pays.
_Avoid_: Reconciliation

### IVA

**IVA**:
Spain's value added tax.
_Avoid_: VAT, sales tax

**IVA type**:
The rule for how **IVA** applies to an **Expense** or **Sales invoice**, such as a standard rate, exempt or **Reverse charge**.
_Avoid_: Tax rate, VAT code

**Reverse charge**:
An **IVA type** where the buyer, not the seller, records the **IVA** on a sale. It is common when buying services from abroad.
_Avoid_: Self-billing
