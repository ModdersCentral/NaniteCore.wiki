***Inserting and Getting Total Rows From Table***

      Dim MyTable as new DataTable("Table_name_here")
      MyTable.AddColumn("username", column_Types.String, 255)'we add a string column that has 255 as the max characters
      MyTable.AddColumn("isSomethingTrue",column_Types.boolean,0) 'we add a true/false column (size doesn't matter)
      MyTable.AddColumn("rank",column_Types.integer,2147683) 'integer, enter the size of the maximum number
      MyTable.AddColumn("time",column_Types.datetime,0) 'saves a date
      Dim MyDatabase as new Database(MyTable)
      MessageBox.Show(MyDatabase.TotalRows) 'gets the total rows (Doesn't count deleted rows)`
***Inserting***

***Deleting***

***Updating***