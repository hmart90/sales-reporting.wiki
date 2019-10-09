# Basic steps

Creating or modifying a report has 5 steps that you need to follow. If you create a new one, than all of the steps are needed, if you just modify an existing one, than maybe some can be skipped.

1. You have to create a stored procedure that will take the parameters and create the data for the report.
2. You have to deploy the sp to the database.
3. You create shared datasets in the SSRS project from the stored procedure.
4. You create the report.
5. You deploy the shared dataset and the report to the SSRS server.


# Creating stored procedure

All report sp's are created in the 'Report' schema. You create a new stored procedure in the Report/Stored Procedures folder. If its based on an existing one, you can copy elements from it, but it must be a separate new stored procedure.

The following are importat.
1. Name should be Report.Get**ReportName** where the name is of course depend on the report. Good example: Report.GetTescoWeeklyBillingReport. It is important to have meaningful name, even if its long. It makes changes later easier.
2. The parameters are the inputs with which you will be able to control the report from SSRS. For example: @StartDate, @EndDate, @SubSupplierId. If you can you should use the respecting column name from the table. (If it will filter SupSuppliers, you should name it SubSupplierId )
3. All columns should have names, mostly important to calculations (sum,count).
4. You can test the query directly by giving values for the parameters and running it.
5. If completed save and go to deployment.

# Database deployment

When the report is ready do a schema compare. Its important because the SSRS project (SalesReport) will look for the DB server for the stored procedures. If its not deployed, it wont find them. ( Even if they are defined in Visual Studio)

1. Select project Sales db and click scehma compare.
2. In target select Sales database.
3. Click compare.
4. It will list the changes, you can deselect the ones that are not related.
5. If the right ones are selected click update.
6. Its advised to compare again after to see if its completed.

# Creating shared dataset

Once deployment is successfull, you create shared dataset from the stored procedure.

1. Right click shared datasets and add new.
2. Select stored procedure and look for it.
3. Name it, advised to use original name (Without the 'Report.' part).
4. Refresh fields and save, close.

# Creating report

1. Right click reports and add new report.
2. First panel is okay, you select Sales db.
3. You define the query. Its always: "exec Report.GetReportName null,null .." Nulls are separated by commas, number of them matches the number of parameters. For example: if the report has start and enddate, than 2 nulls. Click next.
4. Tabular if its a list, or Matrix if its going to be a pivot.
5. In tabular select every field and move to 'Details'.
6. Next and name the report.
7. **First thing to do when opened!** In the left open datasets, you will see a Dataset1. Right click and open dataset properties (NOT conver to shared dataset!). When panel opens you will see that you can select 'use shared dataset', click it and select from list. Also name it the same way as the shared dataset.
8. If the stored procedure had parameters they will appear in parameters. By right clicking you can change the Label name (not the variable name).
9. _Optional_ If you want to populate dropdown for selectors (like supplier lists).
10. Add new dataset on the left panel, next to the one existing. Select a shared dataset, usually it already exists (like SubSupplierList). Name it also.
11. Select the parameter you want to populate, go properties. Go to available values panel. Select "get values from a query". Select the newly added dataset. Label is what will appear (usually the name), value is usually the id that the query will need.
12. _Optional_ Adding computed columns is adding an extra column (to the right or left) and going into Right click 'expressions'. Here you can define the formula for the value, like the product of two fields. ("=Fields!SoldUnits.Value*Fields!Price.Value" helper functions are present as well as a list of fields. By double clicking it adds it. )
13. _Optional_ Formatting is Right click field and 'text box properties'. The panel is similar to excel.

14. In preview you can always test!

# SSRS deployment

1. In the right panel in Visual Studio right click on all newly created shared datasets and reports and 'deploy'. If you modified it, you also need to deploy it.
2. Go into the Chrome and test it to make sure it works.
