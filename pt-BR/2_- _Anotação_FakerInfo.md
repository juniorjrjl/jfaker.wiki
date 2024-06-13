# Configurando os bots

Para você criar o bot que irá melhor te atender em seus testes a seguir vamos explicar as anotações disponíveis e suas configurações nas próximas sessões:

# net.jfaker.annotation.FakerInfo

Anotação usada para marcar a classe que extende `net.datafaker.Faker` e dessa forma apontar a classe que irá gerar a massa de dados de seus bots.

## Propriedades da anotação

**botsConfiguration**: Recebe um array de `net.jfaker.annotation.AutoFakerBot`, é o array que conterá todas as nossas configurações de bots..
