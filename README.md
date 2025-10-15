## Inventory System Requirements
Objective: To be able to track the inventory of the parts, order the quantity at correct times, improve efficiency, helps in decision making by looking at the analytics such as which part is being used most; which fixture is using most parts, etc. 

    1.	There needs to be an inventory system that keeps track of the spare part and tools

    2 .	Fields in Inventory:
        Parts/tools,
        Quantity,
        Life Cycle (Ideal),
        Unique Id for each Item,
        Min Item Count for replenishment (keep at least 2-3 weeks of supplies),
        Max Item Count

    3.	First the technician should be able to scan the part/tool at the warehouse while taking it. The following details should be noted:
        Technician name, 
        part/tool,
        Datetime,
        for which fixture (e.g. Fbt or bsi),
        Fixture number (e.g 01, 02),
        Line/Product,
        For Inline/Fixture,
        New page for inline stock

    4.	As the technician enters/scans the necessary details and submits the form/request and takes the part/tool. The database should be updated. (Backend)
    
    5.	Weekly Report
        1. Current Inventory,
        2. How many used in past week
