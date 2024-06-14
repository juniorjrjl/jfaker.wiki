# net.jfaker.annotation.FieldConfiguration
Used for define a custom provider for specific bot property, for more information about available providers in Datafaker click [here](https://www.datafaker.net/documentation/providers/) or to create your provider and use it click (here)[https://www.datafaker.net/documentation/custom-providers/]

## Propriedades da anotação

**name**: bot property name who will receive a custom configuration.

**fakerProvider**: 
string with java code used to invoke a provider in faker, a Faker instance inside of bot is defined like 'faker', if you want to use , for example, a full name method used inside of name provider input a follow string 'faker.name().fullName()'.

**botSource**: 
If your property is a Class (or java.util.List of this class) who you used to generate a bot, enter with a Bot simple name.
