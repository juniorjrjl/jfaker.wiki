# net.jfaker.annotation.SetterStrategy

Essa estratégia define que o método build do Bot ira popular sua instancia com dados aleatórios a partir dos setters publicos disponíveis em sua classe, somente a presença dessa configuração já é suficiente para o uso correto dela

## Propriedades da anotação

**fieldsInitNull**: caso queira que por padrão sua classe tenha uma ou mais propriedades nulas aqui deve ser informado o nome da proriedade

**fieldsConfiguration**: caso deseje usar uma configuração personalizada de qual provider deve vir os dados da propriedade, deve-se usar essa configuração

**settersToIgnore**: Caso queira que algum setter de sua classe não seja usado no bot, informar todos os setters aqui nesse campo

**ignoreConfig** Ignorar essa propriedade, ela é usada somente para desativar a configuração.
