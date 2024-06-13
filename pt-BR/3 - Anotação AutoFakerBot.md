# net.jfaker.annotation.AutoFakerBot

Anotação com a configuração de geração do bot.

## Propriedades da anotação

**abstractBotQualifiedName**: Qualified Name da classe que será pai do seu bot, para entender melhor essa configuração clique [aqui](9%20-%20Customizando%20seus%20Bots.md).

**generatedInstance**: Qualified Name da classe que será gerada pelo seu bot ex.: `com.my.domain.model.UserModel`

**packageToGenerate**: package onde o seu bot irá ser gerado.

**generatedInstanceSuperClass**: Caso você queira trabalhar com bots polimórficos, aqui você informa a classe/interface que sua classe que será gerada extende/implementa.

**botClassName**: Nome da sua classe de bot, caso queira configurar, caso contrário por padrão a classe terá o nome da classe que ele gera com o sufixo "Bot" ex.: UserEntity gera UserEntityBot.

**botBuildStrategy**: propriedade responsável por configurar a forma que o método build irá gerar as instancias, consultar a sessão [BotBuildStrategy](4%20-%20Anotação%20BotBuildStrategy.md)
