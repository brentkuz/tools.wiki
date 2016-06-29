## Command Query Responsibility Segregation (CQRS)
This is a very simple implementation of the CQRS that I use in my apps. I love using this when I'm working with existing SQL statements as it lends itself toward clean encapsulation of this database logic as well as a separation of concerns.

**Example:**
When I have an existing SQL query, I can create an object representation of the logic that implements the IQuery interface:

    public class GetEmployeesQuery : IQuery<List<EmployeeInfo>>
    {
        private const string sql = "Select * From EmployeeInfo";

        public List<EmployeeInfo> Execute(IDbConnection db)
        {
            using (SqlCommand cmd = new SqlCommand(sql, (SqlConnection)db))
            {                
               return (List<EmployeeInfo>)ListBuilder.GetListFromReader(cmd, typeof(EmployeeInfo));              
            }
        }
    }

I can then create a SQL Server database object that implements the IDatabase interface:

    public class SqlDatabase : IDatabase
    {
        private readonly IDbConnection db;
        private bool disposed = false;
        //ctor
        public SqlDatabase(string connStr)
        {
            this.db = new SqlConnection(connStr);
        }
        //public
        public T Query<T>(IQuery<T> query)
        {
            this.db.Open();
            T data = query.Execute(db);
            this.db.Close();
            return data;
        }
        public void Command(ICommand command)
        {
            this.db.Open();
            command.Execute(db);
            this.db.Close();
        }
        //IDisposable
        protected void Dispose(bool disposing)
        {
            if(disposing)
            {
                if(!disposed)
                {
                    if (this.db != null)
                    {
                        //close if open
                        if (this.db.State == ConnectionState.Open)
                            this.db.Close();
                        //dispose
                        this.db.Dispose();
                        this.disposed = true;
                    }
                    
                }
            }
        }
        public void Dispose()
        {
            this.Dispose(true);
            GC.SuppressFinalize(true);
        }
    }

Then in my business logic code I can access this query like this:

            string connStr = ConfigurationManager.ConnectionStrings["TestConnectionString"].ToString();

            using (SqlDatabase db = new SqlDatabase(connStr))
            {
                List<EmployeeInfo> emps = db.Query<List<EmployeeInfo>>(new GetEmployeesQuery());
                
            }
