Get the table on the website in a class called Site. This contains all information about the site and generates a list that Python understands from the site.

MyTable class:
This is where the raw table from the site is turned into a nice clean list of rows with all the information I'd like together and the stuff I don't need elswhere. It has these values:
self.raw_table (this holds the raw table data generated from the Site class)
self.raw_table_column_names (list of all the column names in self.raw_table)
self.company_column (clean list of company names)
self.effective_date_column (clean list of effective dates)
self.location_column (clean list of locations)
self.worker_count_column (clean list of worker layoff count)
self.final_table (the final product of MyTable class: A full and clean table of the needed values.)

Get_Column(self, raw_column_name)
Returns a list (column) that is all the data from one column obtained from self.raw_table. The column is determined by the name of the column on the site. These names are stored in the Site class in a dictionary. The key will be the column name, the value will be the column index starting at 0. This makes it easier for python to reference the column no matter what the column name is. If a number is passed to column instead of a name the column index will be referenced instead of the name.

Clean_Column_Company(self, column)
Returns a list of company names (One of the four required columns needed for the final layoff site). Uses Get_Column to get the column data and then cleans it.

Clean_Column_Effective_Date(self, column)
Returns a list of effective date (One of the four required columns needed for the final layoff site). Uses Get_Column to get the column data and then cleans it.

Clean_Column_Location(self, column)
Returns a list of company addresses, counties, states, as close to the company location as possible. (One of the four required columns needed for the final layoff site). Uses Get_Column to get the column data and then cleans it.

Clean_Column_Worker_Count(self, column)
Returns a list of number of workers being laid off. (One of the four required columns needed for the final layoff site). Uses Get_Column to get the column data and then cleans it.

Merge_Clean_Columns(self)
Combines all the clean columns into one and gives it to the final_table variable.