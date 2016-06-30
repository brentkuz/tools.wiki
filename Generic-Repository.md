## Generic Repository
This is an implementation of a generic repository that I built to be used specifically with Entity Framework. It works nicely for clean layers that mostly handle CRUD operations on defined entities. I actually built this to be used with the Unit of Work pattern, but have never had a project that would benefit from the increased complexity.

Example:
Say I have this type in my app:

    class Person
    {
        public int ID { get; set; }
        public string Name { get; set; }
        public int Age { get; set; }

        public Person() { }
    } 

First, I create an instance of the repository with the type passed in:

            //init repository
            var connStr = "";
            DbContext context = new DbContext(connStr);
            GenericRepository<Person> personRepos = new GenericRepository<Person>(context);

The Get function is super flexible and takes a lambda expression for filtering and a lambda for ordering the results:

            //get collection of Person objs older the 21 and ordered by name
            var people = personRepos.Get(p => p.Age >= 21, x => x.OrderBy(y => y.Name));

Add a new Person to the set:

            //add a mew person to the db set
            var newPerson = new Person(){ID = 5, Name = "Billy", Age = 13};
            personRepos.Insert(newPerson);
            context.SaveChanges();
