# Utilities.IO
```
using System;
using System.IO;
using Utilities;

public class Name
{
   public string Name { get; set; }
   public override string ToString() { return Name; }
}

public class Program
{
    public static void Main() 
    {
        string filename = "file.xlsx";

        // Writing Files
        using (DataTable table = new DataTable()) {
            table.Columns[0].ColumnName = "Name";
            DataRow row = table.NewRow();
            row[0] = "John Smith";
            table.Rows.Add(row);
            row = table.NewRow();
            row[0] = "Jane Doe";
            table.Rows.Add(row);
            table.WriteXlsx(filename);
        }

        // Reading Files
        if(IO.IsAvailable(filename)) {
            List<Name> list = new List<Name>();
            list.Read(filename);
            foreach (Name name in list) {
                Console.WriteLine(name);
            }
        }
    }
}
```