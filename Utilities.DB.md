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
        // Create Database Connection
        string connString = DB.ConnString("Database", "Table", "Username", "Password").ToString();
        using (SqlConnection conn = new SqlConnection(connString)) {
            conn.Open();

            // Query
            IEnumerable<Person> persons = new List<Person>();
            if (DB.TableExists(conn, "Persons") {
                persons = DB.Query<Person>(conn, 
                    "SELECT Name, Age FROM Persons WHERE Age > @age", new { age = 15 });
            }

            // Modify
            DB.DeleteTable(conn, "Persons");
            DB.BulkInsert<Person>(conn, "Persons", persons);

            // Get Table Information
            List<string> tableNames = DB.GetTableNames(conn);
            foreach (string tableName in tableNames) {
                // Remove Duplicates
                DB.RemoveDuplicates(conn, tableName, "Name", "Age");
            }
            SchemaTable schema = DB.SelectSchema(conn, "SELECT TOP(1) * FROM " + tableNames[0]);
            foreach (SchemaTableColumn column in schema.Columns) {
                Console.WriteLine("name: {0} ordinal: {1}", column.Name, column.Ordinal);
            }
            using (DataTable table = DB.CreateDataTable(conn, tableNames[0])) {
                foreach (DataColumn column in table.Columns) {
                    Console.WriteLine("name: {0} ordinal: {1}", column.ColumnName, column.Ordinal);
                }
            }

            DB.DropTable(conn, "Persons");
        }
    }
}
}
```