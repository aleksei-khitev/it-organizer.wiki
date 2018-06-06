# High level description.
This module is responsible for launching the Organizing and for work of UI, based on Spring Boot.

# Spring Boot
The main class for Spring Boot is [ru.akhitev.organizer.Main](https://github.com/aleksei-khitev/it-organizer/blob/ui_based_on_spring_mvc/it-organizer-web/src/main/java/ru/akhitev/organizer/Main.java).
Server port, data base and other settings are set in the configuration file [resources/application.yml](https://github.com/aleksei-khitev/it-organizer/blob/ui_based_on_spring_mvc/it-organizer-web/src/main/resources/application.yml).

# Controllers
Controllers are situated in the package [ru.akhitev.organizer.web.controller](https://github.com/aleksei-khitev/it-organizer/tree/ui_based_on_spring_mvc/it-organizer-web/src/main/java/ru/akhitev/organizer/web/controller).
Controllers are extended from the [AbstractController](https://github.com/aleksei-khitev/it-organizer/blob/ui_based_on_spring_mvc/it-organizer-web/src/main/java/ru/akhitev/organizer/web/controller/AbstractController.java), where I set fields for redirection and view addresses.
Controllers use services from the [it-organizer-business-logic](https://github.com/aleksei-khitev/it-organizer/wiki/it-organizer-business-logic) module.

# Aspect
For now there is only one aspect, made for forming navigation bar on every controller operation with model.

# View
View of the project is based on [Thymeleaf](https://www.thymeleaf.org/).
The head section was moved to the [fragments/layout.html](https://github.com/aleksei-khitev/it-organizer/blob/ui_based_on_spring_mvc/it-organizer-web/src/main/resources/templates/fragments/layout.html).
The navigation panels was moved to the [fragments/navigation.html](https://github.com/aleksei-khitev/it-organizer/blob/ui_based_on_spring_mvc/it-organizer-web/src/main/resources/templates/fragments/navigation.html).
Text editors are transformed to rich editors by [nicEdit](http://nicedit.com/) java script library.
For good appearance, [glyphicon](https://glyphicons.com/) via bootstrap was used.
