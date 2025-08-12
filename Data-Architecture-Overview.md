Dashboards developed for the Workforce Analytics Tool are supported by several views built on top of an Ed-Fi data store.
* [Edfi_EW_VW_Vacancy.sql](https://github.com/crocusllc/Ed-Fi-Educator-Workforce-Analytics-Tool/blob/main/views/Edfi_EW_VW_Vacancy.sql)
* [Edfi_EW_VW_Staff.sql](https://github.com/crocusllc/Ed-Fi-Educator-Workforce-Analytics-Tool/blob/main/views/Edfi_EW_VW_Staff.sql)
* [Edfi_EW_VW_Student.sql](https://github.com/crocusllc/Ed-Fi-Educator-Workforce-Analytics-Tool/blob/main/views/Edfi_EW_VW_Student.sql)


Each view is designed to supply required data to the dashboard with minimal additional PowerBI transformations.  Because dashboards require time-series data to show trends over time, single Vacany and Staff records containing begin and end dates are transformed, using crossjoins, into annual data sets.




