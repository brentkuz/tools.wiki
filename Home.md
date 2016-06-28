## Welcome to the Tools wiki!

This wiki contains a brief overview of each tool in this repository and also contains an example of how to use each.

### DelegateMapper
DelegateMapper is a simple object-to-object mapper tool that I use primarily for mapping between the various objects that represent state in the different layers of my apps.

**Example:**
Say I have the following two objects representing the same entity, but in different layers of the app.

    /*Test Obj*/
    public class Person
    {
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public int Age { get; set; }
        public string Location { get; set; }
    }
    public class PersonViewItem
    {
        public string Name { get; set; }
        public string Location { get; set; }
    }
    /**/

Instead of manually mapping members between the two classes, I could use DelegateMapper like this:

            /* DelegateMap config */
            DelegateMap mapper = DelegateMap.Instance;
            Func<Person, PersonViewItem> m1 = x => 
            {
                return new PersonViewItem() { Name = x.FirstName + " " + x.LastName, Location = x.Location.ToUpper()};
            };
            Func<Person, PersonViewItem, int> m2 = (src, targ) =>
            {
                targ.Name = src.FirstName + " " + src.LastName;
                targ.Location = src.Location;   
                return 0;
            };
            mapper.AddMapping("PersonReturnPersonViewItem", m1);
            mapper.AddMapping("PersonToPersonViewItem", m2);
            /***********************/

            //Map to new instance
            Person p1 = new Person() { FirstName = "Brent", LastName = "Kuzmanich", Age = 28, Location = "Hillsboro, OR" };
            PersonViewItem pv1 = mapper.Map<Person,PersonViewItem>("PersonReturnPersonViewItem", p1);

Additionally, I could pass in a object of the target class to map by referrence:

            //Map to existing instance
            PersonViewItem pv2 = new PersonViewItem();
            mapper.Map<Person, PersonViewItem, int>("PersonToPersonViewItem", p1, pv2);