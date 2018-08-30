# Description
For database access using Dapper-like queries.

```C#
using System;
using System.Data;
using System.Collections.Generic;
using System.Data.SqlClient;
using Utilities;

namespace Test {

public class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}

public static class Program
{
    public static void Main()
    {
        // Connect to Database
        string connString = DB.ConnString("Database", "Table", "Username", "Password").ToString();
        using (SqlConnection conn = new SqlConnection(connString)) {
            conn.Open();

            IEnumerable<Person> persons = new List<Person>();
            if (DB.TableExists(conn, "Persons") { // Table Exists?
                // Query a table
                persons = DB.Query<Person>(conn, 
                    "SELECT Name, Age FROM Persons WHERE Age > @age", new { age = 15 });
            }

            // Delete all values from a table
            DB.DeleteTable(conn, "Persons");

            // Insert all values into a table
            DB.BulkInsert<Person>(conn, "Persons", persons);

            // Get the names of all tables on the server
            List<string> tableNames = DB.GetTableNames(conn);
            foreach (string tableName in tableNames) {
                DB.RemoveDuplicates(conn, tableName, "Name", "Age"); // Remove all duplicate rows
            }

            // Get table column information (works with joins)
            SchemaTable schema = DB.SelectSchema(conn, "SELECT TOP(1) * FROM " + tableNames[0]);
            foreach (SchemaTableColumn column in schema.Columns) {
                Console.WriteLine("name: {0} ordinal: {1}", column.Name, column.Ordinal);
            }

            // Get table column information (on existing tables)
            using (DataTable table = DB.CreateDataTable(conn, tableNames[0])) {
                foreach (DataColumn column in table.Columns) {
                    Console.WriteLine("name: {0} ordinal: {1}", column.ColumnName, column.Ordinal);
                }
            }

            // Remove a table
            DB.DropTable(conn, "Persons");
        }
    }
}
}
```