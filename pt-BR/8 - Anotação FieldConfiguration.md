# net.jfaker.annotation.FieldConfiguration
Anotação usada para definir um provider personalizado para alguma propriedade específica de seu bot, para conhecer os provider disponíveis da lib Datafaker clique [aqui](https://www.datafaker.net/documentation/providers/) ou para criar seu próprio provider e utiliza-lo clique (aqui)[https://www.datafaker.net/documentation/custom-providers/]

## Propriedades da anotação

**name**: nome da propriedade do Bot que receberá a configuração personalizada.

**fakerProvider**: código em string que será usado para invokar o provider contido no faker, lembrando que a variável Faker dentro do bot é definida como 'faker', caso queira usar, por exemplo, o nome completo do provider de nomes informe a seguinte string 'faker.name().fullName()'

**BotSource**: Caso sua propriedade seja do tipo de uma classe (ou java.util.List dessa da classe) que você também utilizou para gerar um Bot, informe aqui o Simple name da classe do seu bot.