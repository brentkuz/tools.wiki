## User Extensions

This is a static class that I've used to extend the Principal and UserPrincipal classes in the .NET framework.
_Note: This class has methods specific to the user attributes present in my work's Active Directory._

**Example:**

            //Get the current user
            UserPrincipal user = UserPrincipal.Current;
           
            //Extension method to get EmployeeId
            var empId = user.EmployeeId;

            //Generic extension method to get AD attribute by name
            var dept = user.GetPropertyValue<string>("department");

            //Method to check if user is in group
            var inGroup = user.InGroup("IT Analysts");
