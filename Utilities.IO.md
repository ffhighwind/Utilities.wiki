```C#
using System;
using System.Data;
using System.Collections.Generic;
using Utilities;

namespace Test {

public class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
    public override string ToString() 
    { 
        return string.Format("Person{{name: {0} age: {1}}}", Name, Age); 
    }
}

public static class Program
{
    public static void Main() 
    {
        string xlsxFilename = "file.xlsx";
        string csvFilename = "file.csv";

        // Writing Files
        using (DataTable table = new DataTable()) {
            table.Columns.Add("Name");
            table.Columns.Add("Age", typeof(int));
            DataRow row = table.NewRow();
            row[0] = "John Smith";
            row[1] = 26;
            table.Rows.Add(row);
            row = table.NewRow();
            row[0] = "Jane Doe";
            row[1] = 32;
            table.Rows.Add(row);
            table.WriteXlsx(xlsxFilename); // Write XLSX
        }

        // Reading Files
        if(IO.IsAvailable(xlsxFilename)) {
            List<Person> list = new List<Person>();
            list.Read(xlsxFilename);
            list.WriteCsv(csvFilename); // Write CSV
        }

        // Iterating Files
        foreach (Person p in IO.Foreach<Person>(csvFilename)) {
            Console.WriteLine(p);
        }
    }
}
}
```