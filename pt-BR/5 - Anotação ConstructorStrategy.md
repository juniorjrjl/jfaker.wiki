# net.jfaker.annotation.ConstructorStrategy

configuração usada para informar que o método build deve usar o construtor da classe para criar uma nova instância, somente a presença dessa anotação é o suficiente para a estratégia funcionar, por padrão será usado o construtor publico com o maior número de argumentos

## Propriedades da anotação

**argsNames**: caso queira especificar o construtor que será usado aqui deve ser informado o nome dos argumentos do construtor na mesma ordem que foram definidos

**fieldsInitNull**: caso queira que por padrão sua classe tenha uma ou mais propriedades nulas aqui deve ser informado o nome da proriedade

**fieldsConfiguration**: caso deseje usar uma configuração personalizada de qual provider deve vir os dados da propriedade, deve-se usar essa configuração

**ignoreConfig** Ignorar essa propriedade, ela é usada somente para desativar a configuração.
