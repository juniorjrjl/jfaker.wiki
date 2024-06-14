# net.jfaker.annotation.BuilderStrategy

Essa estratégia define que a instância será criada a partir de uma classe builder, além de colocar essa anotação será necessário também realizar algumas configurações em suas propriedades

## Propriedades da anotação

**instantiateMethod**: aqui é possível escolher se o builder será invocado a partir de um método estático da classe (ex.: UserEntity.builder()) que será construida usando a opção `STATIC_METHOD_CLASS` (opção padrão) ou se o builder será instanciado dentro do método build (ex.: new UserEntity.UserEntityBuilder(), new UserEntityBuilder()) usando a opção `DIRECT_INSTANTIATE`

**builderQualifiedName**: Qualified Name da classe builder que será usada para criar a instância.

**builderClassIsInner**: informar true (opção padrão) se o builder for uma inner class, caso contrário informar false

**staticBuilderInvocation**: caso tenha optado pela configuração `STATIC_METHOD_CLASS`, informar aqui o nome do método estático que retorna uma instancia do builder

**prefixMethods**: informar o prefixo dos métodos do builder responsáveis por receber os valores que serão repassados para a instância ex.: withName informar o prefixo with (opção padrão), caso não tenha prefixo informar uma string vazia

**buildMethod**: nome do método responsavel por construir as instancia e devolve-la. Valor padrão 'build()'

**fieldsInitNull**: caso queira que por padrão sua classe tenha uma ou mais propriedades nulas aqui deve ser informado o nome da proriedade

**fieldsConfiguration**: caso deseje usar uma configuração personalizada de qual provider deve vir os dados da propriedade, deve-se usar essa configuração

**methodsToIgnore**: caso queira desconsiderar algum método do seu builder, informa-lo aqui.

**ignoreConfig**: Ignorar essa propriedade, ela é usada somente para desativar a configuração.