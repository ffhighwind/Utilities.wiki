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

            // Write to a file
            table.WriteXlsx(xlsxFilename);
        }

        // Check if a file can be opened for reading/writing
        if(IO.IsAvailable(xlsxFilename)) {
            List<Person> list = new List<Person>();

            // Read from a file
            list.Read(xlsxFilename);

            // Write to a file
            list.WriteCsv(csvFilename);
        }

        // Iterate a file
        foreach (Person p in IO.Foreach<Person>(csvFilename)) {
            Console.WriteLine(p);
        }
    }
}
}
```