# net.jfaker.annotation.ConstructorStrategy

This strategy say to build method use a class constructor to fill instances, if you just use this annotation and change none property is enough for works well, by default is used a public constructor with more argumentos.

## Propriedades da anotação

**argsNames**: if you want specify a construtor used enter here with arguments name in same declared order.

**fieldsInitNull**: If you want by defaul your class have one or more properties with null value enter here with names.

**fieldsConfiguration**: If you want use a custom configurarion about provider use to fill property, use this configuration.

**ignoreConfig** Ignore this property, it's used only to inactive a configuration.
