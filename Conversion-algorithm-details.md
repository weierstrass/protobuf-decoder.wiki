# Virtual constructor pattern
The base in the algorithm creation design is the virtual constructor pattern. It is a very useful pattern in C++ where you do not know the concrete type of the class you want to create. In our case the user chooses an algorithm name in the GUI list and the converter is expected to create an algorithm object from this name. This is realized using the virtual constructor pattern, let's take a look at the most basic case of this pattern.

```c++
class Base
{
public:
  virtual ~Base(){}
  
  // Interface for children
  virtual void action() = 0;

  // Decides which child class to create
  // from the key used. This is the actual
  // "virtual constructor".
  static Base* Create(const std::string& key);

};

Base* Base::Create(const std::string* key)
{
  if (key == "something")
  {
    return new Derived1();
  }
  return new Derived2();
  
{

class Derived1
{
public:
  virtual ~Derived1(){}

  // Action implementation for Derived1.
  virtual void action();
}

class Derived2
{
public:
  virtual ~Derived2(){}

  // Action implementation for Derived2.
  virtual void action();
}

int main()
{
  Base* p1 = Base::Create("something");
  p1->action(); // Action for Derived1.

  Base* p2 = Base::Create("something else");
  p2->action(); // Action for Derived2.
}
```

# Curiously recurring template pattern
