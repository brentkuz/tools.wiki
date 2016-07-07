## Entity Reader Helper

This is a set of simple methods I built and have used to generically get a list of objects from a data reader. This works well with very simple non-inherited classes similar to what you would find in Entity Framework DB first.

Example: 

To get a List of type OrgnaizationalUnitDTO, I can use the one public method like so:

            string username = "billybob";
            string query = "Select * From ADOUDN";
            List<OrganizationanlUnitDTO> ous = null;

            using (SqlCommand cmd = new SqlCommand(query, conn))
            {
                cmd.Parameters.Add(new SqlParameter("@username", SqlDbType.VarChar)).Value = userName;
                conn.Open();
                ous = (List<OrganizationalUnitDTO>)Utility.GetListFromReader(cmd, typeof(OrganizationalUnitDTO));
                conn.Close();
                return ous;
            }


