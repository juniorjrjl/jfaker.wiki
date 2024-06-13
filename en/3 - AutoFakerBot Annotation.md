# net.jfaker.annotation.AutoFakerBot

Annotation with bot generation configuration.

## Annotation properties

**abstractBotQualifiedName**: Qualified name of bot's superclass, for understand better this configuration click [here](9%20-%20Customize%20your%20Bots.md).

**generatedInstance**: Qualified name of class who will be generate by bot ex.: `com.my.domain.model.UserModel`

**packageToGenerate**: package where your bot will be generated.

**generatedInstanceSuperClass**: If you want work with polymorphic bot, here you enter with a class/interface implemented/extended by generated class.

**botClassName**: Name of bot class, if you want customize, by defaul a generated bot will have a generated class name plus sufix "Bot" ex.: UserEntity generates UserEntityBot.

**botBuildStrategy**: property to define who build method will input data in generated instances, please check [BotBuildStrategy`](/en/4%20-%20BotBuildStrategy%20Annotation.md)


