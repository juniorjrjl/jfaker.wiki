# net.jfaker.annotation.BuilderStrategy

This strategy say to populate instance using a builder class, for this configurarion works well is necessary make some configurations in your properties.

## Propriedades da anotação

**instantiateMethod**: here you chose if a builder class is invoked by static method inside class (ex.: UserEntity.builder()) using a config `STATIC_METHOD_CLASS` (default value) or if you want instantiate your builder inside bot's build method (ex.: new UserEntity.UserEntityBuilder(), new UserEntityBuilder()) for this use `DIRECT_INSTANTIATE`

**builderQualifiedName**: Qualified Name da classe builder que será usada para criar a instância.

**builderClassIsInner**: input true (default value) if your builder is a inner class, else input 'false'.

**staticBuilderInvocation**: if you use a `STATIC_METHOD_CLASS` option, input here a static method used to return a builder instance.

**prefixMethods**: enter with builder method prefix used to input data in generated class ex.: withName enter with  'with'prefix (default value), if your method has no prefix enter with empty string

**buildMethod**: method used to build instance inside of builder, default value 'build()'

**fieldsInitNull**: If you want by defaul your class have one or more properties with null value enter here with names.

**fieldsConfiguration**: If you want use a custom configurarion about provider use to fill property, use this configuration.

**methodsToIgnore**: If you want ignore some builder method, input method name here.

**ignoreConfig** Ignore this property, it's used only to inactive a configuration.