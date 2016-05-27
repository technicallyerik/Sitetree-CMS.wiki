# Extending Sitetree
Sitetree was built to be extended.  In fact, the core "Content", "Media", and "Users" libraries were extended from "Sitetree.Core" using the same frameworks put in place for 3rd party developers.  

## Dependency Injection / Inversion of Control

Sitetree uses [Autofac](http://autofac.org/) for dependency injection.  The core library loads any assembly modules it finds in the app domain during application startup.

Your class should inherit from `Autofac.Module`.

Create a module in your library to register any services:

    public class MyLibraryModule : Module
    {
        protected override void Load(ContainerBuilder builder)
        {
            builder.Register(b => new MyService()).As<IMyService>();
        }
    }

## Database

### Migrations

Sitetree uses [MigSharp](https://github.com/dradovic/MigSharp) for database migrations.  The core library looks for any un-run migrations in the app domain during application startup.

Your class should implement the `MigSharp.IMigration` interface and use the `MigrationExportAttribute`.  You should specify a name for your migration module, that does **NOT** begin with `Sitetree.`

    [MigrationExport(ModuleName = "MyLibrary")]
    public class Migration01 : IReversibleMigration
    {
        public void Up(IDatabase db) 
        {
            db.CreateTable("MyTable")....;
        }

        public void Down(IDatabase db) 
        {
            db.Tables["MyTable"].Drop();
        }
    }

### Repositories

Sitetree uses [Dapper](https://github.com/StackExchange/dapper-dot-net) for an ORM.  Your repository should inherit from `Sitetree.Core.DataAccess.Repositories.BaseRepository`.

The base class gives you access to the SqlConnection via `Db`.

    public class MyRepository : BaseRepository
    {
        public MyThing GetThingById(int id)
        {
            Db.Query<MyThing>(.....);
        }
    }

If you need to access the connection string yourself to use your own ORM, you can access this via the configuration class:

`Sitetree.Core.Helpers.SitetreeConfiguration.ConnectionString`

### Routing

If your library needs to return content at custom routes, create a class that implements `IRequestHandler` and exports via [MEF](https://msdn.microsoft.com/en-us/library/dd460648(v=vs.110).aspx).

When setting the order, 0 to 100 are reserved to core Sitetree routing, and Int32.MaxValue is reserved for the core not-found handler.

If you want to use AutoFac in conjunction with your routing handler, add `[ImportingConstructor]` to your constructor.  The Sitetree core has a bridge between MEF and Autofac.

    [Export(typeof (IRequestHandler))]
    public class MyRoutingHandler : IRequestHandler
    {
        [ImportingConstructor]
        public MyRoutingHandler(IMyRepository myRepository) 
        {
            ...
        }

        public int Order => 5000;

        public bool HandleRequest(HttpContext context)
        {
            // Do something

            ...

            if(contentIsReturned)
                return true;

            return false;
            
        }
    }