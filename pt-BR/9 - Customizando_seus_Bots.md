# Customizando seus Bots
Todos os Bots gerados irão herdar a classe abstratda `net.jfaker.bot.AbstractBot` que possui 2 métodos:

`build()`: método que gera uma instancia com dados aleatórios, esse método é abstrado e implementado nos Bots gerados.

`build(long size)`: método que gera uma lista de bots usando o método anterior, esse está devidamente implementado na classe

Agora vamos imaginar que você precise implementar novos comportamentos em seus Bots. Por exemplo você quer que os Bots gerados já sejam salvos em seu banco de dados, você deseja que seu Bot retorne um json, isso é perfeitamente possível, para isso siga os seguintes passos:

1 - Crie uma classe que extenda a classe `net.jfaker.bot.AbstractBot` e crie nela os métodos que você precisa disponibilizar, lembrando que ela deve manter o construtor sem argumentos e você deve informar nos parâmetros da sua classe o que você for precisar ( ex.: passar um repository, uma instancia de alguma classe responsável por serializar seu bot por parâmetro)

2 - Na configuração do seu bot, na anotação @AutoFakerBot informar o Qualified Name da sua classe customizada na propriedade `abstractBotQualifiedName`

3 - Pronto dessa forma quando o seu Bot for gerado ele irá implementar a sua classe customizada