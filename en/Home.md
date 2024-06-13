# Introduction
Welcome a JFaker wiki, here you will find all you need to use JFaker in your projects

## What is a JFaker

JFaker is a lib who use annotation processor to create bot class who create instances of your project class with random  data for you worry only to create your test, follow a test example with and without JFaker:

imagine you be testing a class who maps some object to another

code example without JFaker (fixed data)
```
// configuraçoes da sua classe com sua lib de testes
void mapTest(){
    var entity = new UserEntity();
    entity.setId(1);
    entity.setName("name");
    var dto = testClass.toDTO(entity);
    //asserções do seu código
}
```
code example with JFaker (with random data to make your test more dynamic)
```
// configuraçoes da sua classe com sua lib de testes
void mapTest(){
    var entity = UserEntityBot
        .builder()
        .build();
    var dto = testClass.toDTO(entity);
    //asserções do seu código
}
```
The best part about this is who the UserEntityBot class is generated each time you will do a build using a simple configuration

## Starting with JFaker

Make a follow steps

1- For use JFaker in your project, just add a follow dependencies:

```
```
JFaker use a Datafaker lib in bots for generate random data ( for more informations how Datafaker works [here](https://www.datafaker.net) have a link for Datafaker's documentation)

2 - Extends a class `net.datafaker.Faker` from Datafaker lib and we will start a configure your bots

```
//imports

@FakerInfo(
    botsConfiguration = {
        @AutoFakerBot(
            generatedInstance = "br.com.sample.UserEntity",
            packageToGenerate = "br.com.sample.bot",
            botBuildStrategy = @BotBuildStrategy(
                setterStrategy = @SetterStrategy
            )
        )
    }
)
public class MyCustomFaker extends Faker {

}

```

In a previous code we say to generate a bot for UserEntity class in a package `br.com.sample.bot` and the bot will input data using setters class method.

Now you are ready to use your UserEntityBot who will have a code looks like a follow code:

```
// imports omitidos
public class UserEntityBot extends AbstractBot<UserEntity> {
    private MyCustomFaker faker = new MyCustomFaker();

    private Supplier<Long> id = () -> (long) faker.number().positive();
    private Supplier<String> name = () -> faker.lorem().word();

    public BookModelBot withId(final Supplier<Long> id) {
        this.id = id;
        return this;
    }

    public BookModelBot withName(final Supplier<String> name) {
        this.name = name;
        return this;
    }

    public BookModel build() {
        var userEntity = new br.com.sample.UserEntity();
        userEntity.setId(id.get());
        userEntity.setName(name.get());
        return userEntity;
    }
}

```

Is possible to populate your instance using other strategies (check in a documentation a section where we say about @BotBuildStrategy [here](8%20-%20FieldConfiguration%20Annotation.md) )

How you looks like our bot allow to define a fixed data for tests where we need some specific information in a class property, for this we use a with methods

All generated bots by defaul extend a class `AbstractBot` to provide some methods. A build method without arguments for create a single instance with random data and a overload who receive a long argument and generate a list with X instances, where X is a number input in build argument ( for more informations about `AbstractBot` class click [here](9%20-%20Customize%20your%20Bots.md))

Todos os bots gerados por padrão irão extender a classe

[português brasileiro](../pt-BR/Home.md)