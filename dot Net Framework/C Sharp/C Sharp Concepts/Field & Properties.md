- A **property** is a member that provides a flexible mechanism to read, write, or compute the value of a private field. Properties can be used as if they are public data members, but they actually include special methods called **accessors**.

- The accessor of a property contains the executable statements that help in getting (reading or computing) or setting (writing) a corresponding field. Accessor declarations can include a **get** accessor, a **set** accessor, or both.

```
`class Person
{
  private string name; //field

  public string Name //property
  {
    get { return name; }
    set { name = value; }
  }
}`
```

- **value** is a special keyword, which represents the value we assign to a property using the **set** accessor.

- The name of the property can be anything you want, but coding conventions dictate properties have the same name as the private field with a capital letter.

- Any accessor of a property can be omitted.


-----

So, why use properties? Why not just declare the member variable public and access it directly?

With properties you have the option to control the logic of accessing the variable. 

For example, you can check if the value of **age** is greater than 0, before assigning it to the variable:

```
class Person
{
  private int age=0;
  public int Age
  {
    get { return age; }
    set {
      if (value > 0)
        age = value;
    }
  }
}
```


- You can have any custom logic with **get** and **set** accessors.


# Auto-Implemented Properties

When you do not need any custom logic, C# provides a fast and effective mechanism for declaring private members through their properties.

For example, to create a private member that can only be accessed through the **Name** property's **get** and **set** accessors, use the following syntax:

```
public string Name { get; set; }
```

As you can see, you do not need to declare the private field name separately - it is created by the property automatically. **Name** is called an **auto-implemented property.** Also called auto-properties, they allow for easy and short declaration of private members.