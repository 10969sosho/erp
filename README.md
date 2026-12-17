# Purchasing and inventory ERP

This Laravel application connects purchasing, warehouse operations, and accounting.

Suppose a buyer orders 100 units and the warehouse has already received 70. The next receipt can cover at most 30. The receiving flow checks the outstanding quantity before staff post stock.

## Trace a purchase

1. [Purchasing](backend/tests/Feature/PurchasingFlowTest.php) covers the order workflow.
2. [Receiving and inventory](backend/tests/Feature/ReceivingInventoryTest.php) shows how quality checks and stock posting affect the balance, including the overdelivery case above.
3. [Accounting entries](backend/app/Services/AccountingPostingService.php) shows how the application records postings.

The [feature suite](backend/tests/Feature/) also covers sales, payables, receivables, and access controls.
