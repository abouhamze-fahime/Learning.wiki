We define Anonymous class with "var" keyword. 

 var dude = new { Name = "Lousi", Age = 23 };
     
All the variable in Anonymous types is readonly and immutable:
dude.Name = "Mary";//error

We can define an Anonymous types which is array:

var dudes = new[]
{
  new { Name = "Lina", Age = 30 },
  new { Name = "Unity", Age = 40 }
};






