You have mutiple ways of binding classes into the _TriteJectionModule_.
The following binding options are in _TriteJection_:
1. Automatic bind class
1. Bind class using your own instance
1. Multibind class this would mean you could handle something while its binding. For example cache it somewhere else then where the TriteJection it does.
1. Interface binding to and class that inherts it
---

In order to use the automatic binder all you need to do in your TriteJectionModule class is:
```java
public class ExampleModule extends TriteJectionModule {

    @Override
    public void bindings() {
        // This will make an automatic binding into ExampleClass
        bind(ExampleClass.class).asEagerSingleton();
    }
}
```

In case you have an class you would like to use in the example class we do that as follow:
```java
public class ExampleClass {

    public void doSomething() {
        System.out.println("I just did something");
    }
}

public class ExampleClass2 {

    @TriteJect 
    private ExampleClass exampleClass
    
    // Alternative way:
    @TriteJect
    public ExampleClass2(ExampleClass exampleClass){
        this.exampleClass = exampleClass;
    }

    public void handle() {
        exampleClass.doSomething();
    }
}

// Your module for the above setup would look like:
public class ExampleModule extends TriteJectionModule {

    @Override
    public void bindings() {
        bind(ExampleClass.class).asEagerSingleton();
        bind(ExampleClass2.class).asEagerSingleton();
    }
}
```
---
Binding classes to you're own instance allows you to parse values into the constructor without having to inject them all. In order to do this all we have to do is this:
```Java
public class ExampleClass {

    public ExampleClass(String message) {
        System.out.println(message);
    }
}

// Your module for the above setup would look like:
public class ExampleModule extends TriteJectionModule {

    @Override
    public void bindings() {
        bind(ExampleClass.class).toInstance(new ExampleClass("I just did something")).asEagerSingleton();
    }
}
```

---
The main purpose of multibinding is that it allows you to do something else with the instance while injection. The way we create multibindings and register them looks as followed:
```java
public class ExampleMultiBinding implements TriteJectionMultiBinder {

    @Override
    public Class<?> getMultiBindingClass() {
        return Cache.class;
    }

    @Override
    public void handleMultiBinding(Object triteJectionBindingInstance) {
        Cache.getBindings().put(triteJectionBindingInstance.getClass(), 99);
    }
}

public class Cache {

    private static Map<Class<?>, Integer> bindings = new HashMap<>();

    public static Map<Class<?>, Integer> getBindings() {
        return bindings;
    }

}

// Your module for the above setup would look like:
public class ExampleModule extends TriteJectionModule {

    @Override
    public void bindings() {
        bind(MultiBinderInject.class).toMultiBinder(Cache.class).asEagerSingleton();
    }

    @Override
    public List<TriteJectionMultiBinder> registerMultiBindings() {
        return Collections.singletonList(new ExampleMultiBinding());
    }
}
```
---
Binding you're class using your own interface is done by the TriteNamed annotation:
```java
public interface ExampleInterface {

    public void handle() {}
}

public class ExampleClass implements ExampleInterface {
    
    @Override
    public void handle() {
        System.out.println("Executing the interface method");
    }
}

public class ExampleClass2 {

    @TriteNamed("ExampleClass")
    private ExampleClass exampleClass

    // Alternative way:
    @TriteJect
    public ExampleClass2(@TriteNamed("ExampleClass") ExampleClass exampleClass){
        this.exampleClass = exampleClass;
    }

    public void execute() {
        exampleClass.doSomething();
    }
}

// Your module for the above setup would look like:
public class ExampleModule extends TriteJectionModule {

    @Override
    public void bindings() {
        bind(ExampleInterface.class).annotatedWith("ExampleClass").to(ExampleClass.class).asEagerSingleton();
        bind(ExampleClass2.class).asEagerSingleton();
    }
}
```