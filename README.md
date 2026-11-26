# Extendable

"Extendable" is an open source .NET Core library that lets you add dynamic fields to your objects with almost no effort.


## Features

* Add new fields to your types without changing the underlying database table.


* Simple to use:

  ```
  obj.SetAttribute("LastName", "Menz");
  string lastName = obj.GetAttribute<string>("LastName")
  ```

* Multi-language support for your fields.

  ```
  obj.SetAttribute("LastName", "Menz", "ar");
  string arLastName = obj.GetAttribute<string>("LastName", "ar")
  ```

* Works with any data store (SQL Server, Oracle, etc.), since you implement the field provider.


* Built-in caching layer for better performance.

## Getting Started

This section walks you through installing the library and integrating it into an existing project, step by step.

### Prerequisites

This library targets .NET Core 2.0. Contributions to support more frameworks are welcome.

### Installing

Available as a NuGet package, updated after each successful build (continuous integration).

Package: [https://www.nuget.org/packages/Extendable](https://www.nuget.org/packages/Extendable)

```
PM> Install-Package Extendable
```

### Integrate with your project

* First, implement the `IExtendable` interface in the types you want to extend with dynamic fields.

<pre>
public class User : <b>IExtendable</b>
{
    public int Id { get; set; }

    public string Name { get; set; }
}
</pre>

* Then, create your own field provider to store field values in your permanent store (SQL Server, Oracle, files, XML, etc.).
You only need to override these 3 methods; everything else works as is.

Example provider using Entity Framework:
 
<pre>
public class ApplicationDbContext : DbContext
{
    // ...

    <b>public DbSet<Field> Fields { set; get; }</b>

    // ...
}

public class EntityFrameworkFieldProvider : <b>BaseFieldProvider</b>
{
    <b>public override void UpdateFieldInDb(Field field)</b>
    {
        using (var context = new ApplicationDbContext())
        {
            var entity = context.Fields.Find(field.Id);

            entity.LastUpdatedUtc = field.LastUpdatedUtc;
            entity.FieldValue = field.FieldValue;

            context.SaveChanges();
        }
    }

    <b>public override Field GetFieldFromDb(string holderType, string holderId, string fieldName, string language = "en")</b>
    {
        using (var context = new ApplicationDbContext())
        {
            return context.Fields.SingleOrDefault(f => f.HolderType == holderType
                                                        && f.HolderId == holderId
                                                        && f.FieldName == fieldName
                                                        && f.Language == language);
        }
    }

    <b>public override void AddFieldValueToDb(Field field)</b>
    {
        using (var context = new ApplicationDbContext())
        {
            context.Fields.Add(field);

            context.SaveChanges();
        }
    }
}
</pre>

Another example, used for testing: [InMemoryFieldProvider](src/Extendable.Tests/Providers/InMemoryFieldProvider.cs).

### Configuration

Configure the library at application startup:

<pre>
Extendable.Configuration.<b>FieldProvider</b> = new EntityFrameworkFieldProvider(); // your field provider, mandatory.
Extendable.Configuration.<b>CacheEnabled</b> = true; // true by default
Extendable.Configuration.<b>CacheSizeLimit</b> = 1 * 1024 * 1024; // 1 MB by default
</pre>

### Library API and how to use it

* Set and read dynamic fields on your objects:

<pre>
<b>//Set Attributes</b>
user.SetAttribute("LastName", <b>"Menz"</b>);
user.SetAttribute("LastName", "الكنية", "ar");
user.SetAttribute("LastName", "soyadı", "tr");

user.SetAttribute("Age", <b>28</b>);

<b>//Get Attributes</b>
string enLastName = user.GetAttribute<<b>string</b>>("LastName");
string arLastName = user.GetAttribute<string>("LastName", "ar");
string trLastName = user.GetAttribute<string>("LastName", "tr");

int age = user.GetAttribute<<b>int</b>>("Age");
</pre>

## Build Server

[![Build status](https://ci.appveyor.com/api/projects/status/ny9uauwnnyo70s3l?svg=true)](https://ci.appveyor.com/project/almez/extendable)

## Dependencies

* [xUnit](https://xunit.github.io) - Unit Testing Framework

## Contributing

Contributions are welcome. You can reach me at [me@aldenmenzalji.com](mailto:me@aldenmenzalji.com).

## Versioning

We use [SemVer](http://semver.org/) for versioning.

## Author

* **Alden** - [https://github.com/alden-m](https://github.com/alden-m)

See also the list of [contributors](https://github.com/alden-m/Extendable/graphs/contributors) who participated in this project.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
