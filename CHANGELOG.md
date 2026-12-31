## v10.119.6 - (2026-12-31)

### Ecommerce API

- **Behaviour change for [Magento](connectors/magento) when an extra call to Magento fails.** A single [order](apis/ecommerce/reference/orders), [customer](apis/ecommerce/reference/customers) or [product](apis/ecommerce/reference/products) now returns `200` when only its shipments, orders or categories cannot be read. The response has no `tracking`, or an empty `orders` or `categories` list, and `meta.warnings` names the call that failed. Before, the request ended with a `400`, or a `429` when Magento limited the number of requests. If you try again after a `429`, also read `meta.warnings`.
- A configurable [Magento](connectors/magento) product no longer returns its customizable options as `variants` when its child products cannot be read. `variants` is empty and `meta.warnings` names the call that failed. When the product has no child products, `variants` is also empty, without a warning.
- **Behaviour change for [Magento](connectors/magento) errors on a single [product](apis/ecommerce/reference/products).** The response now has the status that Magento returned, for example `404` when the product does not exist, or `403`. Before, it was a `400`. A `429` on the read of the product does not change. When the parent product of a variant cannot be read, a `401`, `403` or `429` from Magento keeps its status, and each other failure gives a `502`. Before, it was a `400`.

## v10.119.5 - (2026-12-31)

### Ecommerce API

- **Behaviour change for [Magento](connectors/magento) [orders](apis/ecommerce/reference/orders).** `payment_status` is now `pending` when nothing is paid, or `voided` when the order is cancelled and nothing is paid. Before, it was `partial`, the same as for an order that is partially paid. When only a part of the paid amount is refunded, `payment_status` is now `partially_refunded`. Before, it was `refunded`. This applies to a single order and to the list of orders.

## v10.119.4 - (2026-12-31)

### Accounting API

- **Behaviour change for [Xero](connectors/xero) [Invoices](apis/accounting/reference/invoices) update (`PATCH /accounting/invoices/{id}`) and [Bills](apis/accounting/reference/bills) update (`PATCH /accounting/bills/{id}`).** Unify reads the record before an update, because Xero can otherwise change a different record. When Xero does not confirm the id, the update is now not sent. The response has the status of the failed check: `429` (with the `retry-after` header when Xero sends it), the `5xx` of Xero, or a `4xx` of Xero such as `401` or `403`. When Xero gives no answer, the status is `504` for a timeout and `502` otherwise. The message says that the check failed and that no update was sent. It tells you to send the request again only for a `408`, a `429`, a `5xx` or no answer. An application that uses data scopes must have read consent on the resource to update it; without it, the update returns a `403`. Before, an invoice update was sent without the check, and a bill update returned a `400` that did not give the cause. An id that Xero does not have still returns the same `400`.

## v10.119.3 - (2026-12-30)

### Vault API

- **Behaviour change for [Validate Connection State](apis/vault/reference/connections) (`POST /vault/connections/{unified_api}/{service_id}/validate`).** When the token refresh needs a refresh token and the connection has none, the operation does not start the refresh and returns `200` with the connection `state`, for example `invalid` after the user disconnects the app in Xero. Before, each request returned a `500` `UnexpectedError` until the user authorized the connection again. When the connection still needs OAuth authorization, the operation returns the stored state and saves nothing. In other cases, the usual conditions for the validation request apply. The user must still authorize the connection again to make it `callable`.

## v10.119.2 - (2026-12-30)

### Ecommerce API

- [Magento](connectors/magento) now returns `tracking` when you get a single [order](apis/ecommerce/reference/orders): the carrier (`provider`), the tracking `number` and `updated_at`, for each tracking number in the first 20 shipments. Before, `tracking` was missing also when Magento had the data. Magento does not provide a tracking link, so `url` is not returned. The list of orders does not return `tracking`.

## v10.119.1 - (2026-12-30)

### Accounting API

- [Sage Intacct](connectors/sage-intacct) [Aged Debtors](apis/accounting/reference/aged-debtors) and [Aged Creditors](apis/accounting/reference/aged-creditors) now return a `422` when the follow-up requests to Sage that complete the report take too long. Before, the request ended with a gateway timeout. When the request can be made smaller, the message says how: a later `filter[report_as_of_date]`, or one customer (`filter[customer_id]`) or supplier (`filter[supplier_id]`) at a time. If the first request to Sage takes too long, the request can still end with a timeout.
- **Behaviour change for [Sage Intacct](connectors/sage-intacct) [Aged Debtors](apis/accounting/reference/aged-debtors) and [Aged Creditors](apis/accounting/reference/aged-creditors) errors.** When Sage refuses a part of the report with a `401`, `403` or `429`, the request now returns that status. Before, it returned a `502`. When Sage reports that it limits the number of requests, the status is `429`, so the caller can try again later.

## v10.119.0 - (2026-12-30)

### Accounting API

- Added `filter[department_id]` to [Profit and Loss](apis/accounting/reference/profit-and-loss) and [Balance Sheet](apis/accounting/reference/balance-sheet), supported on [Sage Intacct](connectors/sage-intacct). Use the `id` from [Departments](apis/accounting/reference/departments), alone or with `filter[location_id]`. A department includes its child departments. Entries without a department are not in any department report, so the sum of the departments can differ from the company total.
- [Sage Intacct](connectors/sage-intacct) [Profit and Loss](apis/accounting/reference/profit-and-loss) and [Balance Sheet](apis/accounting/reference/balance-sheet) now send `filter[location_id]` to Sage as you write it. Before, an ID such as `100.10` was sent as `100.1`, and Profit and Loss ignored the ID `0`.

## v10.118.0 - (2026-12-30)

### CRM API

- The [Contacts](apis/crm/reference/contacts), [Companies](apis/crm/reference/companies) and [Opportunities](apis/crm/reference/opportunities) lists now have the optional `filter[ids]` filter: a comma-separated list of record ids. [HubSpot](connectors/hubspot) supports it. It reads up to 100 records in one request, with at most 4 HubSpot calls for opportunities, 3 for contacts and 2 for companies. Spaces around the ids and repeated ids are removed. A list with more than 100 unique ids, or an empty list, is refused with `400`. All matches come back on one page with no cursor, whatever `limit` is, and a `cursor` sent with `filter[ids]` is ignored. The order is not guaranteed, so match records by `id`. A record that does not exist, is archived or is not accessible is left out of the response without an error. On HubSpot, `filter[ids]` cannot be combined with another filter or a sort (`400`). A connector that does not support the filter answers with the unsupported-filter error.

## v10.117.3 - (2026-12-29)

### Accounting API

- **Behaviour change for [Sage Intacct](connectors/sage-intacct) [Balance Sheet](apis/accounting/reference/balance-sheet).** With a past `filter[end_date]`, the report now gives the balances at that date. Before, a request without `filter[start_date]` returned the balances of today under the requested date. Equity now includes all the income up to `filter[end_date]`. Total assets, liabilities and equity agree with the balance sheet report in Sage.
- [Sage Intacct](connectors/sage-intacct) [Balance Sheet](apis/accounting/reference/balance-sheet) now ignores the deprecated `filter[start_date]`, and always returns one report. Before, a request with `filter[start_date]` returned two reports: the first one at the start date, the second one at the end date. If you read the report by its position, read the first one. `filter[end_date]` is a `YYYY-MM-DD` date or an ISO 8601 timestamp, of which only the date is used. Any other value now fails with a `400`. Before, a date that does not exist returned the balances of today.

## v10.117.2 - (2026-12-29)

### Accounting API

- **Behaviour change for [Sage Intacct](connectors/sage-intacct) [Aged Creditors](apis/accounting/reference/aged-creditors).** The report now gives the same amounts as the Vendor aging report in Sage with "Based on: Due date" and "Exclude credit card transactions from report". Before, it had open bills only. Now it also has AP adjustments (type `credit_note`, with the [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) id) and the part of each paid advance that is not used yet (type `bill_payment`, a negative `outstanding_balance`). Totals change for suppliers that have open adjustments or advances. No unified resource returns advances, so the `transaction_id` of an advance is only the Sage record number.
- [Sage Intacct](connectors/sage-intacct) [Aged Creditors](apis/accounting/reference/aged-creditors) with a past `filter[report_as_of_date]` now gives the balance on that date: amounts paid or credited since then are added back. A payment counts from its payment date until the date it was voided. Before, bills paid since that date were missing. Payments dated after the date (for example a future-dated payment) are added back for today too.
- [Sage Intacct](connectors/sage-intacct) [Aged Creditors](apis/accounting/reference/aged-creditors) now reads AP adjustments, advances and posted payments. The Sage user needs List and View permission on **Adjustments**, **Posted Payments** and **AP advances**, in addition to **Bills**. If Sage refuses a query, the request fails with a `502` and Sage's message, never a partial report. Each request reads at most 4,000 items of each kind; a request that reaches that limit fails with a `422`.

## v10.117.1 - (2026-12-29)

### Accounting API

- **Behaviour change for [Zoho Books](connectors/zoho-books) [Aged Debtors](apis/accounting/reference/aged-debtors) and [Aged Creditors](apis/accounting/reference/aged-creditors).** The balances now agree with the aging reports in Zoho Books, by due date. The reports add documents that are not due, open credits (a negative `outstanding_balance`) and journal entries, and leave out draft and void documents. With a past `filter[report_as_of_date]`, each item has the balance that it had on that date; before, it had the balance of today.
- **New scope for these two [Zoho Books](connectors/zoho-books) reports.** An OAuth app with separate scopes must add `ZohoBooks.reports.READ`, and each connection must be authorized again. Without it, the reports return a `401`. The default scope `ZohoBooks.fullaccess.all` includes it.
- [Zoho Books](connectors/zoho-books) [Aged Debtors](apis/accounting/reference/aged-debtors) and [Aged Creditors](apis/accounting/reference/aged-creditors) now return a `400` for a `filter[report_as_of_date]` that is not a date or a date-time (before, they gave the report of today), and for `pass_through` parameters that replace a parameter of the report. A report with more than 40,000 open items returns a `422`: filter by customer or supplier. If a page of the report cannot be read, the request fails; the report is never partial.

## v10.117.0 - (2026-12-29)

### Accounting API

- **Behaviour change for [Sage Intacct](connectors/sage-intacct) [Bills](apis/accounting/reference/bills) update (`PATCH /accounting/bills/{id}`).** An update with `status: draft` now keeps a draft bill a draft. An update without `status` reads the state of the bill first, and keeps a draft bill a draft. If Sage Intacct does not return that state, the update can still post the draft bill, so send `status: draft` when the bill must stay a draft. Before, each update posted the draft bill in Sage Intacct, also when it changed only one field, and a posted bill cannot go back to draft. An update with another `status` posts the bill, as before. Sage Intacct refuses `status: draft` on a bill that is already posted. An update for one entity (the `x-apideck-company-id` header or `subsidiary.id`) now returns a `502`, and the bill is not updated, when Sage Intacct does not open a session for that entity. Before, the update was sent on the default session of the connection.
- **Behaviour change for [Sage Intacct](connectors/sage-intacct) [Bills](apis/accounting/reference/bills) create (`POST /accounting/bills`).** A new bill with `status: draft` is now a draft in Sage Intacct. Before, the bill was posted, and a posted bill cannot go back to draft. A bill without `status`, or with another `status`, is posted as before. A draft for one entity returns a `502`, and no bill is created, when Sage Intacct does not open a session for that entity.
- **Behaviour change for [Sage Intacct REST](connectors/sage-intacct-rest) [Bills](apis/accounting/reference/bills) create (`POST /accounting/bills`).** A new bill with `status: draft` is now a draft in Sage Intacct. Before, the bill was posted. A bill without `status`, or with another `status`, is posted as before. Updating a bill cannot post a draft: post it in Sage Intacct.
- [Sage Intacct REST](connectors/sage-intacct-rest) [Bills](apis/accounting/reference/bills) get (`GET /accounting/bills/{id}`) now returns `line_items[].purchase_order` on a bill that was created from a purchase order in Sage Intacct Purchasing: `id` is the purchase order, and `line_id` and `line_number` are its line. When a purchase order lookup fails or is incomplete, the bill is still returned, links can be missing, and `meta.warnings` has an entry.
- [Sage Intacct REST](connectors/sage-intacct-rest) [Bills](apis/accounting/reference/bills) get now returns `custom_fields` on the bill and on its line items. A field without a value is left out. Lists do not return `purchase_order` or `custom_fields`.
- [Sage Intacct (REST)](connectors/sage-intacct-rest) [Bill Payments](apis/accounting/reference/bill-payments) and [Payments](apis/accounting/reference/payments): a payment can now cover a bill or an invoice with more than one line. Each allocation is spread over the open lines in line order. Before, the whole amount went to the first line, and Sage Intacct refused a payment larger than that line. When you read such a payment, `allocations` has one entry per line that received an amount, each with the same bill or invoice `id`.
- **Behaviour change for [Sage Intacct REST](connectors/sage-intacct-rest) [Payments](apis/accounting/reference/payments) create (`POST /accounting/payments`).** A payment that applies more than the credit memo has left, or more than its first line, is now refused with a `400`, and nothing is applied. Before, Sage Intacct could apply a part of the amount and the request returned `201`.
- [Sage Intacct REST](connectors/sage-intacct-rest) now supports [Bill Credit Notes](apis/accounting/reference/bill-credit-notes): list, get, create, update and delete. The list can be filtered by `updated_since`, `created_since`, `id_since`, `number` and `supplier_id`.
- [Sage Intacct REST](connectors/sage-intacct-rest) [Bill Payments](apis/accounting/reference/bill-payments) create (`POST /accounting/bill-payments`) can now apply a bill credit note to one or more bills, with a `credit_memo` allocation. The request returns a `400`, and nothing is applied, when the credit has less left than the amount. Before, a `credit_memo` allocation was refused with a `400`. When two payments use the same credit at the same time and the credit runs out, the second one returns `201` with a `credit_partially_applied` warning in `meta.warnings` that gives the amount applied.
- **Behaviour change for [Sage Intacct REST](connectors/sage-intacct-rest) [Bills](apis/accounting/reference/bills) get and list.** `payment_allocations` now has one entry per payment, and `allocated_amount` is the total that the payment put on the bill. Before, a payment over more than one line gave one entry per line. An amount paid with a bill credit note is now included; before, it was `0` or missing.
- [Sage Intacct REST](connectors/sage-intacct-rest) [Payments](apis/accounting/reference/payments), [Bill Payments](apis/accounting/reference/bill-payments) and [Refunds](apis/accounting/reference/refunds) create: when Sage Intacct cannot answer a lookup that the request needs, the error now has the status of that failure (`401`, `429`, or `502` for others). Before, it was a `400` that said the record was not found.

## v10.116.1 - (2026-12-28)

### Vault API

- Creating a connection (`POST /vault/connections/{unified_api}/{service_id}`) now returns `400` `ConnectionSettingsError` when a setting value does not match the format that the connector expects. Before, the request returned `201`, stored the value, and `authorize_url` was `null`. The `message` names the setting and, when the connector gives one, an example of the format, for example `DATEV Client (Mandant) has an invalid format, for example 455148-1.`, and the `detail` lists the setting ids after `Invalid format:`. This is the same answer that updating the connection settings gives. A refused request does not create the connection. Empty values are not checked.
- Importing a connection (`POST /vault/connections/{unified_api}/{service_id}/import`) now names each refused setting one time in the `ConnectionSettingsError` `detail`. A value that does not match the expected format is listed after `Invalid format:`, not as a missing setting. When that is the only problem, the `message` is the readable sentence above instead of `Missing Required Settings`. The import refuses the same requests as before.
- The [errors](errors#connectionsettingserror) page now describes both cases of `ConnectionSettingsError`.

## v10.116.0 - (2026-12-28)

### Accounting API

- [Xero](connectors/xero) [Ledger Accounts](apis/accounting/reference/ledger-accounts) can now be filtered by account type with `filter[type]`. Xero applies the filter, so only accounts of that type are fetched. Xero keeps a credit card as a bank account, and it still reads back as `type: bank` with `bank_account.account_type: credit_card`. `filter[type]=bank` returns bank accounts and credit cards, and `filter[type]=credit_card` returns only the credit cards. Xero never reads back an account as `balancesheet`, `other_asset` or `other_expense`, so these three values return an empty list. Before, `filter[type]` was rejected with a `400`.

## v10.115.2 - (2026-12-28)

### Accounting API

- **Behaviour change for [Sage Intacct](connectors/sage-intacct) [Aged Debtors](apis/accounting/reference/aged-debtors).** The report now gives the same amounts as the Customer aging report in Sage with "Based on: Due date". Items are aged by due date: invoices by due date (the invoice date when there is none), adjustments by their date and payments by the date they were received. Before, items were aged by invoice date, so an item that is not due yet was in the 1-30 period. Now it is in period 0. Some customers can move to another period: 4 of 44 on our test company. Totals by customer for today's date do not change (checked on the same company).
- [Sage Intacct](connectors/sage-intacct) [Aged Debtors](apis/accounting/reference/aged-debtors) now gives `customer_name` and `currency`, and for each item `transaction_id`, `transaction_type` and `original_amount`, and `due_date` for invoices. The report adds open invoices and credit memos, AR adjustments and the part of complete payments that is not applied yet (a negative `outstanding_balance`). Drafts and documents in an approval state (submitted, partially approved or declined) are left out. `transaction_type` names the resource where `transaction_id` opens the item: `invoice` for invoices and credit memos, `credit_note` for AR adjustments, `payment` for unapplied payments (with the [Payments](apis/accounting/reference/payments) id).
- [Sage Intacct](connectors/sage-intacct) [Aged Debtors](apis/accounting/reference/aged-debtors) with a past `filter[report_as_of_date]` now gives the balance on that date: amounts paid or credited since then are added back. A payment counts from the date it was received, not from the date it was entered in Sage, until the date it was voided. Before, documents paid since that date were missing. Payments dated after the date (for example a future-dated receipt) are added back for today too.
- [Sage Intacct](connectors/sage-intacct) [Aged Debtors](apis/accounting/reference/aged-debtors) now applies `x-apideck-company-id`: the report has the items of that entity. It reads AR invoices, adjustments, payments and the payment applications made after the report date, instead of the Sage AR aging function (`get_araging`). Each request reads at most 4,000 items of each kind; a request that reaches that limit fails with a `422`. A query that fails in Sage makes the request fail with a `502` and Sage's message, never a partial report.

## v10.115.1 - (2026-12-24)

### Webhook API

- [Virtual webhooks](guides/webhooks#virtual-webhooks) that detect changes by timestamp now send an event for a record that changes while a sync runs. Before, such a change got no event unless the record changed again, so connections with long syncs could miss events. The event comes from the next sync. If the record changes again before that sync reads it, the event comes from a later sync. `hris.employee.terminated` events use the same period: an end date that falls while a sync runs now gets its event from the next sync. After this release, the first sync of a connection also sends events for the changes made while its last successful sync ran. Events missed before that are not sent again.

## v10.115.0 - (2026-12-23)

### Accounting API

- [Campfire](connectors/campfire) now supports [Bill Payments](apis/accounting/reference/bill-payments): list (with `filter[updated_since]`), create and delete. A bill payment pays one bill, in full or in part. After a delete the bill is open again, but Campfire keeps the journal entry of the payment. If the response to a create has no `id`, it has a warning of type `created_record_id_unresolved`: the payment exists, so do not send it again.
- [Campfire](connectors/campfire) now supports create on [Bank Feed Statements](apis/accounting/reference/bank-feed-statements). It adds the transactions to an existing Campfire bank feed account and sets the account balance to `end_balance`. `end_balance` and a `source_transaction_id` on each transaction are required. Campfire skips a transaction that it already has, and the response names it in a warning.
- [Campfire](connectors/campfire) now supports create on [Bank Feed Accounts](apis/accounting/reference/bank-feed-accounts), so you can set up a bank feed without a step in Campfire. The Campfire entity is required: select it in the connection settings, or send the `x-apideck-company-id` header. Update and delete are not supported.
- [Campfire](connectors/campfire) [Bank Feed Accounts](apis/accounting/reference/bank-feed-accounts): the list is now in `id` order. Before, a list with more than one page could repeat or miss accounts that have the same name.
- [Campfire](connectors/campfire) [Bank Feed Statements](apis/accounting/reference/bank-feed-statements): list and get now return `credit_or_debit` when Campfire does not send a direction. It then comes from the sign of the amount: `debit` below zero, else `credit`.
- [Campfire](connectors/campfire) [Balance Sheet](apis/accounting/reference/balance-sheet) and [Profit and Loss](apis/accounting/reference/profit-and-loss) now work. Before, every request failed with `404`. Both reports now cover the entity in `x-apideck-company-id`, else the entity in the connection settings. The total of an account includes its sub-accounts, which are nested under it. `filter[accounting_method]=cash` returns a `400`, because Campfire reports on an accrual basis only.
- [Campfire](connectors/campfire) [Ledger Accounts](apis/accounting/reference/ledger-accounts): the list now returns all accounts. Before, it returned only the balance sheet accounts. `type` now follows the subtype of the account: before, every asset and liability account had the type `accounts_receivable`. `classification` now returns `other_income`, `other_expense` and `other`: before, these accounts had the classification `asset`.
- [Campfire](connectors/campfire): create on [Suppliers](apis/accounting/reference/suppliers) now sends email addresses, phone numbers and addresses. Before, a create failed with `400`. Suppliers also return and accept `terms_id`, the id of a Campfire payment term, which is used instead of `terms` when you send both.
- [Campfire](connectors/campfire): create on [Journal Entries](apis/accounting/reference/journal-entries) works. Before, it failed with `400`. List and get now return `total_amount`, `type` and `description` for each line. Before, `total_amount` was `null` and `type` was always `credit`. The list now returns the full history. Before, it returned only the last six months.
- [Campfire](connectors/campfire): create on [Payments](apis/accounting/reference/payments) works for a full or partial payment of one invoice. Before, it failed with `400`. If the response has no `id`, it has a warning of type `created_record_id_unresolved`: the payment exists, so do not send it again. Delete now returns the `id` of the payment. Before, it returned the text `deleted`.
- [Campfire](connectors/campfire): a create or update of [Ledger Accounts](apis/accounting/reference/ledger-accounts) or [Departments](apis/accounting/reference/departments) without `status` no longer makes the record inactive.
- [Campfire](connectors/campfire): `status` on [Invoices](apis/accounting/reference/invoices) and [Bills](apis/accounting/reference/bills) is now correct for overdue, sent, partially paid and uncollectible documents. Before, these returned `draft`. They now return `authorised`, `partially_paid` or `unpaid`.
- [Campfire](connectors/campfire): create on [Bills](apis/accounting/reference/bills), [Invoices](apis/accounting/reference/invoices) and [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) now uses the entity in `x-apideck-company-id`. Before, the header was ignored and the record was made in the entity in the connection settings. An entity in the body (`company_id`, or `subsidiary.id` for bill credit notes) still comes first.
- [Campfire](connectors/campfire): an update of [Bills](apis/accounting/reference/bills), [Invoices](apis/accounting/reference/invoices) or [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) no longer moves the record to the entity in the connection settings. The entity changes only when you send another one.
- [Campfire](connectors/campfire) [Bills](apis/accounting/reference/bills): `notes` is now saved and returned. Campfire has no field for `reference` and `po_number`: a request with these now returns a warning of type `fields_not_stored`.
- [Campfire](connectors/campfire) [Suppliers](apis/accounting/reference/suppliers): the list now includes inactive suppliers and no longer includes Campfire customers.

## v10.114.2 - (2026-12-24)

### HRIS API

- [HiBob](connectors/hibob) and [HiBob (OAuth)](connectors/hibob-oauth) [Employees](apis/hris/reference#tag/Employees) list (`GET /hris/employees`): when HiBob returns the company's list of employee fields without fields, the list now reads the employees with their standard fields, and `meta.warnings` has an entry with `operation: companyFieldsAll` and no `status_code`. `custom_fields` have no value on that page, as when the field list fails (v10.113.3). Before, the response was `200` without a warning, and most fields of each employee were empty. `GET /hris/employees/{id}` already returned the standard fields in this case, and now also returns the warning.
- [HiBob](connectors/hibob) and [HiBob (OAuth)](connectors/hibob-oauth) virtual webhooks for [Employees](apis/hris/reference#tag/Employees): when HiBob refuses the list of employee fields with a `401`, the sync now stops with that status and a message that names the cause (the credentials of the connection). Since v10.111.9 the sync got a `502` and was tried again, but a new attempt cannot read the list with those credentials. A `403` on the field list is still a `502` and is tried again, so the sync continues when the connection gets the permission to read the employee fields in HiBob. Its message now names that cause. A sync that gets a `429` or another failure on the field list is tried again, as before. When HiBob returns the field list without fields, the sync now also fails with a `502` and is tried again, and no `hris.employee.updated` event is sent for the values that are missing. Before, that sync completed with only the default fields of HiBob. If the `403` continues, or the field list stays without fields, the sync is disabled after repeated failures.

## v10.114.1 - (2026-12-24)

### Accounting API

- **Expenses for [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud).** You can list, get, create and delete [Expenses](apis/accounting/reference/expenses). A delete reverses the accounting document in SAP, and the expense then reads `voided`. Before the first call, set the `Expense document type` setting on the connection to an SAP document type that holds expenses only. Connections that do not use expenses need no change. Update is not supported. On Public Edition, reads use the communication scenario `SAP_COM_0303`. On On-Premise and Private Cloud, create and delete are not available, and reads are not yet confirmed: SAP returns an error if the release does not have the `IsReversed` and `JournalEntryLastChangeDateTime` properties of `API_OPLACCTGDOCITEMCUBE_SRV`.
- **Behaviour change for SAP S/4HANA Cloud [Payments](apis/accounting/reference/payments) and [Bill Payments](apis/accounting/reference/bill-payments).** A payment or bill payment that was reversed in SAP, and the document that reverses it, now have `status: voided`. Before, both had `status: paid`. `filter[updated_since]` now also returns a payment or bill payment that was reversed on or after the given day, and its `updated_at` is the time of the reversal. On On-Premise and Private Cloud systems, only the `status` changes.

## v10.114.0 - (2026-12-23)

### Accounting API

- New [Bill Payment Runs](apis/accounting/reference/bill-payment-runs) resource (beta): pay many bills from one bank account as one run, then read the run back with its total, status and reconciled state, or delete it. A run can hold bills of different suppliers. Operations: list, create, get and delete; there is no update. [Xero](connectors/xero) is the first connector, where a run is a batch payment on bills. Use `bill-payment-runs` when the payments belong together and match one bank statement line. Use [Bill Payments](apis/accounting/reference/bill-payments) or its batch create for payments that stand on their own. The API records the payment in the ledger; it does not start a bank transfer.

## v10.113.4 - (2026-12-23)

### Accounting API

- [Microsoft Dynamics 365 Business Central](connectors/microsoft-dynamics-365-business-central): `po_number` on [Invoices](apis/accounting/reference/invoices) now returns the customer's purchase order reference (`customerPurchaseOrderReference`). Before, it returned the seller's own sales order number. Creating or updating an invoice now writes `po_number` to the same field, so the value comes back on read. Before, a create or update with `po_number` failed with `400`, because Business Central does not let a client write the sales order number. Business Central accepts at most 35 characters, and refuses a longer value with `400`.
- [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite): `po_number` on [Bills](apis/accounting/reference/bills) now returns the number of the purchase order that the bill lines link to (the first one when the lines link more than one). Before, it returned the bill number. A bill with no linked purchase order returns no `po_number`. A request that returns bills with linked purchase orders makes one more QuickBooks query (3 at most), and each query counts as one more Apideck API request. To avoid it, send `fields` without `po_number`. Writes are unchanged: a `po_number` sent without `bill_number` is still written as the QuickBooks bill number.
- [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite): `line_items[].item.code` on [Invoices](apis/accounting/reference/invoices) now returns the SKU of the item, when the item has one. A request that returns invoices with item lines makes one more QuickBooks query (3 at most), and each query counts as one more Apideck API request. To avoid it, send `fields` without `line_items`.
- [Xero](connectors/xero): `po_number` on [Bills](apis/accounting/reference/bills) is no longer returned. It returned the supplier's invoice number, which `bill_number` still returns.
- [Fortnox](connectors/fortnox): `po_number` on [Bills](apis/accounting/reference/bills) is no longer returned. It returned the OCR payment reference.
- [Zoho Books](connectors/zoho-books): `po_number` on [Invoices](apis/accounting/reference/invoices) (get one) now returns the Order Number of the invoice, which Zoho Books prints as the P.O. number. Before, it returned the number of the seller's sales order. An invoice made from a sales order returns no `po_number`, because Zoho Books fills its Order Number from the sales order, and that value can be the number of your sales order or quote. `reference` still returns the Order Number as it is in Zoho Books. The list does not return `po_number`, as before.

## v10.113.3 - (2026-12-23)

### HRIS API

- [HiBob](connectors/hibob) and [HiBob (OAuth)](connectors/hibob-oauth) [Employees](apis/hris/reference#tag/Employees) list (`GET /hris/employees`): when HiBob does not return the company's list of employee fields (for example when it limits the request rate), the list now returns `200` with the employees and an entry in `meta.warnings` (`operation: companyFieldsAll`, and a `status_code` when HiBob returned a status). The standard fields have their values. `custom_fields` have no value on that page, and a Custom Mapping has a value only when it reads a HiBob field that the standard fields also use. If the failure is temporary (429 or 5xx), send the request again to get the missing values. Since v10.111.9 the list returned an error (429 or 502) in this case. `GET /hris/employees/{id}` already returned a warning. Virtual webhooks do not change: a sync that cannot read the field list is tried again, so no `hris.employee.updated` event is sent for the values that are missing.

## v10.113.2 - (2026-12-22)

### Accounting API

- [Odoo](connectors/odoo) [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes) and [Bill Credit Notes](apis/accounting/reference/bill-credit-notes): `line_items[].item.id` is now written as the Odoo product of the line on create and update. Before, it was ignored. Odoo fills in from the product what the line does not send: the label, the price, the taxes and the account. Before, such a line got the label `Item`, the price `0` and the default taxes of its account. A line with `item.id` and no `tax_rate.id` now gets the taxes of the product: send `tax_rate.id` to put another tax on the line. An id that is not a positive integer returns `400`.
- [Odoo](connectors/odoo) [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes) and [Bill Credit Notes](apis/accounting/reference/bill-credit-notes): `status` is now applied on create and update. `authorised` (or `posted`) posts the document in Odoo; before, the document stayed in draft and the request returned success. A `status` that the connector cannot set (for example `paid`, or `draft` on a posted document) now returns `400`; a `status` that the document already has is accepted. When Odoo refuses to post a new document, the request returns the Odoo error and the connector removes the new draft; when Odoo does not remove it, the error message says that the draft stays.
- [Odoo](connectors/odoo) [Payments](apis/accounting/reference/payments) and [Bill Payments](apis/accounting/reference/bill-payments): `allocations` are now applied on create. The payment is registered against the allocated invoices or bills with Odoo's payment registration, so the invoice or bill reads `paid` or `partially_paid`. Before, the payment was created without a link to the invoice and the request returned success. A request that Odoo cannot register as one payment returns `400` (an allocated document that is a draft, cancelled or already paid, an allocation `type` other than `invoice` or `bill`, amounts that do not add up to `total_amount`, different customers or suppliers, different currencies, a `total_amount` that Odoo rounds, or a bank journal in another currency than the document). A `pass_through` for Odoo on a create with `allocations` also returns `400`, because it cannot reach the payment that Odoo makes. `status` `authorised` or `paid` now confirms a payment; any other value except `draft` returns `400`.
- [Odoo](connectors/odoo) [Payments](apis/accounting/reference/payments) and [Bill Payments](apis/accounting/reference/bill-payments): `status` on reads now maps the payment statuses of Odoo 18 to 20. In Process returns `authorised`, Paid returns `paid`, Cancelled returns `voided` and Rejected returns `rejected`. Before, these returned the Odoo value (`in_process`, `canceled`).

## v10.113.1 - (2026-12-22)

### Proxy API

- The [Proxy API](apis/proxy/reference) reference now documents the `x-apideck-billed-count` response header. Proxy has returned it since v10.110.0, on success and error responses, including errors from the downstream API. A Proxy request counts as 1 call. A request that was not billed returns `0`. A request that cannot be mapped to a Proxy operation gets a `405` response without the header. `OPTIONS` responses come from API Gateway and do not include it, and API Gateway-generated failures may omit it.

## v10.113.0 - (2026-12-22)

### Accounting API

- [Bills](apis/accounting/reference/bills): the list (`GET /accounting/bills`) now has the optional `filter[ids]` filter: a comma-separated list of bill ids. [Xero](connectors/xero) reads up to `limit` of these bills in one call, which counts as one request against your plan. An id that is not a bill, or that does not exist, is left out of the response without an error. `filter[ids]` works together with the other filters, and a bill must match all of them. More bills than `limit` come back on more pages, with one call for each page. On Xero, `filter[ids]` takes at most 40 ids, and a longer list is refused with `400`. The ids and the values of `filter[reference]` and `filter[bill_number]` go into one Xero URL: a request with `filter[ids]` where they are too long for Xero is refused with `400`. A list still returns no line item `rebilling` or `customer`: read the bill on its own for those. A connector that does not support the filter answers with the unsupported-filter error.

## v10.112.0 - (2026-12-22)

### Webhook API

- Webhook events now have an optional `entity` property: a partial record of the entity that triggered the event, in the unified format. It is present only for the events and connectors that support it, and absent otherwise, so existing events and subscribers are not affected. A field that an event does not list is absent. Subscribers that validate the payload strictly must accept this property. For now, only the Salesforce events in the CRM API below set it.

### CRM API

- [Salesforce](connectors/salesforce) `crm.opportunity.created` and `crm.opportunity.updated` [virtual webhook](guides/webhooks#virtual-webhooks) events now carry `entity` with `id`, `status`, `stage_last_changed_at` and `stage_history`: the stages the opportunity entered since the previous sync, oldest first, each with `stage` and `entered_at`. Stages that the opportunity entered between two syncs are included. `stage_history_complete` is `false` when the history can be partial, and `stage_history_incomplete_reason` tells why: `no_previous_sync` (the first sync), `truncated` (the history was cut to keep the event small, up to 50 entries) or `unavailable` (the event could not get the history, for example when the connected user cannot read it or the data scope does not allow `status`). When it is `false`, read the opportunity to reconcile. An entry can appear in two consecutive events: identify an entry by its `stage` and `entered_at`. A stage change made while a sync runs gets an event only when the opportunity changes again, and that event does not list the stages entered before the previous sync started, even with `stage_history_complete: true`. If you must have every stage, read the opportunity history from Salesforce. With data scopes turned on, `entity` has only the allowed fields, and `stage_history` needs `status` to be allowed. To read the history, the sync makes one more Salesforce API call for each 15 changed opportunities (up to 14 for each page of 200). Each of these calls counts as one Apideck API request, as each sync page does. The [Opportunities](apis/crm/reference/opportunities) responses do not change.

## v10.111.11 - (2026-12-21)

### Accounting API

- **Behaviour change for [Exact Online](connectors/exact-online), [Exact Online NL](connectors/exact-online-nl) and [Exact Online UK](connectors/exact-online-uk) [Payments](apis/accounting/reference/payments).** List (`GET /accounting/payments`) and get one (`GET /accounting/payments/{id}`) now return the payments that customers made. Each payment has `type: accounts_receivable`, the customer in `customer`, and the invoice in `allocations` (`code` is the invoice number, `id` is the invoice id). Before, these calls returned the payments that you make to suppliers: `type: accounts_payable` with a `supplier`. [Bill Payments](apis/accounting/reference/bill-payments) returns these supplier payments, and it does not change. If you read supplier payments from Payments, read them from Bill Payments now. The `id` values change. An old `id` from Payments is now a Bill Payments `id`, and `GET /accounting/payments/{id}` returns `404` for it.
- Payments update (`PATCH /accounting/payments/{id}`) for these three connectors now returns the unsupported-operation error. Exact Online cannot update a customer payment through its REST API, and the old update changed the supplier payment of the same `id`. Payments create is not changed.
- Limits of the new Payments data for these connectors:
  - One payment is one receivable line of a payment entry in Exact Online: one receipt applied to one invoice. Partial receipts are included, an invoice can have several payments, and a bank transfer that pays three invoices gives three payments. They have the same `custom_fields` entry `bank_transaction_id`. A `bank_transaction_amount` entry gives the amount of the whole transfer, so you can see which payments belong together.
  - A payment that Exact Online did not match to an invoice has an empty `allocations` list.
  - `payment_method` and `payment_method_reference` are not available.
  - Only payments on the accounts receivable ledger accounts are returned. A division with more than 51 of these ledger accounts gets a `422` on Payments, because their ids no longer fit in one filter.
  - Payments list and get one set the Exact Online `$filter` themselves, to keep the result to customer receipts. A `pass_through[$filter]` on these calls returns `400`, and no request goes to Exact Online. Other `pass_through` keys are not refused.
  - `total_amount` is positive for money that you receive. `status` is `paid` for a line with Exact Online status 20 (open) or 50 (processed). A line with any other status has no `status`.
  - The Exact Online app registration needs the scopes Financial generalledgers, Financial accounting and Sales invoices for Payments, which reads other Exact Online areas than before. Without the first two, the call returns `403`. Without Sales invoices, `allocations[].id` is missing.

## v10.111.10 - (2026-12-21)

### Accounting API

- **Behaviour change for [NetSuite](connectors/netsuite) bill updates.** [Bills](apis/accounting/reference/bills) update (`PATCH /accounting/bills/{id}`) now returns `400` when a line in `line_items` cannot be placed as an expense line or an item line: a line with `type: other`, or a line with no `type`, no `item.id` and no `ledger_account.id`. The error names each such line, Apideck sends no update to NetSuite, and the bill does not change. Before, the line was left out and the request returned `200`. Because an update replaces the stored lines of the same kind, the bill then lost the stored line or did not get the change. A `line_number` alone does not place a line: send each line that you want to keep with its `line_number` and a `type` of `expense_account` or `expense_item`. Bill create does not change.
- [NetSuite](connectors/netsuite) [Bills](apis/accounting/reference/bills) list (`GET /accounting/bills`) with a `filter` or `sort` now returns `line_items[].type: expense_item` for a line with a Discount item, the same value as `GET /accounting/bills/{id}`. Before, it returned `discount`. That value is not a bill line type, so an update that sent the line back as read was refused with `400`.

## v10.111.9 - (2026-12-17)

### HRIS API

- [HiBob](connectors/hibob) and [HiBob (OAuth)](connectors/hibob-oauth) [Employees](apis/hris/reference#tag/Employees) list (`GET /hris/employees`): each page now gets only the employees on that page from HiBob. Before, each page got all employees of the company with all their fields, so a list for a company with about 1,000 employees or more could time out. The records, their order and the cursors do not change. A cursor whose employee was deleted in HiBob now continues with the next employee. Before, the list started again from the first page. When HiBob does not return the company's list of employee fields (for example when it limits the request rate), the list now returns an error (429 or 502). Before, it returned the employees with most fields empty, such as `employment_status`, `custom_fields` and `nationalities`.

## v10.111.8 - (2026-12-17)

### Accounting API

- Fixed [Zoho Books](connectors/zoho-books) [Ledger Accounts](apis/accounting/reference/ledger-accounts) returning some accounts twice and skipping others when paginating a list. Zoho sorted the list by account type, which many accounts share. Lists are now ordered by account name, which is unique in a Zoho Books organization, so the sort no longer returns accounts twice or skips them, also with the `classification` filter. An account that is created, deleted or renamed while you paginate can still move to a different page. Accounts therefore come back in alphabetical order by name, not grouped by type. A pagination that started before this release and continues after it can still return an account twice or skip one; restart it. See the connector gotchas on the resource for detail.

## v10.111.7 - (2026-12-17)

### HRIS API

- [UKG Pro](connectors/ukg-pro) [Employees](apis/hris/reference#tag/Employees) detail (`GET /hris/employees/{id}`): `jobs[0].employment_status` now gives the same value as the top-level `employment_status`. Both come from the UKG Pro employee status code: `A` gives `active`, `T` gives `terminated`, `L` gives `inactive`, and any other code gives `other`. Before, the job entry used the termination date only. An employee on leave of absence now shows `inactive` in both places (before, the job entry showed `active`). An employee with terminated status and a termination date in the future now shows `terminated` in both places (before, the job entry showed `active`). `jobs[0].end_date` still comes from the termination date. The list endpoint is not changed: UKG Pro does not return `jobs` there.

## v10.111.6 - (2026-12-17)

### Accounting API

- [NetSuite](connectors/netsuite): the date fields of [Payments](apis/accounting/reference/payments) (`transaction_date`), [Bill Payments](apis/accounting/reference/bill-payments) (`transaction_date`), [Journal Entries](apis/accounting/reference/journal-entries) (`posted_at`), [Refunds](apis/accounting/reference/refunds) (`refund_date`), [Credit Notes](apis/accounting/reference/credit-notes) (`date_issued`) and [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) (`date_issued`) now return the date stored in NetSuite at midnight UTC, for example `2025-06-27T00:00:00.000Z`. Before, they returned local midnight of the integration user's time zone as a UTC instant: `2025-06-27T07:00:00.000Z` for a user on US Pacific time, and the previous day for a user east of UTC. List, get and filtered or sorted lists now return the same value. If you convert these values to a time zone west of UTC, use the UTC date instead. For an integration user in UTC−11 (for example Pago Pago) or UTC+14 (Kiritimati), set the `timezone` connection setting. Without it, these dates are one day off.

## v10.111.5 - (2026-12-17)

### Accounting API

- [Odoo](connectors/odoo) [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes) and [Bill Credit Notes](apis/accounting/reference/bill-credit-notes): `line_items[].item` (`id`, `name`) is now returned for a line with a product, and a line without a label has the product name as its `description`. Before, `item` was not returned and the `description` of such a line was empty.
- [Odoo](connectors/odoo) [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes) and [Bill Credit Notes](apis/accounting/reference/bill-credit-notes): `status` now uses the Odoo payment status of a posted document and returns `partially_paid` and `paid`. Before, a posted document always returned `authorised`. From Odoo 18, a document with a registered payment that is not yet matched with a bank transaction keeps its full `balance`: it returns `paid` when the registered payments cover `balance`, and `partially_paid` when they do not. A net payment for an invoice and a credit note, and a payment with an early payment discount, cover `balance`. When the amounts cannot be compared or the lookup fails, `status` stays `paid`; a failed lookup adds a warning to `meta.warnings`. A cancelled credit note or bill credit note returns `voided`; before, a cancelled credit note returned `void`.

## v10.111.4 - (2026-12-16)

### Accounting API

- [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite) [Customers](apis/accounting/reference/customers) update (`PATCH /accounting/customers/{id}`) no longer replaces a "Print on check as" name set in QuickBooks. Before, every update with `display_name` set that name to the display name. Now the update changes it only when it is empty or the same as the display name (the QuickBooks default), so a rename still updates it. Create still sets it from `display_name`. A `display_name` longer than 110 characters no longer fails create or update: the printed name gets its first 110 characters, the QuickBooks limit.

## v10.111.3 - (2026-12-16)

### Accounting API

- [NetSuite](connectors/netsuite) department and location detail, and tax rates read from NetSuite tax groups (list and detail), now return every assigned subsidiary in `subsidiaries`. Before, a record with two or more subsidiaries returned no `subsidiaries`. Inherited subsidiaries are not included.

## v10.111.2 - (2026-12-16)

### Accounting API

- [NetSuite](connectors/netsuite) list endpoints now return `400` when a `cursor` is sent with a `limit` different from the first request. NetSuite keeps the page size of the first request for the whole search, so these requests ended the list early or skipped records. Send the same `limit` with each cursor, or start again without a cursor. A `limit` below 5 counts as 5. Requests with `filter`, `sort` or `pass_through` that go to a different NetSuite search, on lists such as customers, invoices and bills, are not affected.
- [NetSuite](connectors/netsuite) companies, customers, departments, locations, projects and subsidiaries no longer return a `next` cursor when the first page holds all the records. Before, a list with exactly `limit` records returned a `next` cursor, and the request with that cursor failed with `400` (`INVALID_SEARCH_PAGE_INDEX`).

## v10.111.1 - (2026-12-16)

### Accounting API

- [Zoho Books](connectors/zoho-books) [Journal Entries](apis/accounting/reference/journal-entries): `line_items[].supplier.id` is now stored on create and update. Before, the request returned success and the line was stored without a contact. A Zoho Books journal entry line has one contact, a customer or a supplier. A line that has `line_items[].customer.id` and `line_items[].supplier.id` now returns `400`; before, the supplier was dropped without an error. The same rule applies to each item of a batch create. Reads return the contact of a line in `line_items[].customer`, also when it is a supplier.

## v10.111.0 - (2026-12-15)

### Vault API

- [Logs](apis/vault/reference/logs) (`GET /vault/logs`) now return `billed_count`: the number of calls the request was billed, the same value as the `x-apideck-billed-count` response header. It is set on Unified API and Proxy API parent requests. It is `null` on child requests, on other requests and on requests logged before the `x-apideck-billed-count` header was added.

## v10.110.0 - (2026-12-15)

### Unified APIs

- Application success and error responses now return the `x-apideck-billed-count` header: the number of calls the request was billed. A request counts as 1 call, and each additional billed call that Apideck makes on its behalf adds 1, for example a workflow step, a lookup of a related record, or a page fetched after the first. For example, on [Xero](connectors/xero) `GET /accounting/bills/{id}` returns `2`: the bill and its linked transactions. A request that was not billed returns `0`. Proxy responses return `1`. Vault, Webhook and other platform APIs do not return the header. API Gateway-generated failures may omit the header.

## v10.109.3 - (2026-12-15)

### Accounting API

- [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite) [Bills](apis/accounting/reference/bills) now return `status`. Before, no status was returned. QuickBooks has no status field on a bill, so the status comes from the open balance: `paid` when the balance is zero or below, `partially_paid` when part of the total is still open, and `posted` when nothing is paid. A bill with a zero total returns no status. QuickBooks has no draft or voided bills, so `draft` and `void` are not returned.
- [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite) [Invoices](apis/accounting/reference/invoices) and [Credit Notes](apis/accounting/reference/credit-notes) now return `status` by the same rule: `paid` when the balance is zero or below, `partially_paid` when part of the total is still open, and `posted` otherwise. Before, no status was returned. A voided invoice returns `void`: QuickBooks marks it only by changing the memo (`reference`) to "Voided" or "Voided - " followed by the old memo, so a zero-total invoice with such a `reference` also returns `void`. Any other invoice or credit note with a zero total returns no status. With data scopes on, allowing `status` is enough to receive it.
- The [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite) connector specs now list the webhook events for bills, bill payments, expenses and suppliers. These events were already delivered; only the published event list was incomplete.

## v10.109.2 - (2026-12-14)

### Accounting API

- [NetSuite](connectors/netsuite) list endpoints no longer fail with `400` (`INVALID_SEARCH_PAGE_SIZE`) when `limit` is below 5. NetSuite does not accept a page size below 5, so these requests now return up to 5 records, and the `next` cursor continues after the last record returned. On the lists that send `filter`, `sort` or `pass_through` to a different NetSuite search, such as customers, invoices and bills, those requests keep the `limit` you send.

## v10.109.1 - (2026-12-14)

### CRM API

- [Salesforce](connectors/salesforce) now supports the `updated_since` filter on [Companies](apis/crm/reference/companies), [Contacts](apis/crm/reference/contacts), [Leads](apis/crm/reference/leads) and [Opportunities](apis/crm/reference/opportunities). It returns the records whose `updated_at` is at or after the timestamp. The timestamp is read to the whole second, rounded down. The value must be an ISO 8601 date (`2026-12-01`) or date-time (`2026-12-01T10:00:00Z`, or with an offset such as `+01:00`) from 1700-01-01 to 4000-12-31 UTC, the range that Salesforce accepts. Any other value, for example `yesterday`, `01/12/2026` or a Unix timestamp, is refused with `400` and the request does not go to Salesforce.
- The optional `filter[updated_since]` filter is added to the [Leads](apis/crm/reference/leads) and [Opportunities](apis/crm/reference/opportunities) list endpoints (`GET /crm/leads`, `GET /crm/opportunities`). A connector that does not support it answers with the unsupported-filter error.

## v10.109.0 - (2026-12-11)

### Accounting API

- [Oracle Fusion](connectors/oracle-fusion) now supports the payables flow:
  - [Bills](apis/accounting/reference/bills): list, get, create and delete. Only a draft bill can be deleted: a validated bill is refused with `400` and must be cancelled in Oracle Fusion, and Oracle Fusion refuses a draft matched to a purchase order. Each bill returns its open holds in `payment_hold`. A bill line can be matched to a purchase order line, so Oracle Fusion runs its 3-way match.
  - [Suppliers](apis/accounting/reference/suppliers): list, get, create, update and delete. Update changes the name, tax number and status. Delete makes the supplier inactive, because Oracle Fusion does not remove suppliers. Reads return the supplier's active payee bank accounts in `bank_accounts`. The supplier `id` is the Oracle supplier number.
  - [Bill Payments](apis/accounting/reference/bill-payments): list, get and create. Update to `status: voided`, or delete, voids the payment, and the bills it paid open again. Oracle Fusion does not edit or remove a recorded payment.
  - [Purchase Orders](apis/accounting/reference/purchase-orders): list, get and create. A created order is submitted with approvals bypassed. Update and delete are not supported yet.
  - [Goods Receipts](apis/accounting/reference/goods-receipts): list, get and create. A list needs `filter[purchase_order_id]`.
- [Oracle Fusion](connectors/oracle-fusion) now supports [Customers](apis/accounting/reference/customers): list, get, create, update and delete. The customer `id` is the Oracle customer account number. Delete makes the account inactive, because Oracle Fusion does not remove customer accounts.
- [Oracle Fusion](connectors/oracle-fusion) connections have new optional settings for these writes: the business unit and default expense account for bills, the bank account and payment profile for bill payments, the purchasing defaults for purchase orders, and the reference data set and profile class for customers.

## v10.108.3 - (2026-12-11)

### Unified APIs

- **Behaviour change for requests that omit `x-apideck-service-id`.** A request without the header now returns `400` when the consumer has more than one usable connection for that Unified API, listing the service ids of those connections so you can choose one. Previously the request returned `200` with data from whichever connection came first, so a caller that did not check the response's `service` field could receive another provider's records, and a create or update could be written to a different system than intended. The header stays optional: a consumer with a single connection for the Unified API resolves exactly as before, and a request that sends the header is unaffected. **If you currently omit the header, send it on any Unified API where your consumers may connect more than one integration** — the ambiguity appears as soon as a second usable connection exists, for example when an end user connects a second integration in Vault, without any change on your side.

## v10.108.2 - (2026-12-11)

### Accounting API

- [NetSuite](connectors/netsuite): version 1.6.0 of the Apideck connectivity bundle (705521) adds the `Transactions → Track Time` permission to the **Apideck Unify** role. [Time Entries](apis/accounting/reference/time-entries) need it. A connection that uses the bundle role gets it by updating the bundle; the update resets the role, so permissions added to it by hand must be added again. On an older bundle, the permission can instead be added to the role by hand.

## v10.108.1 - (2026-12-11)

### Accounting API

- [NetSuite](connectors/netsuite): listing [Bills](apis/accounting/reference/bills) with a filter or sort (for example `filter[updated_since]`) now returns `updated_at` and `created_at` with the time of day. They were returned as midnight UTC of the day, so they differed from an unfiltered list of the same bill.
- [Virtual webhooks](guides/webhooks#virtual-webhooks) for bills on [NetSuite](connectors/netsuite), [Sage Intacct](connectors/sage-intacct) and [Sage Intacct REST](connectors/sage-intacct-rest) now filter the list by modification time. NetSuite compares zoned timestamps to the second. Sage Intacct REST includes the whole second containing the cutoff. Sage Intacct XML reads changes by calendar day and includes the previous day. As a result, `accounting.bill.created` and `accounting.bill.updated` arrive sooner on large accounts. The first check after a connection is set up still reads every bill.

## v10.108.0 - (2026-12-10)

### Accounting API

- [e-conomic](connectors/e-conomic) now lists and deletes [Journal Entries](apis/accounting/reference/journal-entries), [Bills](apis/accounting/reference/bills) and [Bill Payments](apis/accounting/reference/bill-payments). The list returns the records that are still drafts in e-conomic's daybooks, from every daybook; booked records are not returned. Filters and sort are not supported. Each page reads every daybook again: for every page, one request to e-conomic per daybook, and one more for each 1,000 drafts in a daybook. Delete works on drafts only: a booked record returns `400`, and so does a record that also holds lines of another kind. Delete removes the lines of the record one by one, so a failure part-way returns an error, and the same delete can be sent again to remove the lines that are left. Updating these records is still not supported.

## v10.107.2 - (2026-12-10)

### Webhook API

- The webhook event descriptions now state how to recognize a repeated delivery. Delivery behaviour is unchanged. Each delivery attempt of a webhook event has its own `event_id`: a retry carries a new `event_id`, not the one of the first attempt, so `event_id` cannot be used to detect duplicates. The `x-apideck-idempotency-key` header is the same on every delivery attempt of an event, including retries, and is the value to deduplicate on. It is derived from the event type, the entity, the service and the event `occurred_at`, so separate events with the same values for all of these share a key. The key does not include the consumer, so deduplicate on the pair of `consumer_id` and the key. If the event has no `consumer_id`, use the key alone. `execution_attempt` is the attempt number, starting at 1.

## v10.107.1 - (2026-12-09)

### Accounting API

- [Sage Intacct](connectors/sage-intacct) [Bills](apis/accounting/reference/bills): `bill_number` is now Sage's Bill number and `reference` its Reference number, written and returned separately. Sending both now stores both; `reference` was dropped before. This changes what is returned: `bill_number` was read from the Reference number before, so a bill that has a bill number now returns it; a bill created with only `bill_number` no longer returns that number in `reference`, and a bill created with only `reference` no longer returns it in `bill_number`. An update that sends only `bill_number` no longer overwrites the Reference number, so a bill written before this change keeps the copy of its bill number there, and returns it in `reference`, until the reference is edited.

## v10.107.0 - (2026-12-09)

### Webhook API

- A [webhook](apis/webhook/reference) can now be limited to specific consumers, also thousands of them. Each webhook has a `consumer_scope`: `all` (the default, and the value of every existing webhook), `included` or `excluded`. With `included`, the webhook receives only the events of the consumers linked to it; events that have no consumer are not sent to it, and a webhook with no linked consumers receives no events. With `excluded`, the webhook receives the events of every consumer except the linked ones; events that have no consumer are sent to it, and a webhook with no linked consumers receives every event. Responses return `consumer_scope` and `consumer_count`, the number of linked consumers.
- New endpoints manage the linked consumers: `GET /webhook/webhooks/{id}/consumers` lists them with cursor pagination, `POST /webhook/webhooks/{id}/consumers` links up to 100 consumers per request, `GET /webhook/webhooks/{id}/consumers/{consumer_id}` checks one, and `DELETE /webhook/webhooks/{id}/consumers/{consumer_id}` unlinks one. Linking the same consumer again has no effect. Linking consumers to a webhook for all consumers sets `consumer_scope` to `included`; an `included` or `excluded` webhook keeps its scope. A create request can set `consumer_scope` and link its first consumers with `consumer_ids` (1 to 100 unique ids); `consumer_ids` without `consumer_scope` means `included`, and `consumer_scope: all` with `consumer_ids` is a `400` error. An update that changes `consumer_scope` from `all` starts with no links, an update between `included` and `excluded` keeps the links, and an update to `all` removes all links. Removing the last consumer keeps the scope. When two requests change a webhook from `all` at the same time, the second one waits for the first and then keeps its links; if the first does not finish in about 5 seconds, the second gets a `409` error and can be retried. A request that links consumers while an update to `all` removes the links waits for that update in the same way. An update that changes `consumer_scope` gets a `409` error when another request changed the scope after the update read the webhook; an update that leaves `consumer_scope` out keeps the scope. For a webhook for all consumers, listing the consumers returns an empty list and checking one returns `404`. A list `cursor` that the API did not return is a `400` error.
- Restricting a webhook (`consumer_ids`, or `consumer_scope` `included` or `excluded`, on create or update, and linking consumers) is available on Enterprise plans; other plans get a `401` error, and can still unlink consumers, set `consumer_scope: all`, or send the current `consumer_scope` again in an update. Consumer ids match exactly. Retries and replays follow the current scope and links: for example, when a consumer is unlinked from an `included` webhook, the remaining retries of its events are not delivered. The scope limits delivery only: it does not change which events Unify subscribes to at the connector or polls for.
- Updating a [webhook](apis/webhook/reference) now keeps its `description` when the request leaves the field out. Before, an update without `description`, for example one that only changed `status`, cleared the description. To clear it, send `description: null`. `delivery_url` and `events` already kept their values when the request left them out.

## v10.106.0 - (2026-12-09)

### All APIs

- The OpenAPI specs now list the regional hosts `https://unify-eu.apideck.com` (EU) and `https://unify-us.apideck.com` (US) as servers, next to `https://unify.apideck.com`. `https://unify.apideck.com` stays first and remains the default server in the SDKs.

## v10.105.0 - (2026-12-09)

### Accounting API

- Added the [Time Entries](apis/accounting/reference/time-entries) resource (beta): hours worked by an employee, a supplier or an accounting-system user on a date, against a customer, project, task and service item, with `rebilling`, `hourly_rate` and `cost_rate` for job costing and time billing. Supports list, get, create, update and delete, with `filter[updated_since]`, `filter[start_date]`, `filter[end_date]`, `filter[employee_id]`, `filter[customer_id]`, `filter[project_id]` and sort on `transaction_date`, `updated_at` and `created_at`. Supported for [QuickBooks](connectors/quickbooks) (time activities, for employees and vendors): every operation, every filter except `filter[employee_id]`, and all three sort fields.
- [NetSuite](connectors/netsuite) now supports [Time Entries](apis/accounting/reference/time-entries) on NetSuite time records (Track Time): list, get, create, update and delete, with `filter[updated_since]`, `filter[start_date]`, `filter[end_date]`, `filter[employee_id]`, `filter[customer_id]` and `filter[project_id]`. Sorting is not supported. Time is logged for an employee, or for a vendor that NetSuite marks as a project resource (`supplier`), against a customer or a project and a service item, with `rebilling.rebillable`, department, location and class. `hourly_rate` is the rate on the time record: it is written as a custom rate and needs the NetSuite accounting preference Override Rates on Time Records. `cost_rate` is the Labor Cost of the employee or vendor, returned when the account has NetSuite's Job Costing and Project Budgeting feature; it is not written. `user_id`, `task_id`, `status`, `start_time`, `end_time` and custom fields are not supported. The list is limited to one subsidiary by the `x-apideck-company-id` header or the connection's Default Subsidiary.
- [Time Entries](apis/accounting/reference/time-entries) have `company_id`, the company or subsidiary an entry belongs to, and the list accepts the `x-apideck-company-id` header. On [NetSuite](connectors/netsuite) it is the subsidiary of the employee or vendor and cannot be written. [QuickBooks](connectors/quickbooks) does not return it.
- [QuickBooks](connectors/quickbooks) now supports [Employees](apis/accounting/reference/employees): list, get, create and update, with `filter[status]` and `filter[updated_since]`. QuickBooks cannot delete an employee; send `status: inactive` to deactivate one. The ids are the ones [Time Entries](apis/accounting/reference/time-entries) return in `employee.id`.

## v10.104.1 - (2026-12-08)

### Accounting API

- [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite): the supplier address on [Bills](apis/accounting/reference/bills) now returns `line2` to `line5`. Before, it returned `line1` only.
- [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite): addresses now return all five QuickBooks address lines (`line1` to `line5`) on [Credit Notes](apis/accounting/reference/credit-notes), [Quotes](apis/accounting/reference/quotes), [Purchase Orders](apis/accounting/reference/purchase-orders), [Suppliers](apis/accounting/reference/suppliers), [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) and [Company Info](apis/accounting/reference/company-info). On a free-form address, the last lines often hold the city, postal code or country, and they were dropped before. The credit note address `string` now includes `line5`. Creating or updating a credit note or a purchase order now sends `line5`, and creating or updating a supplier now sends `line3`. QuickBooks keeps only three lines on a supplier address, so `line4` and `line5` are not sent for suppliers.

## v10.104.0 - (2026-12-06)

### Accounting API

- Added [Profit and Loss](apis/accounting/reference/profit-and-loss), [Balance Sheet](apis/accounting/reference/balance-sheet), [Aged Debtors](apis/accounting/reference/aged-debtors) and [Aged Creditors](apis/accounting/reference/aged-creditors) support for [Microsoft Dynamics 365 Business Central](connectors/microsoft-dynamics-365-business-central). All four are read-only. Profit and Loss and Balance Sheet are built from the general ledger and grouped by account category, so groupings and subtotals can differ from the company's own report layouts in Business Central. Profit and Loss covers accrual reporting only and defaults to the fiscal year to date. Aged Debtors and Aged Creditors use Business Central's fixed three aging periods.
- Added [Profit and Loss](apis/accounting/reference/profit-and-loss) and [Balance Sheet](apis/accounting/reference/balance-sheet) support for [MYOB](connectors/myob). Both are read-only. Profit and Loss supports `filter[accounting_method]` (`cash` or `accrual`) and requires both dates to fall in the same financial year. Without `filter[start_date]`, Profit and Loss covers the financial year to date. The Balance Sheet includes the earnings of earlier financial years that the company file has not rolled into Retained Earnings, as one equity line.

## v10.103.3 - (2026-12-04)

### Accounting API

- [Acumatica](connectors/acumatica): listing [Tax Rates](apis/accounting/reference/tax-rates) and getting one now return `total_tax_rate`, `effective_tax_rate` and `components`. Before, both calls answered `200` without `total_tax_rate` and `effective_tax_rate`, and with empty `components`, because the connector read the rate rows from a field that Acumatica does not send. The two rates now give the rate of the `TaxSchedule` row that is in effect today, and `components` holds that row. A tax without rate rows returns rates of `0` and no components.
- [MYOB Acumatica](connectors/myob-acumatica): [Tax Rates](apis/accounting/reference/tax-rates) now return the rate of the `TaxSchedule` row that is in effect today as `total_tax_rate` and `effective_tax_rate`, and `components` holds that row. Before, `total_tax_rate` was the sum of the rates of all dated rows of the tax, `effective_tax_rate` was the sum of their deductible percentages (`100` for a tax with one row), and `components` was empty. A tax without rate rows returns rates of `0` and no components, as before.
- [Acumatica](connectors/acumatica) and [MYOB Acumatica](connectors/myob-acumatica): creating or updating a [Bill](apis/accounting/reference/bills) now sends the `unit_price` of each line as `UnitCost`. Before, it was sent as `UnitPrice`, which the Acumatica Bill entity ignores, and a created bill got line amounts of `0`. When a line has no `unit_price`, `UnitCost` is now `total_amount` divided by `quantity`, and the quantity is `1` when it is not set. Acumatica computes the line amount as quantity × unit cost.

## v10.103.2 - (2026-12-04)

### Accounting API

- [Access Financials](connectors/access-financials): [Payments](apis/accounting/reference/payments) now send the first `tracking_categories` entry as the project (`parent_id`) and the cost centre (`id`) of the receipt. The field was ignored before. A company that requires costing on every transaction line refused every payment with a `400`; it now accepts a payment that has the field. A `tracking_categories` entry that Access Financials does not know now gives a `400`, where the payment was created without costing before. Payment reads do not return `tracking_categories`.
- [Access Financials](connectors/access-financials): [Tax Rates](apis/accounting/reference/tax-rates) now return the tax code as `name` for a tax code that has no description. `name` was an empty string before.

## v10.103.1 - (2026-12-04)

### Accounting API

- [Ledger Accounts](apis/accounting/reference/ledger-accounts) can now be filtered by account type with `filter[type]` on [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite). QuickBooks applies the filter, so only accounts of that type are fetched. It returns only accounts whose `type` is the requested value. QuickBooks never reads back an account as `sales`, `non_current_asset`, `current_liability`, `balancesheet` or `other`, so these five values return an empty list. Other connectors reject `filter[type]` with a `400`.

## v10.103.0 - (2026-12-04)

### Accounting API

- Added new [Sage 50 US](connectors/sage-50-us) connector (beta) for Sage 50 Accounting, US edition. Sage 50 is a Windows desktop product, so the connector works like QuickBooks Desktop: the customer installs the Apideck Sage 50 agent on the PC that runs Sage 50 and pairs it with the code shown in Vault. List, get, create, update and delete are available for [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Bank Accounts](apis/accounting/reference/bank-accounts), [Invoices](apis/accounting/reference/invoices), [Credit Notes](apis/accounting/reference/credit-notes), [Quotes](apis/accounting/reference/quotes), [Bills](apis/accounting/reference/bills), [Purchase Orders](apis/accounting/reference/purchase-orders), [Payments](apis/accounting/reference/payments), [Sales Receipts](apis/accounting/reference/sales-receipts), [Bill Payments](apis/accounting/reference/bill-payments), [Expenses](apis/accounting/reference/expenses) and [Journal Entries](apis/accounting/reference/journal-entries). Before you build against it: reads come from a copy of the company that the agent refreshes every few minutes. Writes run on the customer's PC. A `408` means that the agent did not confirm the write in time, but the write can still complete, so confirm it in Sage 50 before you send it again. Sage cannot change or remove document lines, so an update that sends a non-empty `line_items` or `allocations` is refused with `400`. Sage 50 prices are always tax-exclusive, so `tax_inclusive: true` is refused with `400`. A payment allocation larger than the balance of its invoice or bill is refused with `400`. Companies that use cash-basis accounting accept only customer, supplier and account writes. No webhooks.

## v10.102.2 - (2026-12-03)

### Accounting API

- [Xero](connectors/xero): [Aged Debtors](apis/accounting/reference/aged-debtors) and [Aged Creditors](apis/accounting/reference/aged-creditors) no longer need `filter[customer_id]` or `filter[supplier_id]`. Without the filter, one request returns every customer or supplier with open items. That report is built from Xero's open invoices or bills and unapplied credit notes and overpayments; unapplied credits are items with a negative `outstanding_balance`, and amounts are grouped by currency. Unallocated prepayments are left out, as in Xero's own report. It uses at least 3 Xero API calls, plus one for every further 1,000 open documents of a kind, instead of one request per contact. It needs the `accounting.invoices` and `accounting.payments` scopes (the read-only and legacy `accounting.transactions` scopes also work) and is refused with a `403` without them. A report whose estimated size is over 5 MB gets a `422` and should be requested with the filter; that is roughly 5,000 to 19,000 open documents, fewer when they are spread over many customers or suppliers, and fewer again with `raw=true`. `pass_through` query parameters are refused with a `400` without the filter. Without a `filter[report_as_of_date]` the report date is today in UTC. A past `filter[report_as_of_date]` without the filter ages today's open items as of that date; it cannot restore items paid since.
- [Xero](connectors/xero): [Aged Debtors](apis/accounting/reference/aged-debtors) and [Aged Creditors](apis/accounting/reference/aged-creditors) with `filter[customer_id]` or `filter[supplier_id]` now return the right totals for a contact with documents in a foreign currency, with one `outstanding_balances_by_currency` entry per currency. A contact with documents in more than one currency got totals of `0` before, and a contact billed in a single foreign currency got no `currency`.
- [Xero](connectors/xero): [Aged Debtors](apis/accounting/reference/aged-debtors) and [Aged Creditors](apis/accounting/reference/aged-creditors) now answer `400` when `filter[report_as_of_date]` is neither a `YYYY-MM-DD` date nor a date-time. A date-time is read as its date, so the periods no longer move by a day for a time zone that crosses midnight in UTC. With `filter[customer_id]` or `filter[supplier_id]`, an empty date returned a report of zeros before.

## v10.102.1 - (2026-12-03)

### Accounting API

- [Tripletex](connectors/tripletex): a connection can now have its own consumer token. When it is set, it is used instead of the consumer token of the integration. Tripletex issues separate consumer tokens for its test and production environments, so a test connection can keep a test token after the integration has the production token. The field does not show in Vault: set `settings.consumer_token` with the Vault API. Connections without it use the consumer token of the integration, as before.

## v10.102.0 - (2026-12-02)

### Accounting API

- Added new [Tripletex](connectors/tripletex) Accounting API connector (beta), for Norwegian businesses on Tripletex. It supports [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Products](apis/accounting/reference/invoice-items), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Departments](apis/accounting/reference/departments), [Projects](apis/accounting/reference/projects), [Sales Orders](apis/accounting/reference/sales-orders), [Purchase Orders](apis/accounting/reference/purchase-orders) and [Expense Reports](apis/accounting/reference/expense-reports) (read and write), [Employees](apis/accounting/reference/employees) (create, read and update), [Bills](apis/accounting/reference/bills), [Bill Credit Notes](apis/accounting/reference/bill-credit-notes), [Bill Payments](apis/accounting/reference/bill-payments), [Quotes](apis/accounting/reference/quotes), [Journal Entries](apis/accounting/reference/journal-entries), [Tracking Categories](apis/accounting/reference/tracking-categories) and [Bank Feed Statements](apis/accounting/reference/bank-feed-statements) (create, read and delete), [Invoices](apis/accounting/reference/invoices) and [Credit Notes](apis/accounting/reference/credit-notes) (create and read, including partial credit notes), [Payments](apis/accounting/reference/payments) (create), [Attachments](apis/accounting/reference/attachments) on journal entries, bills, bill credit notes, invoices, credit notes and expense reports (upload, read, download and delete), and [General Ledger Transactions](apis/accounting/reference/general-ledger-transactions), [Fiscal Periods](apis/accounting/reference/fiscal-periods), [Journals](apis/accounting/reference/journals), [Trial Balance](apis/accounting/reference/trial-balance), [Balance Sheet](apis/accounting/reference/balance-sheet), [Profit and Loss](apis/accounting/reference/profit-and-loss), [Aged Debtors](apis/accounting/reference/aged-debtors), [Aged Creditors](apis/accounting/reference/aged-creditors), [Bank Accounts](apis/accounting/reference/bank-accounts), [Tax Rates](apis/accounting/reference/tax-rates), [Payment Methods](apis/accounting/reference/payment-methods), [Expense Categories](apis/accounting/reference/expense-categories), [Companies](apis/accounting/reference/companies) and [Company Info](apis/accounting/reference/company-info) (read). A bill credit note can settle whole bills of its supplier. Bank feed statements are imported into Tripletex as Wise (TransferWise) CSV files. The balance sheet can include up to 12 earlier periods, and the profit and loss can be filtered by customer. Tripletex sends `created`, `updated` and `deleted` webhook events for products, ledger accounts, employees and sales orders, `created` and `updated` events for projects, journal entries, quotes, bills and bill payments (a bill and its payment also send `updated` when Tripletex matches the payment to the bill), and `deleted` events for customers and suppliers; Unify verifies the signature of every Tripletex delivery and subscribes again every day. `created` and `updated` events for customers, suppliers, invoices, credit notes, purchase orders, tax rates and tracking categories are delivered by polling. A connection takes your Tripletex consumer token and the customer's employee token. An accounting office can connect with an accountant token: it selects a client company with the `x-apideck-company-id` header or the connection's **Client company ID** setting, and [Companies](apis/accounting/reference/companies) lists the client companies it can access.

- Added `accounting.journal_entry.created`, `accounting.journal_entry.updated`, `accounting.journal_entry.deleted`, `accounting.employee.created`, `accounting.employee.updated`, `accounting.employee.deleted`, `accounting.sales_order.created`, `accounting.sales_order.updated` and `accounting.sales_order.deleted` webhook events for [Journal Entries](apis/accounting/reference/journal-entries), [Employees](apis/accounting/reference/employees) and [Sales Orders](apis/accounting/reference/sales-orders). [Tripletex](connectors/tripletex) delivers them natively, except `accounting.journal_entry.deleted`: Tripletex sends no event when a journal entry is deleted.

- [Twinfield](connectors/twinfield) [Companies](apis/accounting/reference/companies) now returns the company list when data scopes are enabled. It was returned empty for those applications before. Data scopes now also apply to [Subsidiaries](apis/accounting/reference/subsidiaries).

- [Restaurant365](connectors/restaurant365): with data scopes enabled, the raw vendor payload (`raw=true`) is now limited to the consented fields on every resource that can be read. It was returned unfiltered before. The unified fields were already filtered.

- [Minox](connectors/minox): with data scopes enabled, the raw vendor payload (`raw=true`) is now limited to the consented fields on [Attachments](apis/accounting/reference/attachments), [Aged Debtors](apis/accounting/reference/aged-debtors), [Aged Creditors](apis/accounting/reference/aged-creditors), [Balance Sheet](apis/accounting/reference/balance-sheet) and [Profit and Loss](apis/accounting/reference/profit-and-loss), plus the fields the connector needs to build these reports (account ids, dates and amounts), which it always keeps. It was returned unfiltered before. The unified fields were already filtered.

- [Minox](connectors/minox): the [Balance Sheet](apis/accounting/reference/balance-sheet) now accepts `filter[start_date]` and ignores it, because a balance sheet is as at `filter[end_date]`. It was refused with a `400` before.

- [Minox](connectors/minox) and [e-boekhouden](connectors/e-boekhouden): the schemas of the raw vendor payload are now declared for every list and get operation. They accept the fields Minox omits on some records, and the `type` that e-boekhouden returns as a number or a string. The unified responses do not change.

## v10.101.3 - (2026-12-02)

### Accounting API

- [Sage Intacct](connectors/sage-intacct): listing [Expenses](apis/accounting/reference/expenses) and [Expense Reports](apis/accounting/reference/expense-reports) now returns each record's `line_items`, as getting one record does. The list returned no `line_items` before, which the expense and expense report schemas require. The lines of a whole page are read in one more request to Sage (more when the page has over 2,000 lines); if Sage does not return them, the list answers `502`. The lines are read with the list's entity (`x-apideck-company-id`) and `pass_through[show_private]`, so records of a private entity get their lines too. Line `department.downstream_id` and `location.downstream_id` are not returned on lists.
- [Sage Intacct](connectors/sage-intacct): updating an [Invoice Item](apis/accounting/reference/invoice-items) now updates the item in the path. It identified the item by the `code` in the body before, so an update without `code` failed. Sage does not allow changing an item's `code`. An update without `active` now keeps the item's status; it set the item inactive before. Updating an item that is not of type Inventory (a Non-Inventory item, for example) now works; Sage refused it before, because the update always sent the type Inventory.
- [Sage Intacct](connectors/sage-intacct): updating a [Bank Account](apis/accounting/reference/bank-accounts) with an `account_number` now works. Sage refused it before because of the order of the fields sent.
- [Sage Intacct](connectors/sage-intacct): creating an [Invoice](apis/accounting/reference/invoices) with a `tax_code` and a `number` now reaches Sage's tax check. Sage refused every such invoice before because of the order of the fields sent.
- [Sage Intacct](connectors/sage-intacct): a [Project](apis/accounting/reference/projects) with `billing_method` `time_and_materials` can now be created. It was refused before. A project billed as Fixed Fee & Expenses now reads as `fixed_price`; it read as `time_and_materials` before.
- [Sage Intacct](connectors/sage-intacct): creating a [Bill Credit Note](apis/accounting/reference/bill-credit-notes) without `date_issued` now dates it today (UTC). It was refused before.
- [Sage Intacct](connectors/sage-intacct): updating an [Expense Report](apis/accounting/reference/expense-reports) with a line `currency` now works. Sage refused it before because of the order of the fields sent.
- [Sage Intacct](connectors/sage-intacct): updating an [Expense](apis/accounting/reference/expenses) that carries `account` now works. Sage refused it before, because a card transaction's card cannot change; `account` is now only sent on create.
- [Sage Intacct](connectors/sage-intacct): getting a draft [Payment](apis/accounting/reference/payments) now returns `status` `draft`. It returned `Draft`, which is not a valid status.

## v10.101.2 - (2026-12-02)

### Accounting API

- [FreshBooks](connectors/freshbooks): listing [Journal Entries](apis/accounting/reference/journal-entries) now returns every journal entry, each one whole. Before, the list stopped after the first page, and an entry could come back with only part of its lines. Entries are now returned in the order FreshBooks recorded them, oldest first, where before the first page held the newest. A page can hold fewer entries than `limit` while `meta.cursors.next` is set, so keep following `next` until it is null.
- [FreshBooks](connectors/freshbooks): on a journal entry line, `ledger_account.name` and `ledger_account.nominal_code` are now the name and number of the account for accounts created in the FreshBooks chart of accounts. Before, `name` held an id and `nominal_code` a different number.
- [FreshBooks](connectors/freshbooks): on a [Payment](apis/accounting/reference/payments) that settles a credit note, `allocations[].type` is now `credit_memo`. It was `credit`, which is not a value of the unified API. On create and update, a `credit_memo` allocation is now sent to FreshBooks, which does not accept a payment on a credit note and answers with a `422`. Before, that allocation was left out without notice and the payment was recorded on the invoice alone.
- [FreshBooks](connectors/freshbooks): getting one [Payment](apis/accounting/reference/payments) now returns the payment date in `transaction_date` and the last change in `updated_at`, as the list does. Before, `transaction_date` held the time of the last change and `updated_at` was missing.
- [FreshBooks](connectors/freshbooks): deleting a [Tax Rate](apis/accounting/reference/tax-rates) now returns the `id` of the deleted tax rate. The response was empty before.
- [FreshBooks](connectors/freshbooks): the [Balance Sheet](apis/accounting/reference/balance-sheet) without `filter[end_date]` is now as of today, and the [Profit and Loss](apis/accounting/reference/profit-and-loss) without dates now covers 1 January of the year of the end date up to the end date (today by default). Both returned a `400` before.

## v10.101.1 - (2026-12-01)

### Connector API

- `settings[].type` on [Connectors](apis/connector/reference/connectors) now lists `copy` and `info`, the display-only setting types. The response is unchanged.
- `webhook_support.virtual_webhooks` returns only `request_rate` and `resources`, as the schema lists, and a blank `overview` value is left out instead of returned as `null`.

## v10.101.0 - (2026-12-01)

### Accounting API

- [Sage Intacct](connectors/sage-intacct) now supports [Purchase Orders](apis/accounting/reference/purchase-orders): list, get, create, update and delete. They are the Sage Intacct Purchasing documents whose transaction definition is of the Order class, such as "Purchase Order", "Purchase Order-Inventory" or "Blanket PO". A create uses the transaction definition named in `template_id`, else the new Purchase Order Transaction Definition (`purchase_order_document_type`) connection setting, else the company's only active purchase-order definition; when the company has several, the request is rejected with `422` listing them. Every line needs `item.id` (or `item.code`) and `unit_of_measure`, and `location_id` in a multi-entity company. Lines carry the Sage Intacct class in `tracking_categories` (class ID in `code`) when Class is enabled for Purchasing. Updates are accepted in the Draft, Pending, Closed, Partially Converted By Line and Exception states, and rejected with `422` in any other. A purchase order's `id`, `line_items[].id` and `line_items[].line_number` (starting at 1) are the values a [Bill](apis/accounting/reference/bills) line returns in `purchase_order.id`, `purchase_order.line_id` and `purchase_order.line_number`. A connection whose Default Entity is the top level lists only the purchase orders created at the top level.
- [Sage Intacct REST](connectors/sage-intacct-rest) now supports [Purchase Orders](apis/accounting/reference/purchase-orders): list, get, create, update and delete, on the Purchasing documents whose transaction definition is of the Order class. A create uses the definition named in `template_id`, else the Purchase Order Transaction Definition (`purchase_order_document_type`) connection setting, else the company's only active purchase-order definition; when there are several, the request is rejected with `422` listing them. Every line needs `item.id` (or `item.code`) and `unit_of_measure`, and `location_id` in a multi-entity company. On update, a line with `id` is changed and a line without `id` is added; lines left out are kept. Updates are accepted in the draft, pending, closed and exception states and rejected with `422` in any other, so an order waiting for approval is never sent back to Pending. `line_items[].line_number` starts at 0. Lines carry the class in `tracking_categories` (key in `id`, class ID in `code`) when Class is enabled for Purchasing.

## v10.100.0 - (2026-12-01)

### Accounting API

- [FreshBooks](connectors/freshbooks) now supports [Expenses](apis/accounting/reference/expenses): list, get, create, update and delete. A FreshBooks expense has one line, and `total_amount` includes tax. The line's `account.name` or `account.id` (an [Expense Categories](apis/accounting/reference/expense-categories) id, or on plans with a chart of accounts the linked ledger account) sets the FreshBooks expense category. Without an account the expense is filed under Uncategorized Expenses. Lists filter by `updated_since`, `status` and `type`. A negative amount or `type: refund` records a refund. A deleted expense stays readable with `status: voided`.
- [FreshBooks](connectors/freshbooks) now supports listing and getting [Expense Categories](apis/accounting/reference/expense-categories), the names that expense and bill lines take, filtered by `updated_since` and `status`.
- [FreshBooks](connectors/freshbooks) now supports getting one [Supplier](apis/accounting/reference/suppliers) by id.
- [FreshBooks](connectors/freshbooks) supports creating and updating [Bills](apis/accounting/reference/bills) again. Each line names its expense category in `ledger_account`: by name, by an [Expense Categories](apis/accounting/reference/expense-categories) id, or by the id of the ledger account linked to the category. Deleting a bill now marks it deleted in FreshBooks, as deleting other FreshBooks records does. Bills need a FreshBooks plan that includes them; other plans answer `403`.

## v10.99.0 - (2026-11-30)

### Accounting API

- [MYOB](connectors/myob) now supports [Purchase Orders](apis/accounting/reference/purchase-orders): list, get, create, update and delete. `status` is `open` or `billed` (converted to a bill). Create makes a Service order, or an Item order when any line has `item.id`; Professional and Miscellaneous orders cannot be created, but can be listed, read, updated and deleted. An update changes only the fields you send; sending `line_items` replaces the order's lines (send `row_id` to keep or edit an existing line). Orders with status `billed` cannot be updated or deleted. `filter[updated_since]` and sorting are not supported.
- [MYOB](connectors/myob): on a tax-inclusive document (`tax_inclusive` is `true`), `sub_total` of an [Invoice](apis/accounting/reference/invoices), [Bill](apis/accounting/reference/bills), [Credit Note](apis/accounting/reference/credit-notes), [Bill Credit Note](apis/accounting/reference/bill-credit-notes) and [Purchase Order](apis/accounting/reference/purchase-orders) is now the amount before tax, as on tax-exclusive documents. It included tax before. Tax-exclusive documents are unchanged.

## v10.98.0 - (2026-11-30)

### Accounting API

- [MYOB](connectors/myob) now supports [Expenses](apis/accounting/reference/expenses) (list, get, create, update, delete). An expense is a MYOB Spend Money transaction. `account` is the Bank or Credit Card account it was paid from, `supplier` the payee (any MYOB contact: supplier, customer, employee or personal), each line is coded to an account and a MYOB tax code, header `tracking_categories` is the MYOB category and line `tracking_categories` the MYOB job. `payment_type` is `credit_card` for an expense paid from a Credit Card account and null otherwise. An update keeps every field and line that is not sent: send a line's `id` to change it, leave `id` out to add a line, and omit a line to remove it. A refund, lines adding up to a negative total, a create without a pay-from account, or a new line (on create, or added on update without an `id`) without an account or tax code is rejected with a `400` and nothing is written; a line updated by its `id` keeps its account and tax code when they are not sent. `filter[updated_since]` is not supported, because MYOB does not record when a Spend Money transaction changed.

## v10.97.2 - (2026-11-30)

### Accounting API

- [Sage Business Cloud Accounting](connectors/sage-business-cloud-accounting): uploading an [Attachment](apis/accounting/reference/attachments) now sends the file. Before, every upload failed with a `422` because Sage received no file. Sage refuses some file types, including plain text.
- [Sage Business Cloud Accounting](connectors/sage-business-cloud-accounting): updating an [Expense](apis/accounting/reference/expenses) now works. Every update failed with a `405` before.
- [Sage Business Cloud Accounting](connectors/sage-business-cloud-accounting): the [Balance Sheet](apis/accounting/reference/balance-sheet) without `filter[end_date]` now ends at today, as the trial balance does. It returned a `400` before.
- [Sage Business Cloud Accounting](connectors/sage-business-cloud-accounting): creating or updating a [Bank Account](apis/accounting/reference/bank-accounts) now sends `bank_code` (the sort code) as it is, so a sort code that starts with `0` is no longer refused for its length, and an empty one is left out. `account_type` `cash` now creates a cash account; it was refused before.
- [Sage Business Cloud Accounting](connectors/sage-business-cloud-accounting): a [Credit Note](apis/accounting/reference/credit-notes) `number` with a prefix, such as `SCN-12` as reads return it, is now accepted on create and update. It was refused with a `422` before. Getting one credit note now returns its `number`, as listing credit notes does; it was missing before.

## v10.97.1 - (2026-11-27)

### Vault API

- When the integration rejects a request that Apideck sends with a connection (for example a Unified API request or virtual webhook polling) with a `401` that the connector does not treat as temporary, a connection with `validation_support: true` becomes `invalid` (health usually `needs_auth`) and the `vault.connection.updated` webhook is sent, normally once, with that `state`. It is not sent again while the connection stays invalid; handle duplicates. During refresh-token retention (`credentials_expire_at` is a future time), the state does not change and no webhook is sent; when retention ends, the state can become `invalid` without this webhook. Unified API and Proxy API requests with an invalid connection are still sent, but native and virtual webhook events for it are not delivered. The connection becomes valid again after the next successful Unified API request made with it (send `x-apideck-service-id`; no webhook is sent), or after it is authorized again or its credentials are updated and validation succeeds, or after [Validate Connection State](/apis/vault/reference#operation/validateConnectionState) finds it valid (`vault.connection.updated` is sent, and `vault.connection.callable` when the connection becomes callable). For a Proxy API request, a `401` that the connector does not treat as temporary, or a successful response with an invalid connection, triggers a check of the connection, at most once every 15 minutes, and the check result decides the state. Reading the connection does not check it again. With the current recovery settings, virtual webhook sync jobs stopped by the `401` restart only when the connection changes to `callable` after it is authorized again or its credentials are updated; they stay stopped after a recovery through a successful request or Validate Connection State. The `vault.connection.updated` webhook description and the Vault API FAQ now describe this.
- The [Validate Connection State](/apis/vault/reference#operation/validateConnectionState) description now says that the operation saves the result on the connection and can send the `vault.connection.updated` and `vault.connection.callable` webhooks. It said before that the operation did not save changes.

## v10.97.0 - (2026-11-27)

### Accounting API

- [Odoo](connectors/odoo) now supports creating [Bank Feed Statements](apis/accounting/reference/bank-feed-statements) (`POST /accounting/bank-feed-statements`). `bank_feed_account_id` is an Odoo bank journal id from [Bank Feed Accounts](apis/accounting/reference/bank-feed-accounts), and each transaction becomes a statement line, signed by `credit_or_debit`. The response returns the `id` of the new statement, which `GET /accounting/bank-feed-statements/{id}` takes unchanged. A request without transactions or with more than 1,000, with a transaction missing a valid date, amount or direction, with a `source_transaction_id` that is repeated or was already imported (Odoo keeps these unique across the whole database), or with a journal that is not a bank journal of the selected company is rejected with a `400` and nothing is created.
- [Odoo](connectors/odoo) [Bank Feed Statements](apis/accounting/reference/bank-feed-statements) now return `reference`, `counterparty` and `transaction_type` for each transaction. `source_transaction_id` now returns the import id of the bank transaction (the id sent on create, or the one Odoo's bank synchronization stored); it returned the Odoo line id before, which lines without an import id still return.

## v10.96.1 - (2026-11-26)

### Connector API

- Getting a connector whose setting has an empty `description` no longer fails with a `500`. Since v10.96.0, getting [Justworks](connectors/justworks) or [Personio](connectors/personio) failed, and so did any connector list that included them. Such a setting now returns `description: ""`.

## v10.96.0 - (2026-11-26)

### Accounting API

- [QuickBooks Desktop](connectors/quickbooks-desktop) now supports [Projects](apis/accounting/reference/projects): the QuickBooks jobs (the customers that belong to another customer), with create, update and delete, the `name`, `status` and `updated_since` filters and sorting. A project is created under its `customer` or its `parent_project`.
- [QuickBooks Desktop](connectors/quickbooks-desktop) [Expenses](apis/accounting/reference/expenses) now include credit card charges and credit card credits next to checks. `payment_type` is `credit_card` for those and `type` is `refund` for a credit card credit; they were not returned before. On create the `account` decides: a credit card account makes a credit card charge, `type: refund` a credit card credit. A create whose `payment_type` the account contradicts, a refund on an account that is not a credit card, or a check from an account QuickBooks knows is not a bank account now answers `400`; these wrote a check, or were refused by QuickBooks later, before.
- [QuickBooks Desktop](connectors/quickbooks-desktop) [Bill Payments](apis/accounting/reference/bill-payments) now include payments made by credit card, with `payment_method` set to `check` or `credit_card`. Creating a bill payment from a credit card account records a credit card payment. A credit card payment cannot be updated: QuickBooks has no such operation.

### Connector API

- A connector's `settings[].description` no longer carries a link to a value only a connection has. [QuickBooks Desktop](connectors/quickbooks-desktop)'s "Download apideck.qwc" showed as a link that led nowhere in the integration settings; it is plain text there, and still a working link in Vault.

## v10.95.1 - (2026-11-26)

### Accounting API

- [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud) now posts tax when you create [Invoices](apis/accounting/reference/invoices), [Credit Notes](apis/accounting/reference/credit-notes) and [Journal Entries](apis/accounting/reference/journal-entries). Set `line_items[].tax_rate.code` to the SAP tax code and send the amounts: SAP does not calculate tax on these postings. The tax of a line is its `line_items[].tax_amount`, or for an invoice or credit note its `total_amount` times `line_items[].tax_rate.rate`, rounded per line; an invoice or credit note with one tax code can send `total_tax` instead. Line amounts are without tax. A request whose amounts do not add up, that leaves a taxed line without its tax (no `tax_amount` or `tax_rate.rate`, and no `total_tax` to fall back on), or that SAP would post differently than sent (`tax_inclusive: true` or discount fields on a taxed document) is rejected with a `400` and nothing is posted. Company codes that require tax per item or take no tax date refuse taxed postings, also with a `400`. Requests without a tax code are posted as before, except that a non-zero `line_items[].tax_amount` without a code is rejected with a `400`.
- [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud): when SAP refuses an invoice or credit note because a revenue account needs a profitability assignment, the request is posted again with the customer as the assignment. If SAP still needs a profit center, the error says to send it in `line_items[].tracking_categories[0].id`.

## v10.95.0 - (2026-11-26)

### Accounting API

- Added [Goods Receipts](apis/accounting/reference/goods-receipts) create (`POST /accounting/goods-receipts`, `goodsReceiptsAdd`): records goods received against a purchase order. `purchase_order_id` is required, and every line names the purchase order line it receives (`line_items[].purchase_order.line_number`, or `line_id`) and the `quantity_received`, so a partial receipt is a quantity below what is still open on the order line and one request can receive several lines. The response returns the `id` of the new receipt, which `GET /accounting/goods-receipts/{id}` takes unchanged. [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud) is the first connector to support it: material, plant and unit come from the purchase order item, `location_id` (`<plant>/<storage location>`) sets the storage location, and a posted receipt cannot be changed or deleted through the API. It needs the `SAP_COM_0108` and `SAP_COM_0053` communication scenarios. [Business Central](connectors/microsoft-dynamics-365-business-central), [NetSuite](connectors/netsuite) and [Odoo](connectors/odoo) read goods receipts only and answer this operation with `405`.

## v10.94.0 - (2026-11-26)

### Accounting API

- [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud) can now create and update [Purchase Orders](apis/accounting/reference/purchase-orders) (`POST /accounting/purchase-orders`, `PATCH /accounting/purchase-orders/{id}`). A create needs `supplier.id`, `company_id`, `currency` and `line_items`, each with `item.id`, `quantity`, `unit_price` and a plant (`location_id`, or the `default_plant` connection setting). SAP also needs a purchasing organization and a purchasing group (and a purchase order type, `NB` unless set otherwise): set them in the connection settings, or send them in `pass_through`. On update, `line_items` replaces the order's lines: a line with an `id` is updated, a line without one is added, and a stored line that is left out is removed. An empty `line_items` is rejected (an order without lines cannot be changed again), and `supplier.id`, `company_id` and `currency` cannot be changed on an existing order. A single update can change at most 5 lines; if SAP rejects a line after something was changed, the header and the lines before it stay changed and the `409` response says which. Fields SAP cannot take are rejected with `400` before anything is sent. Deleting purchase orders is not supported.
- [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud): when a write is refused for an expired CSRF token and the re-send with a fresh token fails too, the response now carries what the re-send got instead of the original `403`: SAP's own status and reason when SAP rejected it (nothing was written), or an error saying the write may have been applied when the re-send got a `5xx` or no answer. This applies to the customer, supplier, bill, bill credit note and purchase order writes.
- [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud) [Purchase Orders](apis/accounting/reference/purchase-orders): a line whose first account assignment is marked deleted in SAP now returns the `department_id` and `ledger_account` of the assignment it posts to. It returned the deleted one, so the line could not be sent back unchanged in an update.

## v10.93.0 - (2026-11-26)

### Accounting API

- [QuickBooks Desktop](connectors/quickbooks-desktop) now supports twelve more resources. [Bill Credit Notes](apis/accounting/reference/bill-credit-notes), [Bill Payments](apis/accounting/reference/bill-payments), [Expenses](apis/accounting/reference/expenses), [Sales Receipts](apis/accounting/reference/sales-receipts), [Quotes](apis/accounting/reference/quotes), [Sales Orders](apis/accounting/reference/sales-orders), [Tracking Categories](apis/accounting/reference/tracking-categories) and [Employees](apis/accounting/reference/employees) can be listed, read, created, updated and deleted; [Payment Methods](apis/accounting/reference/payment-methods) can be listed, read, created and deleted; [Goods Receipts](apis/accounting/reference/goods-receipts), [Bank Accounts](apis/accounting/reference/bank-accounts) and [Company Info](apis/accounting/reference/company-info) can be read. They are QuickBooks vendor credits, bill payment checks, checks, sales receipts, estimates, sales orders, classes, employees, payment methods, item receipts, bank and credit card accounts and the company file. Each operation's reference page lists what QuickBooks Desktop does not return or write.
- [QuickBooks Desktop](connectors/quickbooks-desktop) [Bank Accounts](apis/accounting/reference/bank-accounts) can now be created, updated and deleted. A bank account is a QuickBooks account of type Bank, or of type Credit Card when `account_type` is `credit_card`. Creating an account whose name already exists returns that account, so a create that timed out can be sent again.
- [QuickBooks Desktop](connectors/quickbooks-desktop) now supports [Categories](apis/accounting/reference/categories): the QuickBooks customer types (`type: customer`) and vendor types (`type: supplier`), with the `type` filter. A category `id` is `customer-` or `supplier-` followed by the QuickBooks ListID, because the two lists share ids.
- [QuickBooks Desktop](connectors/quickbooks-desktop): reading a record id that does not exist now answers `404` on every resource. [Bills](apis/accounting/reference/bills) and [Tax Rates](apis/accounting/reference/tax-rates) answered `200` with an empty record before. A record created moments ago can also answer `404` until the QuickBooks Web Connector has synced it, usually within a minute.
- [QuickBooks Desktop](connectors/quickbooks-desktop) [Tax Rates](apis/accounting/reference/tax-rates) lists now return every sales tax item and sales tax group at any `limit`. A small `limit` could return none before, and a company file with many items could lose tax rates. Sales tax items are listed first, then sales tax groups, and a cursor issued before this release ends the list instead of continuing it, so restart a tax rate walk that was in progress.
- [QuickBooks Desktop](connectors/quickbooks-desktop): `line_items[].description` is now returned on [Bills](apis/accounting/reference/bills) item lines, [Credit Notes](apis/accounting/reference/credit-notes) and [Purchase Orders](apis/accounting/reference/purchase-orders). It was always empty.
- [QuickBooks Desktop](connectors/quickbooks-desktop): the last page of a list no longer carries a `next` cursor that led to an empty page.
- [QuickBooks Desktop](connectors/quickbooks-desktop): creating or updating a [Payment](apis/accounting/reference/payments) or a [Credit Note](apis/accounting/reference/credit-notes) with a date-time in `transaction_date` or `date_issued` no longer fails, and updating a [Journal Entry](apis/accounting/reference/journal-entries) without `posted_at` no longer fails. QuickBooks accepts a plain date only, and rejected these requests.
- [QuickBooks Desktop](connectors/quickbooks-desktop): new filters `last_name` on [Customers](apis/accounting/reference/customers), `company_name`, `first_name` and `email` on [Suppliers](apis/accounting/reference/suppliers), `po_number` on [Invoices](apis/accounting/reference/invoices), `bill_number` on [Bills](apis/accounting/reference/bills) and `number` on [Journal Entries](apis/accounting/reference/journal-entries), and `sort[by]=id` on Invoices, Bills and [Credit Notes](apis/accounting/reference/credit-notes).

## v10.92.0 - (2026-11-26)

### Connector API

- A resource's release status can now differ per connector. [Trial Balance](apis/accounting/reference/trial-balance) is now `live` on [Xero](connectors/xero), [QuickBooks](connectors/quickbooks), [NetSuite](connectors/netsuite), [Sage Intacct](connectors/sage-intacct), [Zoho Books](connectors/zoho-books), [Moneybird](connectors/moneybird) and [Rillet](connectors/rillet), and stays `beta` on the other connectors that support it. [Connectors](apis/connector/reference/connectors) `supported_resources[].status` and the [Connector Resource](apis/connector/reference/connector-resource) `status` return the connector's value.
- API Resource Coverage (`GET /connector/apis/{id}/resources/{resource_id}/coverage`) now returns `status` on each `coverage[]` item: the resource's release status on that connector. The top-level `status` there, and the resource `status` on [APIs](apis/connector/reference/apis), are not per connector, so they still return `beta` for Trial Balance.

## v10.91.0 - (2026-11-25)

### Accounting API

- [e-conomic](connectors/e-conomic) now honours the `Idempotency-Key` header on every create: [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoice Items](apis/accounting/reference/invoice-items), [Invoices](apis/accounting/reference/invoices), [Credit Notes](apis/accounting/reference/credit-notes), [Quotes](apis/accounting/reference/quotes), [Sales Orders](apis/accounting/reference/sales-orders), [Journal Entries](apis/accounting/reference/journal-entries), [Bills](apis/accounting/reference/bills) and [Bill Payments](apis/accounting/reference/bill-payments). A 32-character value derived from the key is sent as e-conomic's own `Idempotency-Key` header, so a retry with the same key and body within an hour returns the original record instead of creating a second one. e-conomic keeps a key for one hour, and so does Unify. Reusing a key with a different body returns `422`. On invoices, credit notes, quotes, sales orders, journal entries, bills and bill payments, Unify builds the e-conomic request again on a retry from current e-conomic data and, when the date is left out, today's date; if either changed between the attempts, the retry returns `422` instead of the original record, and no second record is created; the first attempt may have created the record, so look it up before resending with a new key. Creates without the header are unchanged. Updates still reject the header with `400`.
- [Suppliers](apis/accounting/reference/suppliers), [Quotes](apis/accounting/reference/quotes), [Sales Orders](apis/accounting/reference/sales-orders) and [Bill Payments](apis/accounting/reference/bill-payments) creates now declare the `Idempotency-Key` header parameter.

## v10.90.3 - (2026-11-25)

### Accounting API

- [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud) [Journal Entries](apis/accounting/reference/journal-entries) now include SAP documents of type `AB` alongside `SA`, in the list and by id. Each journal entry has a `source_type`: `manual` for a general-ledger posting, `clearing` for a document that clears customer or supplier open items (allocating a payment or bill payment through this API posts one, so it now appears in the list), and `reversal` for a reversing document. Lines on a customer or supplier account return the SAP customer or supplier number in `line_items[].customer.id` or `line_items[].supplier.id`. Neither `filter[scope]` nor `filter[source_type]` is supported: to leave out clearing documents, skip the returned entries whose `source_type` is `clearing`. A `reversal` can reverse a clearing document.

## v10.90.2 - (2026-11-25)

### Accounting API

- [NetSuite](connectors/netsuite) now sends a list (dropdown) custom field written with the option's internal ID as `value` as a reference to that option, instead of a number that NetSuite rejected, on [Bills](apis/accounting/reference/bills), [Bill Payments](apis/accounting/reference/bill-payments), [Bill Credit Notes](apis/accounting/reference/bill-credit-notes), [Invoices](apis/accounting/reference/invoices), [Credit Notes](apis/accounting/reference/credit-notes), [Payments](apis/accounting/reference/payments), [Refunds](apis/accounting/reference/refunds), [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers) and [Projects](apis/accounting/reference/projects). Identify the field by its script ID, in `id` or in `name` next to the internal ID, which is the shape the read returns. The connector reads the field's type from NetSuite's field definitions; when those cannot be read for the connection, the option ID is still sent as a number. A list field identified only by its numeric internal ID is still sent as a number and rejected by NetSuite.
- [NetSuite](connectors/netsuite) `custom_fields` on those writes: an entry with only `name` now identifies the field by its script ID instead of being ignored. An entry with no `value` (except a custom segment, whose `name` starts with `cseg`), or with neither `id` nor `name`, is rejected with a `400`; it used to return a `500`, or a `200` that stored nothing.

## v10.90.1 - (2026-11-25)

### Accounting API

- [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud) [Payments](apis/accounting/reference/payments) and [Bill Payments](apis/accounting/reference/bill-payments) posted in SAP's Post Incoming / Post Outgoing Payments apps now read at what they paid. A partial payment that takes over the open remainder of an earlier partial payment returned a `total_amount` of the remainder plus the earlier amount (110 for a 30.00 payment after a 40.00 one) and allocated the whole new remainder to the invoice (70); it now returns 30 and allocates 30, and the earlier payment keeps its 40. A partial payment posted in SAP now returns its allocation to the invoice even when nothing was carried over (it returned none). A later payment that settles that invoice, or that pays off a residual item, now returns its allocation (it returned none), and a payment that settles a document and opens a residual item for the rest allocates only what it paid, whether it was posted in SAP or created through the API. Other payments created through the API read as before, including the earlier 40.00 partial payment in the example. A payment document posted in SAP that only moves an earlier payment onto an invoice, with no bank line, now returns a `total_amount` of 0 instead of the sum of its two offsetting lines.

## v10.90.0 - (2026-11-24)

### Accounting API

- [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite) now honour the `Idempotency-Key` header on [Payments](apis/accounting/reference/payments), [Credit Notes](apis/accounting/reference/credit-notes), [Invoice Items](apis/accounting/reference/invoice-items), [Ledger Accounts](apis/accounting/reference/ledger-accounts) and [Customers](apis/accounting/reference/customers) creates, as they already did on journal entry and invoice creates and invoice updates. A 32-character value derived from the key is sent as the create's `requestid`, so a retry with the same key and body returns the original record instead of creating a second one. Creates without the header are unchanged. Updates of these resources still reject the header with `400`.

## v10.89.2 - (2026-11-23)

### Accounting API

- Added `filter[po_number]` to [Invoices](apis/accounting/reference/invoices) and [Sales Orders](apis/accounting/reference/sales-orders) (`GET /accounting/invoices`, `GET /accounting/sales-orders`): an exact match on the customer's purchase order number, so a document can be found again by the reference sent on create. More than one document can carry the same PO number. [SAP Business One](connectors/sap-business-one) supports it on both. Other connectors return `400 Unsupported Filters Error` for it until they support it.
- [SAP Business One](connectors/sap-business-one) [Sales Orders](apis/accounting/reference/sales-orders) and [Quotes](apis/accounting/reference/quotes) can now be filtered by `updated_since`, `created_since`, `number` and `customer_id`. Before, every filter returned a 400. [Invoices](apis/accounting/reference/invoices) also accept `customer_id`, and [Credit Notes](apis/accounting/reference/credit-notes) also accept `created_since`, `number` and `customer_id`. `number` is the SAP Business One document number; a value that is not a whole number returns a 400.
- [SAP Business One](connectors/sap-business-one): on a company with sales tax, an [Invoice](apis/accounting/reference/invoices) or [Credit Note](apis/accounting/reference/credit-notes) line without `line_items[].tax_rate.id` gets the tax code set on the customer's default ship-to address. When that address has none, the request now returns a 400 that names the field and points to `/accounting/tax-rates`, instead of SAP's "Row without tax was found".

## v10.89.1 - (2026-11-23)

### Proxy API

- A `401` from the downstream API on a Proxy API request made with a Vault connection now triggers a credential check on that connection, using the same validation request Vault uses for the connector. If the validation request is rejected with a `401` that the connector does not treat as transient, the connection is marked invalid, as Unified API requests already do: its `state` becomes `invalid`, its health `needs_auth`, and the `vault.connection.updated` webhook is sent. Before, a Proxy `401` never changed the connection, so a connection used only through the Proxy API kept showing `callable` while every request was rejected. A `401` from one endpoint the credentials are not permitted to use does not invalidate a connection whose credentials still work, because the check succeeds. A successful Proxy API request on an invalid connection also triggers a check, and the connection becomes valid again only when the check succeeds. A connection is checked at most once every 15 minutes, even when several Proxy API requests ask for a check at the same time. `401` responses that a connector already treats as transient (for example the Sage Intacct authentication failure that is retried after a session refresh) do not trigger a check. Requests that supply their own credentials through `x-apideck-downstream-authorization` are unaffected, and the Proxy API response itself is unchanged.

## v10.89.0 - (2026-11-20)

### Vault API

- [Custom fields](apis/vault/reference/connections) (`GET /vault/connections/{unified_api}/{service_id}/{resource}/custom-fields`) can now return `type`, the data type declared for a custom field (`text`, `number`, `date`, `checkbox`, `select`, `multi-select`, …). It is returned by connectors that can read the field's definition. [NetSuite](connectors/netsuite) is the first: each custom field in the list carries the type NetSuite declares for it, where NetSuite declares one.
- The [NetSuite](connectors/netsuite) custom-fields list now also includes custom fields that have no value on the sampled record, so a field can be discovered before any record uses it. Those entries have `name` (the NetSuite script ID), `value: null` and no `id`; send the script ID as `id` to write the field. Line-item custom fields (`custcol…`) are listed too, for bills, invoices, credit notes and quotes. Their `finder` does not locate the field, because it points at the record's own `custom_fields` while a line field is returned under `line_items[].custom_fields`, so it should not be used in a custom mapping. A few list fields are reported as `text` while they have no value on the sampled record and as `select` once they have one, so `text` on an empty field is not definitive. If the connection's NetSuite role cannot read record definitions through NetSuite's REST web services, the list is unchanged.

## v10.88.0 - (2026-11-20)

### Accounting API

- [Wave](connectors/wave) now lists [Payments](apis/accounting/reference/payments) (`GET /accounting/payments`). Wave has no list of payments, only each invoice's payments, so the list holds invoice payments and is read through the invoices that have a payment. `filter[updated_since]` matches a payment's own modification time, and `meta.total_count` is not returned. A request that would read more than 10,000 paid invoices returns `400` asking for `filter[updated_since]`, and a failed read of one of those invoice pages fails the request (`502`, or Wave's `4xx`/`429`) instead of returning a partial list.
- [Wave](connectors/wave) now creates [Expenses](apis/accounting/reference/expenses) (`POST /accounting/expenses`) as Wave money transactions, using Wave's `moneyTransactionCreate`, which Wave marks as beta and allows only on businesses that are not on classic accounting. Wave cannot read, update or delete these transactions through its API, so only create is supported. The connection needs the new `transaction:write` scope: existing connections must re-authorize, and a custom scope list saved on the Wave configuration page must include it. The amount is the sum of `line_items`; `total_amount` is ignored. `reference` becomes Wave's unique `externalId`, so resending the same `reference` returns `400` instead of creating a duplicate.

## v10.87.0 - (2026-11-20)

### Accounting API

- Added optional `po_number` to [Quotes](apis/accounting/reference/quotes): the customer's purchase order number, as on invoices, sales orders and bills. [Wave](connectors/wave) returns it on read and writes it on create and update (the estimate's P.O./S.O. number); an update without `po_number` keeps the current value, and `po_number: null` clears it. Other connectors do not return it yet.

## v10.86.0 - (2026-11-19)

### Accounting API

- [Bills](apis/accounting/reference/bills) now include `payment_hold`, which says whether a bill is on payment hold. A bill on hold is not ready to pay, whatever its `status`: an approved bill on hold returns `status: authorised` with `payment_hold: true`. It is returned for [NetSuite](connectors/netsuite), [Sage Intacct](connectors/sage-intacct), [Sage Intacct REST](connectors/sage-intacct-rest), [Workday](connectors/workday) (the supplier invoice's On Hold flag), [Odoo](connectors/odoo) (payment status Blocked, Odoo 18 and later) and [SAP S/4HANA](connectors/sap-s4hana-cloud) (a payment block reason is set); other connectors do not return it yet. The field is read-only.
- [NetSuite](connectors/netsuite) bill line items now include `purchase_order` when the line was billed from a purchase order, directly or through an item receipt: `id` is the purchase order and `line_id` its line, matching `line_items[].id` on [Purchase Orders](apis/accounting/reference/purchase-orders). Lines not billed from a purchase order do not include it.
- [Sage Intacct](connectors/sage-intacct) bill line items now include `purchase_order` on a single bill read when the bill was created from a purchasing transaction: `id` is the originating purchase order and `line_id` and `line_number` its line, followed through any receiver in between. Bills entered directly in Accounts Payable, and bill lists, do not include it.
- [NetSuite](connectors/netsuite) bill line items now include `custom_fields` (new on bill line items), as bills already did at header level, so customer-defined line fields such as a dispute flag or reason can be read and written. Creates and updates accept `line_items[].custom_fields` on both item lines and expense lines; `value` follows the field's type: a boolean for a checkbox, a number for a numeric field, the option's internal ID for a list field, and a string otherwise. Two values change when a line is sent back as read: a text field holding an ISO 8601 date or date-time (for example `2026-11-18`) is written as a date, which NetSuite stores reformatted (for example `11/18/2026`), and a text field holding JSON is written back re-serialised, so its formatting can change. An entry with an empty `value` is rejected with a `400`; a line custom field cannot be cleared.
- Bill line items now include `purchase_order` on [SAP S/4HANA](connectors/sap-s4hana-cloud) (lines posted against a purchase order), [Odoo](connectors/odoo) (lines created from a purchase order line, with the Purchase app installed), [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite) (`id` and `line_id` on lines linked to a purchase order) and [Zoho Books](connectors/zoho-books) (when the bill is linked to a single purchase order). `id` matches the connector's [Purchase Orders](apis/accounting/reference/purchase-orders) `id`. On [SAP S/4HANA](connectors/sap-s4hana-cloud), creating a bill now takes the purchase order item from `purchase_order.line_id`, as a bill read returns it; `line_number` is still accepted when `line_id` is not sent.
- [Sage Intacct](connectors/sage-intacct) bills now include `custom_fields` on the bill and on its line items, on a single bill read: the company's own custom fields that have a value, with checkbox fields as `true`/`false` and number fields as numbers. Bill lists do not include them.
- Fixed [Odoo](connectors/odoo) [Purchase Orders](apis/accounting/reference/purchase-orders), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Bank Accounts](apis/accounting/reference/bank-accounts) and [Attachments](apis/accounting/reference/attachments) failing with a 400 on Odoo 19 and later. Purchase orders return `memo` again on every Odoo version. When Odoo does not say which fields a record has, the response includes a warning: purchase orders are returned without `memo`, and bank accounts are read with Odoo's older field names. On Odoo versions that renamed those fields, that bank account read then fails instead of returning empty values.
- Fixed [Odoo](connectors/odoo) [Attachments](apis/accounting/reference/attachments) returning every attachment in the Odoo database instead of only the files on the requested record. Listing and reading attachments now only return files attached to the record named by `reference_type` and `reference_id`; reference types Odoo does not support (`quote`, `expense-report`) return an empty list. `reference.type` now echoes the requested `reference_type`, so a bill's attachments return `bill` instead of `invoice`.

## v10.85.0 - (2026-11-19)

### ATS API

- [Lever](connectors/lever) [Applicants](apis/ats/reference#tag/Applicants): creating an applicant is now supported. Lever creates every applicant on behalf of a Lever user, so `owner_id` is required: it is sent as Lever's `perform_as` and becomes the applicant's creator and owner. Lever matches candidates by email: an email that belongs to an existing candidate adds the new applicant to that candidate's contact, and that contact's details take precedence over the ones sent. `archived` is not sent on create.

### Connector API

- [Sage HR](connectors/sage-hr): `supported_operations` for applicants no longer lists `update` and `delete`. Sage HR has no endpoint for either, so requests for them answer `405 ConnectorOperationUnsupportedError`, as they already did.

## v10.84.7 - (2026-11-19)

### HRIS API

- **Breaking change for [SAP SuccessFactors](connectors/sap-successfactors) [Employees](apis/hris/reference#tag/Employees) `custom_fields`** (live since 2026-11-17). When the SAP tenant declares the same field name on both Personal Information (`PerPersonal`) and Job Information (`EmpJob`), for example `customString7`, the two entries are now returned with their own ids, `PerPersonal:customString7` and `EmpJob:customString7`. Before, both entries had the bare id `customString7`, so a custom mapping or a lookup by `id` could not tell them apart and read whichever came first, which varied by employee. Fields declared on only one of the two keep their current id. **If you read a shared field by its bare id, switch to the prefixed id of the entity you want, and re-pick any custom mapping on it.**
- [SAP SuccessFactors](connectors/sap-successfactors) [Employees](apis/hris/reference#tag/Employees): when the picklist label lookup fails, `custom_fields` still returns the raw picklist option id as `value`, and `meta.warnings` now reports the failed lookup. Before, the fallback was silent.

## v10.84.6 - (2026-11-19)

### Accounting API

- [NetSuite](connectors/netsuite) [Tax Rates](apis/accounting/reference/tax-rates) on accounts with SuiteTax: an update now sends only the fields in the request. Before, an update without `status` made an inactive tax rate active again, and an update that left out `effective_tax_rate` or `total_tax_rate` failed with `500` ("'value' on DoubleCustomFieldRef is required").

## v10.84.5 - (2026-11-18)

### Accounting API

- [Visma Netvisor](connectors/visma-netvisor) now connects to production Netvisor companies. A new **Environment** connection setting picks Netvisor's host: **Production** sends requests to `integration.netvisor.fi`, the host Netvisor requires for production partner credentials and production companies; **Test** sends them to `isvapi.netvisor.fi`, the test host the connector always used. Until now every connection used the test host, so production credentials could not work. Connections without the setting keep using the test host.

## v10.84.4 - (2026-11-18)

### Accounting API

- [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite): updating an [Invoice](apis/accounting/reference/invoices), [Payment](apis/accounting/reference/payments), [Bill](apis/accounting/reference/bills), [Expense](apis/accounting/reference/expenses), [Purchase Order](apis/accounting/reference/purchase-orders), [Quote](apis/accounting/reference/quotes), [Refund](apis/accounting/reference/refunds), [Sales Receipt](apis/accounting/reference/sales-receipts) or [Bill Credit Note](apis/accounting/reference/bill-credit-notes) now returns `429` when QuickBooks rate-limits a read the update depends on (the current record, the company's country or the tax rates), with a `retry-after` header when QuickBooks sends one. These requests used to return `400`, or `502` for an invoice update that sets `quotes`, or were sent with `tax_inclusive` amounts left uncorrected. The update is not sent, so it is safe to retry.
- [Sage Intacct (REST)](connectors/sage-intacct-rest): an update sent for one entity (the `x-apideck-company-id` header or the **Default Entity** setting) that is stopped because Sage rate-limits the entity lookup now returns the same rate-limit error as a rate-limited request, with the `x-downstream-ratelimit-*` headers. The status was already `429` and the update is still not sent; before, the response was a connector error about the entity list, without the rate-limit headers.

## v10.84.3 - (2026-11-18)

### HRIS API

- [HiBob](connectors/hibob) and [HiBob (OAuth)](connectors/hibob-oauth) virtual webhooks no longer send `hris.employee.updated` on every sync for terminated [Employees](apis/hris/reference#tag/Employees). HiBob recalculates each terminated employee's time since termination every day, and that was detected as a change to the employee. The first sync after this release still sends one `hris.employee.updated` per terminated employee, as every sync did before; after that, the event is sent only when the employee's data changes. Events for active employees are unchanged.

## v10.84.2 - (2026-11-18)

### Accounting API

- [NetSuite](connectors/netsuite) [Customers](apis/accounting/reference/customers) and [Suppliers](apis/accounting/reference/suppliers): creates and updates now set the NetSuite Customer ID or Vendor ID (`entityId`) only when `display_id` is sent. Before, a request without `display_id` sent `company_name` as the ID (for suppliers, `display_name` and then `company_name`). On accounts that auto-number customers and allow the number to be overridden, a create skipped the auto-number and an update that included `company_name` (or, for suppliers, `display_name`) replaced the existing ID with that name. Where overriding is not allowed, the request failed with `INSUFFICIENT_PERMISSION`. Without `display_id`, a create now gets the ID NetSuite assigns (the next auto-number, or the name on accounts without auto-numbering) and an update keeps the existing ID. **Behaviour change:** on accounts without auto-numbering, renaming a customer or supplier no longer renames its ID; send `display_id` to change it.

## v10.84.1 - (2026-11-18)

### Unified APIs

- Custom mappings: a request now applies the application owner's mappings for its connector and resource, overridden per key by the requesting consumer's own mappings, and nothing else. Until now, on a connector whose id is the start of another connector's id (for example `sdworx-webservice` and `sdworx-webservice-oidc`, `quickbooks` and `quickbooks-desktop`, `sage-intacct` and `sage-intacct-rest`, `jira` and `jira-data-center`), a key mapped on both connectors was read with the longer connector's path. A consumer-level mapping was also applied to the application's other consumers that had no mapping of their own for that key, and a consumer's mapping on one resource could be applied to another resource. Requests for consumers and connectors that are not in one of these situations are unchanged.

## v10.84.0 - (2026-11-17)

### Accounting API

- [Sage Intacct (REST)](connectors/sage-intacct-rest) now works in one entity of a multi-entity company. Set the new **Default Entity** connection setting, or send the `x-apideck-company-id` header with an entity's id (for example `100`); the header wins, and `top-level` works across the whole company. The ids that [Companies](apis/accounting/reference/companies) returns (entity keys, for example `1`) are accepted too; a header value that is the id of one entity and the key of another is rejected with `400`. Inside an entity, lists return that entity's records, including the ones it keeps private, and records created there belong to it: they can only be read, updated and deleted with the same entity. An entity Sage does not know, or an elimination entity (Sage does not let requests work inside one), is rejected with `400` instead of silently answering at top level. Connections without a Default Entity and requests without the header behave as before. If you already send `x-apideck-company-id` to this connector, it was ignored until now and is applied from this version.
- [Sage Intacct (REST)](connectors/sage-intacct-rest): listing [Invoices](apis/accounting/reference/invoices) and [Quotes](apis/accounting/reference/quotes) no longer fails with `REST-1107` ("field does not exist"). Sage moved four project contract billing fields under nested objects, and the list requests asked for the old names.

## v10.83.1 - (2026-11-17)

### Accounting API

- [Workday](connectors/workday): updating a [Purchase Order](apis/accounting/reference/purchase-orders) that is issued in Workday now works. The update is sent to Workday as a change order: send only the fields to change and the line items to change with each line's `id`. A line with `quantity` 0 is cancelled and a line without `id` is added. `supplier.id`, `company_id`, `po_number` and `currency` cannot be changed. Before, these updates failed with a Workday error. When Workday has an approval process for purchase orders, the changed purchase order goes through it again, and reads return it with status `open` until it is approved.
- [Workday](connectors/workday): updating a purchase order that is in progress (for example awaiting approval), approved but not issued, or that has a change order in progress now returns `400` with the reason. Before, Workday's `500` was returned.
- [Workday](connectors/workday): new optional connection setting **Purchase order approvals** on the purchase orders resource. Set to follow the Workday approval process, new purchase orders wait for the approvers Workday assigns instead of being approved automatically. When it is left empty, nothing changes.
- [Workday](connectors/workday): when Workday accepts a purchase order update but reports a problem with it, the problem is now returned in `meta.warnings`.

## v10.83.0 - (2026-11-16)

### Accounting API

- [SAP S/4HANA](connectors/sap-s4hana-cloud) (formerly SAP S/4HANA Cloud) now connects to SAP S/4HANA On-Premise and Private Cloud Edition systems as well as Public Edition tenants. The Vault field **Tenant ID** is now **SAP System URL**: it takes a Public Edition tenant ID as before, the Fiori launchpad address as pasted from the browser, or the HTTPS address (with optional port and path prefix) of a gateway in front of an On-Premise or Private Cloud system. Existing connections keep working without changes. A new optional **SAP Client** setting selects the SAP client on gateway connections; it is sent as the `sap-client` query parameter on unified requests and as the `sap-client` header on Proxy API requests, and never on Public Edition. On gateway connections, creating [Invoices](apis/accounting/reference/invoices), [Credit Notes](apis/accounting/reference/credit-notes), [Journal Entries](apis/accounting/reference/journal-entries), [Payments](apis/accounting/reference/payments) and [Bill Payments](apis/accounting/reference/bill-payments) returns `501`; reading them works. Proxy API URLs that use `{tenant_id}` receive the bare tenant ID on Public Edition and the gateway address on other connections, whichever form was entered in Vault.

## v10.82.2 - (2026-11-13)

### Accounting API

- [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud): the connection has three new optional settings for creating [Customers](apis/accounting/reference/customers) and [Suppliers](apis/accounting/reference/suppliers). **Default Business Partner Grouping** replaces the fixed `BP01` grouping, so tenants where `BP01` expects a manually assigned number can create records without overriding the grouping on every request. Creating a customer or supplier with `company_id` and a reconciliation account (`account.id`, or the new **Default Customer Reconciliation Account** / **Default Supplier Reconciliation Account** setting) now also sets the record up in that company code, so invoices, bills and payments can be posted against it. Send `terms` with an SAP payment terms key (for example `0004`) to set the payment terms in that company code; a bill for a supplier created without `terms` needs `due_date`. None of these fields is returned when the record is read. Requests that send neither behave as before. If you already send both `company_id` and `account.id` on these requests, they were ignored until now and are applied from this version, so they must be a company code and reconciliation account that exist in SAP.
- [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud): updating a [Customer](apis/accounting/reference/customers) or [Supplier](apis/accounting/reference/suppliers) that is a person no longer fails with `Language Key ... is a required entry field`. Every update sent an empty language, which SAP refuses for a person.
- [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud): updating a [Customer](apis/accounting/reference/customers) or [Supplier](apis/accounting/reference/suppliers) without `status` no longer reactivates an inactive record. An update that contains none of the fields that can be updated (`first_name`, `last_name`, `company_name`, `display_name`, `status`) and no `pass_through` now returns a `400` that names them; it used to return `200`.

## v10.82.1 - (2026-11-13)

### Accounting API

- [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud) [Invoices](apis/accounting/reference/invoices), [Payments](apis/accounting/reference/payments) and [Bill Payments](apis/accounting/reference/bill-payments) now store `reference` on create and return it on read. `reference` is the SAP document reference: the value sent on create, the billing document number for invoices created by SAP billing, and `null` when the document has none. Before, `reference` was not stored and reads returned the SAP document number, which `number` still returns. SAP keeps up to 16 characters and stores them in upper case; a longer value is cut.
- [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud) invoice `customer_memo`, payment and bill payment `note`, and [Journal Entries](apis/accounting/reference/journal-entries) `memo` now return the document header text, which is where a create stores them (up to 25 characters), and `null` when it is empty. Before, they returned the text of the document's first line. Invoice line `description` is now stored on create (up to 50 characters) and returned.
- [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud) creates of invoices, [Credit Notes](apis/accounting/reference/credit-notes), payments, bill payments and journal entries now return the same `id` that list and get return, without leading zeros in the document number (`1110:2026:100000001`, not `1110:2026:0100000001`). An id returned by an earlier create still works on get.

## v10.82.0 - (2026-11-12)

### Accounting API

- Added optional `balance_as_of` to [Bank Feed Accounts](apis/accounting/reference/bank-feed-accounts): when `balance` was true, as an ISO 8601 date-time with a timezone offset. [Intuit Bank Feeds](connectors/intuit-bank-feeds) and [Plaid Core Exchange](connectors/plaid-exchange) forward it on create and return it on reads. When `balance` is sent without `balance_as_of`, the time the balance was received is recorded instead. A value without a timezone offset (`Z` or `±hh:mm`), or one that is not a valid date-time, is rejected with `timezone_offset`.
- [Intuit Bank Feeds](connectors/intuit-bank-feeds) now requires account holder contact data, as [Plaid Core Exchange](connectors/plaid-exchange) already does: every [Bank Feed Account](apis/accounting/reference/bank-feed-accounts) must carry at least one entry in each of `account_holders`, `emails`, `addresses` and `phone_numbers`, or it is rejected with one `contact_required` violation per missing list. QuickBooks reads these details with each account.
- [Intuit Bank Feeds](connectors/intuit-bank-feeds) [Bank Feed Statements](apis/accounting/reference/bank-feed-statements) now pass each transaction's `transaction_type`, `merchant_category_code` and `counterparty` to QuickBooks, as the transaction type, the merchant category and (on `bank` accounts only) the payee. When `transaction_type` contradicts `credit_or_debit`, `credit_or_debit` decides.

## v10.81.0 - (2026-11-11)

### ACTION REQUIRED

Users should note the following breaking change that may affect existing integrations implementing any Unified API:

- A request for an operation a connector doesn't support now returns `405 Method Not Allowed` with `type_name: ConnectorOperationUnsupportedError`, on every connector, when the connector has no operation that serves it. Before, it returned `404` `ConnectorExecutionError` ("Connector Returned Error") when the connector did not declare the operation unsupported, which read like a record missing at the provider even though no request was sent to it, and `501` when it did. A batch request or batch item the connector can't write also returns `405` instead of `501`. If your integration checks for `404` or `501` to detect an unsupported operation, check for `405` instead; like `501` before, retrying will not help.
- A list or single-record read the connector doesn't support returns the `405` even when its `filter` or `sort` is also unsupported. Before, it returned `400` (`UnsupportedFiltersError`, `MissingRequiredFiltersError` or `UnsupportedSortFieldError`) first, and the `404` only after the filter or sort was removed. A filter or sort the connector doesn't support on an operation it does serve still returns `400`.
- The `405` response carries an `Allow` header with the other methods that connector implements on the same URL (empty when no other method is known to be served; a method it serves only under some connection settings is left out), exposed to browsers through `Access-Control-Expose-Headers`, and `Vary: x-apideck-service-id, x-apideck-service, x-apideck-consumer-id, x-apideck-app-id, x-apideck-application-id`, since without `x-apideck-service-id` the connector is the consumer's only connection for the API. Its `detail` keeps `context`, plus `error` when there is a reason to give: the connector's declared reason, or `{ reason, error }` when a batch request is refused.
- A batch request for a resource whose batch workflow is misconfigured on our side still returns `501`, now with `type_name: ConnectorWorkflowMappingError` instead of `ConnectorOperationUnsupportedError`: the operation is supported, our configuration is at fault.
- Every connector-backed operation in the OpenAPI specs now documents the `405` response, so the SDKs can return it as a typed error instead of the default one. The Errors section lists `405` and describes `ConnectorOperationUnsupportedError`.

## v10.80.3 - (2026-11-12)

### HRIS API

- [BambooHR](connectors/bamboohr) [Employees](apis/hris/reference#tag/Employees): listing employees now pages through BambooHR's List Employees endpoint instead of fetching the full report on every page. Each page reads report fields for its own employees only, and field and list metadata are reused for up to five minutes, so a page makes two BambooHR requests instead of four (five when that metadata is refreshed). Employees are returned in BambooHR employee-ID order. A `cursor` issued before this release no longer continues a listing: the request returns the first page instead. If BambooHR rejects a stored cursor, for example because the employee it points to was deleted, the listing restarts from the first page and the response carries a warning. New custom fields can take up to five minutes to appear, both in the list and when reading a single employee. Raw employee data no longer includes the unmapped `stateCode` field. The list also now includes employees whose records have not changed since October 2012, which the previous report filter left out. An address with no state now returns `state: null` instead of an empty string. With virtual webhooks, the first sync after this release sends one `employee.updated` event for each previously listed employee that has a state code (because `stateCode` left the raw data) and one `employee.created` event for each newly listed employee.

## v10.80.2 - (2026-11-10)

### Management API

- [Integrations](apis/management/reference/integrations) now include a read-only `webhook_delivery` field for connectors with manually registered native webhooks. It is `execute_url` when you register `webhook_execute_url` in the vendor, `apideck_app` when events arrive through Apideck's own vendor app, and `unavailable_with_apideck_credentials` when native webhooks need your own vendor credentials. Integrations on Apideck credentials for [HubSpot](connectors/hubspot), [QuickBooks](connectors/quickbooks), [Intuit Enterprise Suite](connectors/intuit-enterprise-suite), [Xero](connectors/xero), [Linear](connectors/linear) and [Employment Hero](connectors/employmenthero) no longer return `webhook_execute_url`, because the vendor stores one webhook URL per developer app, which cannot be set for a customer.

## v10.80.1 - (2026-11-10)

### Connector API

- `webhook_support` on connectors now includes `target_url_scope` and `vendor_app_url`. `target_url_scope` says where the vendor stores the webhook target URL: `app` means one URL per vendor developer app, which customers using Apideck's own credentials cannot configure, and `tenant` means each customer's vendor account holds its own URL. `vendor_app_url` says whether Unify accepts webhook URLs scoped to a vendor developer app, rather than to one Apideck application, for the connector. [HubSpot](connectors/hubspot), [QuickBooks](connectors/quickbooks), [Intuit Enterprise Suite](connectors/intuit-enterprise-suite), [Xero](connectors/xero), [Linear](connectors/linear) and [Employment Hero](connectors/employmenthero) report `target_url_scope: app`, and [Officient](connectors/officient-io) reports `tenant`.

## v10.80.0 - (2026-11-09)

### Accounting API

- Added new [SAP Business One](connectors/sap-business-one) Accounting API connector (beta), through the SAP Business One Service Layer. It supports [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Products](apis/accounting/reference/invoice-items), [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Payments](apis/accounting/reference/payments), [Quotes](apis/accounting/reference/quotes), [Sales Orders](apis/accounting/reference/sales-orders), [Purchase Orders](apis/accounting/reference/purchase-orders), [Bank Accounts](apis/accounting/reference/bank-accounts), [Departments](apis/accounting/reference/departments) and [Employees](apis/accounting/reference/employees) (read and write), [Expense Categories](apis/accounting/reference/expense-categories) (create, read and delete), [Tracking Categories](apis/accounting/reference/tracking-categories) and [Journal Entries](apis/accounting/reference/journal-entries) (create and read), [Ledger Accounts](apis/accounting/reference/ledger-accounts) and [Tax Rates](apis/accounting/reference/tax-rates) (read), and [Attachments](apis/accounting/reference/attachments) on invoices, bills, credit notes and quotes (list, get, upload and download). Bank accounts return the bank name, and the currency and balance of the linked G/L account. SAP Business One cannot delete quotes or sales orders, so a delete cancels them. Uploads need the company's attachments folder to be set up in SAP Business One, a file name can be used only once per company, and attachments cannot be deleted. Webhooks are not supported. A connection logs in to the customer's Service Layer with an SAP Business One user name and password, so the Service Layer must be reachable over HTTPS with a CA-signed certificate.

## v10.79.0 - (2026-11-09)

### Accounting API

- [Sage Intacct](connectors/sage-intacct) virtual webhooks now send `accounting.*.deleted` events for invoices, bills, bill payments, payments and ledger accounts, so these events are advertised in `supported_events` again. Deletes are read from the company's Sage Intacct audit trail after each sync, so delete events arrive with the sync cadence, starting from each resource's second sync. Sage can take several minutes to record a delete in the audit trail, so each sync also looks back over the 2 hours before the previous sync started: a delete made within 2 hours before a sync starts can be sent more than once, and a delete Sage takes more than 2 hours to record can be missed. Customers, suppliers and invoice items are not covered, because their audit-trail entries do not carry the record id; tax rates are not covered, because no tax-rate delete has been seen in the audit trail. If the Web Services user cannot read the audit trail, no delete events are sent.
- [Sage Intacct REST](connectors/sage-intacct-rest) virtual webhooks now send `accounting.*.deleted` events for invoices, bills, payments, bill payments, credit notes, ledger accounts and tracking categories, so these events are advertised in `supported_events` again. Deletes are read from the company's audit history after each sync, starting from each resource's second sync. As on Sage Intacct, each sync looks back over the 2 hours before the previous sync started: a delete made within 2 hours before a sync starts can be sent more than once, and a delete the audit history takes more than 2 hours to record can be missed. Customers, suppliers, invoice items, projects, quotes and expenses are not covered. If the authorizing user cannot read the audit history, no delete events are sent.

## v10.78.2 - (2026-11-09)

### Webhook API

- An Intuit webhook event is now delivered through the company's working connection. When a company's connection under the connector the URL belongs to ([QuickBooks](connectors/quickbooks) or [Intuit Enterprise Suite](connectors/intuit-enterprise-suite)) cannot be called (for example disabled, or invalid outside its refresh retention window) and its connection under the other connector works, the event is delivered through the working one, with that connector's `service_id`. Previously that connection kept the event and it was dropped. After moving a company from QuickBooks Online to Intuit Enterprise Suite, disable the old QuickBooks connection: its events then go to the Intuit Enterprise Suite connection. When neither connection works, the event is not delivered, as before.

## v10.78.1 - (2026-11-09)

### Accounting API

- Fixed [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite) [Invoice Items](apis/accounting/reference/invoice-items) returning the wrong `type` for three QuickBooks item types. Non-inventory items now return `non_inventory` instead of `other`, and category and bundle (group) items now return `other` instead of `inventory`; any item type QuickBooks adds later also returns `other`. If you identify non-inventory items by `other`, or treat every `inventory` item as stock-tracked, update that logic. Creating or updating an item with `type: non_inventory` now creates a non-inventory item instead of being rejected by QuickBooks. `type: other` still creates a non-inventory item, as before; send `non_inventory` instead, and omit `type` when updating a category or bundle item to leave its type unchanged.

## v10.78.0 - (2026-11-05)

### Issue Tracking API

- Ticket [Webhook Events](apis/issue-tracking/reference/webhook-events) (`issue-tracking.ticket.created`, `issue-tracking.ticket.updated` and `issue-tracking.ticket.deleted`) now include `collection_id`: the [Collection](apis/issue-tracking/reference/collections) (repository or project) the ticket belongs to, the same value already in `entity_url`. Together with `entity_id` it identifies the ticket for [Collection Tickets](apis/issue-tracking/reference/collection-tickets) calls without searching every collection, which matters on [GitHub](connectors/github), where `entity_id` is the issue number and is only unique within a repository. It is sent for [GitHub](connectors/github), [GitLab](connectors/gitlab), [GitLab on-prem](connectors/gitlab-server), [Jira](connectors/jira) and [Jira (API Token)](connectors/jira-api-token). Other connectors, such as [Linear](connectors/linear), do not include it, so treat `collection_id` as optional.

## v10.77.0 - (2026-11-03)

### HRIS API

- Added new [SD Worx (Web service)](connectors/sdworx-webservice-oidc) connector with support for [Employees](apis/hris/reference/employees) and [Time Off Requests](apis/hris/reference/time-off-requests). It reads the same SD Worx HR Selfservice Absences webservice as the existing SOAP connector, now over REST with OIDC client credentials: SD Worx registers a certificate per customer and issues a Client ID for it, which the consumer enters together with the certificate's private key in the connection form. SD Worx no longer activates the username/password access the SOAP connector relies on, so that connector is now named [SD Worx (Web service) Legacy](connectors/sdworx-webservice) and declares the new connector as its migration target; existing legacy connections keep working. `time-off-requests` returns one record per employee per day (or day part) from the absence report, requires the `start_date`, `end_date`, `company_id` and `employee_id` filters (one employee per request, as the legacy connector does), returns `end_date` (equal to `start_date`, one record per day) and `description` (the absence code label), and converts `updated_at` and the `updated_since` filter between UTC and the Belgian local time SD Worx records; SD Worx limits each Client ID to 1,000 requested employee-months per day. `employees` exposes id, first name, last name and company id only.

## v10.76.1 - (2026-11-03)

### Accounting API

- [NetSuite](connectors/netsuite) [Quotes](apis/accounting/reference/quotes): `status` can now be set on create and update; before, it was accepted and ignored. `sent`, `accepted` and `rejected` set the estimate's sales stage (Proposal, Purchasing and Closed Lost), and `draft` is accepted but sets no sales stage: a new quote starts at the account's default stage, and an update leaves the stage unchanged. On an update, a status the quote already reads as changes nothing, so a quote at another stage that reads as `sent`, such as In Negotiation, keeps it. Proposal, Purchasing and Closed Lost are matched by exact name, so renaming one of them in NetSuite makes the status that sets it return 422; a quote at any other renamed stage reads `draft`. `converted`, `void`, `expired` and `deleted`, which NetSuite sets itself, now return 422, except that an update may send back `converted`, `void` or `expired` when the quote already has that status, so a quote read and sent back unchanged still saves. For a quote whose customer is a prospect, NetSuite also moves the prospect's status to the same stage. Reads also changed: a rejected (Closed Lost) quote reads `rejected`, an expired one `expired` and a voided one `void`, where all three used to read `draft`; an open quote in a sales stage of the account's own reads `draft` instead of `rejected`; and filtered or sorted lists now report the same `status` as unfiltered ones, including on later pages, instead of always `draft`. These read changes do not update a quote's last-modified date, so a sync that filters on `updated_since` keeps the old values until it runs a full resync.

## v10.76.0 - (2026-11-02)

### Accounting API

- [Yuki](connectors/yuki) now supports [Bank Feed Statements](apis/accounting/reference/bank-feed-statements): create, list and get. Yuki has no bank statement API, so a created statement is uploaded to the administration's archive as a CAMT.053 bank file, which Yuki books on its own, usually within a minute; the response returns the archive document `id`. `bank_feed_account_id` is the bank account's IBAN, which does not need to exist in Yuki beforehand; an IBAN with invalid check digits, or the wrong length for a SEPA country, returns a `400`. `start_balance` is required, and an `end_balance` that does not equal the start balance plus the transactions returns a `400`. `status` is `pending` until Yuki has booked the file and `success` after; Yuki never reports a rejection, so a file it could not process stays `pending`, and a statement for a period already imported for the same IBAN is accepted but its transactions are skipped. Get returns the balances and `transactions` read from the stored file; the list returns statement headers only, including files a bookkeeper uploaded directly. The currency is always `EUR`, statements cannot be updated or deleted, and bank feed accounts are not supported because Yuki has no API to list bank accounts.

## v10.75.0 - (2026-11-02)

### Accounting API

- Added `fixed_asset` to [Ledger Accounts](apis/accounting/reference/ledger-accounts) (read-only), for an account that holds the cost of fixed assets: `cost` and `accumulated_depreciation` (totals over the assets in the account), and `acquisition_date`, `depreciation_method` (normalised, with the system's own value in `downstream_depreciation_method`) and `useful_life_months`. An account usually holds several assets, so the date, method and useful life are set only when every asset in the account has the same value. Other accounts, including accumulated-depreciation accounts, have no `fixed_asset`.
- [QuickBooks](connectors/quickbooks): `fixed_asset.cost` and `fixed_asset.accumulated_depreciation` on each top-level account of type Fixed Asset, from the account and its sub-accounts. QuickBooks has no acquisition date, depreciation method or useful life.
- [Xero](connectors/xero) and [Zoho Books](connectors/zoho-books): the whole `fixed_asset` object, from the fixed-asset register. Reading the register costs extra requests, so it is computed only when `fields` names `fixed_asset` or one of its sub-fields. Xero needs the `assets.read` scope, which is now in Apideck's default scope set: connections authorized before this release must be re-authorized, and until then `fixed_asset` is not set. Zoho Books needs a Premium plan or higher with the Fixed Asset module enabled.

## v10.74.2 - (2026-11-02)

### Ecommerce API

- [Amazon Seller Central](connectors/amazon-seller-central) integrations have a new optional **Selling Partner Appstore listing** setting. **Not listed (Draft)**, the default, keeps today's behaviour; choose **Listed on the Selling Partner Appstore (Published)** once your SP-API app is published there, so authorisation no longer requests your app's Draft version (`version=beta`). The setup guides were also corrected: apps that are not listed are supported (Amazon allows up to 25 seller authorisations for them), and MD1000, MD9000 and MD9100 are explained.

## v10.74.1 - (2026-11-02)

### Accounting API

- [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud) [Invoices](apis/accounting/reference/invoices), [Credit Notes](apis/accounting/reference/credit-notes), [Journal Entries](apis/accounting/reference/journal-entries), [Payments](apis/accounting/reference/payments) and [Bill Payments](apis/accounting/reference/bill-payments) lists now return `meta.cursors.next` and page through every record; before, they stopped after the first page. `limit` counts SAP posting lines, so a page can hold fewer records than `limit`; a record with more posting lines than `limit` comes back complete on a page of its own unless it has more than 5,000 lines or cannot be read within the request's time budget. `meta.total_count` is no longer returned for these lists and `meta.cursors.previous` is always `null`; `pass_through` of `$top`, `$skip` or `$orderby` on them returns 400.

## v10.74.0 - (2026-10-30)

### Accounting API

- [Invoices](apis/accounting/reference/invoices) now include `quotes`: the quotes (estimates) linked to an invoice, each with its `id` and, where available, `number`. Supported on [QuickBooks](connectors/quickbooks), [Intuit Enterprise Suite](connectors/intuit-enterprise-suite), [Zoho Books](connectors/zoho-books), [Sage Business Cloud Accounting](connectors/sage-business-cloud-accounting), [Moneybird](connectors/moneybird), [Pennylane](connectors/pennylane) and [NetSuite](connectors/netsuite). Creates can link quotes on all of these except Pennylane and NetSuite, and updates only on QuickBooks and Intuit Enterprise Suite; QuickBooks and Intuit Enterprise Suite accept several quotes per invoice, the others one. Zoho Books returns `quotes` on get but not on list.

## v10.73.2 - (2026-10-29)

### HRIS API

- Fixed [Workday](connectors/workday) [Employees](apis/hris/reference/employees) returning parts of the street line in `addresses[].line2` for some countries. Spanish addresses with a separate street type (`Calle`, `Carrer`) now return it at the start of `line1` (for example `Calle Montesa 16`), and French addresses whose house number Workday labels `Street Number` now return it in `street_number` and at the end of `line1` (for example `Rue Juliette Lamber 13`). In both cases `line2` no longer carries that component. Street-name components labelled `Street`, `Name of Street` or `Street Name and Type` are now recognised directly instead of by position, and a labelled street name now goes to `line1` even when it is not Workday's first address line. `jobs[].location` follows the same rules.
- Fixed [Workday](connectors/workday) [Companies](apis/hris/reference/companies) and [Departments](apis/hris/reference/departments) lists failing with a `500` on tenants whose company or cost center hierarchy organization type has a different reference ID (for example `COMPANY_HIERARCHY_TYPE`). The list is now requested again without the hierarchy type and returns the companies and cost centers; tenants where the hierarchy type exists are unchanged.
- [Workday](connectors/workday) [Time-Off Requests](apis/hris/reference/time-off-requests) now return `501` (unsupported). Workday's web services have no operation that reads time off requests, and the previous mapping failed on every call.
- Fixed [Workday](connectors/workday) [Employees](apis/hris/reference/employees) returning `compensations[].payment_unit` and `jobs[].payment_unit` as `null` for workers paid hourly or weekly. They now return `hour` or `week`, alongside `month` and `year`; other pay frequencies (for example bi-weekly) return `other`.

### ATS API

- Fixed [Workday](connectors/workday) [Applicants](apis/ats/reference/applicants) returning parts of the street line in `addresses[].line2` for some countries. A separate street type (Spanish `Calle`, `Carrer`) now starts `line1` (for example `Calle Montesa 16`), and a house number that Workday labels `Street Number` is now returned in `street_number` and at the end of `line1` (for example `Rue Juliette Lamber 13`). In both cases `line2` no longer carries that component. Street-name components labelled `Street`, `Name of Street` or `Street Name and Type` are now recognised directly, and a labelled street name now goes to `line1` even when it is not Workday's first address line.
- [Workday](connectors/workday) [Applicants](apis/ats/reference/applicants) create, update and delete now return `501` (unsupported) instead of `404`. These operations were never implemented for Workday; listing and getting applicants is unchanged.

### Accounting API

- Fixed [Workday](connectors/workday) [Customers](apis/accounting/reference/customers) and [Suppliers](apis/accounting/reference/suppliers) returning parts of the street line in `addresses[].line2` for some countries. A separate street type (Spanish `Calle`, `Carrer`) now starts `line1` (for example `Calle Montesa 16`), and a house number that Workday labels `Street Number`, as on South African addresses, is now returned in `street_number` and at the end of `line1` (for example `Swartkoppies Road 35`). In both cases `line2` no longer carries that component. Street-name components labelled `Street`, `Name of Street` or `Street Name and Type` are now recognised directly, and a labelled street name now goes to `line1` even when it is not Workday's first address line.
- Fixed [Workday](connectors/workday) [Payments](apis/accounting/reference/payments) returning no `id` for payments without a payment reference ID. The `id` now falls back to the Workday WID, which get and update accept; payments that have a reference ID keep it as their `id`.
- Fixed [Workday](connectors/workday) [Bills](apis/accounting/reference/bills) and [Purchase Orders](apis/accounting/reference/purchase-orders) delete always failing with a Workday validation error; they now cancel the bill or purchase order. Fixed purchase order update failing whenever `shipping_address.id` or `billing_address.id` was sent.
- Fixed [Workday](connectors/workday) [Bills](apis/accounting/reference/bills) returning attachment `notes` as an object instead of the comment text.
- Fixed [Workday](connectors/workday) [Journal Entries](apis/accounting/reference/journal-entries) create failing with a Workday validation error when `source_type` is not sent. The journal source now defaults to `Manual_Journal`.
- Fixed [Workday](connectors/workday) [Suppliers](apis/accounting/reference/suppliers) returning no `payment_method` when the supplier accepts several payment types; it now returns the default payment type. A supplier update now keeps the supplier's other accepted payment types instead of replacing them with `payment_method`, which becomes the default.
- [Workday](connectors/workday) [Customers](apis/accounting/reference/customers) and [Suppliers](apis/accounting/reference/suppliers) create and update now use `display_name` as the business entity name when `company_id` is not sent. Workday requires the two names to match, so a create with only `display_name` no longer fails.

## v10.73.1 - (2026-10-26)

### Unified APIs

- `name` on [Pipelines](apis/crm/reference/pipelines) no longer carries a `minLength: 1` constraint and may be an empty string. It is now always returned: [HubSpot](connectors/hubspot), [Pipedrive](connectors/pipedrive), [ActiveCampaign](connectors/activecampaign) and [folk](connectors/folk) return an empty string for a pipeline without a name, where the field used to be left out.
- Contact lists (`phone_numbers`, `emails`, `websites` and `social_links`) no longer include entries without a value on [Act](connectors/act), [ADP iHCM](connectors/adp-ihcm), [ADP run](connectors/adp-run), [ADP Workforce Now](connectors/adp-workforce-now), [Exact Online](connectors/exact-online), [Exact Online (NL)](connectors/exact-online-nl), [Exact Online (UK)](connectors/exact-online-uk), [Folks HR](connectors/folks-hr), [Freshsales](connectors/freshsales), [Intuit Bank Feeds](connectors/intuit-bank-feeds), [JumpCloud](connectors/jumpcloud), [Liantis](connectors/liantis), [Microsoft Dynamics HR](connectors/microsoft-dynamics-hr), [Odoo](connectors/odoo), [Paylocity](connectors/paylocity), [Plaid Core Exchange](connectors/plaid-exchange), [Salesflare](connectors/salesflare), [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud), [SAP SuccessFactors](connectors/sap-successfactors), [UKG Pro](connectors/ukg-pro), [Wix](connectors/wix), [Workday](connectors/workday) and [Zoho People](connectors/zoho-people). These connectors could return an entry such as `{ "id": "primary" }` without its `email`, or a phone entry with an `extension` but no `number`, which made strict clients reject the whole response; a record with none now returns an empty list. [Lightspeed](connectors/lightspeed) order phone numbers are now returned in `number`.

## v10.73.0 - (2026-10-26)

### Accounting API

- [MYOB](connectors/myob) now supports [Suppliers](apis/accounting/reference/suppliers): list, get, create, update and delete. Suppliers return their purchase tax code (`tax_rate`), ABN or tax number (`tax_number`), default expense account (`account`), remittance bank account (`bank_accounts`), up to five addresses and their contact details. Create requires `tax_rate.id`. `tax_number` is saved as the ABN when it has 11 digits, otherwise as the Tax ID number. An update changes only the fields you send and keeps the rest of the supplier, including details the unified model does not expose; it reads the supplier first, so it also needs read consent on suppliers. `row_version` is optional and a stale one returns `409`. MYOB keeps no address type, so addresses read back by position (`primary`, `secondary`, then `other`). Each address has an `id` (its position, `"1"` to `"5"`) to update it in place; addresses cannot be removed, and requests MYOB cannot store, such as more than five addresses or more than one bank account, are rejected with a `400`.
- Fixed [MYOB](connectors/myob) [Customers](apis/accounting/reference/customers) never returning `display_id`. It now returns the MYOB card ID (for example `CUS00011`); writes were unaffected.

## v10.72.1 - (2026-10-26)

### Accounting API

- [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud) [Invoice Items](apis/accounting/reference/invoice-items) now return `unit_price` and `purchase_details.unit_price` from the product's valuation (cost) price, with its `currency`, and `quantity` from unrestricted-use stock (needs the SAP_COM_0164 communication scenario, otherwise `quantity` is `null` and the response carries a warning). [Invoices](apis/accounting/reference/invoices) now also lists invoices created by SAP billing (financial accounting document type RV); billing credit memos and cancellations are not listed. For those invoices `line_items` are the billing items, with `item`, `quantity`, `unit_price` and `unit_of_measure` (needs the SAP_COM_0120 communication scenario, otherwise the lines stay G/L account lines and the response carries a warning), and line ids are `<billing document>:<item>`.

## v10.72.0 - (2026-10-23)

### Accounting API

- [NetSuite](connectors/netsuite) virtual webhooks now send `accounting.*.deleted` events for customers, suppliers, invoices, invoice items, ledger accounts, bills, bill payments, payments, purchase orders, projects, credit notes, quotes and expenses, so these events are advertised in `supported_events` again. Deletes are detected from NetSuite's deleted-records log after each sync, so delete events arrive with the sync cadence, starting from each resource's second sync. Connections scoped to a subsidiary receive delete events for the whole account, because NetSuite does not record the subsidiary of a deleted record. Tax rates are not covered. Delete events need the Deleted Records and SuiteAnalytics Workbook permissions on the connection's role (both are in the Apideck NetSuite bundle; Deleted Records from v1.5.0); without them, created and updated events keep arriving and no delete events are sent.

## v10.71.1 - (2026-10-22)

### Connector API

- [Connectors](apis/connector/reference/connectors) `supported_events` no longer lists `*.deleted` events for [NetSuite](connectors/netsuite), [Sage Intacct](connectors/sage-intacct), [Sage Intacct REST](connectors/sage-intacct-rest), [Zoho Books](connectors/zoho-books), [Workday](connectors/workday), [Magento](connectors/magento), [PrestaShop](connectors/prestashop) and [Wix](connectors/wix). These connectors use virtual (polling) webhooks, which detect created and updated records but not deletions, so these events were never sent. Existing webhook subscriptions are unchanged, and created and updated events keep arriving as before.

## v10.71.0 - (2026-10-22)

### Vault API

- Applications can now hide connection form fields they don't use from their consumers in Vault. In the dashboard, under Configuration → the unified API → the connector, untick fields in **Fields visible in Vault**: those fields come back with `hidden: true` in the connection's `form_fields`, so Vault no longer shows them. Only optional fields can be hidden; required and required-for-authorization fields always stay visible, so consumers can always complete the connection. Hiding only affects the form: a value already saved on a connection keeps applying. Other applications using the same connector are unaffected.

### Connector API

- [Connectors](apis/connector/reference/connectors) `settings[]` now include `required`, `required_for_authorization`, `hidden` and, when present, `description`, so you can tell which connection settings can be hidden from Vault and what each one is for.

## v10.70.0 - (2026-10-22)

### Accounting API

- [Zoho Books](connectors/zoho-books) now supports [General Ledger Transactions](apis/accounting/reference/general-ledger-transactions) (list only). It returns every posting in the ledger, including invoices, payments, credit notes, expenses and manual journals, not only the manual journals that [Journal Entries](apis/accounting/reference/journal-entries) returns. Each transaction comes back whole with its balanced lines, and `source_type` and `source_id` identify the document that posted it; `id` is the document id plus the posting date, because a document can post on more than one date (for example a payment received in advance and applied to an invoice later). The list covers the organization's full history; narrow it with `pass_through[from_date]` and `pass_through[to_date]`, and use `pass_through[cash_based]=true` for cash basis. `filter[...]` is not supported, a single transaction cannot be read by `id`, and a page can hold fewer records than `limit` because `limit` counts ledger lines: follow `next` until it is `null`.

## v10.69.10 - (2026-10-21)

### HRIS API

- [Workday](connectors/workday) [Employees](apis/hris/reference/employees) lists now support `filter[as_of_date]` (`YYYY-MM-DD`) to return workers as of that date. Workday answers as of today by default, so future-dated hires were never returned; passing a future date includes them. The date applies to every worker in the list, so future-dated job and compensation changes are also returned as of that date. Lists without the filter are unchanged, and Get Employee does not accept it and always returns the worker as of today.

## v10.69.9 - (2026-10-21)

## v10.69.9 - (2026-10-21)

### HRIS API

- Fixed [Workday](connectors/workday) [Employees](apis/hris/reference/employees) dropping every address line when Workday returns more than one address component. `addresses[].line1`, `line2` and `line3` were `null` for such addresses (most non-US formats, for example France, Germany, the Netherlands, Sweden, Singapore and Japan), with only `string` populated. `line1` now holds the street line with the house number appended when Workday's country format has a separate house-number component, that number is returned as `street_number`, and further components (building, unit, floor) fill `line2` to `line5` in Workday's order. `jobs[].location` follows the same rules and now also returns `street_number`. Addresses with a single `ADDRESS_LINE_1` component, such as US ones, are unchanged apart from trimming of surrounding whitespace.

### ATS API

- Fixed [Workday](connectors/workday) [Applicants](apis/ats/reference/applicants) dropping every address line when Workday returns more than one address component. `addresses[].line1` now holds the street line with the house number appended when the country format has a separate house-number component, `street_number` holds that number, and further components fill `line2` to `line5`. Addresses with a single `ADDRESS_LINE_1` component, such as US ones, are unchanged apart from trimming of surrounding whitespace.

### Accounting API

- Fixed [Workday](connectors/workday) [Customers](apis/accounting/reference/customers) and [Suppliers](apis/accounting/reference/suppliers) returning an empty `addresses[].line1` when Workday returns more than one address component. `line1` now holds the street line with the house number appended when the country format has a separate house-number component, and `line2` to `line5` and `street_number` are now returned. Addresses with a single `ADDRESS_LINE_1` component, such as US ones, are unchanged apart from trimming of surrounding whitespace.

## v10.69.8 - (2026-10-20)

### Accounting API

- Fixed missing nested data on [Odoo](connectors/odoo) connections using data scopes. Requested and consented `line_items` are now returned on [Bills](apis/accounting/reference/bills), [Invoices](apis/accounting/reference/invoices), [Credit Notes](apis/accounting/reference/credit-notes), [Bill Credit Notes](apis/accounting/reference/bill-credit-notes), [Purchase Orders](apis/accounting/reference/purchase-orders) and [Goods Receipts](apis/accounting/reference/goods-receipts); `transactions` on [Bank Feed Statements](apis/accounting/reference/bank-feed-statements), `allocations` on [Payments](apis/accounting/reference/payments) and [Bill Payments](apis/accounting/reference/bill-payments), and `default_account` on [Journals](apis/accounting/reference/journals) are also retained. These fields could previously be empty or missing. Applications without data scopes are unchanged, and consent is not widened.

## v10.69.7 - (2026-10-19)

### CRM API

- [HubSpot](connectors/hubspot) webhooks now deliver events from HubSpot's `object.*` subscription format (`object.creation`, `object.propertyChange`, `object.deletion`), the default in HubSpot's current developer UI, for contacts, companies and deals, as `crm.contact.*`, `crm.company.*` and `crm.opportunity.*` created, updated and deleted events. Previously these events were accepted and dropped without an error, so only subscriptions using the classic names (`contact.creation`, …) delivered. Subscribing to the same event in both formats delivers it twice; both deliveries carry the same `x-apideck-idempotency-key` header. Merge, restore and association-change events are not delivered in either format.

## v10.69.6 - (2026-10-16)

### Webhook API

- One Intuit webhook URL now delivers events for companies connected through either [QuickBooks](connectors/quickbooks) or [Intuit Enterprise Suite](connectors/intuit-enterprise-suite). When the company (realm) of an incoming event has no connection under the connector the URL belongs to, the event is delivered through its connection under the other connector, with that connector's `service_id`. A company connected through both receives the event only through the URL's connector. A disabled or invalid connection under the URL's connector still counts, so when a company moves between the two connectors, remove the old connection rather than disabling it. Delivery for companies that have a connection under the URL's connector is unchanged.

### Connector API

- `webhook_support` on connectors now includes `shared_with`: the service IDs of connectors whose connections also receive events from this connector's webhook URL. [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite) list each other.

## v10.69.5 - (2026-10-16)

### Unified APIs

- Application success and error responses now return the existing parent Logs ID in the `x-apideck-request-id` header, so you can correlate requests with Dashboard logs and share the ID with support. Proxy keeps its existing behavior. API Gateway-generated failures may omit the header. No `request_id` field is added to response bodies.

## v10.69.4 - (2026-10-15)

### Accounting API

- **Behaviour change for [NetSuite](connectors/netsuite) [Bill Payments](apis/accounting/reference/bill-payments) updates.** An update that includes `allocations` now replaces the payment's bill allocations with the list sent: a bill left out is removed from the payment and its open balance is restored, so a payment can now be moved from one bill to another, and the payment total becomes the sum of the allocations applied. Previously the sent allocations were merged into the existing ones: a bill left out stayed applied, so moving a payment to another bill made it pay both. An update that omits `allocations`, or sends an empty list, still leaves the existing allocations unchanged. **If you add a bill to a payment by sending only the new allocation, send the payment's full list of allocations instead, each with its `amount`.** Vendor credits are unchanged: they can still only be applied when a payment is created, and an update does not unapply a credit applied then.

## v10.69.3 - (2026-10-14)

### Accounting API

- [Sage Intacct](connectors/sage-intacct) now honours the `Idempotency-Key` header on [Journal Entries](apis/accounting/reference/journal-entries), [Invoices](apis/accounting/reference/invoices) and [Credit Notes](apis/accounting/reference/credit-notes) creates. A 32-character value derived from the key is sent as the create's control id with Sage Intacct's duplicate check switched on, so a retry with the same key and body never creates a second record. It returns the original record's id when the values you sent identify it: a journal entry by its `source_id`, an invoice or credit note by its `number` (or an invoice's `code`) and customer. Otherwise (no such value, or document sequencing replaced the number you sent) the retry returns Sage Intacct's "already recorded" error instead; nothing is written onto the record to find it. Creates without the header are unchanged.
- [Sage Intacct REST](connectors/sage-intacct-rest) now honours the `Idempotency-Key` header on [Journal Entries](apis/accounting/reference/journal-entries), [Invoices](apis/accounting/reference/invoices) and [Credit Notes](apis/accounting/reference/credit-notes) creates. A 32-character value derived from the key is sent as Sage's own `Idempotency-Key` header, and Sage answers a retry with the same key and body with the original record, id included. Keys are remembered for 1 hour. Creates without the header are unchanged.
- [Sage Intacct](connectors/sage-intacct) [Credit Notes](apis/accounting/reference/credit-notes) lists now support `filter[number]` (exact match).
- Documented the Sage Intacct Accounts Receivable setting **If duplicate numbers**, which rejects an [Invoices](apis/accounting/reference/invoices) or [Credit Notes](apis/accounting/reference/credit-notes) create whose `number` already exists for the same customer.

## v10.69.1 - (2026-10-14)

### Accounting API

- Fixed [NetSuite](connectors/netsuite) returning date-only fields one calendar day early when the NetSuite integration user's time zone is east of UTC. NetSuite sends a date-only field as local midnight in the user's zone, expressed at the Pacific offset, so a record dated 2025-06-26 by a user on Amsterdam time arrives as `2025-06-25T15:00:00.000-07:00`, which was read as 2025-06-25. This affected `invoice_date` and `due_date` on [Invoices](apis/accounting/reference/invoices), `bill_date` and `due_date` on [Bills](apis/accounting/reference/bills), `due_date`, `issued_date` and `delivery_date` on [Purchase Orders](apis/accounting/reference/purchase-orders), `quote_date` and `expiry_date` on [Quotes](apis/accounting/reference/quotes), `received_date` on [Goods Receipts](apis/accounting/reference/goods-receipts), `hire_date`, `termination_date` and `birth_date` on [Employees](apis/accounting/reference/employees), `start_date` and `end_date` on [Projects](apis/accounting/reference/projects), and `due_date` and the line `transaction_date` on [Expense Reports](apis/accounting/reference/expense-reports) (get only). The fix applies to gets and to lists without `filter`, `sort` or `pass_through`; filtered and sorted lists are unchanged. **No action is required for almost all accounts** — these dates now read correctly without configuration for any NetSuite integration user between UTC-10 and UTC+13, and users from UTC-10 to UTC see unchanged values. The optional `timezone` connection setting from v10.37.0 now applies to reads as well: when set, reads are exact for every zone and tolerate a setting up to about 12 hours off in either direction. **One regression: UTC-11 users (Pago Pago, Niue, Midway) read these dates correctly before and now read them one day late until `timezone` is set, the same setting they already need for writes.** Kiritimati (UTC+14) read a day early before and still does without the setting.

### Proxy API

- [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud): OData write requests (any method other than `GET`, `HEAD` or `OPTIONS`) sent through the Proxy API now pass SAP's CSRF protection. Previously they failed with `403` "CSRF token validation failed", because SAP requires the session cookie issued with its CSRF token and the proxy does not forward a caller's `Cookie` header. Immediately before each write, the proxy fetches a token and session cookies from the OData service root of the requested URL and sends them with the write, retrying once if SAP still answers `403` with `x-csrf-token: required`. A retried write that still fails returns SAP's real response with `x-apideck-downstream-error: true`; a repeat CSRF rejection returns the original `403`. Callers no longer need to fetch a token; an `x-csrf-token` they send is replaced by the proxy's when the handshake succeeds. If the proxy's token fetch fails, the request is forwarded unchanged and SAP's own `403` is returned. Each write makes one extra `GET` to the service root. The handshake, the write and the retry share the request's 28-second budget: the token fetch is shortened when little time remains, the write is given only the remaining time, a request that reaches the proxy with no time left is answered with `504` without contacting SAP, and the retry is skipped rather than started when it could not finish in time. Requests that supply their own credentials through `x-apideck-downstream-authorization` are not covered, and SOAP endpoints (`/sap/bc/srt/…`) are unaffected.

## v10.69.0 - (2026-10-13)

### Accounting API

- Added new [Fiken](connectors/fiken) Accounting API connector (beta), for Norwegian small businesses on Fiken. It supports [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Products](apis/accounting/reference/invoice-items) and [Projects](apis/accounting/reference/projects) / [Tracking Categories](apis/accounting/reference/tracking-categories) (read and write), [Invoices](apis/accounting/reference/invoices) (create, read, and update of the due date), [Credit Notes](apis/accounting/reference/credit-notes), [Quotes](apis/accounting/reference/quotes), [Sales Orders](apis/accounting/reference/sales-orders), [Journal Entries](apis/accounting/reference/journal-entries) and [Bank Accounts](apis/accounting/reference/bank-accounts) (create and read), [Bills](apis/accounting/reference/bills), [Payments](apis/accounting/reference/payments), [Bill Payments](apis/accounting/reference/bill-payments) and [Sales Receipts](apis/accounting/reference/sales-receipts) (create, read and delete), [Attachments](apis/accounting/reference/attachments) on invoices, bills and journal entries, and [Ledger Accounts](apis/accounting/reference/ledger-accounts) with current balances, [Tax Rates](apis/accounting/reference/tax-rates), [Payment Methods](apis/accounting/reference/payment-methods), [General Ledger Transactions](apis/accounting/reference/general-ledger-transactions), [Companies](apis/accounting/reference/companies), [Company Info](apis/accounting/reference/company-info) and [Trial Balance](apis/accounting/reference/trial-balance) (read). Fiken has no webhook API, so `created` and `updated` events for customers, suppliers, invoices, credit notes, products and bills are delivered by polling. A connection is authorized with OAuth, and the customer picks the Fiken company to connect.

## v10.68.1 - (2026-10-13)

### Accounting API

- [NetSuite](connectors/netsuite) [Credit Notes](apis/accounting/reference/credit-notes) now return `status` from how much of the credit has been applied: `authorised` when none of it has, `partially_paid` when part of it has, `paid` when all of it has, and `voided` for voided credit memos. Open credit memos were returned as `draft` before, and `partially_paid` was never returned. A status NetSuite reports without amounts that Apideck does not recognise is now left out instead of being returned as `draft`.

- [NetSuite](connectors/netsuite) [Invoices](apis/accounting/reference/invoices) now return `authorised` for open invoices instead of `draft`, `partially_paid` for open invoices with part of the amount paid (on filtered lists, where NetSuite reports the paid amount), `submitted` while pending approval, `draft` when rejected and `void` when voided. An unrecognised status is left out instead of being returned as `draft`.

## v10.68.0 - (2026-10-13)

### Accounting API

- Added new [e-conomic](connectors/e-conomic) Accounting API connector (beta), for Danish businesses on e-conomic. It supports [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Products](apis/accounting/reference/invoice-items), [Quotes](apis/accounting/reference/quotes) and [Sales Orders](apis/accounting/reference/sales-orders) (read and write), [Invoices](apis/accounting/reference/invoices) and [Credit Notes](apis/accounting/reference/credit-notes) (booked records to read; drafts to create, update and delete), [Journal Entries](apis/accounting/reference/journal-entries), [Bills](apis/accounting/reference/bills) and [Bill Payments](apis/accounting/reference/bill-payments) (create and read), and [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Tax Rates](apis/accounting/reference/tax-rates), [Journals](apis/accounting/reference/journals), [Payment Methods](apis/accounting/reference/payment-methods), [Departments](apis/accounting/reference/departments), [Fiscal Periods](apis/accounting/reference/fiscal-periods), [Trial Balance](apis/accounting/reference/trial-balance) and [Company Info](apis/accounting/reference/company-info) (read). Webhooks are delivered natively for customers, suppliers, products, invoices, quotes, ledger accounts and tax rates; credit notes arrive as invoice events. A connection takes the Agreement Grant Token the customer receives when they approve your e-conomic app.

## v10.67.2 - (2026-10-13)

### Accounting API

- [NetSuite](connectors/netsuite) now honours the `Idempotency-Key` header on [Journal Entries](apis/accounting/reference/journal-entries) creates. The key is sent as the journal entry's `externalId`, so a retry with the same key and body returns the original journal entry's id instead of writing again or failing with `DUP_RCRD`, including after a create that timed out but was saved. Creates without the header are unchanged.

## v10.67.1 - (2026-10-13)

### Ecommerce API

- [Shopify (Public App)](connectors/shopify-public-app) now requests Shopify's expiring offline access tokens on authorization (`expiring=1`) and refreshes them automatically using the issued refresh token, as Shopify requires for all public apps from 2027-01-01 (and already for apps created since 2026-04-01). Connections authorized before this release hold a non-expiring token without a refresh token and need to be re-authorized once through Vault.

## v10.67.0 - (2026-10-10)

### Accounting API

- Added [Fiscal Periods](apis/accounting/reference/fiscal-periods) (list and get, beta): the posting periods of a company's fiscal calendar, with `start_date`, `end_date`, `fiscal_year` (the four-digit year the fiscal year ends in), `period_number`, `type` (`period`, `quarter` or `year`), `is_adjustment`, a `status` of `open`, `locked` (blocked for some users or transaction types), `closed` (blocked for all users) or `future`, and `locked_through`, the last date in the period a lock date rejects postings for, so an integration can check that a date is open before posting into it. `status` is null where the connector does not expose it, or reports a state with no unified equivalent.

- Fiscal periods are supported on [NetSuite](connectors/netsuite), [Oracle Fusion](connectors/oracle-fusion), [Microsoft Dynamics 365 Business Central](connectors/microsoft-dynamics-365-business-central), [Exact Online](connectors/exact-online) (NL and UK), [Twinfield](connectors/twinfield) and [Procountor](connectors/procountor-fi). [Pennylane](connectors/pennylane), [Fortnox](connectors/fortnox), [Spiris](connectors/spiris), [Visma eAccounting](connectors/visma-eaccounting), [Visma Netvisor](connectors/visma-netvisor), [DATEV Unternehmen Online](connectors/datev-unternehmen-online), [Minox](connectors/minox) and [FreeAgent](connectors/freeagent) expose fiscal years only, returned as records with `type: year`. [Xero](connectors/xero), [QuickBooks](connectors/quickbooks), [Odoo](connectors/odoo) and [SnelStart](connectors/snelstart) have no fiscal-year list: their years are generated from the company's fiscal year-end setting, with `status` taken from the lock or closing dates where the connector has them. Which fields each connector derives, and how it maps its own period states, is listed per connector on the operation. On Fortnox, `status` and `locked_through` come from the company's locked period, which needs the optional `settings` scope. Connections do not request it by default, so they return `status` null until the application owner adds the scope and the customer re-authorizes.

- Added [Trial Balance](apis/accounting/reference/trial-balance) (get, beta): every ledger account's balance as of `filter[end_date]` (today in UTC by default), as `debit`, `credit` and a signed `balance`, with `total_debit` and `total_credit`. Each line has a `line_type` and an `account_id` that `GET /accounting/ledger-accounts/{id}` accepts; lines with a zero balance are left out, and a report whose debits and credits do not balance returns a `502`. Balance sheet accounts are cumulative to the date; income and expense accounts are year-to-date within the fiscal year that contains it. `filter[accounting_method]` selects cash or accrual where the connector supports it, and returns a `400` where it does not.

- Trial balance is supported on [NetSuite](connectors/netsuite), [Xero](connectors/xero), [QuickBooks](connectors/quickbooks), [Intuit Enterprise Suite](connectors/intuit-enterprise-suite), [Sage Intacct](connectors/sage-intacct), [Microsoft Dynamics 365 Business Central](connectors/microsoft-dynamics-365-business-central), [Odoo](connectors/odoo), [FreeAgent](connectors/freeagent), [DualEntry](connectors/dualentry), [Campfire](connectors/campfire), [Zoho Books](connectors/zoho-books), [Sage Business Cloud Accounting](connectors/sage-business-cloud-accounting), [Minox](connectors/minox), [Moneybird](connectors/moneybird), [DATEV Unternehmen Online](connectors/datev-unternehmen-online), [FreshBooks](connectors/freshbooks), [Twinfield](connectors/twinfield), [Visma Netvisor](connectors/visma-netvisor), [Spiris](connectors/spiris), [Visma eAccounting](connectors/visma-eaccounting), [Rillet](connectors/rillet), [Pennylane](connectors/pennylane), [Exact Online](connectors/exact-online) (NL and UK) and [SnelStart](connectors/snelstart). NetSuite, Exact Online, Minox, Moneybird, DATEV and Twinfield report as of the end of the period or month that contains the date. Pennylane returns a `422` while an earlier fiscal year is still open, since its balance sheet balances would miss that year. Where a connector does not close earlier years' results into equity (NetSuite, Exact Online, Business Central, Odoo, Sage Business Cloud Accounting, Moneybird, Twinfield, Visma Netvisor, Minox), they are returned as one extra line, "Result of previous fiscal years (not yet appropriated)", with `line_type` `unappropriated_result` and null `account_id` and `code`, so debits equal credits. SnelStart needs the `rapportage` scope on the connection key. The date semantics of each connector are listed on the operation.

## v10.66.4 - (2026-10-09)

### Accounting API

- Added the optional `Idempotency-Key` header to [Invoices](apis/accounting/reference/invoices) updates. A key on an update is scoped to the invoice it updates; connectors that cannot honour it reject it with `400`.

- [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite) now honour the `Idempotency-Key` header on [Journal Entries](apis/accounting/reference/journal-entries) and [Invoices](apis/accounting/reference/invoices) creates and on [Invoices](apis/accounting/reference/invoices) updates, voids included. A retry with the same key and body returns the original result instead of writing again, for 24 hours from the first attempt.

## v10.66.3 - (2026-10-09)

### Accounting API

- Changed the example value of the `Idempotency-Key` header on [Journal Entries](apis/accounting/reference/journal-entries), [Invoices](apis/accounting/reference/invoices) and [Bills](apis/accounting/reference/bills) creates from a UUID to a readable placeholder. Behaviour is unchanged.

## v10.66.2 - (2026-10-08)

### Accounting API

- [NetSuite](connectors/netsuite) now supports number filters on every transaction list that offers one: `filter[number]` on [Credit Notes](apis/accounting/reference/credit-notes) and [Bill Credit Notes](apis/accounting/reference/bill-credit-notes), and `filter[bill_number]` and `filter[reference]` on [Bills](apis/accounting/reference/bills), joining [Invoices](apis/accounting/reference/invoices), [Quotes](apis/accounting/reference/quotes) and [Journal Entries](apis/accounting/reference/journal-entries). Each is an exact match on the value the list and get return, and combines with the other filters. A bill number is the supplier's own, so `filter[bill_number]` can return bills from several suppliers.

- Fixed [NetSuite](connectors/netsuite) [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) returning `number: null` on filtered lists (any `filter[...]`); they now return the same number (for example `VENDCRED4`) as the unfiltered list and get.

- Fixed [NetSuite](connectors/netsuite) [Products](apis/accounting/reference/invoice-items) creates and updates for Service items with a price returning `Please enter missing quantity level(s)` when NetSuite had actually rejected them for another reason, such as a missing tax schedule; the error now carries NetSuite's actual reason.

## v10.66.1 - (2026-10-08)

### Accounting API

- Added `accounting.sales_receipt.created`, `accounting.sales_receipt.updated`, `accounting.sales_receipt.deleted`, `accounting.refund.created`, `accounting.refund.updated` and `accounting.refund.deleted` webhook events for [Sales Receipts](apis/accounting/reference/sales-receipts) and [Refunds](apis/accounting/reference/refunds). Delivered by [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite), which map their native SalesReceipt and RefundReceipt change notifications to these events; emailed and voided notifications are delivered as the corresponding `.updated` event.

## v10.66.0 - (2026-10-08)

### Accounting API

- Added new [Minox](connectors/minox) connector. Supported: [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes) and [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) (list, get, create, delete), [Journal Entries](apis/accounting/reference/journal-entries) (list, get, create, delete), [Ledger Accounts](apis/accounting/reference/ledger-accounts) and [Invoice Items](apis/accounting/reference/invoice-items) (list, get, create, update, delete), [Journals](apis/accounting/reference/journals) and [Tracking Categories](apis/accounting/reference/tracking-categories) (list, get, create, update), [Customers](apis/accounting/reference/customers) and [Suppliers](apis/accounting/reference/suppliers) (list, get, create, update), [Tax Rates](apis/accounting/reference/tax-rates) and [Categories](apis/accounting/reference/categories) (read), [Balance Sheet](apis/accounting/reference/balance-sheet), [Profit and Loss](apis/accounting/reference/profit-and-loss), [Aged Debtors](apis/accounting/reference/aged-debtors), [Aged Creditors](apis/accounting/reference/aged-creditors), and [Attachments](apis/accounting/reference/attachments) on journal entries, invoices, bills and both credit-note types.

- [Minox](connectors/minox) books invoices, bills and credit notes on the administration's sales or purchase journal, so they are posted on create (no drafts), cannot be updated (delete and create again), and take no discounts. Their `status` and `balance` follow Minox's open items. When an administration has more than one sales or purchase journal, choose the one to book on in the connection settings.

- [Minox](connectors/minox) supports virtual webhooks (`created` and `updated` events) for invoices, bills, credit notes, customers, suppliers, invoice items, ledger accounts, tax rates and tracking categories. Deletions are not reported, and sorting is not supported on any list: Minox records have no timestamps.

- [Minox](connectors/minox) connections are approved by the main user of the Minox subscription, and a record holds at most one attachment. Quotes are not available yet: Minox has to enable its ordering API for the subscription.

## v10.65.0 - (2026-10-08)

### Accounting API

- Added a new [Sales Orders](apis/accounting/reference/sales-orders) resource (beta): the customer's committed order with product line items, as distinct from the AR invoice it later becomes. It carries `number`, `order_type` (the downstream order/transaction type), `customer`, `po_number` (the customer's purchase order number) and `reference`, `order_date`, `delivery_date` (the requested delivery date), `status` (`draft`, `open`, `on_hold`, `back_ordered`, `invoiced`, `closed`, `cancelled`, `other`), amounts (`sub_total`, `total_tax`, `total` and the read-only `unbilled_amount`), `shipping_method`, `payment_method`, `customer_memo` and internal `notes`, `invoice_id` and `quote_id` where the system records the link, billing and shipping addresses, `custom_mappings`, and `line_items` using the shared invoice line-item model so each line can reference an inventory `item`. List, get, create, update and delete are available, with `filter[number]`, `filter[customer_id]`, `filter[updated_since]`, `filter[created_since]` and `filter[subsidiary_id]`. Supported on [Acumatica](connectors/acumatica) and [MYOB Acumatica](connectors/myob-acumatica) (`SalesOrder` entity; every line needs an `InventoryID` via `item.id` or `code`; `order_type` defaults to `SO`; `status: on_hold` places the order on hold on create), [Sage Intacct](connectors/sage-intacct) (Order Entry documents of the Order class; lists are header-only, lines come back on get; create resolves the Order transaction definition from `order_type`, the new `sales_order_document_type` connection setting, or the company's single active definition; lines need `item.id` and `unit_of_measure`, and `location_id` on multi-entity companies), [Sage Intacct REST](connectors/sage-intacct-rest) (same definition resolution via `document::{definition}`; `SYS-` fulfilment definitions are excluded) and [Fortnox](connectors/fortnox) (customer orders on `/3/orders`; `status` derived from the cancelled/invoiced/sent flags, `invoice_id` and `quote_id` from the invoice and offer references; `DELETE` cancels the order, as Fortnox has no delete). Sage Intacct does not record the invoice created from an order, so `invoice_id` is not returned there; the document an order was converted from is exposed as the `source_document_key` custom field, because it is not necessarily a quote. Not yet mapped on other accounting connectors.

## v10.64.0 - (2026-10-07)

### Accounting API

- Added an optional `Idempotency-Key` header to [Journal Entries](apis/accounting/reference/journal-entries), [Invoices](apis/accounting/reference/invoices) and [Bills](apis/accounting/reference/bills) creates, so a create that times out or ends with an uncertain outcome can be retried safely. Generate one key per record you create (a UUID is recommended; 1-255 printable ASCII characters, sent bare or as a quoted string) and resend it with the same body on every retry: the record is created at most once. A key is remembered for 24 hours from its first use, or for the connector's own deduplication window where that is shorter ([Xero](connectors/xero): 6 minutes); after that, the same key is treated as a new request, so retry within the window. A retry while the first attempt is still running returns `409`, reusing a key with a different body returns `422`, and a key sent to a connector or operation that cannot honour it returns `400` instead of creating the record unprotected. Requests without the header are unchanged. Support is enabled per connector, starting with [Xero](connectors/xero) Bills creates.

## v10.63.0 - (2026-10-07)

### Accounting API

- [FreeAgent](connectors/freeagent) now supports [Bill Payments](apis/accounting/reference/bill-payments), [Payments](apis/accounting/reference/payments), [Projects](apis/accounting/reference/projects), [General Ledger Transactions](apis/accounting/reference/general-ledger-transactions) (read-only), [Expenses](apis/accounting/reference/expenses), [Quotes](apis/accounting/reference/quotes), [Bank Feed Statements](apis/accounting/reference/bank-feed-statements) and [Attachments](apis/accounting/reference/attachments) on bills, bill credit notes and expenses, plus deleting [Bank Accounts](apis/accounting/reference/bank-accounts). FreeAgent records a payment as an explanation on a bank account, so each bill payment or payment settles exactly one document and lists are read across every bank account. A bill, credit note or expense holds one attachment, and uploading again replaces it. Bank feed statements cannot be updated. See the FreeAgent notes on each resource for the details.

- [FreeAgent](connectors/freeagent) now supports virtual webhooks for invoices, credit notes, customers, suppliers, bills, bill payments, payments, invoice items, ledger accounts, projects, expenses and quotes (`created` and `updated` events).

- [FreeAgent](connectors/freeagent) [Invoices](apis/accounting/reference/invoices) and [Bills](apis/accounting/reference/bills) that FreeAgent marks `Overdue` were returned as `draft` (invoices) and now return `submitted`; `Zero Value` returns `paid`. An open or overdue invoice or bill with part of its amount paid now returns `partially_paid` instead of `submitted`, and an invoice FreeAgent marks `Part written-off` returns `partially_paid` only while an amount is still due (`paid` otherwise).

- [FreeAgent](connectors/freeagent) [Credit Notes](apis/accounting/reference/credit-notes) that FreeAgent marks `Overdue` were returned as `draft` and now return `authorised`; a credit note with part of its amount refunded returns `partially_paid`. `balance` is now the amount still to be refunded (it was always `null`), and `date_issued` is now sent when creating a credit note (it was ignored and FreeAgent used the current date).

- [FreeAgent](connectors/freeagent) [Bills](apis/accounting/reference/bills) now support `filter[status]` (`paid` and `unpaid`; `partially_paid` is rejected with a 400) and `filter[updated_since]`.

- Fixed [FreeAgent](connectors/freeagent) writes that FreeAgent rejected or silently changed: creating an invoice with `status: submitted` left it as a draft (it is now marked as sent, without emailing the customer); credit notes were created with positive amounts, which FreeAgent cannot send; invoices with only a `due_date`, or with `terms` such as `Net 30 days`, were rejected for missing payment terms; and balanced [Journal Entries](apis/accounting/reference/journal-entries) with positive credit amounts were rejected as unbalanced.

- Fixed [FreeAgent](connectors/freeagent) [Invoices](apis/accounting/reference/invoices) and [Credit Notes](apis/accounting/reference/credit-notes) returning an empty `line_items[].tax_amount`: it is now the line's net amount × `sales_tax_rate`. Creating or updating a [Journal Entry](apis/accounting/reference/journal-entries) now returns only `id`, as the unified contract specifies.

- Fixed [FreeAgent](connectors/freeagent) [Profit and Loss](apis/accounting/reference/profit-and-loss) failing schema validation: `income.records` and `expenses.records` are now returned (empty, as FreeAgent's summary has no per-account lines).

## v10.62.1 - (2026-10-07)

### Accounting API

- Added [Credit Notes](apis/accounting/reference/credit-notes) support for [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud), with list, get and create. A credit note is posted as an FI customer credit memo (the accounts-receivable mirror of how [Invoices](apis/accounting/reference/invoices) are posted on this connector) — not an SD credit memo request or billing document, so it does not appear in SD reporting or link to a sales order. On create, `company_id`, `customer.id`, `currency`, a positive `total_amount` and at least one `line_items[].ledger_account` are required, and the line amounts must add up to the total; `note` (25 characters), `reference` (16 characters), `line_items[].description`, `line_items[].department_id` and `line_items[].tracking_categories` are posted and read back; tax and `allocations` are not posted; `number` is assigned by SAP. When SAP refuses the posting (for example an unbalanced document or an account that requires a tax code), the request fails with a `400` instead of returning a `201` for a document that does not exist. Posted credit notes are immutable: `update` and `delete` are unsupported, and `type` is always `accounts_receivable_credit`. Supported filters are `updated_since`, `created_since` and `number`, compared on whole days and inclusive. Also fixed on this connector: getting an [Invoice](apis/accounting/reference/invoices) by an id that belongs to a different SAP document type (for example a payment id) previously returned a `200` with an empty record and now returns a `404` (as does a [Bill Credit Note](apis/accounting/reference/bill-credit-notes) or [Bill](apis/accounting/reference/bills) fetched by an id of the other type), an invoice whose customer item has been cleared now reads `status: paid`, and lists of [Invoices](apis/accounting/reference/invoices), [Journal Entries](apis/accounting/reference/journal-entries), [Payments](apis/accounting/reference/payments) and [Bill Payments](apis/accounting/reference/bill-payments) are now returned newest first with `sort` honoured (the ordering was previously never sent to SAP).

## v10.62.0 - (2026-10-06)

### Accounting API

- Added new [Plaid Core Exchange](connectors/plaid-exchange) connector to the Accounting API (early access) for [Bank Feed Accounts](apis/accounting/reference/bank-feed-accounts) and [Bank Feed Statements](apis/accounting/reference/bank-feed-statements). It works like [Intuit Bank Feeds](connectors/intuit-bank-feeds): accounts and statements you create are stored on the Apideck side for Plaid to read, rather than pushed into a ledger. Plaid requires account holder contact data, so every account must carry at least one entry in each of `account_holders`, `emails`, `addresses` and `phone_numbers`, or it is rejected with one `contact_required` violation per missing list. Client authentication between Plaid and Apideck is still pending, so ingested data is stored but not yet served to Plaid.

- Added optional `account_holders`, `emails`, `addresses` and `phone_numbers` to [Bank Feed Accounts](apis/accounting/reference/bank-feed-accounts). `account_holders` items carry `type` (`consumer` or `business`), `relationship`, `first_name`, `middle_name`, `last_name`, `suffix` and `business_name`; the other three lists use the same item shapes as on customers and suppliers. [Intuit Bank Feeds](connectors/intuit-bank-feeds) and Plaid Core Exchange forward up to 10 items per list and only the fields the bank-feed provider stores: an address keeps `type`, `line1` to `line3`, `city`, `state`, `postal_code` and `country`, and an item's `id` is not forwarded.

## v10.61.1 - (2026-10-05)

### Accounting API

- [NetSuite](connectors/netsuite) and [Sage Intacct](connectors/sage-intacct) now return `number` when listing or getting [Journal Entries](apis/accounting/reference/journal-entries) — the journal number NetSuite assigns (for example `JE1493`) and the batch number Intacct assigns — and both support `filter[number]` as an exact-match lookup on it. Sage Intacct additionally stores `source_id` on create and update, returns it on reads, and supports the new `filter[source_id]`, so a caller can find an entry again by the reference it supplied. Together these close the write-timeout gap: a create that times out or returns a 5xx may still have been recorded, and there was previously no supported way to check before retrying. On both connectors `number` cannot be set on create — the value sent is ignored and the connector-assigned number is returned instead. On Sage Intacct both filters are exact-match and case-sensitive. Intacct numbers batches per journal, so `filter[number]` can return one entry per journal (check `journal_symbol`, or combine it with `filter[source_id]`), and `source_id` is not enforced as unique, so `filter[source_id]` can return several entries if the same value was reused; use a unique value per entry. [Sage Intacct REST](connectors/sage-intacct-rest), which already stored and returned `source_id`, now supports `filter[source_id]` as well (exact, case-sensitive). The `filter[source_id]` key is declared on the unified Journal Entries filter, so other connectors reject it with `UnsupportedFiltersError` until mapped. Note for NetSuite: filtered lists (any `filter[...]`) previously returned NetSuite's internal transaction number in `number`; they now return the journal number, matching the unfiltered list and get.

## v10.61.0 - (2026-10-05)

### Ecommerce API

- Added read-only `tax_number` to [Customers](apis/ecommerce/reference/customers) on both list and get-by-id, at two levels: on the customer itself and on each entry in its `addresses`. It carries the tax or VAT identification number as free text, with leading and trailing whitespace removed and internal spacing kept as registered (for example `GB 123 456 789`). It is always present and is `null` when no number is registered, including when the stored value is blank. Populated on [Magento](connectors/magento) from the customer's `taxvat` and each address's own `vat_id`; an address without a `vat_id` is `null` and does not inherit the customer-level number. The field is not populated on other ecommerce connectors yet.

- Fixed [Magento](connectors/magento) list pagination returning the first page twice on [Customers](apis/ecommerce/reference/customers), [Products](apis/ecommerce/reference/products) and [Orders](apis/ecommerce/reference/orders). Magento numbers pages from 1 and treats page 0 as page 1, so the first two pages of a cursor walk held the same records. No records were skipped, so a full walk now returns each record exactly once and reaches the end one page sooner; clients that de-duplicated by `id` see no difference. Cursors issued before this change continue from the correct position.

## v10.60.1 - (2026-10-02)

### Accounting API

- Added new [Oracle Fusion Cloud](connectors/oracle-fusion) connector to the Accounting API (beta), covering [Journal Entries](apis/accounting/reference/journal-entries), [Invoices](apis/accounting/reference/invoices), [Invoice Items](apis/accounting/reference/invoice-items), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Tracking Categories](apis/accounting/reference/tracking-categories), [Subsidiaries](apis/accounting/reference/subsidiaries) and [Company Info](apis/accounting/reference/company-info). Journal entry and ledger account reads are scoped to the ledger configured on the connection: only records belonging to that ledger's chart of accounts are returned, and a record outside it is answered exactly as one that does not exist. The other resources are not ledger-scoped — subsidiaries are tenant-wide, invoices and invoice items follow the integration user's own Oracle data-access grant, and tracking categories are scoped by the tracking segment value set named on the connection. Journal entries support list, get, create and delete; ledger accounts, tracking categories, subsidiaries and invoice items are read-only, and invoices support list, get and create.

  **Creating a journal entry is asynchronous, and this shapes how the response works.** Oracle imports journals through a background job, so the create returns before the journal exists and its `id` is a receipt of the form `ess-group:<id>` rather than a journal id. Use that receipt exactly as returned: reading it answers `404` while the import is still running — retry after a short wait, seconds to minutes depending on the batch and Oracle's job queue — and resolves to the journal itself once it exists, for as long as it exists. Deleting by the receipt works the same way and reports the id of the journal it removed. Journals are always imported unposted; a caller-supplied `status` is ignored, and posting is a separate step in Oracle that this connector does not perform. Updating a journal entry is not supported: Oracle exposes no route to edit journal content.

  Three limits are enforced up front rather than being silently truncated by Oracle. A journal entry's `title` is limited to 87 characters, and its `memo` and each line's `description` to 214 and 240 respectively. Each character outside the Basic Multilingual Plane, such as an emoji, counts as **four** characters against those limits, and depending on the Oracle tenant's database character set it may read back as a replacement character. Carriage returns, line feeds and other control characters are replaced with a single space before the value reaches Oracle.

  A ledger account is selected by `ledger_account.code`, the full account combination (for example `01.000.1110`); cost centres, departments and similar dimensions are segments of that combination rather than tracking fields. Multi-currency journals and line-level tax are refused rather than accepted and dropped. `posted_at` is the journal's accounting date, while `filter[start_date]`/`filter[end_date]` select on Oracle's separate posting date, so a journal can fall outside a range that contains its `posted_at`. Each entry's `line_items` is capped at 25 lines, and on a list at the request's own `limit` when that is lower; a response whose lines may be incomplete carries a `truncated_child_collection` entry in `meta.warnings`.

## v10.60.0 - (2026-10-01)

### Accounting API

- Added batch create to [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Tracking Categories](apis/accounting/reference/tracking-categories), [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers) and [Journal Entries](apis/accounting/reference/journal-entries), on the same contract as the batch endpoints added in v10.59.0: `POST /accounting/{resource}/batch` creates several records in one request. The body is `{ "items": [{ "_ref": "...", "data": { ...record } }] }`, and each item's optional `_ref` comes back on its own result. Items are processed independently, so the endpoint returns `200` with one result per item in the order sent — read the per-item `status`, not the HTTP status, to see which records were written. Each item's `data` follows that resource's `{Model}CreateInput` schema, the same as the other batch endpoints. Batch update is not part of this release.
- [Xero](connectors/xero) now accepts batch create for [Credit Notes](apis/accounting/reference/credit-notes), [Payments](apis/accounting/reference/payments) and [Bill Payments](apis/accounting/reference/bill-payments), which previously rejected every batch request outright. Records are written one at a time rather than in a single call to the provider, so a request counts as one call per record against the Xero rate limit and takes proportionally longer than a single write. For Payments and Bill Payments, a payment allocated across several invoices is recorded by Xero as several payments, so each result carries the id of the first payment Xero creates for that item. See each resource's gotchas for the current item cap.
- A batch request for a resource a connector has no single-record create for at all — for example [Tracking Categories](apis/accounting/reference/tracking-categories) on [Xero](connectors/xero) and [Zoho Books](connectors/zoho-books) — is rejected with `501` before anything is written.

## v10.59.1 - (2026-09-30)

### CRM API

- Added [Notes](apis/crm/reference/notes) support for [Teamleader](connectors/teamleader) — list, create, update and delete. Getting a single note by id is not supported, as Teamleader has no endpoint for it; the request returns `501`.
- Added the optional `filter[contact_id]`, `filter[company_id]` and `filter[opportunity_id]` filters to the [Notes](apis/crm/reference/notes) list endpoint. They are available to every connector, but only connectors that support them accept them; other connectors return the existing `UnsupportedFiltersError`.
- Teamleader only lists the notes of a single parent record, so one of these filters is required; without one, Teamleader's `400` ("filter must be present") is returned. When more than one is sent, `contact_id` is used first, then `company_id`, then `opportunity_id`. The same order applies when creating a note, which is attached to exactly one parent. No total record count is returned.
- Teamleader treats note `content` as HTML and stores it as Markdown: special characters such as `[` and `]` are returned escaped, whitespace is trimmed, and a `<` directly followed by a letter (for example `a<b`) can cut off the rest of the text even though the request succeeds. Only `content` can be updated — a note cannot be moved to another parent. `title`, `owner_id` and `updated_at` are not available, and leads (Teamleader contacts in this connector) are addressed with `contact_id`.

## v10.59.0 - (2026-09-25)

### Accounting API

- Added batch create to [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Bill Credit Notes](apis/accounting/reference/bill-credit-notes), [Payments](apis/accounting/reference/payments) and [Bill Payments](apis/accounting/reference/bill-payments): `POST /accounting/{resource}/batch` creates several records in one request. The body is `{ "items": [{ "_ref": "...", "data": { ...record } }] }`, and each item's optional `_ref` comes back on its own result. Items are processed independently, so the endpoint returns `200` with one result per item in the order sent — read the per-item `status`, not the HTTP status, to see which records were written. The item limit per request depends on the connector; a request over it is rejected before anything is written. Batch update is not part of this release.
- Added `batch_support` to the [Connector](apis/connector/reference/connectors) model, alongside `webhook_support`. It reports how a connector satisfies a batch create: `native` (one call to the provider's own batch endpoint), `loop` (a sequential fan-out, one call per item) or `none` (no batch write; the batch endpoints reject the request). The request and response contract is identical either way — the field is published so a client can anticipate latency and downstream call volume. `none` is the default, so check it before calling a batch endpoint.
- Each batch item's `data` follows a `{Model}CreateInput` schema — the resource model with the read-only properties removed, so a batch item accepts exactly what the single-record create endpoint accepts and rejects a caller-supplied `id` the same way. The models returned on reads are unchanged.
## v10.58.19 - (2026-09-24)

### Accounting API

- [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite) now return `line_items[].ledger_account` (`id` and `name`) when getting or listing [Credit Notes](apis/accounting/reference/credit-notes), populated from the income account on each sales line, the same way as on Invoices. Previously this field was only returned on Invoices. As on Invoices, `name` is the account's own name, without its parent account path.

## v10.58.18 - (2026-09-24)

### Accounting API

- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [Lexware Office](connectors/lexware-office) — list, get, create and update (delete is not supported; the vendor has no delete endpoint for this document type). Backed by Lexware Office purchase credit notes (`voucherType: purchasecreditnote` on the shared `/v1/voucherlist` and `/v1/vouchers` endpoints), the accounts-payable mirror of the existing AR `credit-notes`; carries a `supplier` counterparty and `type: accounts_payable_credit`. Can only be created finalized — `status: "draft"` is rejected with a `400` rather than silently creating a finalized record — and `status` is fixed at creation (a status sent on update is ignored, as the vendor rejects status transitions on update). Amounts are stored in EUR only; a non-EUR `currency` is not persisted and reads back as `EUR`. Line items are summary-level — only `total_amount`, `tax_amount`, `tax_rate` and `ledger_account` are kept; `description`, `quantity`, `unit_price` and discounts sent on a line are dropped. The list always excludes overdue credit notes (the vendor's status filter rejects combining `overdue` with other statuses) and offers no filters; list entries carry no line items and populate `supplier.display_name`, whereas get-one returns `line_items` but only `supplier.id`. On update, supplying `line_items` replaces the entire set of lines.

## v10.58.17 - (2026-09-24)

### Accounting API

- Added full-CRUD [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [Rillet](connectors/rillet) — list, get, create, update and delete. Backed by Rillet Vendor Credits, the accounts-payable mirror of the existing `credit-notes` (Rillet Credit Memos, AR); carries a `supplier` counterparty and `type: accounts_payable_credit`. `status` reflects how much of the credit has been applied: `posted` while open (nothing applied), `partially_paid` when partially used and `paid` when fully applied; `balance` reports the unapplied amount. `subsidiary.id` is required, and line ledger accounts are selected by `line_items[].ledger_account.id` using the account code (e.g. `50110`), not a UUID. Supplying `allocations` (type `bill`) applies the credit against those bills at create time — each allocation's `amount` is applied to its `bill_id`, and a null allocation amount defaults to the credit's `total_amount` (only when a single bill is targeted; when applying to multiple bills every allocation must carry its own amount). Rillet rejects applying a credit to a bill that contains fixed-asset lines; when an application is rejected the credit note is still created but left unapplied. An applied credit cannot be deleted and cannot be unapplied through the API. Line-level tax is not sent (`line_items[].tax_rate`/`tax_amount` are ignored — send `line_items[].total_amount` tax-inclusive), and `currency_rate` is not persisted. On update, supplying `line_items` replaces the entire set of lines. The credit note `number` cannot be changed after creation.

## v10.58.16 - (2026-09-24)

### Accounting API

- Added full-CRUD [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [Alegra](connectors/alegra) — list, get, create, update and delete. Backed by Alegra's debit notes (`/debit-notes`, "nota débito de proveedor"), the accounts-payable document that reduces the balance owed to a supplier — the AP mirror of the existing AR `credit-notes` (Alegra credit notes). Carries a `supplier` counterparty and `type: accounts_payable_credit`; `allocations` reference the supplier bills the note is applied to. `status` is derived from the applied/outstanding amounts: `posted` while unapplied, `partially_paid` when partially applied, `paid` once fully applied (there is no draft or void state on the document). Line discounts are percentage-based; `currency` is returned as `MXN`.

## v10.58.14 - (2026-09-23)

### HRIS API

- [Workday](connectors/workday) now returns `department_id` and `department_name` when listing [Employees](apis/hris/reference/employees), with the same values as Get Employee. Previously these fields were only available on Get Employee. `company_id`, `company_name`, `division_id`, `division` and `custom_fields` are still returned on Get Employee only.

## v10.58.13 - (2026-09-23)

### Accounting API

- Added `bank-feed-accounts.add` support for [Zoho Books](connectors/zoho-books). Creates a new bank/credit-card account — Zoho has no way to register an existing account as a separate feed object, matching the existing behaviour of [NetSuite](connectors/netsuite) and the [Exact Online](connectors/exact-online) family for this same operation. `target_account_name` is required even though it is not strict-required by this schema; omitting it is rejected.
- Rebuilt `bank-feed-statements` support for [Zoho Books](connectors/zoho-books) on Zoho's statement-import endpoints (`POST /bankstatements`, `GET`/`DELETE` on `.../statement/...`) instead of individually-posted bank transactions. `add` no longer requires any connector setting and now accepts multiple `transactions` per call instead of only the first. **`id` changes format for every record**, from `transaction_id-account_id` to `account_id:statement_id` — a previously stored id for this resource is no longer valid. `status` always reads as `pending`, since every transaction created through this endpoint starts uncategorized in Zoho and stays that way until categorized inside Zoho's own UI. `delete` is newly supported; `update` remains unimplemented. Zoho inverts `transactions[].credit_or_debit` between what is submitted and what is read back on this endpoint — the value returned here is the corrected direction.

## v10.58.12 - (2026-09-23)

### Accounting API

- Added `filter[number]` to [Journal Entries](apis/accounting/reference/journal-entries) — an exact-match lookup on a journal entry's `number` — and mapped it for [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite). This closes a gap in the write-timeout flow: a create that times out or returns a 5xx may still have been recorded, and the Journal Entries list previously accepted only `filter[updated_since]`, so there was no supported way to check whether an entry existed before retrying. Two QuickBooks behaviours are worth knowing: QuickBooks does not enforce unique journal entry numbers, so a retried create with the same `number` records a second entry and `filter[number]` can return more than one match — use a unique `number` per entry and look it up before retrying; and `number` is limited to 21 characters, with longer values rejected rather than truncated. The new filter key is declared on the unified Journal Entries filter, so other connectors reject it with `UnsupportedFiltersError` until mapped.

## v10.58.11 - (2026-09-23)

### Accounting API

- Added full-CRUD [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [Campfire](connectors/campfire) — list, get, create, update and delete. Backed by Campfire Debit Memos, the accounts-payable mirror of the existing `credit-notes` (Campfire Credit Memos, AR); carries a `supplier` counterparty and `type: accounts_payable_credit`. Filterable by `number` and `supplier_id`. `status` reflects how much of the credit has been applied: `posted` while open (nothing applied), `partially_paid` when partially used, `paid` when fully used and `voided` when voided; `balance`/`remaining_credit` report the unapplied amount. Line items are ledger-account based, so `line_items[].quantity`, `unit_price` and `item` are not populated, and `allocations` is not returned (a debit memo is applied against accounts payable rather than linked to a specific bill). On update, supplying `line_items` replaces the entire set of lines; omit it to leave existing lines unchanged.
- Marked [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) as unsupported for [FreshBooks](connectors/freshbooks): FreshBooks exposes Bills, Vendors and Bill Payments but has no accounts-payable credit note object (no vendor/supplier credit note endpoint; its `credit_notes` endpoint is accounts-receivable/client-only) and no negative-bill representation.

## v10.58.10 - (2026-09-23)

### HRIS API

- Added new [SD Worx BE SME OpenPayroll](connectors/sdworx-be-sme) connector with support for [Employees](apis/hris/reference/employees) and [Companies](apis/hris/reference/companies) resources, plus virtual (polling-based) `hris.employee.created`, `hris.employee.updated`, `hris.employee.terminated`, `hris.company.created` and `hris.company.updated` webhook events. The third SD Worx connector alongside [SD Worx](connectors/sdworx) and [SD Worx Webservice](connectors/sdworx-webservice), which remains the connector for time off. `companies` lists the employers (payroll files) available to a connection, which is scoped to one employer at a time via the `employer_file_number` setting; credentials are entered per connection rather than once for the whole application, so one customer's employers are never visible to another's. `employees` returns only currently active contracts for the selected employer — a contract can still read `employment_status: terminated` for a period after its leaving date passes, until SD Worx fully removes it from the active list.

## v10.58.9 - (2026-09-23)

### Accounting API

- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [Access Financials](connectors/access-financials) — list, get, create and delete (Access Financials purchase transactions are immutable, so `update` is not supported). Backed by the GraphQL creditor (purchase) transaction branch — the AP mirror of the existing `credit-notes` (AR, debtor side); carries a `supplier` counterparty and `type: accounts_payable_credit`. Filterable by `number`, `supplier_id`, `updated_since` and `created_since`, and sortable by `created_at` and `updated_at`. `status` is derived from the outstanding balance: `paid` when fully settled, `posted` while outstanding, `partially_paid` in between (Access Financials posts credit notes immediately, so there is no draft lifecycle). `line_items` and `allocations` are returned only on get-one, not in the list. If the company has compulsory costing enabled, every line must carry a project and cost centre via `line_items[].tracking_categories`. Billing and shipping addresses are not available on purchase transactions.

## v10.58.8 - (2026-09-22)

### Accounting API

- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [FreeAgent](connectors/freeagent). FreeAgent has no dedicated bill credit note object — a bill credit note is a FreeAgent bill with a negative total — so this resource supports get (by id), create and delete, but **not** listing: FreeAgent offers no server-side filter for credit notes, and isolating them client-side would break the bills list's pagination. Discover credit notes through [Bills](apis/accounting/reference/bills), where they appear as bills with a negative total; fetching a non-credit bill's id through this resource returns `404`. Amounts are stored negative by FreeAgent and normalized to positive on read (`total_amount`, `sub_total`, `total_tax`, `balance` and each `line_items[].total_amount`; `total_tax` is derived as `total_amount` − `sub_total`). `status` is `posted` while a balance is outstanding and `paid` once fully settled — there is no draft state. `line_items[].tax_rate.code` carries the FreeAgent sales-tax percentage; `tax_rate.id`, `remaining_credit`, `allocations`, `tax_code`, `subsidiary`, `tracking_categories`, `custom_fields` and `row_version` are not populated.

## v10.58.7 - (2026-09-22)

### Accounting API

- Added full-CRUD **bill credit notes** (AP / supplier credit notes) to the [Exact Online](connectors/exact-online) and [Exact Online (UK)](connectors/exact-online-uk) connectors, mirroring the existing [Exact Online (NL)](connectors/exact-online-nl) implementation. As on NL, an AP credit note is an Exact purchase entry (`Type 31`, distinguished from a purchase invoice by the sign of the line amounts); creating one requires the `purchase_journal_code` connection setting, and `line_items[].total_amount` must be a positive amount of at least one cent. See the resource gotchas for the full behaviour (settlement fields not returned, tax-exclusive line booking, duplicate rejection).
- The shared Exact write-guard hook now derives its verification host from the connection's own declared server (Dutch, UK, or the multi-region base connector's `tld`) instead of a hardcoded Dutch host, so the update/delete type-check runs against the correct Exact instance for every variant.

## v10.58.6 - (2026-09-22)

### Ecommerce API

- Added a read-only `addresses` array to the [Stores](apis/ecommerce/reference/stores) model, using the existing Ecommerce address shape. [BigCommerce](connectors/bigcommerce) returns the store's default shipping origin; without the `store_inventory_read_only` scope the array is empty. `raw=true` on the BigCommerce store endpoint now returns the payload keyed by `store` and `locations`.

## v10.58.5 - (2026-09-21)

### Accounting API

- Added **bill credit notes** (AP / supplier credit notes) to the [Workday](connectors/workday) connector, mapped to Workday's Supplier Invoice Adjustment object. List, get one, and the `supplier_id`/`subsidiary_id` filters are supported; `total_amount` reflects the sum of the credit note's line items when Workday leaves the header control total unset. Create, update, and delete are implemented but require the connection's Workday integration user to be granted the supplier-invoice-adjustment write security domain (see the resource gotchas).

### Ecommerce API

- Added `order_number` to [Orders](apis/ecommerce/reference/orders) for [Magento](connectors/magento), mapped from Magento's `increment_id` — the customer-facing order number shown in the storefront and on order confirmations. Previously only Magento's internal `entity_id` was returned, as `id`, and `order_number` was absent from every record. The two are different numbers: an order with `id` `73556` has `order_number` `000071639`. Returned on both the list and get-one endpoints.

## v10.58.4 - (2026-09-21)

### Accounting API

- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [Exact Online (NL)](connectors/exact-online-nl) — list, get, create, update and delete. Exact records an AP supplier credit note as a purchase entry whose amounts are credits rather than as a separate document type, so the list returns only credit notes and never the purchase invoices served by [Bills](apis/accounting/reference/bills); fetching a bill's id through this resource returns `404` rather than the same record relabelled. Creating one requires a purchase journal code on the connection setting `purchase_journal_code`. Because Exact derives the document type from the amounts themselves, `line_items[].total_amount` must be a positive amount of at least one cent — a zero, negative or sub-cent line would silently record a bill instead of a credit note and is rejected, as is a header `total_amount` that disagrees with the sum of the lines. Line amounts are always booked excluding tax and `tax_inclusive` is ignored, so tax from the line's `tax_rate.code` is added on top: a line of `100` with a 21% code produces a credit note whose `total_amount` is `121`, and this holds even for a tax code Exact presents as tax-inclusive. Updates are header-level only — `line_items` sent on a `PATCH` are ignored, so a line change means deleting and recreating. Filterable by `ids`, `number`, `updated_since`, `created_since` and `supplier_id`, sortable by `created_at`, `updated_at` and `id`. `status` reflects the entry's own state: an open entry reads as `authorised`, a processed one as `paid`. Exact does not track settlement on a purchase entry, so `balance`, `remaining_credit`, `date_paid` and `allocations` are never returned.
- `id` and `total_amount` are no longer marked required on the [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) model. The document models it is built on — [Bills](apis/accounting/reference/bills), [Invoices](apis/accounting/reference/invoices) and [Purchase Orders](apis/accounting/reference/purchase-orders) — carry no required list, and it made the generated create request demand an `id` the caller cannot know and a `total_amount` the ledger is supposed to compute from the lines. Generated SDK models now type both as optional. No connector's behaviour changes: both fields are still returned on every read where the connector populates them. The AR twin [Credit Notes](apis/accounting/reference/credit-notes) still declares both required, so the two now differ; aligning them is tracked separately.
- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [NetSuite](connectors/netsuite), backed by NetSuite Vendor Credits — with list, get, create, update and delete. Carries a `supplier` counterparty, `type: accounts_payable_credit`, line items, and `allocations[]` to a bill, expense report, journal entry, bill credit or vendor prepayment. Filterable by `updated_since`, `supplier_id` and `subsidiary_id`, and sortable by `created_at`, `updated_at` and `id`.

## v10.58.3 - (2026-09-21)

### CRM API

- `parent_id` on the [Companies](apis/crm/reference/companies) resource is no longer read-only and can now be set on create and update. Supported by [HubSpot](connectors/hubspot), where a company's parent is a relationship between two companies rather than a stored field: send a company id to set or change the parent, `null` to remove it, and omit the field to leave the current parent untouched (an empty string is treated as omitted, not as a removal). A company cannot be made its own ancestor — HubSpot rejects a `parent_id` that would close a loop, at any depth. Three behaviours are worth planning for. **Reading a company back immediately after any parent change returns the previous `parent_id`**, because HubSpot derives the field from the underlying relationship and updates it a few seconds later; a read-modify-write loop that echoes a freshly-read record back will therefore re-apply the old parent, so wait for the value to settle or omit `parent_id` from updates not meant to change it. **The parent is applied before the rest of an update**, so if the request then fails for an unrelated reason — most commonly an unknown or mistyped `custom_fields` key — the parent change has already taken effect and is kept even though you receive an error; do not treat a failed company update carrying `parent_id` as "nothing happened". And **changing a parent leaves the two companies associated** under a plain, unlabelled relationship, so the previous parent still appears as a related company in HubSpot's UI without being the parent. On create, a `parent_id` naming a company that does not exist rejects the whole request and no company is created.
- Note that `parent_id` is writable on the CRM Company model for **every** connector, but only [HubSpot](connectors/hubspot) and [Act](connectors/act) map it on writes. Other CRM connectors accept the field and silently discard it.
- Fixed [HubSpot](connectors/hubspot) returning `parent_id` as an empty string instead of `null` for a company whose parent had been removed. A company that never had a parent already returned `null`; only the cleared state was affected. Clients checking `parent_id === ''` for "no parent" should check for `null`.

## v10.58.2 - (2026-09-18)

### Accounting API

- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [MYOB Acumatica](connectors/myob-acumatica) — list, get, create, update and delete. MYOB Acumatica (MYOB Advanced, the Acumatica engine) models an AP supplier credit note as a `Bill` document with `Type: "Credit Adj."` (the AP mirror of the existing `credit-notes`, Invoice documents with `Type: "Credit Memo"`); the list is filtered to `Type eq 'Credit Adj.'`. `supplier` counterparty, `type: accounts_payable_credit`, line items, and `status` mapped via a new `bill-credit-notes.status` table. Line amounts are `unit_price × quantity`; a line supplying only `total_amount` derives its unit price as `total_amount / quantity`. Filterable by `updated_since`, `supplier_id` and `number`. Mirrors the Acumatica connector's implementation.

## v10.58.1 - (2026-09-18)

### Accounting API

- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [Acumatica](connectors/acumatica) — list, get, create, update and delete. Acumatica models an AP supplier credit note as a `Bill` document with `Type: "Credit Adj."` (the AP mirror of the existing `credit-notes`, which are Invoice documents with `Type: "Credit Memo"`); the list is filtered to `Type eq 'Credit Adj.'`. `supplier` counterparty, `type: accounts_payable_credit`, line items, and `status` mapped via a new `bill-credit-notes.status` table. Line amounts are `unit_price × quantity`; a line supplying only `total_amount` derives its unit price as `total_amount / quantity`. Filterable by `updated_since`, `supplier_id` and `number`. Currency follows the supplier's configured currency, and `total_tax`/`tracking_categories` are not persisted (Acumatica computes or omits them).

## v10.58.0 - (2026-09-18)

### Accounting API

- Added [Profit and Loss](apis/accounting/reference/profit-and-loss), [Balance Sheet](apis/accounting/reference/balance-sheet), [Aged Debtors](apis/accounting/reference/aged-debtors) and [Aged Creditors](apis/accounting/reference/aged-creditors) support for [Zoho Books](connectors/zoho-books). All four are read-only. Profit and Loss and Balance Sheet are backed by undocumented-but-verified Zoho Books report endpoints; only `filter[start_date]`/`filter[end_date]` (Profit and Loss — both required together) and `filter[end_date]` (Balance Sheet) are supported, and accounts with a zero balance for the requested period are omitted from the response entirely rather than returned with a zero value. Aged Debtors and Aged Creditors are synthesized from the existing Invoices and Bills lists respectively.

## v10.57.5 - (2026-09-17)

### Accounting API

- Added `balance` to [Customers](apis/accounting/reference/customers) — the amount the customer currently owes. Read-only for [QuickBooks](connectors/quickbooks), [Intuit Enterprise Suite](connectors/intuit-enterprise-suite), [Zoho Books](connectors/zoho-books), [Xero](connectors/xero), [NetSuite](connectors/netsuite), [Sage Intacct](connectors/sage-intacct), [MYOB](connectors/myob), [Workday](connectors/workday) and [FreeAgent](connectors/freeagent).
- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [Sage Business Cloud Accounting](connectors/sage-business-cloud-accounting), backed by Sage's dedicated `/purchase_credit_notes` endpoint — the AP mirror of the existing `credit-notes` (AR, `/sales_credit_notes`). List, get, create and update; `supplier` counterparty, `type: accounts_payable_credit`, line items, and `status` (mapped via a new `bill-credit-notes.status` table, an improvement the AR sibling lacks). Optionally links to a bill via the first `allocations[]` entry (`invoice_id`).

## v10.57.4 - (2026-09-16)

### Ecommerce API

- [Shopify](connectors/shopify) now emits `ecommerce.order.delivered`, which v10.56.0 declared but left unemitted. It fires when a Shopify `fulfillments/update` reports `shipment_status: delivered`. Shopify has no dedicated delivery topic — the delivery transition rides `fulfillments/update` alongside every other shipment state (`in_transit`, `out_for_delivery`, `attempted_delivery`, …) — so for this one topic the event type is chosen from the fulfillment's `shipment_status` rather than from the topic alone. [Shopify Public App](connectors/shopify-public-app) behaves identically.
- **Behaviour change for `ecommerce.order.shipped` subscribers.** `order.delivered` and `order.shipped` are mutually exclusive for a given `fulfillments/update`: the delivery transition now emits `order.delivered` where it previously emitted `order.shipped`. A subscriber to `order.shipped` alone therefore stops receiving a delivery as if it were a shipment; the shipment transitions that event is meant to describe are unaffected. `ecommerce.order.updated` is still emitted for the delivery, so `order.updated` and wildcard (`*`) subscribers see no change in coverage — only in which granular event accompanies it.
- Nothing needs re-authorizing or re-subscribing. `order.delivered` rides the `fulfillments/update` subscription existing connections already hold, so no Shopify webhook is registered, replaced or orphaned. A webhook subscribing to `order.delivered` alone now registers `fulfillments/update` for it.

## v10.57.3 - (2026-09-16)

### Accounting API

- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [MYOB](connectors/myob). MYOB has no dedicated AP credit-note endpoint — bill credit notes are `Purchase/Bill` records with Status `Debit` (the AP mirror of AR credit notes, which are invoices with Status `Credit`). Read-only (list and get); negative header amounts are normalized to positive, line items are available only on get-one, and writes are unsupported (create via the bills endpoint with negative line amounts).

## v10.57.2 - (2026-09-16)

### Accounting API

- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [DualEntry](connectors/dualentry), backed by DualEntry Vendor Credits — list, get, create and update (`delete` is not supported by the DualEntry API). Vendor credits carry a `supplier` counterparty, `type: accounts_payable_credit`, at most one `allocations[]` entry to a bill (or a direct expense), and item-based line items.

## v10.57.1 - (2026-09-16)

### Accounting API

- Added `filter[bill_number]` and `filter[reference]` to [Bills](apis/accounting/reference/bills) — exact-match lookups on a bill's `bill_number` and `reference` — and mapped both for [Xero](connectors/xero). This closes a gap in the write-timeout flow: a create that returns `outcome: uncertain` asks you to verify before retrying (a blind replay duplicates the bill), but the Bills list previously accepted only `filter[updated_since]`, so the only way to check whether a bill existed was a `/proxy` call with a hand-written vendor query. Both filters can be combined with each other and with `filter[updated_since]`; all conditions are ANDed. Three Xero behaviours are worth knowing: matching is case-insensitive but otherwise literal (surrounding whitespace must match); Xero does not enforce unique bill numbers, so `filter[bill_number]` can return more than one bill — compare `supplier.id`, `total` or `reference` on the matches rather than assuming a single hit; and without a filter or sort Xero returns bills oldest-updated first, so a bill created moments ago lands on the **last** page of an unfiltered list — use the new filters or `sort[by]=updated_at&sort[direction]=desc` to find it. The new filter keys are declared on the unified Bills filter, so other connectors reject them with `UnsupportedFiltersError` until mapped.
- Fixed [Xero](connectors/xero) `filter[number]` on [Invoices](apis/accounting/reference/invoices) and [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) failing with a vendor `400` (`QueryParseException`) when the value contained a double quote. The value is now escaped the way Xero's query language expects, and a value shaped like a query fragment can no longer alter the query.

## v10.57.0 - (2026-09-16)

### Accounting API

- Added the [Goods Receipts](apis/accounting/reference/goods-receipts) resource (beta) — the record of goods physically received against a purchase order, the middle document in a three-way match between purchase order, receipt and bill. Read-only (list and get); `line_items[].purchase_order` carries the same `{id, line_id, line_number}` shape bills use, so purchase-order, receipt and bill lines join on identical keys. Supported for [Microsoft Dynamics 365 Business Central](connectors/microsoft-dynamics-365-business-central) (`filter[updated_since]`, sort on `updated_at`), [NetSuite](connectors/netsuite), [Odoo](connectors/odoo) (`filter[updated_since]`, `filter[supplier_id]`, `filter[purchase_order_id]`, sort on `created_at` and `updated_at`) and [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud) (sort on `created_at`). Only receipts created against a purchase order are returned — returns, internal transfers and production receipts are excluded. Connector-specific caveats are published as gotchas on both operations.
- Fixed list filters being silently ignored on every [Odoo](connectors/odoo) Accounting resource. `filter[updated_since]`, and the customer/supplier filters, were accepted and then dropped before the request reached Odoo, so a filtered list returned the same records as an unfiltered one. They are now applied downstream — a request that previously came back over-broad will return fewer records.
- Added `meta.warnings` to [Odoo](connectors/odoo) responses whose nested lookups fail. A failed line-item fetch on [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Purchase Orders](apis/accounting/reference/purchase-orders), [Bank Feed Statements](apis/accounting/reference/bank-feed-statements) and Goods Receipts — and a failed address or activity-type lookup on the CRM reads and writes — previously returned a clean `200` with the field silently unset. The data shape and status code are unchanged; the failure is now described in `meta.warnings`.

## v10.56.1 - (2026-09-15)

### Accounting API

- Fixed line-level tax on [Odoo](connectors/odoo) [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes) and [Bill Credit Notes](apis/accounting/reference/bill-credit-notes). A `line_items[].tax_rate` sent on create/update was silently dropped, so records were stored untaxed; tax is now written from `line_items[].tax_rate.id`. On read, each line now surfaces `tax_rate` and `tax_amount` (a line with multiple Odoo taxes reports `tax_amount` but no `tax_rate`, since a single `tax_rate` cannot represent several). The document-total mappings are unchanged, but because Odoo now applies the line tax, `total_tax`/`total_amount` on a taxed record reflect it (previously such a record was stored untaxed).

## v10.56.0 - (2026-09-15)

### Ecommerce API

- Added four granular order webhook event types: `ecommerce.order.paid`, `ecommerce.order.shipped`, `ecommerce.order.refunded` and `ecommerce.order.delivered`. [Shopify](connectors/shopify) now emits the first three.
- `ecommerce.order.paid`, `ecommerce.order.shipped` and `ecommerce.order.refunded` are emitted **in addition to** `ecommerce.order.updated` for the same underlying change — existing subscribers to `ecommerce.order.updated` receive exactly the same events as before, and no subscription needs changing. A wildcard (`*`) subscription now receives **two** deliveries per payment, fulfilment or refund instead of one, and each delivered event counts as one billable webhook.
- No ordering is guaranteed between the granular event and `ecommerce.order.updated`. They are separate HTTP deliveries with separate idempotency keys; treat each as independently complete.
- `ecommerce.order.shipped` fires on **partial** fulfilment as well as full. The order's `fulfillment_status` field distinguishes them: `partial` versus `shipped`.
- `ecommerce.order.delivered` is declared but **not emitted by any connector** — no supported ecommerce platform exposes a delivery-confirmation signal today. It is declared so the contract is stable if one becomes available.

## v10.55.3 - (2026-09-15)

### Accounting API

- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud), backed by supplier credit memos (Supplier Invoices flagged as credit memos) — with list, get, create and delete (delete posts a reversal, since posted documents are immutable; update is unsupported for the same reason). Supplier credit memos are now returned under this resource and are no longer mixed into the [Bills](apis/accounting/reference/bills) list.
- Added new [sevDesk](connectors/sevdesk) connector (beta) with support for [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoices](apis/accounting/reference/invoices), [Credit Notes](apis/accounting/reference/credit-notes), [Bills](apis/accounting/reference/bills) and [Attachments](apis/accounting/reference/attachments)

## v10.55.2 - (2026-09-15)

### HRIS, Ecommerce & Accounting API

- Fixed connection validation and hook-issued requests ignoring an integration's configured **Environment** and using the connector's default host instead. Affects [HiBob](connectors/hibob), [HiBob (OAuth)](connectors/hibob-oauth), [eBay](connectors/ebay), and the Projects GraphQL host on [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite). As a result, a HiBob integration set to **Sandbox** without a HiBob Sandbox account now reports an invalid connection instead of a healthy one — its reads were already failing with `401`. Integrations on their default environment are unaffected.

### HRIS API

- Clarified the **Environment** integration setting on [HiBob](connectors/hibob) and [HiBob (OAuth)](connectors/hibob-oauth): **Sandbox** (`api.sandbox.hibob.com`) is only for Bob accounts that purchased HiBob's Sandbox add-on, with a service user (HiBob) or your Marketplace app (HiBob (OAuth)) set up inside that sandbox tenant. Partner test accounts and every other account use **Production**. Routing is unchanged.

## v10.55.1 - (2026-09-15)

### Accounting API

- Fixed vendor-credit allocations on [NetSuite](connectors/netsuite) [Bill Payments](apis/accounting/reference/bill-payments) and [Bill Credit Notes](apis/accounting/reference/bill-credit-notes). Both resources write to NetSuite's purchase-side records but resolved `allocations[].type` through the sales-side type table, so a `credit_memo` allocation carried a sales transaction type. Both now use purchase-side types, and `expense` and `pre_payment` allocations — previously writable but always read back as `other` — round-trip correctly.
- Added gotchas documenting two [NetSuite](connectors/netsuite) [Bill Payments](apis/accounting/reference/bill-payments) limitations found while testing the above. Updating `allocations` **merges** into the payment's existing allocations rather than replacing them: an omitted allocation is kept, so an allocation can never be removed, and because `total_amount` is recalculated from the merged set, adding one raises the payment's total and overrides the `total_amount` sent. Separately, a bill payment can only be allocated to the supplier's most recent open items — allocating to an older open bill is rejected, and suppliers with very many open items are affected across the board.

## v10.55.0 - (2026-09-14)

### Accounting API

- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [Odoo](connectors/odoo), backed by Odoo vendor credit notes (`account.move` with `move_type=in_refund`) — with full list, get, create, update and delete.

## v10.54.0 - (2026-09-11)

### Accounting API

- Added new [Lexware Office](connectors/lexware-office) connector (formerly lexoffice), a German SMB accounting platform, with native webhook support. List, get and create for [Invoices](apis/accounting/reference/invoices) and [Credit Notes](apis/accounting/reference/credit-notes) (no update or delete — the vendor has no path to modify a financial document once created); list, get, create and update for [Bills](apis/accounting/reference/bills) (create requires a finalized status — the vendor has no draft-bill endpoint); list, get, create and update for [Customers](apis/accounting/reference/customers) and [Suppliers](apis/accounting/reference/suppliers) (shared contacts endpoint, server-side `customer`/`vendor` role filter, no delete); and read-only, list-only [Ledger Accounts](apis/accounting/reference/ledger-accounts). [Payments](apis/accounting/reference/payments), [Journal Entries](apis/accounting/reference/journal-entries), [Journals](apis/accounting/reference/journals) and [Tax Rates](apis/accounting/reference/tax-rates) are unsupported — the vendor has no API surface for any of the four.

## v10.53.0 - (2026-09-08)

### Accounting API

- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [Sage Intacct](connectors/sage-intacct), backed by Sage Intacct AP Adjustments — with full list, get, create, update and delete.

## v10.52.0 - (2026-09-07)

### Accounting API

### ACTION REQUIRED

Beta users should note the following breaking change that may affect existing integrations implementing the `Accounting` API:

- The `reference.type` enum on [Attachments](apis/accounting/reference/attachments) gains a new value, `journal-entry`. A strictly-typed client generated against the previous enum set may reject this value; the Apideck SDKs handle unknown enum values gracefully and are unaffected.

- Added the [Journals](apis/accounting/reference/journals) resource (beta) — a list of an accounting system's journal types/daybooks (general, sales, purchase, cash, bank), distinct from individual [Journal Entries](apis/accounting/reference/journal-entries). Read support for [Microsoft Dynamics 365 Business Central](connectors/microsoft-dynamics-365-business-central), [SnelStart](connectors/snelstart), [Odoo](connectors/odoo), [Fortnox](connectors/fortnox), [Sage Intacct](connectors/sage-intacct), [Pennylane](connectors/pennylane), [Twinfield](connectors/twinfield), [Exact Online](connectors/exact-online), [Exact Online NL](connectors/exact-online-nl) and [Exact Online UK](connectors/exact-online-uk); full create, update and delete support for [Odoo](connectors/odoo); create support for [Pennylane](connectors/pennylane) and [Exact Online](connectors/exact-online) (all three Exact Online variants).
- Added journal-entry attachment support: [Journal Entries](apis/accounting/reference/journal-entries) now expose an `attachments` reference, with support for [Microsoft Dynamics 365 Business Central](connectors/microsoft-dynamics-365-business-central), [Exact Online NL](connectors/exact-online-nl), [Zoho Books](connectors/zoho-books) and [Fortnox](connectors/fortnox).
- Added full [Journal Entries](apis/accounting/reference/journal-entries) create, update and delete support for [MYOB](connectors/myob) and [FreeAgent](connectors/freeagent).
- Fixed foreign-currency [Journal Entries](apis/accounting/reference/journal-entries) on [AFAS](connectors/afas): base-currency debit/credit amounts are now written correctly, and line items expose a `base_currency_amount` field.
- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [Xero](connectors/xero), backed by Xero credit notes of type `ACCPAYCREDIT` — with full list, get, create, update and delete.

## v10.51.0 - (2026-09-07)

### Accounting API

- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [Zoho Books](connectors/zoho-books), backed by Zoho Books Vendor Credits — with full list, get, create, update and delete.

## v10.50.0 - (2026-09-07)

### CRM API

- Added `filter[status_id]` to [Opportunities](apis/crm/reference/opportunities) to filter on the identifier of an opportunity's status — the same value returned in `status_id`. Mapped for [Close](connectors/close), [Odoo](connectors/odoo), [Microsoft Dynamics CRM](connectors/microsoft-dynamics) and [Attio](connectors/attio).

## v10.49.0 - (2026-09-07)

### Ecommerce API

- Added read-only `tax_status` enum to [Products](apis/ecommerce/reference/products) on both list and get-by-id, indicating the product's tax applicability: `taxable` (the product is taxed), `shipping` (only the shipping is taxed, the product itself is exempt) or `none` (neither is taxed). Populated on [WooCommerce](connectors/woocommerce), whose native `tax_status` uses the same three values, so `shipping` is preserved as a distinct value rather than collapsed into `none`. The field is not populated on other ecommerce connectors yet; WooCommerce `tax_class` and `shipping_taxable` remain available via `?raw=true` only.

## v10.48.0 - (2026-09-04)

### Accounting API

- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [Intuit Enterprise Suite](connectors/intuit-enterprise-suite), backed by Intuit Vendor Credits — with full list, get, create, update and delete.

## v10.47.1 - (2026-09-04)

### HRIS API

- Added the employee personal email for [Lucca HR](connectors/lucca-hr) [Employees](apis/hris/reference/employees), returned as a second `emails[]` entry typed `personal` on both the list and get-by-id endpoints. The existing professional address is unchanged and stays first in the array, so anything reading `emails[0]` today is unaffected. The personal entry is only present when the employee has one on file in Lucca, so select it by `type` rather than by array position. One-off note: the new field changes each record's change-detection checksum, so existing connections using employee webhooks will see a single burst of `hris.employee.updated` covering every employee on the first sync after release.

## v10.47.0 - (2026-09-04)

### Accounting API

- Added [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) support for [QuickBooks](connectors/quickbooks), backed by QuickBooks Online Vendor Credits — with full list, get, create, update and delete.

## v10.46.0 - (2026-09-02)

### Accounting API

- Added new [e-Boekhouden](connectors/e-boekhouden) connector (beta) for the Dutch e-Boekhouden.nl bookkeeping platform — consumers connect with a personal API token from their own administration, with no partnership or app registration. Read and create support for [Bills](apis/accounting/reference/bills), [Invoices](apis/accounting/reference/invoices), [Journal Entries](apis/accounting/reference/journal-entries), [Payments](apis/accounting/reference/payments) and [Bill Payments](apis/accounting/reference/bill-payments); these have no update or delete, so corrections are booked as a reversing entry. List, get, create and update for [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Customers](apis/accounting/reference/customers) and [Suppliers](apis/accounting/reference/suppliers); full create, read, update and delete for [Tracking Categories](apis/accounting/reference/tracking-categories); and read support for [General Ledger Transactions](apis/accounting/reference/general-ledger-transactions), [Aged Creditors](apis/accounting/reference/aged-creditors) and [Aged Debtors](apis/accounting/reference/aged-debtors). Worth knowing before you build against it: e-Boekhouden stores no customer/supplier flag on a contact, so `customers` and `suppliers` return the same list; payments and bill payments reference their invoice or bill by its human-readable number in `allocations[].id`, and the allocations must add up to `total_amount`; the bills list is a summary view, with `line_items`, `total_tax`, `notes`, `supplier` and `due_date` available from the get-by-id call; tax rates are not exposed as a resource, since e-Boekhouden's VAT codes are a fixed set defined by Dutch tax law and are passed as `tax_rate.code` on each line. No webhooks — e-Boekhouden's API exposes no last-modified timestamp on any resource, so polling-based emulation isn't possible either.
- Added the [Bill Credit Notes](apis/accounting/reference/bill-credit-notes) resource — supplier-issued (accounts payable) credit notes, the AP-side counterpart to [Credit Notes](apis/accounting/reference/credit-notes). It carries a `supplier` counterparty, `line_items`, and `type: accounts_payable_credit`, and is first implemented on [Microsoft Dynamics 365 Business Central](connectors/microsoft-dynamics-365-business-central) (backed by Business Central Purchase Credit Memos) with read and write support. Other connectors report the resource as unsupported until mapped. The existing Credit Notes resource is unchanged and remains accounts-receivable (customer-side).

## v10.45.0 - (2026-08-25)

### Accounting API

- Added `filter[ids]` — a comma-separated list of record ids — to [Invoices](apis/accounting/reference/invoices), [Credit Notes](apis/accounting/reference/credit-notes) and [Customers](apis/accounting/reference/customers), and mapped it for [DualEntry](connectors/dualentry) on all three; it was already available on DualEntry [Invoice Items](apis/accounting/reference/invoice-items). This makes fetching a known set of records possible in one call instead of one request per id. Two DualEntry behaviours are worth knowing: a response returns at most 100 records per page, so a list of more than 100 ids is paged rather than truncated — the filter is preserved across pages; and because a DualEntry invoice's or credit note's unified `id` and `number` are the same value, `filter[ids]` and `filter[number]` address the same field, with `filter[number]` taking precedence when both are supplied. The new `ids` filter key is declared on the unified Invoices, Credit Notes and Customers filters, so other connectors reject it with `UnsupportedFiltersError` until mapped.

## v10.44.0 - (2026-08-21)

### Accounting API

- Added new [SnelStart](connectors/snelstart) connector with read and write support for [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoice Items](apis/accounting/reference/invoice-items), [Payments](apis/accounting/reference/payments) and [Bill Payments](apis/accounting/reference/bill-payments); get-by-id (no listing) and create for [Journal Entries](apis/accounting/reference/journal-entries); read-only [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Tax Rates](apis/accounting/reference/tax-rates), [Bank Accounts](apis/accounting/reference/bank-accounts), and [Company Info](apis/accounting/reference/company-info); and create-only [Bank Feed Statements](apis/accounting/reference/bank-feed-statements) and [Attachments](apis/accounting/reference/attachments).

## v10.43.0 - (2026-08-20)

### Accounting API

- Added list filters for [Zoho Books](connectors/zoho-books) [Journal Entries](apis/accounting/reference/journal-entries): `filter[start_date]` / `filter[end_date]` (posting-date range, inclusive on both ends, new filter keys on the resource), `filter[updated_since]` and `filter[status]` (`draft` / `posted`). Previously the resource accepted no filters at all, so every sync had to paginate the full ledger. Two behaviours worth knowing: `updated_since` is applied at day granularity in the organization's local timezone and is widened one day back so no modified record is ever missed — expect results to include records modified up to two days before the requested instant, and deduplicate on `updated_at` client-side if the exact cut-off matters; a `status` value other than `draft` or `posted` is rejected by Zoho with "Invalid value passed for status" since Zoho journals have no other states. The new `start_date` / `end_date` filter keys are declared on the unified Journal Entries filter, so other connectors reject them with `UnsupportedFiltersError` until mapped.

## v10.42.0 - (2026-08-20)

### Accounting API

- Added [Payment Methods](apis/accounting/reference/payment-methods), [Projects](apis/accounting/reference/projects), [Refunds](apis/accounting/reference/refunds) and [Sales Receipts](apis/accounting/reference/sales-receipts) support for [Intuit Enterprise Suite](connectors/intuit-enterprise-suite) — each with full list, get, create, update and delete.
- Added 15 new webhook events to [Intuit Enterprise Suite](connectors/intuit-enterprise-suite), covering bill payments, classes, estimates, projects, and supplier deletion.

## v10.41.0 - (2026-08-19)

### Accounting API

- Added new [Twinfield](connectors/twinfield) connector (Wolters Kluwer), with full read/write/update/delete support for [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Tracking Categories](apis/accounting/reference/tracking-categories) and [Projects](apis/accounting/reference/projects); read and create support for [Bills](apis/accounting/reference/bills), [Journal Entries](apis/accounting/reference/journal-entries), [Expenses](apis/accounting/reference/expenses) and [Invoices](apis/accounting/reference/invoices) (lists unpaid invoices only; an invoice line's `ledger_account.id` must be a profit-and-loss account, and `line_items[].description` is not preserved — Twinfield derives the line's description from the ledger account it posts to); and read support for [Companies](apis/accounting/reference/companies), [Subsidiaries](apis/accounting/reference/subsidiaries), [Company Info](apis/accounting/reference/company-info), [Payments](apis/accounting/reference/payments), [Payment Methods](apis/accounting/reference/payment-methods), [Bill Payments](apis/accounting/reference/bill-payments), [Tax Rates](apis/accounting/reference/tax-rates), [Bank Accounts](apis/accounting/reference/bank-accounts) and [General Ledger Transactions](apis/accounting/reference/general-ledger-transactions), plus virtual (polling-based) webhook events across 11 of those resources. [Bank Feed Statements](apis/accounting/reference/bank-feed-statements) supports create only.

## v10.40.0 - (2026-08-18)

### Accounting API

- Added new [Restaurant365](connectors/restaurant365) connector (beta), covering [Bills](apis/accounting/reference/bills) and [Credit Notes](apis/accounting/reference/credit-notes) with read and create support, [Journal Entries](apis/accounting/reference/journal-entries) create support, and read support for [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Suppliers](apis/accounting/reference/suppliers), [Subsidiaries](apis/accounting/reference/subsidiaries), [Company Info](apis/accounting/reference/company-info), [Payments](apis/accounting/reference/payments), [Bill Payments](apis/accounting/reference/bill-payments), [Purchase Orders](apis/accounting/reference/purchase-orders), [Locations](apis/accounting/reference/locations) and [Bank Accounts](apis/accounting/reference/bank-accounts), plus virtual (polling-based) webhook events across 10 of those resources. Connecting requires a Restaurant365-issued account, gated behind their Technology Partner program.

## v10.39.0 - (2026-08-18)

### Issue Tracking API

- Added new [Freshservice](connectors/freshservice) connector (beta) as an auth-only connector: consumers authenticate through Vault with their Freshservice subdomain and API key (HTTP Basic auth — the key acts as the username), after which the full Freshservice v2 API is available through the [Proxy API](apis/proxy/reference). No unified Issue Tracking resources are mapped, and the API key inherits the permissions of the agent who generated it. Connections are validated against the tenant's ticket list, so the key must come from an agent account that can view tickets.

## v10.38.1 - (2026-08-12)

### Accounting API

- Fixed [Zoho Books](connectors/zoho-books) [Journal Entries](apis/accounting/reference/journal-entries) returning some records twice and skipping others when paginating a list. Lists are now ordered by Zoho's entry number, which is unique, rather than by posting date, which is not — so each entry is returned exactly once. Journal entries therefore come back newest-created first; to sort by posting date instead, pass `?pass_through[sort_column]=journal_date&pass_through[sort_order]=D`, which reinstates the pagination problem. See the connector gotchas on the resource for detail.

## v10.38.0 - (2026-08-11)

### Accounting API

- [NetSuite](connectors/netsuite) now supports [Refunds](apis/accounting/reference/refunds) — list, get, create, update and delete — joining [QuickBooks](connectors/quickbooks) and [Sage Intacct (REST)](connectors/sage-intacct-rest). Refunds map onto NetSuite's Customer Refund record, which settles money back to a customer against credits they already hold, so a refund is created by listing those credits in `allocations[]` with the `amount` to take from each. Four behaviours are worth knowing before you build against it: `total_amount` is derived from the allocations and is not writable, so a refund sent without them is created for 0; each allocation must reference an **open** credit note, as NetSuite does not offer draft or fully-applied credits for refunding; customer-deposit allocations cannot be expressed on the write side, though they read back correctly with `type: other`; and a refund that has been applied cannot be deleted, so unapply or void it in NetSuite instead. `number` is assigned by NetSuite and cannot be set on create.

## v10.37.0 - (2026-08-11)

### Accounting API

- Fixed [NetSuite](connectors/netsuite) storing date-only fields one calendar day early for accounts behind UTC. NetSuite has no date-only type on the SOAP wire, so a unified `format: date` value such as `invoice_date: 2026-06-05` was expanded to UTC midnight and then resolved against the NetSuite user's time zone — an account on Pacific stored `2026-06-04`. This affected every date-only write field across [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Journal Entries](apis/accounting/reference/journal-entries), [Payments](apis/accounting/reference/payments), [Bill Payments](apis/accounting/reference/bill-payments), [Purchase Orders](apis/accounting/reference/purchase-orders), [Quotes](apis/accounting/reference/quotes), [Expense Reports](apis/accounting/reference/expense-reports), [Employees](apis/accounting/reference/employees) and [Invoice Items](apis/accounting/reference/invoice-items). **No action is required for almost all accounts** — these dates now store on the intended calendar day for any NetSuite integration user between UTC-10 and UTC+13, which covers all but four IANA time zones. Note this changes the instant NetSuite receives for existing connections as well as new ones: the stored calendar day becomes correct across the Americas where it was previously a day early, and is unchanged from UTC to UTC+13 where it was already correct. Four zones need the new optional `timezone` connection setting. Three were already wrong and stay wrong without it — UTC-11 (Pago Pago, Niue, Midway), which store a day early. One is a **regression**: an integration user on UTC+14 (Kiritimati) previously stored the correct day and now stores a day late until the setting is applied. Set it to the IANA zone of the user the connection authenticates as, read from that user's Home > Set Preferences > Time Zone (Setup > Company > Company Information only supplies the default). When set, dates are anchored to local midday in that zone and are exact for every zone, including across daylight-saving boundaries. If you set it, use a zone within 12 hours of that user's real one in either direction — more than ~12h east stores dates a day early, more than ~12h west stores them a day late.

## v10.36.0 - (2026-08-11)

### Accounting API

- Added new [Payment Methods](apis/accounting/reference/payment-methods) resource with full CRUD support (list, get, create, update, delete). Supported by [QuickBooks](connectors/quickbooks) and [NetSuite](connectors/netsuite)

## v10.35.0 - (2026-08-07)

### Accounting API

- Added the optional `source_routing_number`, `source_account_number`, `balance` and `available_balance` fields to the [Bank Feed Accounts](apis/accounting/reference/bank-feed-accounts) resource. The resource previously described the source bank account by `source_account_id` alone, with no attributes attached and no balance fields of any kind — `target_account_*` describes the destination account inside the accounting platform, not the account being fed. `balance` is the current balance and `available_balance` accounts for pending transactions and overdraft, matching the naming already used on [Bank Accounts](apis/accounting/reference/bank-accounts). All four are optional and no existing field changed, so current integrations are unaffected.
- Added the optional `merchant_category_code` field to transactions on the [Bank Feed Statements](apis/accounting/reference/bank-feed-statements) resource — the ISO 18245 merchant category code (MCC) classifying the merchant for a transaction, expected as a four-digit code such as `5812`. The format is not enforced by the API, matching the other bank identifier fields. Note that this key was already accepted on transaction objects because the transaction schema does not reject unknown properties, but was discarded rather than stored; it is now a declared field.


## v10.34.0 - (2026-08-07)

### CRM API

- `title` on the [Opportunity](apis/crm/reference/opportunities) resource no longer carries a `minLength: 1` constraint and may now be an empty string. Several CRMs permit an opportunity to have no name — HubSpot deals are one case — and the constraint forced connectors to substitute a placeholder rather than report the value the downstream system actually holds. `title` remains required and non-nullable, so it is always present; it is an empty string when the connector's source record genuinely has no name. Clients that treat `title` as a display label should handle the empty case. The same constraint is relaxed on opportunity writes, so an empty `title` is accepted on create and update where the downstream connector permits it.
- Fixed [HubSpot](connectors/hubspot) opportunities omitting the required `title` field entirely when a deal's name is blank. HubSpot's Search API omits blank properties from results, so the mapped response left `title` unset and violated the response contract — strict clients, including the Apideck SDKs, rejected the whole page and could not paginate past the affected record. `title` is now always emitted, falling back to an empty string when HubSpot has no deal name.

## v10.33.0 - (2026-08-06)

### Accounting API

- Added new [Sales Receipts](apis/accounting/reference/sales-receipts) resource.
- Supported by [QuickBooks](connectors/quickbooks); connector-specific tax behavior per country edition is documented as gotchas on the resource.
## v10.32.0 - (2026-08-06)

### CRM API

- Added the [List Members](apis/crm/reference/lists) operation (`GET /crm/lists/{id}/members`) for retrieving the records that belong to a [List](apis/crm/reference/lists) — previously the Lists resource was metadata-only, exposing `record_count` but no way to enumerate which records a list contains. Returns a cursor-paginated set of members, each carrying the downstream record `id` and its `object_type`. Members are returned as bare ids rather than hydrated records, so resolve them against the resource matching the list's `object_type` (for example [Contacts](apis/crm/reference/contacts)). Supported by [HubSpot](connectors/hubspot); on HubSpot `object_type` is always `null` because the record type is a property of the List rather than of each member — read it once from `GET /crm/lists/{id}` and apply it to every member of that list. Members come back sorted by record id ascending, and for dynamic lists the result is a point-in-time snapshot of a saved segment rather than a stored set.

## v10.31.0 - (2026-08-05)

### Vault API

- Added the [Migrate Connection](apis/vault/reference/connections) operation (`POST /vault/connections/{unified_api}/{service_id}/migrate`) for converting a connection from one connector to another while keeping its credentials and connection state (settings, metadata, configuration, subscriptions, consents) — the source connection record is removed without revoking the downstream token, and retries are idempotent (a partially-completed migration resumes where it left off). Available migration targets are declared per connector and exposed as `migration_targets` on the Connector API; [QuickBooks](connectors/quickbooks) ↔ [Intuit Enterprise Suite](connectors/intuit-enterprise-suite) is the first supported pair, so a QuickBooks Online company upgraded to Intuit Enterprise Suite can be moved to the IES connector with no end-user re-authorization. Note that migrated tokens carry the source connector's OAuth scopes, so target-exclusive operations may require re-authorization.
- Added the `vault.connection.migrated` webhook event, emitted for the target connection of a migration alongside `vault.connection.created` (target) and `vault.connection.deleted` (source); its payload carries `migrated_from` with the source connector's `service_id`, and all three events share the same request id for correlation.

### Connector API

- Added the optional `migration_targets` field to the Connector resource — the service ids a connector's connections can be migrated to via the Vault Migrate Connection operation.

## v10.30.0 - (2026-08-04)

### Accounting API

- Added new [Sage Intacct (REST)](connectors/sage-intacct-rest) connector, covering [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Payments](apis/accounting/reference/payments), [Bill Payments](apis/accounting/reference/bill-payments), [Refunds](apis/accounting/reference/refunds), [Journal Entries](apis/accounting/reference/journal-entries), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Tax Rates](apis/accounting/reference/tax-rates), [Quotes](apis/accounting/reference/quotes), [Expenses](apis/accounting/reference/expenses), [Expense Reports](apis/accounting/reference/expense-reports), [Expense Categories](apis/accounting/reference/expense-categories), [Invoice Items](apis/accounting/reference/invoice-items), [Projects](apis/accounting/reference/projects), [Departments](apis/accounting/reference/departments), [Locations](apis/accounting/reference/locations), [Tracking Categories](apis/accounting/reference/tracking-categories), [Subsidiaries](apis/accounting/reference/subsidiaries), [Companies](apis/accounting/reference/companies), [Company Info](apis/accounting/reference/company-info), [Employees](apis/accounting/reference/employees), [Bank Accounts](apis/accounting/reference/bank-accounts), [Bank Feed Statements](apis/accounting/reference/bank-feed-statements) and [Attachments](apis/accounting/reference/attachments), plus virtual (polling-based) webhook events for created, updated and deleted across 13 of those resources.
- Added [Quotes](apis/accounting/reference/quotes) read and write support for [Sage Intacct (REST)](connectors/sage-intacct-rest) — the REST API only accepts order-entry document writes on a type-qualified path, and the document type is defined per company, so quotes are resolved against the company's own Order Entry transaction definitions on each request. Requires the Order Entry module permission.
- Financial reports are not available on [Sage Intacct (REST)](connectors/sage-intacct-rest). Sage's REST v1 reporting endpoints return downloadable files asynchronously rather than queryable data, so balance sheet, profit and loss, aged debtors and aged creditors are served only by the XML-based [Sage Intacct](connectors/sage-intacct) connector.
- Known limitations on [Sage Intacct (REST)](connectors/sage-intacct-rest): at most one attachment is visible per record, `sub_total` equals `total` on invoices, bills and credit notes because Sage exposes no pre-tax subtotal, credit note amounts are signed as Sage stores them, the `x-apideck-company-id` header has no effect because Sage scopes entities per line rather than per request, and `status` accepts only `active` or `inactive` on writes.

## v10.29.1 - (2026-07-30)

### Accounting API

- Added the `customer_id` filter to the [Invoices](apis/accounting/reference/invoices), [Credit Notes](apis/accounting/reference/credit-notes), and [Quotes](apis/accounting/reference/quotes) resources for narrowing lists to a single customer. Supported on the [QuickBooks](connectors/quickbooks) and [NetSuite](connectors/netsuite) connectors.

## v10.29.0 - (2026-07-30)

### HRIS API

- Added new [Hailey HR](connectors/haileyhr) connector with support for [Employees](apis/hris/reference/employees) (list, get, create), [Companies](apis/hris/reference/companies), [Departments](apis/hris/reference/departments), and [Time Off Requests](apis/hris/reference/time-off-requests) (list), plus virtual (polling-based) `hris.employee.created`, `hris.employee.updated`, and `hris.employee.terminated` webhook events.

## v10.28.2 - (2026-07-27)

### Ecommerce API

- Added virtual (polling-based) webhook events support for [Orders](apis/ecommerce/reference/orders), [Products](apis/ecommerce/reference/products), and [Customers](apis/ecommerce/reference/customers) on the [Wix](connectors/wix) connector, covering create, update, and delete events. Wix has no runtime per-connection webhook-subscription API for API-key connections, so these events are emitted by polling the connector's list endpoints; the connector's previous unbacked `native` webhook configuration has been corrected to `virtual`.

## v10.28.1 - (2026-07-24)

### Ecommerce API

- Added native webhook events support for [Orders](apis/ecommerce/reference/orders), [Products](apis/ecommerce/reference/products), and [Customers](apis/ecommerce/reference/customers) on the [BigCommerce](connectors/bigcommerce) connector, covering create, update, and delete events. BigCommerce has no order-deletion event, so `ecommerce.order.deleted` is emitted when an order is archived (`store/order/archived`).

## v10.28.0 - (2026-07-24)

### Issue Tracking API

- Added new [Jira (API Token)](connectors/jira-api-token) connector for connecting Jira Cloud through a service account (Atlassian email + API token, HTTP Basic auth) instead of OAuth 2.0, with support for [Collections](apis/issue-tracking/reference/collections), [Collection Tickets](apis/issue-tracking/reference/collection-tickets), [Collection Ticket Comments](apis/issue-tracking/reference/collection-ticket-comments), [Collection Users](apis/issue-tracking/reference/collection-users), and [Collection Tags](apis/issue-tracking/reference/collection-tags) resources, plus native webhook events for tickets.

## v10.27.0 - (2026-07-22)

### Accounting API

- Added `billed_since` and `due_since` filters to the [Bills](apis/accounting/reference/bills) resource for narrowing by document date and due date (on or after, `YYYY-MM-DD`). `billed_since` is supported on the [Workday](connectors/workday), [Fortnox](connectors/fortnox), [DualEntry](connectors/dualentry), [Campfire](connectors/campfire), [Procountor](connectors/procountor-fi), and [Yuki](connectors/yuki) connectors; `due_since` on [Workday](connectors/workday), [DualEntry](connectors/dualentry), and [Procountor](connectors/procountor-fi).

## v10.26.3 - (2026-07-17)

### Accounting API

- Added the `reference` field to the [ExpenseReport](apis/accounting/reference/expense-reports) resource for parity with the other transactional resources, and extended `reference` field mapping across the most-used accounting connectors (NetSuite, QuickBooks Online, Xero, Sage Intacct, Sage Business Cloud Accounting, Microsoft Dynamics 365 Business Central, DualEntry) so it round-trips to each connector's document-reference field.

## v10.25.3 - (2026-07-14)

### Issue Tracking API

- Added new [GitHub Enterprise Cloud](connectors/github-enterprise-cloud) connector for GitHub Enterprise Cloud tenants with data residency (`*.ghe.com`), templating both the API host and all OAuth URLs off the tenant subdomain, with support for [Collections](apis/issue-tracking/reference/collections), [Collection Tickets](apis/issue-tracking/reference/collection-tickets), [Collection Ticket Comments](apis/issue-tracking/reference/collection-ticket-comments), [Collection Users](apis/issue-tracking/reference/collection-users), and [Collection Tags](apis/issue-tracking/reference/collection-tags) resources.

## v10.25.2 - (2026-07-14)

### HRIS API

- Added `hris.time-off-request.created`, `hris.time-off-request.updated`, and `hris.time-off-request.deleted` webhook events for [Time Off Requests](apis/hris/reference/time-off-requests).
- Added webhook events support for [Time Off Requests](apis/hris/reference/time-off-requests) on [Employment Hero](connectors/employmenthero) connector.

## v10.25.1 - (2026-07-10)

### Accounting API

- Added the `pass_through` query parameter to the list endpoints for [Expenses](apis/accounting/reference/expenses), [Expense Categories](apis/accounting/reference/expense-categories), [Expense Reports](apis/accounting/reference/expense-reports), [Employees](apis/accounting/reference/employees), [Departments](apis/accounting/reference/departments), [Locations](apis/accounting/reference/locations), [Categories](apis/accounting/reference/categories), [Companies](apis/accounting/reference/companies), [Subsidiaries](apis/accounting/reference/subsidiaries), [Quotes](apis/accounting/reference/quotes), and [Attachments](apis/accounting/reference/attachments), bringing them in line with the other Accounting list endpoints. You can now pass connector-specific query options through to the downstream API on these resources — for example Sage Intacct's `show_private` for cross-entity visibility.

## v10.25.0 - (2026-07-07)

### CRM API

- Added new read-only [Lists](apis/crm/reference/lists) resource (`GET /crm/lists` and `GET /crm/lists/{id}`) representing user-defined static or dynamic collections and segments of CRM records — HubSpot lists, Salesforce list views, Attio lists, ActiveCampaign lists, and Close smart views. Each List surfaces its `type` (`static` or `dynamic`), the `object_type` it contains (e.g. contacts, companies, opportunities), `visibility`, `record_count`, ownership, and timestamps where the downstream API provides them. Supported by [HubSpot](connectors/hubspot), [Salesforce](connectors/salesforce), [Attio](connectors/attio), [ActiveCampaign](connectors/activecampaign), and [Close](connectors/close); connector-specific field availability and pagination behavior are documented as gotchas on the resource.

## v10.24.48 - (2026-07-06)

### Vault API

- [QuickBooks](connectors/quickbooks) and [NetSuite](connectors/netsuite) now populate the normalized `metadata.company_id` on [Connections](apis/vault/reference/connections) — the identifier of the authorized organization (QuickBooks realm, NetSuite account) — joining the accounting connectors that already surface it. Because `metadata.company_id` is included on the `connection.updated` webhook payload, you can detect when a consumer re-authorizes a different organization by diffing `metadata.company_id` across successive `connection.updated` events.

## v10.24.47 - (2026-07-03)

### Accounting API

- Added `accounting.tracking_category.created`, `accounting.tracking_category.updated`, and `accounting.tracking_category.deleted` webhook events for [Tracking Categories](apis/accounting/reference/tracking-categories). Delivered by [QuickBooks](connectors/quickbooks), which maps its native Class entity change notifications to these events.

## v10.24.46 - (2026-06-25)

### Issue Tracking API

- Added new [GitHub Enterprise Server](connectors/github-server) connector for self-hosted GitHub instances with support for [Collections](apis/issue-tracking/reference/collections), [Collection Tickets](apis/issue-tracking/reference/collection-tickets), [Collection Ticket Comments](apis/issue-tracking/reference/collection-ticket-comments), [Collection Users](apis/issue-tracking/reference/collection-users), and [Collection Tags](apis/issue-tracking/reference/collection-tags) resources

## v10.24.45 - (2026-06-19)

### HRIS API

- Added an optional `meta.warnings` array to single-resource (`get`) responses, surfaced when an optional enrichment step on a multi-step connector returns an error but the overall request still succeeds (HTTP `200`). Each warning includes `type`, `status_code`, `error`, `operation`, and `message`, so consumers can detect partial or degraded data instead of treating a missing field as genuinely empty. For example, when [PeopleHR](connectors/people-hr) rate-limits the manager lookup while fetching an [Employee](apis/hris/reference/employees), the response now reports a `downstream_request_failed` warning. PeopleHR also now falls back to the manager details already present on the employee record when that lookup fails, instead of returning `manager` as `null`.

## v10.24.44 - (2026-06-18)

### Ecommerce API

- Added read-only `tax_inclusive` boolean to [Orders](apis/ecommerce/reference/orders), indicating whether the order's monetary amounts are inclusive of tax. Populated on [BigCommerce](connectors/bigcommerce), [Shopify](connectors/shopify), [Shopify (Public App)](connectors/shopify-public-app), [Shopware](connectors/shopware), [WooCommerce](connectors/woocommerce), [Wix](connectors/wix), and [Lightspeed](connectors/lightspeed)

## v10.24.43 - (2026-06-12)

### Accounting API

- Added write support (create, update, delete) to [QuickBooks Desktop](connectors/quickbooks-desktop) for [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Payments](apis/accounting/reference/payments), [Journal Entries](apis/accounting/reference/journal-entries), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Invoice Items](apis/accounting/reference/invoice-items), and [Purchase Orders](apis/accounting/reference/purchase-orders)
- Added filtering and sorting to [QuickBooks Desktop](connectors/quickbooks-desktop) list endpoints across its accounting resources, with cursor-based pagination
- Added gotchas documenting [QuickBooks Desktop](connectors/quickbooks-desktop) create/update field limitations on [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Invoices](apis/accounting/reference/invoices), [Payments](apis/accounting/reference/payments), [Purchase Orders](apis/accounting/reference/purchase-orders), and [Suppliers](apis/accounting/reference/suppliers)

## v10.24.42 - (2026-06-11)

### Accounting API

- Added filters to [Quotes](apis/accounting/reference/quotes): filter by `number`, `updated_since`, and `created_since`. Supported on [NetSuite](connectors/netsuite), [QuickBooks](connectors/quickbooks), and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite)

## v10.24.41 - (2026-06-11)

### Accounting API

- Added write support to [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud) for [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoices](apis/accounting/reference/invoices), [Journal Entries](apis/accounting/reference/journal-entries), [Payments](apis/accounting/reference/payments), and [Bill Payments](apis/accounting/reference/bill-payments), and [Bills](apis/accounting/reference/bills)

## v10.24.40 - (2026-06-05)

### CRM API

- Added filters to [Notes](apis/crm/reference/notes): filter by `title`, `owner_id`, `updated_since`, and `created_since`. Supported on [Zoho CRM](connectors/zoho-crm)
- Added filters to [Users](apis/crm/reference/users): filter by `email` and `name`. Supported on [Zoho CRM](connectors/zoho-crm)

## v10.24.39 - (2026-06-03)

### HRIS API

- Added new [HiBob (OAuth)](connectors/hibob-oauth) connector with support for [Employees](apis/hris/reference/employees) (read, create, update), [Departments](apis/hris/reference/departments), and [Time Off Requests](apis/hris/reference/time-off-requests) (read, create, delete). Uses OAuth authentication and virtual webhooks for `hris.employee.created`, `hris.employee.updated`, and `hris.employee.terminated` events

## v10.24.38 - (2026-06-02)

### Vault API

- Added filters to [Logs](apis/vault/reference/logs): filter by `path` (with `path_match_mode` of `CONTAINS` (default), `STARTS_WITH`, `ENDS_WITH`, or `EXACT`), by `http_method` / `http_methods`, and by a `start_date` / `end_date` time range. For example, `filter[path]=/crm/contacts&filter[path_match_mode]=ENDS_WITH` returns only the list endpoint and excludes per-record detail paths.

### Accounting API

- Added new [Alegra](connectors/alegra) connector (beta) with support for [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Payments](apis/accounting/reference/payments), [Bill Payments](apis/accounting/reference/bill-payments), [Journal Entries](apis/accounting/reference/journal-entries), [Quotes](apis/accounting/reference/quotes), [Purchase Orders](apis/accounting/reference/purchase-orders), [Invoice Items](apis/accounting/reference/invoice-items), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Bank Accounts](apis/accounting/reference/bank-accounts), [Tax Rates](apis/accounting/reference/tax-rates), [Departments](apis/accounting/reference/departments) and [Company Info](apis/accounting/reference/company-info), plus native webhooks

## v10.24.37 - (2026-05-28)

### Accounting API

- Added optional `subsidiary` field ([LinkedSubsidiary](apis/accounting/reference/subsidiaries)) to [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Journal Entries](apis/accounting/reference/journal-entries), [Payments](apis/accounting/reference/payments), and [Bill Payments](apis/accounting/reference/bill-payments) so transaction reads carry legal-entity attribution (`id`, `display_id`, `name`) alongside the existing `company_id` scalar. Populated on [Sage Intacct](connectors/sage-intacct) from `MEGAENTITY*`.
- Fixed [Sage Intacct](connectors/sage-intacct) [Subsidiaries](apis/accounting/reference/subsidiaries) to return only legal entities (Intacct `LOCATIONENTITY`) instead of all locations, matching the behavior of the [Companies](apis/accounting/reference/companies) endpoint.
- Fixed [Sage Intacct](connectors/sage-intacct) error responses to surface Intacct's native error code and message via `downstream_errors[]` (previously returned `null` with a raw XML dump). Closed-period and validation errors now expose `code: "BL01001973"` with the actionable description text.
- Fixed [Sage Intacct](connectors/sage-intacct) [Credit Notes](apis/accounting/reference/credit-notes) to actually create credit memos. Previous behavior sent the unified positive `total_amount` as-is to `create_aradjustment`, which Intacct interpreted as a debit memo. The connector now negates the line amount on write and normalizes back to positive on read so the consumer's view is unchanged.
- Fixed [Sage Intacct](connectors/sage-intacct) [Credit Note](apis/accounting/reference/credit-notes) updates by dropping `basecurr`/`currency` from the update payload — Intacct rejects currency on `update_aradjustment` (currency is create-only)
- Added new gotchas for [Sage Intacct](connectors/sage-intacct) on [Credit Notes](apis/accounting/reference/credit-notes) (allocation gap + proxy escape hatch), [Journal Entries](apis/accounting/reference/journal-entries) (headers-only list + tracking-category matching), and [Locations](apis/accounting/reference/locations) (returns all LOCATION records vs entity-only)

## v10.24.36 - (2026-05-26)

### HRIS API

- Documented per-tenant, per-country address-field behavior for [SAP SuccessFactors](connectors/sap-successfactors): `line1`–`line5` now pass through verbatim from SAP's positional `address1`–`address5`, `street_number` is not populated, and consumers must compose addresses client-side using `addresses[].country`.

## v10.24.35 - (2026-05-26)

### Accounting API

- Added new [SAP S/4HANA Cloud](connectors/sap-s4hana-cloud) connector with read-only support for [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Payments](apis/accounting/reference/payments), [Bill Payments](apis/accounting/reference/bill-payments), [Journal Entries](apis/accounting/reference/journal-entries), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Invoice Items](apis/accounting/reference/invoice-items), [Purchase Orders](apis/accounting/reference/purchase-orders), [Subsidiaries](apis/accounting/reference/subsidiaries), and [Departments](apis/accounting/reference/departments) resources

## v10.24.34 - (2026-05-20)

### Accounting API

- Added new [QuickBooks Desktop](connectors/quickbooks-desktop) connector with read-only support for [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Payments](apis/accounting/reference/payments), [Journal Entries](apis/accounting/reference/journal-entries), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Tax Rates](apis/accounting/reference/tax-rates), [Invoice Items](apis/accounting/reference/invoice-items), and [Purchase Orders](apis/accounting/reference/purchase-orders) resources

## v10.24.33 - (2026-05-09)

### Accounting API

- Added new [Visma eAccounting](connectors/visma-eaccounting) connector with support for [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Payments](apis/accounting/reference/payments), [Bill Payments](apis/accounting/reference/bill-payments), [Journal Entries](apis/accounting/reference/journal-entries), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Tax Rates](apis/accounting/reference/tax-rates), [Invoice Items](apis/accounting/reference/invoice-items), [Bank Accounts](apis/accounting/reference/bank-accounts), [Tracking Categories](apis/accounting/reference/tracking-categories), [Company Info](apis/accounting/reference/company-info), and [Attachments](apis/accounting/reference/attachments) resources

## v10.24.32 - (2026-05-05)

### Accounting API

- Added new [Wafeq](connectors/wafeq) connector with support for [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Payments](apis/accounting/reference/payments), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Journal Entries](apis/accounting/reference/journal-entries), [Tax Rates](apis/accounting/reference/tax-rates), [Invoice Items](apis/accounting/reference/invoice-items), [Departments](apis/accounting/reference/departments), and [Attachments](apis/accounting/reference/attachments) resources

## v10.24.31 - (2026-05-04)

### Accounting API

- Added new [Fortnox](connectors/fortnox) connector with support for [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Payments](apis/accounting/reference/payments), [Bill Payments](apis/accounting/reference/bill-payments), [Journal Entries](apis/accounting/reference/journal-entries), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Tax Rates](apis/accounting/reference/tax-rates), [Invoice Items](apis/accounting/reference/invoice-items), [Bank Accounts](apis/accounting/reference/bank-accounts), [Tracking Categories](apis/accounting/reference/tracking-categories), [Company Info](apis/accounting/reference/company-info), [Purchase Orders](apis/accounting/reference/purchase-orders), and [Attachments](apis/accounting/reference/attachments) resources

## v10.24.30 - (2026-04-27)

### Accounting API

- Added `accounting_method` field to [Company Info](apis/accounting/reference/company-info) with support for [QuickBooks](connectors/quickbooks) and [Intuit Enterprise Suite](connectors/intuit-enterprise-suite) connectors

## v10.24.29 - (2026-04-23)

### Accounting API

- Added new [Spiris / Visma eAccounting](connectors/spiris) connector with support for [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Payments](apis/accounting/reference/payments), [Bill Payments](apis/accounting/reference/bill-payments), [Journal Entries](apis/accounting/reference/journal-entries), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Tax Rates](apis/accounting/reference/tax-rates), [Invoice Items](apis/accounting/reference/invoice-items), [Bank Accounts](apis/accounting/reference/bank-accounts), [Tracking Categories](apis/accounting/reference/tracking-categories), [Company Info](apis/accounting/reference/company-info), and [Attachments](apis/accounting/reference/attachments) resources

## v10.24.28 - (2026-04-23)

### Accounting API

- Added [Bank Feed Accounts](apis/accounting/reference#tag/Bank-Feed-Accounts) and [Bank Feed Statements](apis/accounting/reference#tag/Bank-Feed-Statements) to [NetSuite](connectors/netsuite) in the Accounting API, via a RESTlet bundle

## v10.24.27 - (2026-04-23)

### Accounting API

- Added [Expenses](apis/accounting/reference/expenses) and [Projects](apis/accounting/reference/projects) support for [Zoho Books](connectors/zoho-books)

## v10.24.26 - (2026-04-22)

### Accounting API

- Added [Holded](connectors/holded) Accounting API support with coverage for [Invoices](apis/accounting/reference#tag/Invoices), [Bills](apis/accounting/reference#tag/Bills), [Credit Notes](apis/accounting/reference#tag/Credit-Notes), [Purchase Orders](apis/accounting/reference#tag/Purchase-Orders), [Quotes](apis/accounting/reference#tag/Quotes), [Customers](apis/accounting/reference#tag/Customers), [Suppliers](apis/accounting/reference#tag/Suppliers), [Payments](apis/accounting/reference#tag/Payments), [Bill Payments](apis/accounting/reference#tag/Bill-Payments), [Tax Rates](apis/accounting/reference#tag/Tax-Rates), [Bank Accounts](apis/accounting/reference#tag/Bank-Accounts), [Ledger Accounts](apis/accounting/reference#tag/Ledger-Accounts), [Journal Entries](apis/accounting/reference#tag/Journal-Entries), [Locations](apis/accounting/reference#tag/Locations), and [Attachments](apis/accounting/reference#tag/Attachments) resources

## v10.24.25 - (2026-04-17)

### Accounting API

- Added new [DATEV Unternehmen Online](connectors/datev-unternehmen-online) connector with support for [Company Info](apis/accounting/reference#tag/Company-Info), [Ledger Accounts](apis/accounting/reference#tag/Ledger-Accounts), [Journal Entries](apis/accounting/reference#tag/Journal-Entries), [Balance Sheet](apis/accounting/reference#tag/Balance-Sheet), [Tax Rates](apis/accounting/reference#tag/Tax-Rates), [Customers](apis/accounting/reference#tag/Customers), [Suppliers](apis/accounting/reference#tag/Suppliers), and [Attachments](apis/accounting/reference#tag/Attachments) resources

## v10.24.24 - (2026-04-16)

### Accounting API

- Added new [Yuki](connectors/yuki) connector with support for [Customers](apis/accounting/reference#tag/Customers), [Suppliers](apis/accounting/reference#tag/Suppliers), [Invoices](apis/accounting/reference#tag/Invoices), [Bills](apis/accounting/reference#tag/Bills), [Ledger Accounts](apis/accounting/reference#tag/LedgerAccounts), [Journal Entries](apis/accounting/reference#tag/JournalEntries), [Tracking Categories](apis/accounting/reference#tag/TrackingCategories), [Tax Rates](apis/accounting/reference#tag/TaxRates), [Company Info](apis/accounting/reference#tag/CompanyInfo), [Aged Debtors](apis/accounting/reference#tag/AgedDebtors), [Aged Creditors](apis/accounting/reference#tag/AgedCreditors), and [Attachments](apis/accounting/reference#tag/Attachments) resources

## v10.24.23 - (2026-04-15)

### Ecommerce API

- Added new [Shopify (Public App)](connectors/shopify-public-app) connector with OAuth2 authorization code flow for multi-tenant merchant connections, supporting [Orders](apis/ecommerce/reference/orders), [Products](apis/ecommerce/reference/products), [Customers](apis/ecommerce/reference/customers), and [Stores](apis/ecommerce/reference/stores) resources

## v10.24.22 - (2026-04-10)

### Accounting API

- Added new [Pennylane](connectors/pennylane) connector with support for [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Journal Entries](apis/accounting/reference/journal-entries), [Invoice Items](apis/accounting/reference/invoice-items), [Tracking Categories](apis/accounting/reference/tracking-categories), [Bank Accounts](apis/accounting/reference/bank-accounts), [Company Info](apis/accounting/reference/company-info), [Purchase Orders](apis/accounting/reference/purchase-orders), and [Quotes](apis/accounting/reference/quotes) resources

## v10.24.21 - (2026-04-09)

### Accounting API

- Added [Bill Payments](apis/accounting/reference/bill-payments) support for [Workday](connectors/workday) with read operations

## v10.24.20 - (2026-04-09)

### Accounting API

- Added new [Wave](connectors/wave) connector with support for [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoices](apis/accounting/reference/invoices), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Invoice Items](apis/accounting/reference/invoice-items), [Tax Rates](apis/accounting/reference/tax-rates), [Company Info](apis/accounting/reference/company-info), [Bank Accounts](apis/accounting/reference/bank-accounts), [Balance Sheet](apis/accounting/reference/balance-sheet), [Profit and Loss](apis/accounting/reference/profit-and-loss), and [Bank Feed Statements](apis/accounting/reference/bank-feed-statements) resources

## v10.24.19 - (2026-04-09)

### Accounting API

- Added support for [Projects](apis/accounting/reference/projects) in [Sage Intacct](connectors/sage-intacct)

## v10.24.18 - (2026-04-08)

### Accounting API

- Added new [Moneybird](connectors/moneybird) connector with support for [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Expenses](apis/accounting/reference/expenses), [Payments](apis/accounting/reference/payments), [Bill Payments](apis/accounting/reference/bill-payments), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Journal Entries](apis/accounting/reference/journal-entries), [Tax Rates](apis/accounting/reference/tax-rates), [Invoice Items](apis/accounting/reference/invoice-items), [Tracking Categories](apis/accounting/reference/tracking-categories), [Bank Accounts](apis/accounting/reference/bank-accounts), and [Company Info](apis/accounting/reference/company-info) resources
- Added einvoicing_id field to [Customers](apis/accounting/reference/customers) and [Suppliers](apis/accounting/reference/suppliers) for e-invoicing/Peppol support

## v10.24.16 - (2026-04-07)

### Accounting API

- Added `status` filter to [Tax Rates](apis/accounting/reference#tag/Tax-Rates) with [QuickBooks](connectors/quickbooks) support

## v10.24.15 - (2026-04-06)

### Accounting API

- Added [Bill Payments](apis/accounting/reference#tag/Bill-Payments) support for [Microsoft Dynamics 365 Business Central](connectors/microsoft-dynamics-365-business-central)

## v10.24.14 - (2026-04-04)

### Accounting API

- Added [Odoo](connectors/odoo) accounting support with [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Payments](apis/accounting/reference/payments), [Bill Payments](apis/accounting/reference/bill-payments), [Tax Rates](apis/accounting/reference/tax-rates), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Journal Entries](apis/accounting/reference/journal-entries), [Invoice Items](apis/accounting/reference/invoice-items), [Company Info](apis/accounting/reference/company-info), [Expenses](apis/accounting/reference/expenses), [Bank Accounts](apis/accounting/reference/bank-accounts), [Tracking Categories](apis/accounting/reference/tracking-categories), [Bank Feed Statements](apis/accounting/reference/bank-feed-statements), and [Bank Feed Accounts](apis/accounting/reference/bank-feed-accounts) resources

## v10.24.13 - (2026-04-03)

### Accounting API

- Added new [Stripe](connectors/stripe) connector with support for [Customers](apis/accounting/reference/customers), [Invoices](apis/accounting/reference/invoices), [Invoice Items](apis/accounting/reference/invoice-items), [Credit Notes](apis/accounting/reference/credit-notes), [Refunds](apis/accounting/reference/refunds), [Tax Rates](apis/accounting/reference/tax-rates), [Payments](apis/accounting/reference/payments), [Expenses](apis/accounting/reference/expenses), [Company Info](apis/accounting/reference/company-info), and [Bank Accounts](apis/accounting/reference/bank-accounts) resources

## v10.24.12 - (2026-03-31)

### Accounting API

- Added new [Rillet](connectors/rillet) connector with read and write support for [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Journal Entries](apis/accounting/reference/journal-entries), [Invoice Items](apis/accounting/reference/invoice-items), [Payments](apis/accounting/reference/payments), [Bill Payments](apis/accounting/reference/bill-payments), [Expenses](apis/accounting/reference/expenses), [Bank Accounts](apis/accounting/reference/bank-accounts), [Bank Feed Statements](apis/accounting/reference/bank-feed-statements), [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Tax Rates](apis/accounting/reference/tax-rates), [Subsidiaries](apis/accounting/reference/subsidiaries), [Balance Sheet](apis/accounting/reference/balance-sheet), [Profit and Loss](apis/accounting/reference/profit-and-loss), and [Company Info](apis/accounting/reference/company-info)

## v10.24.11 - (2026-03-28)

### HRIS API

- Added new [Remote](connectors/remote) connector with read and write support for [Employees](apis/hris/reference/employees), [Companies](apis/hris/reference/companies), [Departments](apis/hris/reference/departments), [Time Off Requests](apis/hris/reference/time-off-requests), and [Payrolls](apis/hris/reference/payrolls)

## v10.24.10 - (2026-03-27)

### Vault API

- Added `token-refresh.pending` and `token-refresh.recovered` webhook events for monitoring connection token refresh lifecycle

## v10.24.9 - (2026-03-26)

### Accounting API

- Added [Payments](apis/accounting/reference/payments) and [Bill Payments](apis/accounting/reference/bill-payments) create support for [Exact Online](connectors/exact-online), [Exact Online NL](connectors/exact-online-nl), and [Exact Online UK](connectors/exact-online-uk)
- Added [Bills](apis/accounting/reference/bills) create, update, and delete support for [Exact Online NL](connectors/exact-online-nl)

## v10.24.8 - (2026-03-24)

### Accounting API

- Added [Profit & Loss](apis/accounting/reference/profit-and-loss) and [Balance Sheet](apis/accounting/reference/balance-sheet) financial report support for [NetSuite](connectors/netsuite)

## v10.24.7 - (2026-03-20)

### Accounting API

- Added `tax_type` field to [Journal Entry](apis/accounting/reference/journal-entries) line items, allowing individual lines to specify their own tax applicability (`sales` or `purchase`) independently of each other
- The root-level `tax_type` on Journal Entries is now deprecated — it remains functional as a fallback for lines that do not set their own `tax_type`
- Implemented per-line `tax_type` mapping for [QuickBooks](connectors/quickbooks) journal entries on create, update, and read operations

## v10.24.6 - (2026-03-18)

### Accounting API

- Added `employee` field to [Journal Entry](apis/accounting/reference/journal-entries) line items for referencing employee accounts alongside customer and supplier
- Added `employee` type to `LinkedFinancialAccount` for [Expenses](apis/accounting/reference/expenses) payment accounts
- Added `LinkedEmployee` schema for employee references on accounting entities
- Implemented employee account type support for [Microsoft Dynamics 365 Business Central](connectors/microsoft-dynamics-365-business-central) on journal entries and expenses

## v10.24.5 - (2026-03-17)

### Issue Tracking API

- Added [Jira Teams](connectors/jira-teams) proxy connector with Basic Auth support

## v10.24.4 - (2026-03-16)

### Accounting API

- Added new [Bank Feed Statements](apis/accounting/reference/bank-feed-statements) resource for [Sage Intacct](connectors/sage-intacct) with list, get, create, and delete operations

## v10.24.3 - (2026-03-11)

### ATS API

- Added [Applications](apis/ats/reference/applications) resource support for [JobAdder](connectors/jobadder) with list and get operations
- Added create and update operations for [Jobs](apis/ats/reference/jobs) in [JobAdder](connectors/jobadder)

## v10.24.1 - (2026-03-10)

### Accounting API

- Added new [Refunds](apis/accounting/reference/refunds) resource with full CRUD support (list, get, create, update, delete)
- Implemented [Refunds](apis/accounting/reference/refunds) for [QuickBooks](connectors/quickbooks)

### ATS API

- Added new [JobAdder](connectors/jobadder) connector with support for [Applicants](apis/ats/reference/applicants) and [Jobs](apis/ats/reference/jobs) resources

## v10.24.0 - (2026-02-27)

### Accounting API

- Added new [Companies](apis/accounting/reference/companies) resource with support for listing accessible companies within a connection — available for multi-company connectors
- Added `x-apideck-company-id` header parameter to all Accounting API endpoints, allowing consumers to override the default company at request time for multi-company connectors
- Implemented [Companies](apis/accounting/reference/companies) for [Xero](connectors/xero), [Sage Business Cloud](connectors/sage-business-cloud-accounting), [Microsoft Dynamics 365 Business Central](connectors/microsoft-dynamics-365-business-central), [Sage Intacct](connectors/sage-intacct), [Exact Online](connectors/exact-online), [Workday](connectors/workday), and [DualEntry](connectors/dualentry)

### Vault API

- Connection `metadata.company_id` is now automatically synced when a company setting is updated or set via OAuth authorization for multi-company connectors — providing a standardized, connector-agnostic way to identify the active company

## v10.23.22 - (2026-02-27)

### Accounting API

- Added `terms_id` support to [Invoices](apis/accounting/reference/invoices), [Bills](apis/accounting/reference/bills), [Purchase Orders](apis/accounting/reference/purchase-orders), [Credit Notes](apis/accounting/reference/credit-notes), [Customers](apis/accounting/reference/customers), [Quotes](apis/accounting/reference/quotes), and [Suppliers](apis/accounting/reference/suppliers)

## v10.23.22 - (2026-02-26)

### Accounting API

- Aligned [Expenses](apis/accounting/reference/expenses) `status` enum to `draft`, `posted`, `voided` — removed unsupported values (`pending_approval`, `approved`, `rejected`, `deleted`, `other`).
- Updated Expenses filter `status` to match the model enum

## v10.23.21 - (2026-02-20)

### Accounting API

- Added new [Employees](apis/accounting/reference/employees) resource with support for list, get, create, and update operations
- Added new [Expense Categories](apis/accounting/reference/expense-categories) resource with support for list and get operations
- Added new [Expense Reports](apis/accounting/reference/expense-reports) resource with support for list and get operations
- Implemented Employees, Expense Categories, and Expense Reports for [NetSuite](connectors/netsuite)
- Implemented Employees with full CRUD operations for [Sage Intacct](connectors/sage-intacct)

### Issue Tracking API

- Added new [Linear Multiworkspace](connectors/linear-multiworkspace) connector with support for [Collections](apis/issue-tracking/reference/collections) and [Collection Tickets](apis/issue-tracking/reference/collection-tickets), including webhook support
- Added [Collections](apis/issue-tracking/reference/collections) and [Collection Tickets](apis/issue-tracking/reference/collection-tickets) support to [Linear](connectors/linear), including webhook support

## v10.23.20 - (2026-02-18)

### Accounting API

- Added new [DualEntry](connectors/dualentry) connector with support for Invoices, Bills, Credit Notes, Journal Entries, Ledger Accounts, Customers, Suppliers, Payments, Bill Payments, Purchase Orders, Invoice Items, Subsidiaries, Company Info, Departments, Locations, Tracking Categories, and Attachments

## v10.23.19 - (2026-02-12)

### CRM API

- Added `updated_since` and `created_since` filters to [Companies](apis/crm/reference/companies) and [Contacts](apis/crm/reference/contacts) for [HubSpot](connectors/hubspot)

## v10.23.18 - (2026-02-12)

### Accounting API

- Added `updated_since` filter to [InvoiceItems](apis/accounting/reference/invoice-items) schema.
- Implemented `updated_since` filter for [Netsuite](connectors/netsuite)

## v10.23.17 - (2026-02-11)

### HRIS API

- Added `retired` to `hris.employee.leaving_reason` enum.

## v10.23.16 - (2026-02-09)

### Ecommerce API

- Added `updated_since` and `created_since` filter support for [Customers](apis/ecommerce/reference/customers) across Wix, Shopify, BigCommerce, Magento, and Shopware connectors

## v10.23.15 - (2026-02-09)

### Accounting API

- Added new [Digits](connectors/digits) connector with support for Ledger Accounts, Journal Entries, Customers, Suppliers, Tracking Categories, Balance Sheet, and Profit and Loss reports

## v10.23.14 - (2026-02-06)

### CRM API

- Added new [Folk](connectors/folk) connector

### Accounting API

- Added new [Campfire](connectors/campfire) connector with support for Invoices, Bills, Credit Notes, Journal Entries, Ledger Accounts, Customers, Suppliers, Payments, Bank Feed Accounts, Bank Feed Statements, Company Info, Invoice Items, Departments, and Tracking Categories

## v10.23.13 - (2026-02-03)

### Accounting API

- Added support for [Projects](apis/accounting/reference/projects) in [Quickbooks](connectors/quickbooks)

## v10.23.12 - (2026-01-28)

- Added support for `customer_ids` filter to [Customers](apis/ecommerce/reference/customers) schema.
- Implemented `customer_ids` filter for [BigCommerce](connectors/bigcommerce), [Magento](connectors/magento), [Shopify](connectors/shopify), [Shopware](connectors/shopware), [Wix](connectors/wix) and [WooCommerce](connectors/woocommerce)

## v10.23.10 - (2026-01-20)

### Accounting API

- Added `tracking_categories` field to [Expenses](apis/accounting/reference/expenses) schema

## v10.23.9 - (2026-01-20)

### HRIS API

- Added new [Liantis](connectors/liantis) connector

## v10.23.8 - (2026-01-19)

### Accounting API

- Added new [Intuit Enterprise Suite](connectors/intuit-enterprise-suite) connector

### Proxy API

- Added [Gmail](connectors/gmail) as an auth-only connector

## v10.23.7 - (2026-01-16)

### Proxy API

- Added `x-apideck-unified-api` header to Proxy endpoints for specifying which unified API connection to use with multi-API connectors (e.g., Workday)

## v10.23.6 - (2026-01-14)

### Accounting API

- Migrated [Expenses](apis/accounting/reference/expenses) from `bank_account` to `account` (LinkedFinancialAccount) for [Sage Business Cloud](connectors/sage-business-cloud-accounting) and [Workday](connectors/workday)
- Removed deprecated `bank_account` field from [Expenses](apis/accounting/reference/expenses) schema - use `account` with `type: bank_account` or `type: ledger_account` instead

## v10.23.5 - (2025-12-31)

### Accounting API

- Added `location_id` field to [Bills](apis/accounting/reference/bills), [Credit Notes](apis/accounting/reference/credit-notes), [Invoices](apis/accounting/reference/invoices), and [Purchase Orders](apis/accounting/reference/purchase-orders) schemas
- Added `location` object to [Expenses](apis/accounting/reference/expenses) schema for consistent location tracking across accounting resources
- Implemented `location_id` mapping for [QuickBooks](connectors/quickbooks) Bills, Credit Notes, Invoices, Purchase Orders, and Expenses - both locations and departments now map to QuickBooks DepartmentRef

## v10.23.4 - (2025-12-30)

### Accounting API

- Added support for `customer_id` filter to [Payments](apis/accounting/reference/payments) schema.
- Implemented `customer_id` filter for [Sage Business Cloud](connectors/sage-business-cloud-accounting), [Sage Intacct](connectors/sage-intacct), [QuickBooks](connectors/quickbooks), [NetSuite](connectors/netsuite) and [Xero](connectors/xero)

## v10.23.3 - (2025-12-18)

- Added new connector for [Access Financials](connectors/access-financials)

## v10.23.2 - (2025-12-17)

### Accounting API

- Added support for [Expenses](apis/accounting/reference/expenses) in [Sage Intacct](connectors/sage-intacct) with full CRUD operations
- Added `downstream_id` field to [Departments](apis/accounting/reference/departments), [Locations](apis/accounting/reference/locations), and [Subsidiaries](apis/accounting/reference/subsidiaries) schemas to support connectors with dual ID systems
- Added LinkedDepartment, LinkedSubsidiary, LinkedLocation, and LinkedFinancialAccount schemas for better reference handling in transactions
- Added `posted` and `partially_paid` status support to [Bills](apis/accounting/reference/bills), [Invoices](apis/accounting/reference/invoices), and [Credit Notes](apis/accounting/reference/credit-notes) in [Sage Intacct](connectors/sage-intacct)
- Removed deprecated `billable` field from [Expenses](apis/accounting/reference/expenses) line items (use `rebilling.rebillable` instead)
- Removed `customer` and `customer_id` from [Expenses](apis/accounting/reference/expenses) header level (available in line items only)
- Fixed 404 error handling for read one operations in [Sage Intacct](connectors/sage-intacct)

## v10.23.1 - (2025-12-12)

### Accounting API

- Added support to [Expenses](apis/accounting/reference/expenses) in [Workday](connectors/workday)

## v10.23.0 - (2025-12-10)

### File Storage API

- Added `created_at` support to [Files](apis/file-storage/reference/files) sorting.

## v10.22.4 - (2025-12-09)

### Accounting API

- Added `type` filter to [Payments](apis/accounting/reference/payments) schema.
- Implemented `type` filter for [Sage Business Cloud](connectors/sage-business-cloud-accounting)

## v10.22.3 - (2025-12-08)

### CRM API

- Added `lead_id` and `contact_id` fields to [Leads](apis/crm/reference/leads) schema
- Added `archived`, `created_at`, `updated_at` fields to [Pipelines](apis/crm/reference/pipelines) stage items

### Ecommerce API

- Updated [Orders](apis/ecommerce/reference/orders) line item schema to support flexible identification - line items can now be identified by (`id` OR `product_id`) AND (`name` OR `sku`)

## v10.22.2 - (2025-12-03)

### Accounting API

- Added [Invoice Items](apis/accounting/reference/invoice-items) in [Acumatica](connectors/acumatica)
- Added [Invoice Items](apis/accounting/reference/invoice-items) in [MYOB Acumatica](connectors/myob-acumatica)
- When filling `line_items`, you can either link an existing item by providing the item `code` or create a new item by filling in the item details. Using both options at the same time is not supported.

## v10.22.1 - (2025-12-02)

### Accounting API

- Added write support for [Invoice Items](apis/accounting/reference/invoice-items) in [Workday](connectors/workday)

## v10.22.0 - (2025-11-27)

### Ecommerce API

- Added new connector for [eBay](connectors/ebay)

## v10.21.19 - (2025-11-26)

### Accounting API

- Added `accounting_method` filter to [Profit and Loss](apis/accounting/reference/profit-and-loss) and [Balance Sheet](apis/accounting/reference/balance-sheet) reports to specify cash or accrual basis
- Implemented `accounting_method` filter for [QuickBooks](connectors/quickbooks) and [Xero](connectors/xero) connectors

## v10.21.18 - (2025-11-26)

### Accounting API

- Added write support for [Tax Rates](apis/accounting/reference/tax-rates) in [Workday](connectors/workday)
- Added full CRUD support for [Bank Accounts](apis/accounting/reference/bank-accounts) in [Sage Intacct](connectors/sage-intacct) - unifies checking accounts, savings accounts, and credit cards into a single resource
- Added `partially_paid` status to [Credit Notes](apis/accounting/reference/credit-notes) schema
- Added `downstream_id` field to [Bank Accounts](apis/accounting/reference/bank-accounts) schema

## v10.21.17 - (2025-11-25)

### Accounting API

- Added write support for [Payments](apis/accounting/reference/payments) in [Workday](connectors/workday)

## v10.21.16 - (2025-11-24)

### Accounting API

- Added write support for [Projects](apis/accounting/reference/projects) in [Workday](connectors/workday)

## v10.21.15 - (2025-11-11)

### Accounting API

- Added write support for [Customers](apis/accounting/reference/customers) in [Workday](connectors/workday)

## v10.21.14 - (2025-11-11)

### Accounting API

- Added `taxable` boolean field to [Customers](apis/accounting/reference/customers) and [Suppliers](apis/accounting/reference/suppliers) schemas to indicate whether the entity is subject to taxation
- Implemented `taxable` field mapping for [QuickBooks](connectors/quickbooks), [NetSuite](connectors/netsuite), [Sage Intacct](connectors/sage-intacct), and [Zoho Books](connectors/zoho-books) connectors

## v10.21.13 - (2025-11-10)

### Accounting API

- Added `address` field to [Subsidiaries](apis/accounting/reference/subsidiaries) schema to support main subsidiary address with full address structure (line1-3, city, state, postal_code, country)
- Improved [NetSuite](connectors/netsuite) subsidiaries mapping to include `status`, `display_id`, and `currencies` fields
- Enhanced [NetSuite](connectors/netsuite) subsidiaries write operations (create/update) to support address and status fields

## v10.21.12 - (2025-11-09)

### Accounting API

- Added `bank_account`, `account`, `supplier`, `sub_total`, `total_tax`, and `tax_inclusive` fields to [Expenses](apis/accounting/reference/expenses)
- Added `type`, `tax_amount`, `quantity`, `unit_price`, and `item` fields to [Expenses](apis/accounting/reference/expenses) line items

## v10.21.11 - (2025-11-03)

### Vault API

- [Get Connection](/apis/vault/reference/connections) now returns a persisted `health` property to better indicated connection health.
- OAuth tokens are now resilient to provider downtime and apply a 48 retention period before removing credentials when we fail to refresh tokens.

## v10.21.10 - (2025-10-31)

### Accounting API

- Added `status` filter to [Bills](apis/accounting/reference/bills) schema.
- Added `status` filter to [Workday](connectors/workday)

## v10.21.9 - (2025-10-30)

### Ecommerce API

- Added `partially_refunded` to `ecommerce.order.payment_status` enum.

## v10.21.8 - (2025-10-29)

### Accounting API

- New webhook event `accounting.bill_payment.created`, `accounting.bill_payment.updated`, and `accounting.bill_payment.deleted` is now available to subscribe to.

## v10.21.7 - (2025-10-29)

### Accounting API

- Added `posted` status support to [Bills](apis/accounting/reference/bills) and [Invoices](apis/accounting/reference/invoices)

## v10.21.6 - (2025-10-17)

### Accounting API

- Added write support for [Ledger Accounts](apis/accounting/reference/ledger-accounts) in [Workday](connectors/workday)

## v10.21.5 - (2025-10-14)

### Accounting API

- Added write support for [Journal Entries](apis/accounting/reference/journal-entries) in [Workday](connectors/workday)
- Added `worktags` and `ledger_account.parent_id` fields in [Journal Entries](apis/accounting/reference/journal-entries) line items

## v10.21.4 - (2025-10-08)

### Accounting API

- Added `service_date` support to [Invoices](apis/accounting/reference/invoices) and [Quotes](apis/accounting/reference/quotes) and [Credit Notes](apis/accounting/reference/credit-notes) line items

## v10.21.3 - (2025-10-07)

### Accounting API

- Added [Bank Accounts](apis/accounting/reference/bank-accounts) and [Projects](apis/accounting/reference/projects) resource to [Workday](connectors/workday) accounting
- Added `active` field to [Projects](apis/accounting/reference/projects) resource

## v10.21.2 - (2025-09-29)

### Accounting API

- Added [Ledger Accounts](apis/accounting/reference/ledger-accounts), [Customers](apis/accounting/reference/customers), [Subsidiaries](apis/accounting/reference/subsidiaries), [Payments](apis/accounting/reference/payments), [Journal Entries](apis/accounting/reference/journal-entries), [Invoice Items](apis/accounting/reference/invoice-items), and [Tax Rates](apis/accounting/reference/tax-rates) read support for [Workday](connectors/workday)
- Added `terms` and `customer_category` fields to [Customers](apis/accounting/reference/customers)
- Added `transaction_type` filter to [Invoice Items](apis/accounting/reference/invoice-items)

## v10.21.1 - (2025-09-28)

### Accounting API

- Added [Projects](apis/accounting/reference/projects) and support for the [NetSuite](connectors/netsuite) connector.

## v10.21.0 - (2025-09-25)

### Accounting API

- Added `line5` support to [Invoices](apis/accounting/reference/invoices), [Customers](apis/accounting/reference/customers), [Suppliers](apis/accounting/reference/suppliers), [Bills](apis/accounting/reference/bills), and [Credit Notes](apis/accounting/reference/credit-notes) address fields

### HRIS API

- Added `line5` support to [Employees](apis/hris/reference/employees) address fields

### CRM API

- Added `line5` support to [Contacts](apis/crm/reference/contacts), [Companies](apis/crm/reference/companies), and [Leads](apis/crm/reference/leads) address fields

## v10.20.17 - (2025-09-24)

### Accounting API

- Added [Quotes](apis/accounting/reference/quotes) support for [NetSuite](connectors/netsuite) connector.

## v10.20.16 - (2025-09-15)

### Vault API

- Added `status_codes` filter to [Logs](apis/vault/reference/logs)

## v10.20.15 - (2025-09-15)

### Accounting API

- Added [Bank Accounts](apis/accounting/reference/bank-accounts) resource.

## v10.20.14 - (2025-09-02)

### Accounting API

- Added SuiteTax support to [NetSuite](connectors/netsuite) with tax jurisdiction breakdown and fallback to Legacy Tax fields
- Added [Sage Intacct REST](connectors/sage-intacct-rest) as an auth-only connector

## v10.20.13 - (2025-09-01)

### CRM API

- Added new [Blackbaud](connectors/blackbaud) connector

## v10.20.12 - (2025-08-25)

### Accounting API

- Added `status` field to [Expenses](apis/accounting/reference/expenses) schema
- Added `updated_since` and `status` filters to [Expenses](apis/accounting/reference/expenses)
- Added `status` filter to [Journal Entries](apis/accounting/reference/journal-entries)

## v10.20.11 - (2025-08-25)

### HRIS API

- Improved `start_date` and `end_date` filter descriptions for [Time Off Requests](apis/hris/reference/time-off-requests) to clarify date range functionality

## v10.20.10 - (2025-08-21)

### ATS API

- Make `job.blocks.content` nullable.

### Accounting API

- Added `tax_details`, `tax_status_details`, `issued_method`, `issued_email` and `integration_system_id` fields to [Suppliers](apis/accounting/reference/suppliers) schema

## v10.20.9 - (2025-08-20)

### ATS API

- Added `accepting_candidates`, `open`, `closed`, `archived` to `job.status` enum.

## v10.20.8 - (2025-08-19)

### Accounting API

- PhoneNumber unify enum type extended to include `billing`

## v10.20.7 - (2025-08-16)

### Accounting API

- Added [Dualentry](connectors/dualentry) connector
- Added `currencies` field to [Subsidiaries](apis/accounting/reference/subsidiaries) schema

## v10.20.6 - (2025-08-13)

### Accounting API

- Added `department_id` support to [Bills](apis/accounting/reference/bills), [Invoices](apis/accounting/reference/invoices), [Purchase Orders](apis/accounting/reference/purchase-orders), and [Credit Notes](apis/accounting/reference/credit-notes)
- Added Locations and Departments support for [QuickBooks](connectors/quickbooks)

## v10.20.5 - (2025-08-12)

### ATS API

- Added `salutation`, `social_security_number`, `gender`, `type` fields to [Applicants](apis/ats/reference/applicants) schema

## v10.20.4 - (2025-08-11)

### HRIS API

- Fixed mapping for phone number in [AFAS](connectors/afas)
- Fixed enum mapping for leaving reasons in [Humaans-io](connectors/humaans-io)

## v10.20.3 - (2025-08-11)

### Ats API

- Added Job status enum mapping for [bullhorn-ats](connectors/bullhorn-ats)

### Accounting API

- Added `approved_by`, `amortization_type`, `tax_method`, `template_id` and `attachments` support to [Bills](apis/accounting/reference/bills)
- Added `retention_amount`, `payment_amount`, `shipping_id`, `memo`, `prepaid`, `tax_applicable_on`, `tax_recoverability`, `tax_method` and `worktags` support to [Bills](apis/accounting/reference/bills) line items
- Added `worktags` and removed `budget` and `project_id` support in [Purchase Orders](apis/accounting/reference/purchase-orders) line items

### File Storage API

- Added native webhook events for [OneDrive](connectors/onedrive)

### Webhook API

- New webhook event `file-storage.drive.updated` is now available to subscribe to.

## v10.20.2 - (2025-08-01)

### Accounting API

- Fixed `account` field in `Payments` in [Sage Business Cloud](connectors/sage-business-cloud-accounting)

### File Storage API

- Added native webhook events for [Sharepoint](connectors/sharepoint)

## v10.20.1 - (2025-07-25)

### Ecommerce API

- Added `name`, `created_since`, `updated_since` filters to [Products](apis/ecommerce/reference/products)

## v10.20.0 - (2025-07-24)

### Accounting API

- Added [Tracking Categories](apis/accounting/reference/tracking-categories) support to [Microsoft Dynamics 365 Business Central](connectors/microsoft-dynamics-365-business-central)

## v10.19.1 - (2025-07-24)

### Accounting API

- Added `billing_address`, `terms`, `tax_method`, `issued_method`, and `issued_email` support to [Purchase Orders](apis/accounting/reference/purchase-orders)
- Added `shipping_id`, `memo`, `tax_applicable_on`, `tax_recoverability`, `tax_method`, `budget` and `project_id` support to [Purchase Orders](apis/accounting/reference/purchase-orders) line items

## v10.19.0 - (2025-07-23)

### Accounting API

- Added [Quotes](apis/accounting/reference/quotes).

### Accounting API

- Added `supplier_id` filter to [Payment Events](apis/accounting/reference/payment-events)

## v10.18.5 - (2025-07-23)

### Accounting API

- Added `supplier_id` filter to [Payment Events](apis/accounting/reference/payment-events)

## v10.18.4 - (2025-07-22)

### Accounting API

- Added `notes` and `amortization_type` support to [Purchase Orders](apis/accounting/reference/purchase-orders)
- Added `subsidiary_id` and `prepaid` support to [Purchase Orders](apis/accounting/reference/purchase-orders) line items
- Added `subsidiary_id` and `purchase_order` support to [Bills](apis/accounting/reference/bills) line items

## v10.18.3 - (2025-07-18)

- Added `rebilling` field to [Bills](apis/accounting/reference/bills) and [Expenses](apis/accounting/reference/expenses)

## v10.18.2 - (2025-07-09)

### Accounting API

- Added `type` field and filter to [Categories](apis/accounting/reference/categories)

## v10.18.1 - (2025-06-27)

### Accounting API

- Added `country` field to bank_account and `terms` field to [Suppliers](apis/accounting/reference/suppliers) schema

### HRIS API

- Added new [Fourth](connectors/fourth) connector (beta) with support for [Employees](apis/hris/reference/employees)

## v10.18.0 - (2025-06-17)

### Accounting API

- Added [Categories](apis/accounting/reference/categories) resource
- Added `categories` coverage to [Workday](connectors/workday)

## v10.17.2 - (2025-05-29)

### Accounting API

- Added `status` field to [Journal Entry](apis/accounting/reference/journal-entries)
- Added support to update Journal Entry in [Xero](connectors/xero)

## v10.17.1 - (2025-05-27)

### CRM API

- Added [Custom Object Schemas](apis/crm/reference/custom-object-schemas) schema.
- Added [Custom Objects](apis/crm/reference/custom-objects) schema.
- Added `custom-object-schemas` and `custom-objects` coverage to [Salesforce](connectors/salesforce)

## v10.17.0 - (2025-05-26)

- Added new [bol.com](connectors/bol-com) connector with orders API

## v10.16.9 - (2025-05-26)

### Accounting API

- Added write support for Invoices and Purchase orders for [Workday](connectors/workday)

## v10.16.8 - (2025-05-23)

### ECOMMERCE API

- Added `refunds` to [Ecommerce Orders](apis/ecommerce/reference/ecommerce-orders)

## v10.16.7 - (2025-05-15)

### ACCOUNTING API

- Added `invoice_id` propertie to shared Payments Filters schema
- Added `payment_allocations` to [Freshbooks](connectors/freshbooks)
- Added `payment_allocations` to [Zoho Books](connectors/zoho-books)

## v10.16.6 - (2025-05-15)

### ACCOUNTING API

- Added `subsidiary_id` to Purchase Orders in [Netsuite](connectors/netsuite)

## v10.16.5 - (2025-05-02)

### ACCOUNTING API

- Added `supplier_id` and `updated_since` filter to Purchase Orders in [Workday](connectors/workday)
- Added `updated_since` filter to Suppliers in [Workday](connectors/workday)
- Added `updated_since` filter to Bills in [Workday](connectors/workday)

## v10.16.4 - (2025-04-23)

### CRM API

- Added `notes`, `opportunities` and `companies` coverage to [Freshsales](connectors/freshsales)

## v10.16.3 - (2025-04-22)

### CRM API

- Added `notes` coverage to [Odoo](connectors/odoo)
- Added `activity_id` field to shared Opportunities schema

## v10.16.2 - (2025-04-18)

### Webhooks

- Ensure all headers are properly defined in all events

## v10.16.1 - (2025-04-17)

### Webhooks

- Outgoing webhooks now include a `x-apideck-signature` for you to verify the authenticity of the event. Read more about [this feature here](https://developers.apideck.com/guides/webhook-signature-verification).

## v10.16.0 - (2025-04-15)

### Accounting API

- Added [Workday](connectors/workday) connector for Accounting API

## v10.15.2 - (2025-04-11)

### Accounting API

- Added `payment_allocations` field to [Accounting](apis/accounting) connectors.

## v10.15.1 - (2025-04-11)

### CRM API

- Added new [Odoo](connectors/odoo) connector for the CRM API

## v10.15.0 - (2025-04-10)

### Accounting API

- Added virtual webhook support for [Netsuite](connectors/netsuite)

## v10.14.1 - (2025-04-02)

### Accounting API

- Added new [MYOB Acumatica](connectors/myob-acumatica) connector for the Accounting API

## v10.14.0 - (2025-03-28)

### CRM API

- Added [Attio](connectors/attio) connector for the CRM API
- Added [Webhooks](apis/crm/reference/webhooks) support for [Attio](connectors/attio) connector in the CRM API

## v10.12.4 - (2025-03-20)

### HRIS API

- Added new [Acerta](connectors/acerta) connector for the HRIS API

## v10.13.0 - (2025-03-17)

### Accounting API

- Added `time-off-requests` coverage to [People-hr](connectors/people-hr)
- Added `time-off-requests` coverage to [Employment Hero](connectors/employmenthero)

## v10.12.3 - (2025-03-11)

### Accounting API

- Added new filter for `supplier_id` to [Customers](apis/accounting/reference/customers)

## v10.12.2 - (2025-03-11)

### Accounting API

- Addded `cost_of_goods_sold`, `other_income`, `other_expenses`, `uncategorized_categories` support to [Profit And Loss](apis/accounting/reference/profit-and-loss)

## v10.12.1 - (2025-03-07)

### Accounting API

- Added `expenses` support for [Netsuite](connectors/netsuite)

## v10.12.0 - (2025-03-04)

### ATS API

- Added new [Bullhorn](connectors/bullhorn-ats) connector for the ATS API

## v10.11.5 - (2025-02-17)

### File Storage API

- Added `raw` parameter to [Files Search](apis/file-storage/reference/files)

## v10.11.4 - (2025-02-14)

### Accounting API

- Added credit-note webhooks support for [Quickbooks](connectors/quickbooks)

## v10.11.3 - (2025-02-11)

### Ecommerce API

- Added new [Etsy](connectors/etsy) connector

## v10.11.2 - (2025-01-30)

### CRM API

- Added gotchas for [Planhat connector](connectors/planhat)

## v10.11.1 - (2025-01-30)

### HRIS API

- Added `companies` coverage to [BambooHR](connectors/bamboohr)

## v10.11.0 - (2025-01-25)

### Ecommerce API

- Added new webhook events for [Ecommerce](apis/ecommerce/reference/webhook-events)
- Added native webhook support for [Shopify](connectors/shopify) which api_managed (both delete and creation).

### CRM API

- Added new [Planhat](connectors/planhat) connector (beta) with support for [Companies](apis/crm/reference/companies), [Contacts](apis/crm/reference/contacts), [Opportunities](apis/crm/reference/opportunities), [Notes](apis/crm/reference/notes), [Users](apis/crm/reference/users) and [Activities](apis/crm/reference/activities)

## v10.10.1 - (2025-01-23)

### Accounting API

- Added `sort` parameter to [Invoice Items](apis/accounting/reference/invoice-items)

## v10.10.0 - (2025-01-16)

- Added `Users` resource to [Microsoft Dynamics CRM](connectors/microsoft-dynamics).

## v10.9.1 - (2025-01-13)

- Added `custom_fields` to [Journal Entry](apis/accounting/reference/journal-entries)

## v10.9.0 - (2024-12-11)

## Accounting API

- Added [Aged Creditors](apis/accounting/reference/aged-creditors) schema.
- Added [Aged Debtors](apis/accounting/reference/aged-debtors) schema.

## v10.8.3 - (2024-12-05)

### Accounting API

- Added `subsidiaries` field to [Tax Rates](apis/accounting/reference/tax-rates) schema.
- Added `subsidiaries` field to [Tracking Categories](apis/accounting/reference/tracking-categories) schema.
- Added `subsidiary_id` field to [Suppliers](apis/accounting/reference/suppliers) schema.

## v10.8.2 - (2024-12-05)

### Accounting API

- Added `payment_type` field to [Expenses](apis/accounting/reference/expenses) schema.

## v10.8.1 - (2024-11-12)

### HRIS API

- Added `status` field to jobs for [Employee](apis/hris/reference/employees) schema.

## v10.8.0 - (2024-10-30)

### Vault API

- Added `createCallbackState` endpoint to [Create Callback State](/apis/vault/reference#operation/createCallbackState) to create a short-lived state for callback requests.

## v10.7.7 - (2024-10-22)

### Accounting API

- Added new field `subsidiaries` to Ledger Accounts, including support for [Netsuite](connectors/netsuite) and [Sage Intacct](connectors/sage-intacct) connectors.

## v10.7.6 - (2024-09-26)

### Vault API

- Added `/vault/connections/:unified_api/:service_id/:resource/custom-mappings` endpoint to retrieve all custom mappings for a connection.
- Added `/vault/custom-mappings/:unified_api/:service_id` endpoint to retrieve all custom mappings for a service.

## v10.7.5 - (2024-09-24)

### Lead API

- Removed min length for the field `name` on Unify Lead

### HRIS API

- Early-access release of the [Keka](connectors/keka) connector with support for the Employee resource

## v10.7.4 - (2024-09-23)

### Accounting API

- Added `number` filter to [Invoices](apis/accounting/reference/invoices)
- Added `number` filter support for [Quickbooks](connectors/quickbooks), [Xero](connectors/xero), [MYOB](apis/accounting/myob), [Zoho-Books](apis/accounting/zoho-books) and [FreshBooks](apis/accounting/freshbooks) connectors.

## v10.7.3 - (2024-09-17)

### Accounting API

- Added [Expenses](apis/accounting/reference/expenses) schema.
- Added [Expenses](apis/accounting/reference/expenses) support for [Quickbooks](connectors/quickbooks) and [Xero](connectors/xero) connector.

## v10.7.2 - (2024-09-03)

### Accounting API

- Added [Bill Payments](apis/accounting/reference/bill-payments) schema.
- Added [Bill Payments](apis/accounting/reference/bill-payments) support for [Quickbooks](connectors/quickbooks) connector.

## v10.7.1 - (2024-08-28)

### CRM API

- Added type filter in [Activities](apis/crm/reference/activities)
- Added `owner_name` to [Leads](apis/crm/reference/leads) schema.

### HRIS API

- Added pass_through property to HRIS API.
- Added `id` as optional field in [Employee](apis/hris/reference/employees) schema.

### Accounting API

- Added accounting_period in [Bill](apis/accounting/reference/bills) and [Journal Entry](apis/accounting/reference/journal-entries) schema.
- Added `line_number` to Invoice Line Items and Journal Entry Line Items.
- Added supplier_id filter to [Purchase Orders](apis/accounting/reference/purchase-orders).
- Added code in [Tracking Categories](apis/accounting/reference/tracking-categories) schema.

## v10.7.0 - (2024-07-16)

### Accounting API

- Added [Tracking Categories](apis/accounting/reference/tracking-categories) schema.
- Added [Tracking Categories](apis/accounting/reference/tracking-categories) support for [Quickbooks](connectors/quickbooks) connector.

## v10.6.3 - (2024-07-11)

### Vault API

- Added `validate` [Validate Connection State](/apis/vault/reference#operation/validateConnectionState) to validate the state of a connection is set to 'callable'.

## v10.6.2 - (2024-06-25)

### Accounting API

- Updated [Balance Sheet](apis/accounting/reference/balance-sheet) schema.

## v10.6.1 - (2024-06-24)

### Accounting API

- Updated [Balance Sheet](apis/accounting/reference/balance-sheet) schema.

## v10.6.0 - (2024-06-19)

### HRIS and ATS API

- Added support for OAuth 2.0 for [SAP SuccessFactors](connectors/sap-successfactors)

## v10.5.0 - (2024-06-19)

### Unify

- Introduction of the `pass_though` property as part of the [Unified Pass Through](https://developers.apideck.com/guides/pass-through) feature

## v10.4.2 - (2024-05-10)

### Ecommerce API

- Added `updated_since` and `created_since` filter support for [Orders](apis/ecommerce/reference/ecommerce-orders).

### Accounting API

- Added `created_since` filter support for [Invoices](apis/accounting/reference/invoices).

## v10.4.1 - (2024-05-06)

### Accounting API

- Added `opportunity_ids` field to [Contacts](apis/accounting/reference/contacts)
- Updated Balance Sheet schema.

## v10.4.0 - (2024-03-26)

### Accounting API

- Add endpoints for Attachments (all, one, delete, download, upload)
- Add support for attachments to [Quickbooks](connectors/quickbooks)
- Add support for attachments to [Xero](connectors/xero)

## v10.3.6 - (2024-03-07)

### Vault API

- Remove required `refresh_token` when calling [Import Connection](apis/vault/reference#operation/connectionsImport) operation. This allows import of ApiKey based connections as well as those with long lived tokens, or tokens that are obtained via client credentials.

## v10.3.5 - (2024-03-01)

### HRIS

- Employee job `is_manager` field is now supported for [Hibob](connectors/hibob)

## v10.3.4 - (2024-02-26)

### Proxy

- Schema description for Proxy request bodies [`POST`, `PUT`, `PATCH`] extended to allow for `object`, `string` or `array`.

## v10.3.3 - (2024-02-23)

### Vault

- Including the [connectionsToken](apis/vault/reference#operation/connectionsToken) in SDK supported operations.
- Only connections with `auth_type` `oauth2` and `grant_type` `authorization_code` will have the `authorize_url` and `revoke_url` in the response.

## v10.3.2 - (2024-02-21)

### Accounting API

- Added [Microsoft Dynamics Business Central](connectors/microsoft-dynamics-365-business-central) connector
- Added filtering resources by update_since support for [Quickbooks](connectors/quickbooks) connector
- Added `company_id` field to [Bill](apis/accounting/reference/bills), [Credit Note](apis/accounting/reference/credit-notes), [Customer](apis/accounting/reference/customers), [Invoice](apis/accounting/reference/invoices), [Journal Entry](apis/accounting/reference/journal-entries), [Payment](apis/accounting/reference/payments), [Purchase Order](apis/accounting/reference/purchase-orders), [Supplier](apis/accounting/reference/suppliers),

### Ecommerce API

- Added sorting orders support for [Wix](connectors/wix) connector

## v10.3.1 - (2024-02-20)

### Unify

- When a `ConnectorExecutionError` occurs, we attempt to proxy as much detail from downstream as we can. An update to the UnauthorizedError Schema now correctly reflects that the downstream error can be provided as a string OR an object.

## v10.3.0 - (2024-01-31)

### Accounting API

- Added all, one, create, update and delete Departments and Locations endpoint
- Release Departments and Locations endpoint for [Netsuite](connectors/netsuite)

## v10.2.2 - (2024-01-19)

### Accounting API

- Added create, update and delete Subsidiaries endpoint
- Release Subsidiaries endpoint for [Netsuite](connectors/netsuite)

## v10.2.1 - (2024-01-18)

### Proxy API

- Added 2 new `static IPs`

## v10.2.0 - (2024-01-05)

### Accounting API

- Added get and list Subsidiaries endpoint
- Release Subsidiaries endpoint for [Sage Intacct](connectors/sage-intacct)

### HRIS API

- Added of the [Kenjo](connectors/kenjo) connector as early-access
- Added of the [Sesame HR](connectors/kenjo) connector as early-access
- Added of the [Cezanne HR](connectors/cezannehr) connector as early-access
- Improved mapping manager for employee for [AFAS](connectors/afas)

- Added and improved of the mapping for departments for integrations: [AFAS](connectors/afas), [AlexisHR](connectors/alexishr), [BambooHR](connectors/bamboohr), [Breathe HR](connectors/breathehr), [Deel](connectors/deel), [Loket](connectors/loket-nl), [Lucca HR](connectors/lucca-hr), Rippling, [NMBRS](connectors/nmbrs), [Officient](connectors/officient-io),

### Issue tracking

- Added [Shortcut](connectors/shortcut) as an auth-only connector

### CRM API

- Updated filtering & sorting for Activities for [Salesforce](connectors/salesforce)
- Updated filtering & sorting for Opportunities for [Salesforce](connectors/salesforce)
- Added filtering for Activities for [Pipedrive](connectors/pipedrive)

### Ecommerce API

- Added [Amazon Seller Central](connectors/amazon-seller-central) with resources: orders, products

## v10.1.3 - (2023-12-18)

### HRIS API

- Release of the [Holded](connectors/holded) connector with support for the Employee resources
- Added manager info for an employee for [AFAS](connectors/afas)
- Improved employee mapping for [BambooHR](connectors/bamboohr)
- Improved employee mapping for [NMBRS](connectors/nmbrs)

### Issue tracking

- Added [Basecamp](connectors/basecamp) as an auth-only connector

### Connector API

- Fix [Connector Resource](apis/connector/reference#operation/connectorResourcesOne) to describe supported_properties as circular reference

## v10.1.2 - (2023-12-12)

### Accounting API

- Improved the write Journal Entry mapping for [Netsuite](connectors/netsuite)
- Added `company_id` to the Journal Entry model
- Added the option to enter Sender ID & Password in Vault for [Sage Intacct](connectors/sage-intacct)

### CRM API

- Added additional filtering for Contacts for [Microsoft Dynamics CRM](connectors/microsoft-dynamics)
- Added mapping for reading/writing Notes for [Zoho CRM](connectors/zoho-crm)
- Added mapping for Users for [Zoho CRM](connectors/zoho-crm)
- Added mapping for Users for [Pipedrive](connectors/pipedrive)
- Added filtering for Contacts for [Pipedrive](connectors/pipedrive)

## v10.1.1 - (2023-12-06)

### HRIS API

- Overall improvements of the coverage for department properties for integrations: Gusto, [Cascade HR](connectors/cascade-hr)

### CRM API

- Added sorting capabilities for the Unify Activities
- Added filtering by `company_id`, `owner_id`, `contact_id` for the Unify resource Activity
- Added filtering by `owner_id`, `primary_contact_id` for the Unify resource Opportunity
- Added sorting & filtering for Opportunities and Activities for [Microsoft Dynamics CRM](connectors/microsoft-dynamics)
- Added mapping for reading/writing Notes for [Microsoft Dynamics CRM](connectors/microsoft-dynamics)
- Added mapping for reading/writing Notes for [Close](connectors/close)
- Removed minLength for a Unify Contact

### Accounting API

- Added the option to write Journal Entries for [Netsuite](connectors/netsuite)
- Added the option to write Journal Entries for [Sage Intacct](connectors/sage-intacct)
- Improved the [Xero](connectors/xero) mapping for Bills

## v10.1.0 - (2023-12-04)

### Ecommerce API

- Added `customer_id` filter to E-Commerce: [Orders](apis/ecommerce/reference/orders)

### HRIS API

- Improved employee mapping & pagination for [UKG Pro](connectors/ukg-pro)
- Deprecated API key authentication & "people" endpoint for [Hibob](connectors/hibob) in favor a new faster "people/search" endpoint and Service User authentication.
- Improved employee mapping for [Hibob](connectors/hibob)
- Extended the employee mapping for [Ceridian Dayforce](connectors/ceridian-dayforce)
- Overall improvements of the coverage for employee properties for integrations: [Officient](connectors/officient-io), [Namely](connectors/namely), [Paychex](connectors/paychex), [PayFit](connectors/payfit), [Ceridian Dayforce](connectors/ceridian-dayforce), [Cegid talentsoft](connectors/cegid-talentsoft), [Employment Hero](connectors/employmenthero)
- Employee model `leaving_reason` can be null

### Accounting API

- Added write support for Journal Entries for [Exact Online](connectors/exact-online)
- Added filtering & sorting options for [Netsuite](connectors/netsuite)

### Proxy API

- Added automatic HMAC authentication for [Netsuite](connectors/netsuite)

### Ecommerce API

- Added orders filter by customer_id on [Shopify](connectors/shopify), [Picqer](connectors/picqer), [Shopware](connectors/shopware), [BigCommerce](connectors/bigcommerce), [Prestashop](connectors/prestashop), [Magento](connectors/woocommerce)

### ATS API

- Added support for writing Job applications for [Teamtailor](connectors/teamtailor)

### CRM API

- Added [Attio](connectors/attio) as auth-only integration

## v10.0.1 - (2023-10-31)

### Accounting API

- remove `custom_mappings` from `InvoiceLineItem` as only belongs on root of resources

### HRIS API

- Release of the [Charlie HR](connectors/charliehr) connector with support for the resources: Employee, Department, Time-off
- The [Humaans](connectors/humaans-io) includes inactive employees by default.
- Overall improvements of the coverage for employee properties for integrations: [Google Workspace](connectors/google-workspace), [Lucca HR](connectors/lucca-hr), [Rippling](connectors/rippling) ,[SD Worx](connectors/sdworx), [ADP run](connectors/adp-run), [ADP Workforce Now](connectors/adp-workforce-now), [Breathe HR](connectors/breathehr), [Deel](connectors/deel), Freshteam, [Loket](connectors/loket-nl), [Paylocity](connectors/paylocity), [NMBRS](connectors/nmbrs), [Sage HR](connectors/sage-hr), Zenefits

### Filestorage API

- Improved the filtering for [Dropbox](connectors/dropbox)
- Reviewed the for [OneDrive](connectors/onedrive) & [Sharepoint](connectors/sharepoint) connectors

## v10.0.0 - (2023-10-24)

### Unify

- Introduction of the `custom_mappings` property as part of the Custom Mapping field feature

## v9.9.3 - (2023-10-23)

### Accounting API

- Extended [Journal Entries](https://developers.apideck.com/apis/accounting/reference/journal-entries) with customer.

### HRIS API

- Release of the [CatalystOne](connectors/catalystone) connector with support for the resources: Employee, Department
- Improvement of the employment status for [People HR](connectors/people-hr)
- Extended [Rippling](connectors/rippling) mapping with custom_fields and company information
- Added custom_fields mapping for [Lucca HR](connectors/lucca-hr)
- Added custom_fields mapping for [Google Workspace](connectors/google-workspace)

### File Storage API

- Fix for the search operation for the [Dropbox](connectors/dropbox) connector

## v9.9.2 - (2023-09-29)

### HRIS API

- Corrected employees model for GetEmployeesResponse, which impacted the SDKs

## v9.9.1 - (2023-09-25)

### HRIS API

- Added a new property `ethnicity` to the [Employee](apis/hris/reference/employees) resource

- Added jobs fields mappings for [SD Worx](connectors/sdworx)
- Added support for custom fields for [Sage HR](connectors/sage-hr)
- Improved pagination for [UKG Pro](connectors/ukg-pro)
- Extended [Cascade HR](connectors/cascade-hr) mapping with middle_name, preferred_name, initials, marital_status, division, department, team, company, employment_role, manager, jobs, compensations information
- Extended [AlexisHR](connectors/alexishr) mapping with initials, company_name, pronouns, custom_fields, compensation information
- Extended [Humaans](connectors/humaans-io) mapping with display_name, initials, department, team, manager, ssn, pronouns, languages, photo_url, jobs, custom_fields, compensation information
- Added custom_fields mapping for [SAP Successfactors](connectors/sap-successfactors)
- Added custom_fields mapping for [Okta](connectors/okta)
- Added departments resource mapping for [SAP Successfactors](connectors/sap-successfactors)
- Added departments resource mapping for [Azure AD](connectors/azure-active-directory)
- Added departments resource mapping for [Humaans](connectors/humaans-io)
- Added departments resource mapping for [Google Workspace](connectors/google-workspace)

- Mapped the ethnicity field for the connectors that support it: [ADP run](connectors/adp-run), [ADP Workforce Now](connectors/adp-workforce-now), [BambooHR](connectors/bamboohr), [Breathe HR](connectors/breathehr), [Cascade HR](connectors/cascade-hr), [Ceridian Dayforce](connectors/ceridian-dayforce), [Hibob](connectors/hibob), [Justworks](connectors/justworks), [Namely](connectors/namely), [Paychex](connectors/paychex), [Trinet](connectors/trinet), [UKG Pro](connectors/ukg-pro), [Workday](connectors/workday)

### Accounting API

- Added option to write journal entries and improved pagination for journal entries for [Xero](connectors/xero)
- Improved bills, tax rate, company & suppliers mapping for [Quickbooks](connectors/quickbooks)
- Improved bill_number mapping for [Sage Business Cloud](connectors/sage-business-cloud-accounting)
- Improved bill_number mapping for [Sage Intacct](connectors/sage-intacct)
- Added the option to create and update invoices for [Sage Business Cloud](connectors/sage-business-cloud-accounting)

### CRM API

- Added filter contacts by Company ID for [Salesforce](connectors/salesforce)
- Improved custom fields logic for companies, contacts/leads for [Hubspot](connectors/hubspot)
- Improved address mapping for companies for [Pipedrive](connectors/pipedrive)

### ATS API

- Added custom job board URL setting for [Greenhouse](connectors/greenhouse)

### Issue tracking API

- Added [Zendesk](connectors/zendesk) as auth-only integration
- Added [Linear](connectors/linear) as auth-only integration
- Added [ClickUp](connectors/clickup) as auth-only integration
- Added [Asana](connectors/asana) as auth-only integration
- Added [Intercom](connectors/intercom) as auth-only integration
- Added [Monday](connectors/monday) as auth-only integration

## v9.9.0 - (2023-08-21)

### HRIS API

- Release of the [Paycheck](/apis/hris/paychex) connector with support for the resources: Employee, Department, Company
- Early-access release of the Silae connector with support for the Employee resource
- Early-access release of the [Cegid talentsoft](connectors/cegid-talentsoft) connector with support for the Employee resource
- Early-access release of the [Justworks](connectors/justworks) connector with support for the Employee resource
- Early-access release of the [Trinet](connectors/trinet) connector with support for the Employee resource

- Enhanced additional employee resource properties with null support
- Improved employee_status logic for [Personio](connectors/personio)
- Improved country field mapping for [SD Worx](connectors/sdworx)
- Extended mapping of [Workday](connectors/workday) with custom fields and locations
- Added employee_status mapping for [Paylocity](connectors/paylocity)
- Added custom field support for [Sage HR](connectors/sage-hr)

### Issue Tracking API

- Improved handling of null values for the Issue Tracking API

### CRM API

- Improved handling of null values for the Issue Tracking API

### File Storage API

- Improved calculation of the downloadable detection
- Improved handling of null values for the File Storage API

### E-commerce API

- Improved handling of null values for the Ecommerce API

### ATS API

- Added the job description field to the [Job](apis/ats/reference/jobs) resource for [Greenhouse](connectors/greenhouse)

### Accounting API

- Added category tracking support and improved the supplier mapping for [Quickbooks](connectors/quickbooks)

## v9.8.1 - (2023-08-02)

### ACCOUNTING API

- Released [Netsuite](connectors/netsuite) with additional resources: Invoices, Customers, Payments, Suppliers, Journal Entries, Ledger Accounts, Bills, Products, Credit notes, Purchase Orders

### HRIS API

- Released [People HR](connectors/people-hr) connector with support for Employees
- Released [Deel](connectors/deel) connector with support for Employees
- Released [Employment Hero](connectors/employmenthero) connector with support for Employees
- Overall improvements of the coverage for employee properties for integrations: ADP Run, ADP Workforce Now, Afas, Alexis HR, BambooHr, BeatheHr, Cascade HR, Ceridian Dayforce, Deel, Employment hero, Factorial HR, Freshteam, Google Workspace, Gusto, Hibob, Humaans, Lokket, Lucca HR, Namely, Nmbrs, Officient, Payfit, Paylocity, People-hr, Personio, Rippling, Sage-hr, Sap-successfactors, Sapling, SD Worx, UKG Pro, Workday, Zenefits, Zoho-people

- Extended employee resource properties with nullable
- Improved employees [SAP SuccessFactors](connectors/sap-successfactors) mapping
- Enhanced employees [Workday](connectors/workday) mapping
- Performance & employee mapping improvements + updated the connection guide for [HiBob](connectors/hibob)
- Introduced write (create,update, delete) support for [HiBob](connectors/hibob)
- Extended [Breathe HR](connectors/breathehr) mapping for employees
- Implemented native webhook events for [Okta](connectors/okta)

### Ecommmerce API

- Changed the authentication for [Shopify](connectors/shopify) from OAuth to API key

### CRM

- Improved updating leads & contacts for [Salesforce](connectors/salesforce)

## v9.8.0 - (2023-07-19)

### File Storage API

- Added [Export File](apis/file-storage/reference#operation/filesExport) endpoint. This endpoint lets you convert files into other formats and download them. Handy for working with Google Docs, Slides, and Sheets. Right now, it's only supported for Google Drive.

## v9.7.6 - (2023-07-10)

- Add `bank_accounts` support to the [Employee](apis/hris/reference/employees) resource.

## v9.7.5 - (2023-07-05)

- Add the `payment_frequency` field on the [Employee](apis/hris/reference/employees) compensations resource.

## v9.7.4 - (2023-06-06)

- Adding properties object to PassThroughQuery as it is required for OpenAPI Generator.

## v9.7.3 - (2023-06-06)

### Vault API

- New webhook event `vault.connection.revoked` is now available to subscribe to. Event is broadcast when a call to revoke an access token down stream is successful.

## v9.7.2 - (2023-06-05)

- Fix webhook schema object names to align across APIs

## v9.7.1 - (2023-06-03)

### ACCOUNTING API

- Added `status` filter to [Quickbooks](connectors/quickbooks).

## v9.7.0 - (2023-05-31)

### Accounting API

### Resources

- [Purchase Orders](apis/accounting/reference/purchase-orders)

### Connectors

- Added new [Procountor](connectors/procountor-fi) connector
- Added new [Netvisor](connectors/visma-netvisor) connector
- Updated [Quickbooks](connectors/quickbooks) connector with Purchase Order support
- Updated [Xero](connectors/xero) connector with Purchase Order support

### ATS API

### Connectors

- Updated [Lever](connectors/lever) connector
- Updated [Teamtailor](connectors/teamtailor) connector
- Updated [Workable](connectors/workable) connector
- Updated [Greenhouse](connectors/greenhouse) connector
- Updated [Workday](connectors/workday) connector
- Updated [SAP-Successfactors](connectors/sap-successfactors) connector
- Updated Freshteam connector
- Updated [Sage HR](connectors/sage-hr) connector
- Updated [Recruitee](connectors/recruitee) connector

## v9.6.0 - (2023-05-25)

### HRIS API

- Add the `probation_period` field on the [Employee](apis/hris/reference/employees) resource.

## v9.5.0 - (2023-05-15)

### Accounting API

- Added new connectors for [Kashflow](connectors/kashflow) and [Clearbooks](connectors/clearbooks-uk)
- Updated [Exact Online](connectors/exact-online) connector

### HRIS API

- Added [Employee Terminated](/apis/hris/reference#operation/employeeTerminated) event.

## v9.4.0 - (2023-05-09)

### ATS API

- Added [Create Applicant](/apis/ats/reference#operation/applicantsCreate) and added [Delete Applicant](/apis/ats/reference#operation/applicantsUpdate)

## v9.3.1 - (2023-05-07)

### ATS API

- Added `job_id` filter to [Teamtailor](connectors/teamtailor).

## v9.3.0 - (2023-04-18)

### Vault API

- Added new `invalid` state and new `validation_support` field on [Connections](apis/vault/reference/connections) to support connection validation.
- Added `prefix` and `suffix` to `form_fields` on [Connections](apis/vault/reference/connections)

## v9.2.0 - (2023-04-17)

### HRIS API

- Deprecate the `department` field in favor of the dedicated `department_id` and `department_name` field on the [Employee](apis/hris/reference/employees) resource.

## v9.1.5 - (2023-04-17)

### HRIS API

- Improved Sage-HR mapping

### Unify

- Updated Unify specs by referencing the PassThrough query parameter required for the Unify SDKs

## v9.1.4 - (2023-04-14)

### Accounting API

- added optional `payment_method_id` to [Payments](apis/accounting/reference/payments) resource.
- added `taxable` to [InvoiceItems](apis/accounting/reference/invoice-items) resource.

## v9.1.3 - (2023-04-13)

- Unify shared field representing `currency` enum extended to include `ETH`

## v9.1.2 - (2023-03-24)

### Accounting API

- pass_through parameter is now available on all list endpoints.
- added `terms` to [Credit Notes](apis/accounting/reference/credit-notes) resource.
- added `rate` to [Tax Rates](apis/accounting/reference/tax-rates) resource.

## v9.1.1 - (2023-03-13)

### Accounting API

- Added `discount_amount` to [Invoices](apis/accounting/reference/invoices) resource and it's Line Items.

## v9.1.0 - (2023-02-28)

- Added `List Tags` endpoint to [Issue Tracking API](apis/issue-tracking/reference).

## v9.0.0 - (2023-02-24)

### Connector API

- Removed `resource` property in `supported_events` of a [Connector](https://developers.apideck.com/apis/connector/reference).
- Added `resources` and `entity_type` property in `supported_events` of a [Connector](https://developers.apideck.com/apis/connector/reference).

## v8.93.0 - (2023-02-23)

### Issue Tracking API

Added the [Issue Tracking API](apis/issue-tracking/reference).

### Resources

- [Tickets](apis/issue-tracking/reference/tickets)
- [Collections](apis/issue-tracking/reference/collections)
- [Users](apis/issue-tracking/reference/users)
- [Comments](apis/issue-tracking/reference/comments)

### Webhooks

- [Webhook Events](apis/issue-tracking/reference/webhook-events)

### Connectors

- [GitLab](connectors/gitlab)
- [GitHub](connectors/github)
- [Jira](connectors/jira)

## v8.92.0 - (2023-02-22)

### File Storage API

- Added [Rename or move File](apis/file-storage/reference#operation/filesUpdate).

## v8.91.1 - (2023-02-22)

### Ecommerce API

- [Product](apis/ecommerce/reference/product) `inventory` property is now a string instead of number.

### Connectors

- [Magento](connectors/magento)

## v8.91.0 - (2023-02-15)

- Added `parent` and `project` fields to the [Customer](apis/accounting/reference/customer) schema on Accounting.

## v8.90.0 - (2023-02-15)

### Ecommerce API

Added the [Ecommerce API](apis/ecommerce/reference).

### Resources

- [Orders](apis/ecommerce/reference/orders)
- [Customers](apis/ecommerce/reference/customers)
- [Products](apis/ecommerce/reference/products)
- [Store](apis/ecommerce/reference/stores)

### Connectors

- [BigCommerce](connectors/bigcommerce)
- [Lightspeed](connectors/lightspeed)
- [Picqer](connectors/picqer)
- [Shopify](connectors/shopify)
- [Shopware](connectors/shopware)
- [Wix](connectors/wix)
- [Magento](connectors/woocommerce)
- [Prestashop](connectors/prestashop)

## v8.89.0 - (2023-02-07)

### Accounting API

- Added the [Journal Entries](apis/accounting/reference/journal-entries) resource.

## v8.88.0 - (2023-02-07)

### CRM API

- Added the [Users](apis/crm/reference/users) resource to [HubSpot](connectors/hubspot).

## v8.87.0 - (2023-01-24)

### CRM API

- Added `filter[updated_since]` to [Activities](apis/crm/reference/activities)

## v8.86.0 - (2023-01-11)

### Vault API

- Added [Create Consumer](/apis/vault/reference#operation/consumersCreate)
- Added [Update Consumer](/apis/vault/reference#operation/consumersUpdate)
- Added [Delete Consumer](/apis/vault/reference#operation/consumersDelete)

## v8.85.1 - (2022-12-19)

### Webhooks API

- Added `disabled_reason` to [Webhook](apis/webhooks/reference/webhooks) to reflect when a webhook has been automatically disabled.

## v8.85.0 - (2022-11-15)

### Connector API

- Added `free_trial_available`, `signup_url` and `webhook_support` to [Connector](apis/connector/reference/connectors)

### CRM API

- Added `company_id` filter to [Opportunities](apis/crm/reference/opportunities)

## v8.84.0 - (2022-11-12)

### ATS API

- Added [Jobs](apis/ats/reference/jobs) and [Applicants](apis/ats/reference/applicants) resource to [SAP SuccessFactors](connectors/sap-successfactors).
- Added `created_by` and `updated_by` fields to the Applicant schema.

## v8.83.0 - (2022-11-10)

- Added [Mollie](/connectors/mollie) and [monday.com](/connectors/monday) auth-only connector

## v8.82.0 - (2022-11-09)

- Added [Calendly](/connectors/calendly) and [Google Contacts](/connectors/google-contacts) auth-only connector

## v8.81.0 - (2022-11-09)

### HRIS API

- Added [Time Off Requests](apis/hris/reference/time-off-requests) resource to [ADP Workforce Now](connectors/adp-workforce-now).
- Added [Time Off Requests](apis/hris/reference/time-off-requests) resource to [BambooHR](connectors/bamboohr).
- Added [Time Off Requests](apis/hris/reference/time-off-requests) resource to [Personio](connectors/personio).
- Added [Time Off Requests](apis/hris/reference/time-off-requests) resource to [Sage Hr](connectors/sage-hr).
- Added [Time Off Requests](apis/hris/reference/time-off-requests) resource to [SAP SuccessFactors](connectors/sap-successfactors).
- Added [Time Off Requests](apis/hris/reference/time-off-requests) resource to [Workday](connectors/workday).

### ATS API

- Added `job_id` filter to [Recruitee](connectors/recruitee).

## v8.80.0 - (2022-11-07)

### ATS API

- Added `jobs` resource to [Greenhouse](connectors/greenhouse).

## v8.79.0 - (2022-11-07)

### Procurement API

- Added [Portt](/connectors/portt) auth-only connector

### Expense management API

- Moved the [Web Expenses](/connectors/webexpenses) auth-only settings to connection level

### Connector API

- Added `custom_scopes` to [Connector](apis/connector/reference/connectors)

## v8.78.0 - (2022-11-07)

- Added webhooksResolve operation to the Webhooks API to provide a shorter route.

## v8.77.0 - (2022-11-03)

- Updated Orders [Clover](apis/pos) on POS with additional modifier fields on line items.

## v8.76.0 - (2022-10-31)

- Added Connection Hooks
- Added support cor Connection based Webhooks
- Added Connection webhook support [FactorialHR](/connectors/factorialhr)

### Vault API

- Added subscriptions prop to [Connections](apis/vault/reference/connections)

## v8.75.0 - (2022-10-28)

### ACCOUNTING API

- Added `credit-notes` resource to [Sage Intacct](/connectors/sage-intacct).
- Added create, update and delete operations to payments resource in [Sage Intacct](/connectors/sage-intacct).
- Added workflows to separate between receivable payments and payable payments in [Sage Intacct](/connectors/sage-intacct).
- Expanded `invoices` resource mapping in [Sage Intacct](/connectors/sage-intacct).
- Expanded fields to `Bill`, `BillLineItem`, `CreditNote`, `InvoiceLineItem` and `Payment` schemas.
- Updated workflow client to support `unified_metadata`.

## v8.74.0 - (2022-10-27)

### Connector API

- Added `downstream_unsupported_operations` to [ConnectorResource](apis/connector/reference/connector-resource)
- # Added `unified_apis[].downstream_unsupported_resources` to [Connector](apis/connector/reference/connectors)

## v8.73.0 - (2022-10-27)

- Added [Google Calendar](/connectors/google-calendar) auth-only connector
- Added [Microsoft Outlook Calendar](/connectors/microsoft-outlook-calendar) auth-only connector

## v8.72.1 - (2022-10-24)

### Accounting API

- Updated Ledger accounts, invoice items, payments, suppliers to use [QuickBooks] SyncToken

## v8.72.0 - (2022-10-18)

### Accounting API

- Added `bill`, resource for [Sage Intacct](/connectors/sage-intacct).
- Improved array mappings for xml cases.
- Added new fields to the Bill schema.

## v8.71.0 - (2022-10-17)

### Connector API

- Added `unified_apis[].name` and `unified_apis[].supported_resources` to [Connector](apis/connector/reference/connectors)
- Added `?unified_api` parameter to [ConnectorResource](apis/connector/reference/connector-resources)

## v8.70.2 - (2022-10-14)

### Vault API

- Add `show_sidebar` to settings on [create session](apis/vault/reference/sessions).

## v8.70.1 - (2022-10-13)

### Accounting API

- Added `discount_percentage` to root of [Invoice](apis/accounting/reference/invoices) object. Quickbooks has limited support for LineItem discounts, so this is a workaround to support discounts on invoices.

## v8.70.0 - (2022-10-11)

### HRIS API

- Reworked [Workday](/connectors/workday) auth + mapping to use SOAP API

### Expense management API

- Added [Web Expenses](/connectors/webexpenses) auth-only connector

## v8.69.0 - (2022-10-07)

### HRIS API

- Added [Ceridian Dayforce](connectors/ceridian-dayforce) connector

## v8.68.0 - (2022-10-06)

- Added `create`, `update` and `delete` operations to `credit-notes` resource for [QuickBooks].

## v8.67.1 - (2022-09-30)

### Connector API

- extended connector API to return nested filed level coverage

## v8.67.0 - (2022-09-29)

### Accounting API

- Added `display_id`, `created_by` and `updated_by` fields to the Payment schema.

## v8.66.0 - (2022-09-28)

- Added filter support for employees in [Loket](connectors/loket-nl) connector.
- Added support to filter employees by employee number.
- Added [Lucca HR](connectors/lucca-hr) connector

## v8.65.0 - (2022-09-28)

### HRIS API

- Added [SDWorx](connectors/sdworx) as an auth-only connector.

## v8.64.0 - (2022-09-28)

### Accounting API

- Added [NetSuite](connectors/netsuite) as an auth-only connector.

## v8.63.0 - (2022-09-27)

- Added the Project Management API for auth-only connectors.
- Added [JIRA](connectors/jira) as an auth-only connector.

## v8.62.0 - (2022-09-27)

### HRIS API

- Added Jobs support for [Officient](connectors/officient-io).

## v8.61.0 - (2022-09-26)

### HRIS API

- Added filter support for employees in [ADP Workforce Now](connectors/adp-workforce-now) connector.

## v8.60.0 - (2022-09-23)

### HRIS API

- Added [Time Off Requests](apis/hris/reference/time-off-requests) resource.

## v8.59.0 - (2022-09-22)

### Team Messaging API

- Added [Microsoft Teams](connectors/microsoft-teams) connector

## v8.58.0 - (2022-09-19)

### Connector API

- Added `blind_mapping` to [Connector](apis/connector/reference/connectors)

## v8.57.0 - (2022-09-13)

### HRIS API

- Added [PayFit](connectors/payfit) connector

## v8.56.0 - (2022-09-12)

### HRIS API

- Added [Okta](connectors/okta) connector

## v8.55.0 - (2022-09-12)

### HRIS API

- Added [Alexis HR](connectors/alexishr) connector

## v8.54.0 - (2022-09-12)

### HRIS API

- Added [Microsoft Dynamics HR](connectors/microsoft-dynamics-hr) connector

## v8.53.0 - (2022-09-09)

### HRIS API

- Added [Namely](connectors/namely) connector.

## v8.52.1 - (2022-09-09)

- Generalize example detail for Unprocessable Entity Error to prevent confusing when using the Mock API (sunsetted).

## v8.52.0 - (2022-09-07)

- Added [Paylocity](connectors/paylocity) connector

## v8.51.0 - (2022-09-06)

- Expanded support for `Employees` for the [UKG Pro](connectors/ukg-pro) connector

## v8.50.0 - (2022-09-06)

- Added [Zoho People](connectors/zoho-people) connector

## v8.49.0 - (2022-09-05)

### ACTION REQUIRED

Beta users should note the following breaking changes that may affect existing integrations implementing the `POS` API:

- The schema description for a `bank_account` on the `Payments` object has been defined as `PosBankAccount` to avoid confusion with the `BankAccount` object in other APIs.
- This change is backwards compatible, but we recommend updating your integrations to use the new name if you are using typed definitions.
- **Note:** the properties on the `PosBankAccount` object have not changed. [PosPayments](apis/pos/reference/payments)

## v8.48.0 - (2022-09-05)

- Added [UKG Pro](connectors/ukg-pro) connector

## v8.47.0 - (2022-09-05)

- Added [ADP Workforce Now](connectors/adp-workforce-now) connector
- extended gender enum to include `not-specified`
- Added `tls_support` to [Connector](apis/connector/reference/connectors)

## v8.46.0 - (2022-09-02)

### HRIS API

- Added Zenefits connector

## v8.45.0 - (2022-09-02)

### HRIS API

- Added [Factorial](connectors/factorialhr) connector.

## v8.44.0 - (2022-09-01)

### HRIS API

- Added [Sapling](connectors/sapling) connector

## v8.43.0 - (2022-08-30)

### HRIS API

- Added Freshteam connector

## v8.42.0 - (2022-08-24)

### Accounting API

- Added sorting support to [Invoices](apis/accounting/reference/invoices). To sort results, use the `sort[by]` and `sort[direction]` query parameters. First available `sort[by]` value is `updated_at`. Supported for [Xero](connectors/xero) and [Quickbooks](connectors/quickbooks).

## v8.41.1 - (2022-08-24)

### Accounting API

- Make `invoice_date` and `due_date` nullable on [Invoices](apis/accounting/reference/invoices)

## v8.41.0 - (2022-08-17)

### Accounting API

- Added [Credit Note](apis/accounting/reference/credit-notes) support.
- Added Credit Notes support for [Xero](connectors/xero).
- Added Credit Notes readOnly support for [Quickbooks](connectors/quickbooks).

## v8.40.1 - (2022-08-16)

### Accounting API

- Added `filter[start_date]`, `filter[end_date]` to [Customers](apis/accounting/reference/balance-sheet)

## v8.40.0 - (2022-08-15)

- Added Mock API and SDKs to documentation for all APIs.

## v8.39.1 - (2022-08-10)

### Accounting API

- Added [Bills](apis/accounting/reference/bills)

## v8.39.0 - (2022-08-09)

### Connector API

- Added `supported_list_fields` to [ConnectorResource](apis/connector/reference/connector-resource)

## v8.38.0 - (2022-08-03)

- Added [Drives](apis/file-storage/reference/drives) resource on the File Storage API.
- Added [Drive Groups](apis/file-storage/reference/drive-groups) resource on the File Storage API.

## v8.37.1 - (2022-07-25)

- Mapped `price_amount` property on variations to [Items](apis/pos/reference/items) on the POS API for the Square connector.

## v8.37.0 - (2022-07-20)

- Added `modifier_groups` property to [Items](apis/pos/reference/items) on the POS API.

## v8.36.0 - (2022-07-20)

- Added `status` property to [Company info](apis/accounting/reference/company-info) on the Accounting API and for the [MYOB](connectors/myob) connector.

## v8.35.1 - (2022-07-20)

- Added docs for [QuickBooks](connectors/quickbooks) as supported connector for [Profit And Loss](apis/accounting/reference/profit-and-loss) resource on the Accounting API.

## v8.35.0 - (2022-07-20)

- Added [Profit And Loss](apis/accounting/reference/profit-and-loss) resource on the Accounting API.

## v8.34.0 - (2022-07-06)

- Added [Jobs](apis/hris/reference/employees) on the HRIS API

## v8.33.0 - (2022-07-02)

- Added `deceased_on` and `partner` to [Employee](apis/hris/reference/employees) on the HRIS API.
- Added new resource [EmployeeSchedules](https://developers.apideck.com/apis/hris/reference/employee-schedules) on the HRIS API.

## v8.32.6 - (2022-06-24)

- Fix faulty examples

## v8.32.5 - (2022-06-21)

- Updated Orders and Payments for the Clover connector

## v8.32.4 - (2022-06-16)

- Added `filter[first_name]` and `filter[display_name`] to to [Customers](apis/accounting/reference/customer)
- Added `automated_sales_tax` to [CompanyInfo](apis/accounting/reference/company-info)

## v8.32.3 - (2022-06-15)

- Added `country`, `sales_tax_enabled` and `default_sales_tax` to [CompanyInfo](apis/accounting/reference/company-info)

## v8.32.2 - (2022-06-15)

### Accounting API

- Added `filter[company_name]`, `filter[last_name]`, `filter[email]` to [Customers](apis/accounting/reference/customer)

## v8.32.1 - (2022-06-08)

### [ATS API](apis/ats/reference)

- Extended `department` properties on [Jobs](apis/ats/reference/job)

## v8.32.0 - (2022-06-03)

### [HRIS API](apis/hris/reference)

- Added [Humaans](connectors/humaans-io)

## v8.31.3 - (2022-06-02)

### Accounting API

- Added filter[name] to [InvoiceItems](apis/accounting/reference/invoice-item)

## v8.31.2 - (2022-06-01)

- Added `row_type` [Companies](apis/crm/reference/company)

## v8.31.1 - (2022-05-31)

- Added [`ConnectorOperationUnsupportedError`](errors#connectoroperationunsupportederror) to provide detail when a Unify call is made that the downstream connector does not support.

### Accounting API

### ACTION REQUIRED

Beta users should note the following breaking changes that may affect existing integrations implementing the `Accounting` API:

- [LedgerAccount](apis/accounting/reference/ledger-account) `nominal_code` has been deprecated in favour of `code`.

## v8.31.0 - (2022-05-26)

### CRM API

- Added `pipelines` [Pipelines](apis/crm/reference/pipelines) for [Salesforce](connectors/salesforce)

## v8.30.1 - (2022-05-24)

### Accounting API

- Added `bank_accounts` [Suppliers](apis/accounting/reference/supplier)

## v8.30.0 - (2022-05-23)

### [ATS API](apis/ats/reference)

- Added Freshteam and [Recruitee](connectors/recruitee)

## v8.29.5 - (2022-05-19)

### Accounting API

- Added [Balance Sheet](apis/accounting/reference/balance-sheet)

## v8.29.4 - (2022-05-16)

- Made `is_primary` optional for [Employee](apis/hris/reference/employees) jobs of HRIS API.

## v8.29.3 - (2022-05-10)

- Extended [Bills](apis/accounting/reference/bills) with `paid_date`, `deposit`, `sub_total`, and `total_tax`. If these properties are available in downstream connector response, they will be mapped returned.

## v8.29.2 - (2022-05-10)

- Added optional `inventory_date` to [InvoiceItem](apis/accounting/reference/invoice-items)

## v8.29.1 - (2022-05-06)

### Accounting API

- Added [Bills](apis/accounting/reference/bills)

## v8.29.0 - (2022-05-05)

### Accounting API

- Added [Suppliers](apis/accounting/reference/suppliers)

## v8.28.2 - (2022-05-05)

### Accounting API

- Added optional `tax_code` to [Invoice](apis/accounting/reference/invoices)

## v8.28.1 - (2022-05-03)

### POS API

- Added Square Locations

## v8.28.0 - (2022-05-03)

### HRIS API

- Added [Personio](connectors/personio) connector to HRIS

## v8.27.2 - (2022-04-29)

### HRIS API

- Added [Webhook Support](/apis/hris/reference/webhook-events)

## v8.27.1 - (2022-04-27)

### Vault API

- Added docs for `authorize_url` and `revoke_url` to [Connections](apis/vault/reference/connections)

## v8.27.0 - (2022-04-27)

- Added [`ConnectorRateLimitError`](errors#connectorratelimiterror)

## v8.26.1 - (2022-04-26)

### Vault API

- Include connectionsImport when running sdk generation.

## v8.26.0 - (2022-04-25)

### HRIS API

- Added [Payrolls](apis/hris/reference/payrolls) and [EmployeePayrolls](apis/hris/reference/employee-payrolls)to HRIS

## v8.25.0 - (2022-04-22)

### ATS API

- Added [Workable](connectors/workable) connector to ATS

## v8.24.1 - (2022-04-21)

### Accounting API

- Updated [TaxRates](apis/accounting/reference/tax-rates) components.id to be `string`

## v8.24.0 - (2022-04-20)

- Add [Company info](apis/accounting/reference/company-info) to [QuickBooks](connectors/quickbooks) connector

## v8.23.0 - (2022-04-19)

- Added [`Tenders`](apis/pos/reference/tenders) to Clover connector

## v8.22.0 - (2022-04-17)

- Added `Order Types` and `Modifier Groups` to Clover connector

## v8.21.0 - (2022-04-14)

- Added `Orders` to Clover connector

## v8.20.0 - (2022-04-12)

## Connector API

- Added `oauth_scopes` to [Connector](apis/connector/reference/connectors)

## v8.19.3 - (2022-04-11)

### Vault API

- Added TokenRefreshFailed to Vault spec to include in docs

## v8.19.2 - (2022-04-08)

- Bump version to initialize PHP SDK

## v8.19.1 - (2022-04-08)

- Removed `minLength: 1` limitation because responses can contain empty strings.
- Set default value of `raw` parameter to `false`, it was `true`.

## v8.19.0 - (2022-04-04)

### Vault API

- Added [Import Connection](/apis/vault/reference#operation/connectionsImport)

## v8.18.0 - (2022-04-04)

### Connector API

- Added `docs` to [Connector](apis/connector/reference/connectors)
- Added endpoint to get the content of a Connector Doc
- Added `events`, to [API](apis/connector/reference/apis)

## v8.17.0 - (2022-03-24)

### Connector API

- Added `oauth_grant_type`, `oauth_credentials_source` and `has_sandbox_credentials` to [Connector](apis/connector/reference/connectors)

## v8.16.0 - (2022-03-24)

### HRIS API

- Added [Departments](apis/hris/reference/departments) to HRIS
- Fixed Nmbrs birthday date format on Employees

## v8.15.0 - (2022-03-23)

- Added [Greenhouse](connectors/greenhouse) connector to ATS
- Added Merchant ID to Clover connector

## v8.14.0 - (2022-03-18)

### Accounting API

- Added [Sage Intacct](connectors/sage-intacct) connector
- [LedgerAccounts](apis/accounting/reference/ledger-accounts)
  - `LedgerAccount.type` enum extended to include `balancesheet`
  - Added `categories` property
- [AccountingCustomer](apis/accounting/reference/accounting-customer)
  - `AccountingCustomer.status` enum extended to include `inactive`
- [Payment](apis/accounting/reference/payment)
  - `Payment` extended with optional `payment_method` string

### Vault API

- Extended [Connections](apis/vault/reference/connection) `auth_type` enum to include `custom`.

## v8.13.0 - (2022-03-09)

- Added `Items` and `Orders` POS mapping to Square

## v8.12.1 - (2022-02-18)

### Accounting API

- Added `taxRatesFilter` filter to [TaxRates](apis/accounting/reference/tax-rates)

## v8.12.0 - (2022-02-16)

### Vault API

- Added `oauth_grant_type` property to [Connections](apis/vault/reference/connection).
- Added [Token](apis/vault/reference#operation/connectionsToken) endpoint to support the `client_credentials` OAuth flow.

### HRIS API

- Added [Workday](connectors/workday) and [Paylocity](connectors/paylocity) connectors.

## v8.11.1 - (2022-02-09)

### Accounting API

- optional `report_tax_type` property added to [TaxRates](apis/accounting/reference/tax-rates)

## v8.11.0 - (2022-01-15)

### POS API

- Added Square connector.

## v8.10.2 - (2022-01-12)

### HRIS API

- Moved compensations out of jobs array on [Employees](apis/hris/reference/employee)

## v8.10.1 - (2021-12-14)

### Accounting API

- Shared Schema `Address` extended with optional `line3` and `line4` properties
- [LedgerAccounts](apis/accounting/reference/ledger-accounts)

  - `LedgerAccount.type` enum extended to include `other_income`

- [AccountingCustomer](apis/accounting/reference/accounting-customer)

  - `AccountingCustomer` extended with `websites`, `title`, `display_name`, `middle_name`, `last_name`, and `suffix` properties

- [Invoice](apis/accounting/reference/invoice)

  - `Invoice` extended with optional `terms` string

- [Payment](apis/accounting/reference/payment)
  - `Payment` extended with optional `note` string

## v8.10.0 - (2021-12-05)

### File Storage API

- Added [Upload Sessions](apis/file-storage/reference/upload-sessions) resource.
- Added File Upload to the [Google Drive](connectors/google-drive) connector.

### HRIS API

- Added [BambooHR](connectors/bamboohr) connector.

## v8.9.0 - (2021-12-03)

### ATS API

- Added [Lever](connectors/lever) connector.

## v8.8.1 - (2021-11-24)

### Accounting API

- [Payments](apis/accounting/reference/payments)
  - `Payment.reconciled` added to reflect reconciliation state
  - `Payment.status` enum added to reflect payment state [`authorised`, `paid`, `voided`, `deleted`]
  - `Payment.type` enum added
    [
    `accounts_receivable`,
    `accounts_payable`,
    `accounts_receivable_credit`,
    `accounts_payable_credit`,
    `accounts_receivable_overpayment`,
    `accounts_payable_overpayment`,
    `accounts_receivable_prepayment`,
    `accounts_payable_prepayment`
    ]

### ACTION REQUIRED

<span className='tag'>Accounting API</span>

Beta users should note the following breaking changes that may affect existing integrations implementing the `Accounting` API:

- [Payments](apis/accounting/reference/payments) `accounts_receivable_account_type` and `accounts_receivable_account_id` have been deprecated in favour of a single `account` object.

## v8.8.0 - (2021-11-18)

### File Storage API

- Added [Shared Links](apis/file-storage/reference/shared-links) resource.

## v8.7.1 - (2021-11-16)

### Accounting API

- added `BankAccount.account_type` and `BankAccount.currency`. Account type is an enum [`bank_account`, `credit_card`, `other`]

- [LedgerAccounts](apis/accounting/reference/ledger-accounts)

  - `LedgerAccount.type` enum extended to include `fixed_asset` and `revenue`
  - `LedgerAccount.status` added to reflect downstream provider who allow different states (soft delete) [`active`, `inactive`, `archived`]

- [InvoiceItems](apis/accounting/reference/invoice-items)
  - `InvoiceItem.purchase_details` added to reflect purchase cost detail on an item
  - `InvoiceItem.tracked` added to indicate whether or not the item is tracked via inventory
  - `InvoiceItem.asset_account` added to reflect the asset account that this item should be related to.
  - `InvoiceItem.purchased` boolean added to indicate whether or not the item is available for purchase transactions

## v8.7.0 - (2021-11-15)

### File Storage API

- Added [File Upload](apis/file-storage/reference#operation/filesUpload).

## v8.6.0 - (2021-11-11)

### ACTION REQUIRED

<span className='tag'>Accounting API</span>

Beta users should note the following breaking changes that may affect existing integrations implementing the `Accounting` API:

- Type of [TaxRates](apis/accounting/reference/tax-rates) `tax_type` has been deprecated to facilitate migrating from an enum to string using new `TaxRate.type`. Values sent via `TaxRate.type` should be aligned with any downstream connector requirements.

## v8.5.0 - (2021-11-09)

### File Storage API

- Added [Folders](apis/file-storage/reference/folders) resource.

## v8.4.1 - (2021-11-08)

### File Storage API

- Added sorting support to Files. To sort results, use the `sort[by]` and `sort[direction]` query parameters. Available `sort[by]` values are `name` and `updated_at`.

## v8.4.0 - (2021-11-04)

- Added [Connector API](apis/connector/reference).

## v8.3.2 - (2021-11-03)

### Accounting API

- Extend [InvoiceItems](apis/accounting/reference/invoice-items) to include `income_account` and `expense_account`.

## v8.3.1 - (2021-11-02)

### Accounting API

- Ensure Customer is shared model between Invoice and Payment

## v8.3.0 - (2021-11-02)

### Accounting API

- Added [Payments](apis/accounting/reference/payments)
- Added `downstream_id` to [Invoices](apis/accounting/reference/invoices) allowing for single endpoint fanning out to multiple downstream endpoints for Invoices.

## v8.2.0 - (2021-11-01)

### SMS API

- Added [MessageBird](connectors/messagebird) and [Vonage](connectors/vonage) messages.

## v8.1.0 - (2021-10-26)

### SMS API

- Added [Twilio](connectors/twilio) and [Plivo](connectors/plivo) messages.

## v8.0.0 - (2021-10-25)

- Added [SMS API](apis/sms/reference).

## v7.2.0 - (2021-10-23)

### CRM API

- Added [users](apis/crm/reference/users) support for the [Salesforce connector](connectors/salesforce).

## v7.1.0 - (2021-10-22)

### Webhook API

- Rename `url` to `delivery_url`.

## v7.0.0 - (2021-10-19)

### Customer Support API

- Added the [Kustomer connector](connectors/kustomer) to the [Customer Support API](apis/customer-support/reference).

### CRM & Lead API

- Added the [Flexmail connector](connectors/flexmail) to the [CRM API](apis/crm/reference).

## v6.0.0 - (2021-10-14)

### Webhook API

- Added beta version of the [Webhook API](apis/webhook/reference).

## v5.12.1 - (2021-10-13)

### Vault API

- Connection.form_fields is readOnly. The values should be sent via Connection.settings when mutating a connection.

## v5.12.0 - (2021-09-16)

- Extended phone number resource with `country_code`, `area_code`, and new `direct-dial-in` type

### Accounting API

- Mapped Xero [customers](/apis/accounting/reference#Customers)

### File Storage API

- Added the [Dropbox](connectors/dropbox) and [Box](connectors/box) connectors

## v5.11.0 - (2021-09-15)

### File Storage API

- Added `/file-storage/files/search` endpoint.
- Added the [Sharepoint](connectors/sharepoint) and [OneDrive](connectors/onedrive) connectors

## v5.10.0 - (2021-09-13)

### File Storage API

- Renamed `folderId` filter to `folder_id`
- Add `shared` filter to the Files resource

## v5.9.1 - (2021-09-08)

### File Storage API

- Added filter on `folderId` to the Files resource.

## v5.8.1 - (2021-09-08)

## Proxy API

- Added support for responses larger than 6MB. For more information, see the [Proxy API docs](/apis/proxy/reference#limitations).

## v5.8.0 - (2021-09-08)

### File Storage API

- Added beta version of the [File Storage API](apis/file-storage/reference) and the [Google Drive connector](connectors/google-drive).

## v5.7.0 - (2021-09-06)

- Add [Company info](apis/accounting/reference/company-info) resource. Replace Contact and Company resource by [Customer](apis/accounting/reference/customers) resource.

## v5.6.0 - (2021-09-06)

### Accounting API

- Add [Customers](apis/accounting/reference/customers) resource.

## v5.5.1 - (2021-08-29)

### Accounting API

- Rename `general_ledger_account` to `ledger_account` read-only on [Invoices](apis/accounting/reference/invoices).

## v5.4.1 - (2021-08-27)

### Accounting, CRM, Lead & Vault API

- normlized the naming of definitions
- fixed response descriptions to match shared definitions and avoid duplicates

## v5.4.0 - (2021-08-25)

### CRM API

- Make `duration_minutes` read-only on [Activities](apis/crm/reference/activities).

## v5.3.0 - (2021-08-19)

### Vault API

- Add `custom_consumer_settings` to [create session](apis/vault/reference/sessions). Allow wildcard objects to be passed through the `metadata` field on a connection.

## v5.2.0 - (2021-08-15)

### CRM API

- Add `contact_id`, `company_id`, `opportunity_id`, `lead_id`, and `active` to [Notes](apis/crm/reference/notes).

## v5.1.0 - (2021-08-13)

### Accounting API

- Added alpha version of the [Accounting API](apis/accounting/reference) and the [MYOB connector](connectors/myob).

Supported resources:

- Ledger Accounts
- Tax Rates
- Invoices
- Contacts
- Companies

## v5.0.1 - (2021-08-11)

### CRM, Lead & Vault API

- For all error responses, `typeName` was renamed to `type_name` for consistency.

## v5.0.0 - (2021-08-01)

### CRM & Lead API

- `expected_revenue`, `type`, `last_activity_at`, `lead_source`, and `stage_last_changed_at` added to Opportunity resource
- `annual_revenue`, `number_of_employees`, `industry`, `last_activity_at`, `ownership`, and `parent_id` added to Company resource
- Renamed `image_url` to `image` on the Company resource
- Remove `tax` on the Company resource, since it's already present in `phone_numbers`
- `image`, `last_activity_at`, `first_email_at`, and `first_call_at` added to Contact resource

## v4.3.3 - (2021-07-29)

### Vault API

- `vault/callback`: Added `code` parameter

## v4.3.2 - (2021-07-23)

### Vault API

- Connection.json#updated_at is nullable
- `vault/logs` filter for exclude_unified_apis has been refactored to be comma separated string

## v4.3.1 - (2021-07-15)

### Vault API

- Added ability to filter log results in vault.

## v4.3.0 - (2021-07-14)

### Vault API

- New `/vault/logs` endpoint released to enable fetching paginated list of request logs scoped to application and consumer.

## v4.2.0 - (2021-07-07)

### Vault API

- Added a `services` array to list all active services when listing all consumers.

## v4.1.1 - (2021-07-05)

### CRM API & Lead API & Vault API

- extend examples for fields that allow `anyOf` (in this case errors that allow strings or objects)

## v4.1.0 - (2021-07-02)

### CRM API

- Added sorting support to Leads, Companies and Opportunities. To sort results, use the `sort[by]` and `sort[direction]` query parameters.
  - **Leads**: available `sort[by]` values are `name`, `first_name`, `last_name`, `email`, `created_at` and `updated_at`.
  - **Companies**: available `sort[by]` values are `name`, `created_at` and `updated_at`.
  - **Opportunities**: available `sort[by]` values are `title`, `status`, `monetary_amount`, `win_probability`,`created_at` and `updated_at`.

## v4.0.0 - (2021-07-01)

### CRM API

- Added `note` and `task` as allowed values for `type` on the activity resource
- `activity_datetime` and `duration_seconds` are no longer required on the activity resource

### ACTION REQUIRED

<span className='tag'>CRM API</span>

Beta users should note the following breaking changes that may affect existing integrations implementing the `CRM` API:

- On the activity resource, following fields were removed:
  - `recurrence_activity_id`
  - `recurrence_start_datetime`
  - `recurrence_end_date`
  - `recurrence_timezone`
  - `recurrence_interval`
  - `recurrence_day_of_week_mask`
  - `recurrence_day_of_month`
  - `recurrence_instance`
  - `recurrence_month_of_year`
  - `recurrence_end_date_only`
  - `recurrence_type`

## v3.0.3 - (2021-07-01)

### CRM API & Lead API & Vault API

- `detail` property on all errors can be a string _or_ and object

## v3.0.2 - (2021-06-29)

### CRM API & Lead API & Vault API

- all required fields are validated with `minLength: 1`

## v3.0.1 - (2021-06-28)

### CRM API & Lead API

- `lead_source` and `language` added to Lead resource
- `account_id` and `duration_in_minutes` added to Activity resource

## v3.0.0 - (2021-06-18)

### ACTION REQUIRED

<span className='tag'>Vault API</span>

Beta users should note the following breaking changes that may affect existing integrations implementing the `Vault` API:

- Moved `api_key` field from the root in the request body to the settings object when creating/updating connections.

## v2.4.0 - (2021-06-08)

### CRM API

- Added sorting support to Contacts. To sort Contacts, use the `sort[by]` and `sort[direction]` query parameters. Available `sort[by]` values are `name`, `first_name`, `last_name`, `email`, `created_at` and `updated_at`.

## v2.3.0 - (2021-06-07)

### CRM API & Lead API

- Remove connectors table

## v2.2.0 - (2021-06-07)

### Proxy API

- Documented `static IP` and `limitations`

## v2.1.0 - (2021-05-31)

### Vault API

- Undocumented `connectionsAdd` added
- Normalized reponses for `connectionsGetSettings` and `connectionsUpdateSettings`

## v2.0.0 - (2021-05-28)

### Vault/Proxy API

- Deprecated [/vault/proxy](apis/vault/reference/proxy) and moved to the [Proxy API](apis/proxy)

## v1.10.0 - (2021-05-28)

### CRM API

- Added filter query parameter for opportunity

## v1.9.0 - (2021-05-26)

### CRM API

- Added filter query parameter for lead

## v1.8.0 - (2021-05-24)

### CRM API

- Added [Activities](apis/crm/reference/activities) resource

## v1.7.0 - (2021-05-21)

### CRM API

- Added [Users](apis/crm/reference/users) resource

## v1.6.0 - (2021-05-20)

### CRM API

- Added Notes resource

## v1.5.0 - (2021-05-19)

- Configuration options per resource extended to fetch dynamic options when configuring settings.

### Vault API

- Added `filter-type` to `FormField.type` that allows configuration options to be filtered by the value of a separate setting.
- `FormFieldOptionGroup` schema added to define grouping of options within a FormField

<span className='tag'>1.4.0</span>

## v1.4.0 - (2021-05-18)

Added configuration options per resource.

<span className='tag'>1.4.0</span>

### Vault API

- Renamed `schema_support` to `resource_schema_support` and introduced `resource_settings_support` to the [connection settings endpoint](apis/vault/reference#operation/connectionsDelete)
- Add `configurable_resources` to the [connections endpoint](apis/vault/reference#operation/connectionsAll)

## v1.3.0 - (2021-05-13)

Apideck APIs now use a single semver version for clarity.

<span className='tag'>1.3.0</span>

### CRM API & Lead API

- `SpecRequestValidationError` was replaced by 2 more helpful errors. [`RequestBodyValidationError`](errors#requestbodyvalidationerror) and [`RequestParametersValidationError`](errors#requestparametersvalidationerror) are more readable, informative and provide suggestions.

## v1.2.0 - (2021-05-12)

New consumer endpoints added to the Vault API providing a list and aggregate data on the type of requests consumers are making.

<span className='tag'>Vault 1.2.0</span>

- [`/vault/consumers`](apis/vault/reference#operation/consumersAll) added to provide paginated [list of consumers](apis/vault/reference#operation/consumersAll) scoped to application
- [`/vault/consumers/{consumer_id}`](apis/vault/reference#operation/consumersOne) added to provide consumer detail including `aggregated_request_count` and request counts across the Unified APIs.
- [`/vault/consumers/{consumer_id}/stats`](apis/vault/reference#operation/consumersRequestCounts) added to provide request count aggregation data within a datetime range.

## v1.1.1 - (2021-05-10)

Initial spec of new Vault Consumers API drafted for upcoming release.

<span className='tag'>Vault 1.1.1</span>

## v1.1.0 - (2021-04-23)

We switched to a dynamic way of using filters instead of fixed query parameters.

### ACTION REQUIRED

<span className='tag'>CRM 1.1.0</span>

Beta users should note the following breaking changes that may affect existing integrations implementing the `CRM` API:

- Filtering on contacts has now a dedicated `filter` query parameter instead of seperated query parameters per field

- Filtering on opportunities has now a dedicated `filter` query parameter instead of seperated query parameters per field

## v1.0.0 - (2021-04-21)

Moving towards widespread public release, we're updating our specs to version `1.0.0` across the board. This acts as a starting point to officially implement semantic versioning
across all of our specs.

From here on in, we'll be tracking, documenting and broadcasting implemented or upcoming API changes within this document.

### ACTION REQUIRED

<span className='tag'>CRM 1.0.0</span> <span className='tag'>Lead 1.0.0</span>

Beta users should note the following breaking changes that may affect existing integrations implementing either `Lead` or `CRM` API:

- `Address.type` enum updated to `["primary", "secondary", "home", "office", "shipping", "billing", "other"]`

- `Website.category` has been renamed to `Website.type` and is now an `enum`. Now accepts: `["primary", "secondary", "work", "personal", "other"]`

- `Email.type` migrated from string to `enum`. Now accepts: `["primary", "secondary", "work", "personal", "billing", "other"]`

- `PhoneNumber.phone_type` changed to `PhoneNumber.type` and `enum` now accepts: `["primary", "secondary", "home", "office", "mobile", "assistant", "fax", "other"]`.

> Note: All enums that previously accepted `default` now expect `primary`!
