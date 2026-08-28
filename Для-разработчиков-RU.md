Основной класс для получения доступа к сервисам API - [sawfowl.synapse.api.Synapse](https://github.com/SawFowl/Synapse/blob/main/synapse-api/src/main/java/sawfowl/synapse/api/Synapse.java)

### Создание локализаций для вашего плагина.

Используйте сервис `LocaleService`.
Для начала вам необходимо создать вашу коллекцию локализаций. Обратите внимание, что при этом будет выполнена проверка на наличие ранее созданных файлов локализаций и попытка их загрузить, если они есть. По окончании загрузки сервера Synapse начнет отслеживать изменения в файлах локализаций, по этому рекомендуется создавать их как можно раньше.
```java
@Plugin(
    id = "pluginid",
    authors = {"Вы"},
    dependencies = {
        @Dependency(id = "synapse")
    },
    version = "1.0.0"
)
public class Main {

    private LocalesList<T> locales; // T - Ваш сериализуемый класс локализации. Если вы не хотите использовать сериализуемые классы, то можете указать `Translation` или `?`. Можно указать ваш интерфейс или абстрактный класс вашей локализации. Ваш класс должен расширять интерфейс Translation.

    @Inject
    public Main(ProxyServer server, @DataDirectory Path dataDirectory, PluginContainer container) {
        // Какой-то ваш код.
        locales = LocaleService.get().createLocales(container, LocaleConfig.class); // `LocaleConfig.class` - Ваш сериализуемый конфиг локализации. Если не используете, то укажите `null`. Тут недопустимо указывать интерфейс или абстрактный класс.
        // Вариант с сериализуемым классом конфигурации.
        // Вы можете указать класс или создать объект этого класса.
        // Обязательно создавайте локализацию по умолчанию - Locales.DEFAULT.
        // Вы так же можете выбрать один из семи вариантов загрузчиков конфигурации. Обратите внимание, что не все из них поддерживают комментарии. Администратор сервера может переопределить ваш выбор через конфигурацию Synapse.
        // При использовании сериализуемых классов не будет разницы в производительности между различными форматами конфигураций.
        if(!locales.contains(Locales.DEFAULT)) locales.createReferencedTranslation(ConfigTypes.GEYSER_YAML, Locales.DEFAULT, LocaleConfig.class);
        // Получение конфига. Вы получите экземпляр вашего сериализуемого класса.
        locales.getAsReferenced(Locales.DEFAULT);
        // Вариант без сериализуемых классов конфигураций
        if(!locales.contains(Locales.DEFAULT)) {
            PluginLocale locale = locales.createSimpleTranslation(ConfigTypes.GEYSER_YAML, Locales.DEFAULT);
            // Вам будет необходимо заполнить вашу конфигурацию.
            // Метод `addIfNotExist` добавит объект, если секция не существует.
            // Секция указывается последней, в данном случае это массив строк `"Config", "Path"`.
            locale.addIfNotExist(Component.text("Какой-то текст"), "Комментарий", "Config", "Path");
            // Получение объекта. Используйте тот способ, который вам будет более удобен.
            // Обратите внимание, что при использовании данного варианта работы с конфигурацией вы каждый раз будете выполнять десериализацию объектов, что может немного снизить производительность вашего кода.
            Component var1 = locale.getComponent("Config", "Path");
            try {
                Component var2 = locale.getRootNode().node("Config", "Path").get(Component.class);
            } catch (SerializationException e) {
                e.printStackTrace();
            }
        }
        // Получение конфига локализации и необходимых объектов без сериализуемых классов.
        locales.getSimple(Locales.DEFAULT);
        Component var1 = locale.getComponent("Config", "Path");
        // Какой-то ваш код.
    }

}
```
-----------------
### Создание конфигурации вашего плагина.

Если вы будете в сериализуемом классе вашей конфигурации использовать аннотацию `@LocalizedComment` для комментариев, то необходимо сначала создать локализации, иначе комментарии не будут сгенерированы.
```java
@Plugin(
    id = "pluginid",
    authors = {"Вы"},
    dependencies = {
        @Dependency(id = "synapse")
    },
    version = "1.0.0"
)
public class Main {

    private ReferencedConfig<SerializableConfig> referencedConfig; // Config - Ваш сериализуемый класс.
    private Config config; // Простой конфиг.

    @Inject
    public Main(ProxyServer server, @DataDirectory Path dataDirectory, PluginContainer container) {
        // Какой-то ваш код.
        // Создание конфигурации с сериализуемым классом.
        referencedConfig = ConfigurationService.get()
                               .createReferencedConfig(container, SerializableConfig.class)
                               .setPath(dataDirectory)
                               .setName("Config")
                               // Тут вы должны выбрать один из семи вариантов загрузчиков конфигурации. Обратите внимание, что не все из них поддерживают комментарии. Администратор сервера может переопределить ваш выбор через конфигурацию Synapse.
                               .setType(ConfigTypes.GEYSER_YAML)
                               .build();
        // Получение экземпляра вашего сериализуемого класса конфигурации.
        referencedConfig.get();
        // Создание простого конфига без сериализуемых классов. В некоторых случаях это может быть удобнее.
        // Заполнение простого конфига выполняется аналогично примеру с локализацией без сериализуемых классов.
        config = ConfigurationService.get()
                     .createSimpleConfig(container)
                     .setName("Config")
                     .setPath(configDir)
                     .setType(ConfigTypes.GEYSER_YAML)
                     .build();
        // Какой-то ваш код.
    }


}
```
---------------------

### Использование BuilderService
Данный сервис позволяет вам зарегистрировать ваши конструкторы объектов.
Вы можете посмотреть пример регистрации вашего билдера в [коде](https://github.com/SawFowl/Synapse/blob/af2bcbc08c443cc9c21ac07b26c497db3c5ff907/synapse-plugin/src/main/java/sawfowl/synapse/implementapi/services/IBuilderService.java#L31) Synapse. Обратите внимание, что `Supplier` должен всегда возвращать новый экземпляр вашего билдера.

### CallbackSevice
Вам нет необходимости на прямую обращаться к этому сервису. Все что вам нужно это использование интерфейсов `Callback` и `Pagination`.
Интерфейс `Callback` позволит сделать ваше сообщение кликабельным с выполнением на прокси сервере вашего произвольного кода. Это может быть полезно, если вы хотите запросить подтверждение у игрока какого-либо действия или просто добавить какие-то кнопки в чате. Вы можете сделать действие одноразовым или установить условия для доступности его выполнения. \
Интерфейс `Pagination` позволяет создавать целые многостраничные меню или справочные сообщения. Вы можете его комбинировать с `Callback` для того, что бы строки выполняли какие-то определенные действия. Меню может быть и одностраничным без показа номеров страниц и стрелок для пролистывания, если число предоставленных строк меньше установленного вами ограничения для конкретного меню. Ну используйте ограничение в 0 строк или отрицательное значение!

Примеры использования:
```java
void exampleCallback() {
    Player player = ...;
    Component component = Component.text("Какой-то текст").clickEvent(Callback.of(source -> {
        // Ваш код, который будет выполнен, если игрок кликнет по сообщению.
    }));
    player.sendMessage(component);
}

void examplePagination() {
    Player player = ...;
    Component component1 = Component.text("Какой-то текст").clickEvent(Callback.of(source -> {
        // Ваш код, который будет выполнен, если игрок кликнет по сообщению.
    }));
    Component component2 = Component.text("Какой-то текст").clickEvent(Callback.of(source -> {
        // Ваш код, который будет выполнен, если игрок кликнет по сообщению.
    }));
    Pagination.builder(10)
        .header(Component.text("Заголовок"))
        .padding('=', TextColor.color(120, 120, 120))
        .content(Arrays.asList(component1, component2))
        .build();
}
```
### LoggerService
Данный сервис содержит всего 2 метода для создания логеров с небольшим количеством методов и поддержкой преобразования цветов в консольные варианты.
Нет смысла приводить для него примеры.

### PlaceholderService
Данный сервис позволяет изменять текст в сообщениях без постоянного перечисления того, что нужно заменить. В отличие от классического PlaceholderAPI при использовании этого сервиса требуется каждый раз указывать объекты из которых будут получаться данные для замены текста. Это может быть полезно, если объект из которого необходимо получить данные не тот, который по умолчанию будет использовать PlaceholderAPI. По сути это дополнение для интерфейса `Text`, который существует для упрощения работы с текстом, в том числе для выполнения множественных замен.
Пример регистрации плейсхолдеров можно увидеть в [коде](https://github.com/SawFowl/Synapse/blob/af2bcbc08c443cc9c21ac07b26c497db3c5ff907/synapse-plugin/src/main/java/sawfowl/synapse/implementapi/services/IPlaceholderService.java#L22) Synapse. Там же можно увидеть варианты плейсхолдеров по умолчанию для применения их в вашем тексте.
Пример использования:
```java
void exampleUsePlaceholders() {
    Player player1 = ...;
    Player player2 = ...;
    YourObject yourObject = ...;
    Component component = ...;
    Component altReplace = Component.text("n/a"); // Альтернативный текст для реплейса, если плейсхолдер поддерживает его использование и выполняется условие для его применения. Можно использовать пустой `Component`
    // В данном примере данные для подмены текста будут браться из объектов player2 и yourObject. Для yourObject необходимо, что бы был зарегистрирован плейсхолдер. Для player2 плейсхолдер зарегистрирован по умолчанию.
    player1.sendMessage(PlaceholderService.get().apply(component, altReplace, player2, yourObject).get());
}
```
### Использование ServiceProvider.
Этот интерфейс позволяет вам обращаться к зарегистрированным в Synapse сервисам. По умолчанию зарегистрированы следующие сервисы: BuilderService, CallbackSevice, CommandService, ConfigurationService, LocaleService, LoggerService, PlaceholderService. Так же в качестве сервиса зарегистрирован ProxyServer, так что вам нет нужды самостоятельно сохранять ссылку на него при загрузке вашего плагина. \
В Synapse так же существует интерфейс для сервиса экономики - EconomyService. Но он не имеет реализации. Подразумевается, что другой плагин должен создать реализацию для синхронизации экономики между серверами и прокси сервером. EconomyService частично схож с API экономики в SpongeAPI.
Для доступа к с ServiceProvider используйте основной класс API - Synapse.
Пример регистрации сервиса можно увидеть в [коде](https://github.com/SawFowl/Synapse/blob/af2bcbc08c443cc9c21ac07b26c497db3c5ff907/synapse-plugin/src/main/java/sawfowl/synapse/implementapi/services/IServiceProvider.java#L38) Synapse.
Пример получения сервиса можно увидеть в любом из интерфейсов сервисов по умолчанию или в главном классе Synapse.
Пример регистрации слушателя регистрации сервисов:
```java
@Plugin(
    id = "pluginid",
    authors = {"Вы"},
    dependencies = {
        @Dependency(id = "synapse")
    },
    version = "1.0.0"
)
public class Main {

    private EconomyService economyService;

    @Inject
    public Main(ProxyServer server, @DataDirectory Path dataDirectory, PluginContainer container) {
        // Какой-то ваш код.
        // В качестве примера выбран нереализованный сервис экономики.
    }
}
```