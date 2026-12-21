# Product scope

What opencashbook is for, and what the first version does. Terms are defined in the [glossary](../GLOSSARY.md), and the reasons behind the main decisions are in [docs/adr](./adr/).

## Who it's for

Small limited companies (SLs) in Spain that sell services and work with a gestor. Other kinds of business, and other countries, may come later.

## Goal of the first version

Someone can keep a realistic month of books for a made-up company, and the reports match what an established accounting tool produces for the same data.

> **Not for real invoices.** Sales invoices created in the first version don't meet Spain's VERI\*FACTU rules. Use them only with test data.

## In the first version

- **Users:** each person has their own sign-in, and an administrator decides who can access which company.
- **Companies:** keep separate books for more than one company.
- **Opening balances:** start from a company's existing position.
- **Expenses:** record them, attach receipts and choose an IVA type, including reverse charge.
- **Foreign currency expenses:** keep the original amount, and record the euros the bank charged.
- **Sales invoices:** create them with an IVA type and download them as a PDF to send yourself, or record ones created in another tool.
- **Issuing sales invoices:** a draft can be changed until it's issued. After that it can't be changed, it's numbered in order, and mistakes are fixed with a corrective invoice.
- **Bank transactions:** import them from a file.
- **Matching:** link bank transactions to expenses and sales invoices.
- **Reports:** profit and loss, and balance sheet.
- **Export:** give the gestor the records they need.
- **Backup and restore:** owners can do both themselves.
- **Languages:** English first, with all app text and account names ready to translate.
- **Source code link:** the app links to its own source code, and whoever runs it can change the link. Anyone who changes the app must offer their version's source code to everyone who uses it over a network.

The books use double-entry accounting, are kept in euros and follow the *Plan General Contable de Pymes*.

## Later

- Meeting Spain's VERI\*FACTU rules for sales invoices, and other countries' and regions' invoicing rules
- Sending sales invoices from the app
- IVA summaries for tax returns
- Automatic bank connections
- Gestor access
- Exchange rates, exchange differences and bank accounts in other currencies
- Adding receipts from a phone
- Payroll
- A hosted service

## Open questions

If you work with Spanish company accounts, your view on these is welcome. The answers could change the first version.

- Can a company's official books be produced from opencashbook, or will the gestor keep them in other software?
- What must the export contain, and in which format?
- Is our handling of reverse charge and foreign currency expenses correct?
