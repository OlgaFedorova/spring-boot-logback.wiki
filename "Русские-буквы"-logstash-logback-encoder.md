# "Русские буквы" logstash-logback-encoder
По умолчанию доступна кодировка UTF-8, но jackson по умолчанию исключает все не ascii-символы. Поэтому необходимо
переопределить поведение, создав класс, который имплементирует **JsonFactoryDecorator** и отключает эту опцию.

https://github.com/OlgaFedorova/spring-boot-logback/blob/master/config-log/src/main/java/ofedorova/logstash/logback/decorate/NoEscapingJsonFactoryDecorator.java

Затем, конфигурируем encoder, используя созданный класс.

https://github.com/OlgaFedorova/spring-boot-logback/blob/master/config-log/src/main/resources/logback-console-json.xml