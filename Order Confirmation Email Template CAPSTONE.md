**Order Confirmation Email Template** 



Dear {!HandsMen\_Order\_\_c.HandsMen\_Customer\_\_c},



Your order #{!HandsMen\_Order\_\_c.Name} has been confirmed!



Thank you for shopping with us.



Best Regards,



Sales Team



**Alert Email Template**





Congratulations! You are now a {!HandsMen\_Customer\_\_c.Loyalty\_Status\_\_c} member and you are eligible for our Loyalty Rewards Program.

Enjoy exclusive discounts, early access to offers, and special member benefits.

Thank you for your continued Support.



**APEX TRIGGERS CODE**



trigger OrderTotalTrigger on HandsMen\_Order\_\_c (before insert, before update) {

&nbsp;   Set<Id> productIds = new Set<Id>();

&nbsp;

&nbsp;   for (HandsMen\_Order\_\_c order : Trigger.new) {

&nbsp;       if (order.HandsMen\_Product\_\_c != null) {

&nbsp;           productIds.add(order.HandsMen\_Product\_\_c);

&nbsp;       }

&nbsp;   }

&nbsp;

&nbsp;   Map<Id, HandsMen\_Product\_\_c> productMap = new Map<Id, HandsMen\_Product\_\_c>(

&nbsp;       \[SELECT Id, Price\_\_c FROM HandsMen\_Product\_\_c WHERE Id IN :productIds]

&nbsp;   );

&nbsp;

&nbsp;   for (HandsMen\_Order\_\_c order : Trigger.new) {

&nbsp;       if (order.HandsMen\_Product\_\_c != null \&\& productMap.containsKey(order.HandsMen\_Product\_\_c)) {

&nbsp;           HandsMen\_Product\_\_c product = productMap.get(order.HandsMen\_Product\_\_c);

&nbsp;           if (order.Quantity\_\_c != null) {

&nbsp;               order.Total\_Amount\_\_c = order.Quantity\_\_c \* product.Price\_\_c;

&nbsp;           }

&nbsp;       }

&nbsp;   }

}



**Stock Deduction Trigger**





trigger StockDeductionTrigger on HandsMen\_Order\_\_c (after insert, after update) {

&nbsp;   Set<Id> productIds = new Set<Id>();

&nbsp;

&nbsp;   for (HandsMen\_Order\_\_c order : Trigger.new) {

&nbsp;       if (order.Status\_\_c == 'Confirmed' \&\& order.HandsMen\_Product\_\_c != null) {

&nbsp;           productIds.add(order.HandsMen\_Product\_\_c);

&nbsp;       }

&nbsp;   }

&nbsp;

&nbsp;   if (productIds.isEmpty()) return;

&nbsp;

&nbsp;   // Query related inventories based on product

&nbsp;   Map<Id, Inventory\_\_c> inventoryMap = new Map<Id, Inventory\_\_c>(

&nbsp;       \[SELECT Id, Stock\_Quantity\_\_c, HandsMen\_Product\_\_c 

&nbsp;        FROM Inventory\_\_c 

&nbsp;        WHERE HandsMen\_Product\_\_c IN :productIds]

&nbsp;   );

&nbsp;

&nbsp;   List<Inventory\_\_c> inventoriesToUpdate = new List<Inventory\_\_c>();

&nbsp;

&nbsp;   for (HandsMen\_Order\_\_c order : Trigger.new) {

&nbsp;       if (order.Status\_\_c == 'Confirmed' \&\& order.HandsMen\_Product\_\_c != null) {

&nbsp;           for (Inventory\_\_c inv : inventoryMap.values()) {

&nbsp;               if (inv.HandsMen\_Product\_\_c == order.HandsMen\_Product\_\_c) {

&nbsp;                   inv.Stock\_Quantity\_\_c -= order.Quantity\_\_c;

&nbsp;                   inventoriesToUpdate.add(inv);

&nbsp;                   break;

&nbsp;               }

&nbsp;           }

&nbsp;       }

&nbsp;   }

&nbsp;

&nbsp;   if (!inventoriesToUpdate.isEmpty()) {

&nbsp;       update inventoriesToUpdate;

&nbsp;   }

}







**Execute anonymous window code**





System.schedule('Daily Inventory Sync', '0 0 0 \* \* ?', new InventoryBatchJob());







