# High level description.
This module implements business logic of application.
It invokes data base layer repositories, converts entities to VOs and DTOs and provides methods like give, remove, save and others.

# Value Objects
In the package [ru.akhitev.organizer.logic.business.vo](https://github.com/aleksei-khitev/it-organizer/tree/ui_based_on_spring_mvc/it-organizer-business-logic/src/main/java/ru/akhitev/organizer/logic/business/vo) value objects are situated.
They are immutable objects just for show in menus, lists and something like this.

# Data Transfer Objects
In the package [ru.akhitev.organizer.logic.business.dto](https://github.com/aleksei-khitev/it-organizer/tree/ui_based_on_spring_mvc/it-organizer-business-logic/src/main/java/ru/akhitev/organizer/logic/business/dto) data transfer objects are situated.
They are mutable objects which are used in UI forms.

# Converters
The aim of converters is to create VO, DTO or their lists from entity. And make entity from them.
They are situated in the package [ru.akhitev.organizer.logic.business.converter](https://github.com/aleksei-khitev/it-organizer/tree/ui_based_on_spring_mvc/it-organizer-business-logic/src/main/java/ru/akhitev/organizer/logic/business/converter).
Generally:
* prepare{some name}ForShow creates collection of VOs
* prepare{some name}ForEdit creates DTO
* merge{DTO name}To{entity name} prepares an entity for saving. If there is no entity (in case, it's a new one), a new instance will be created and used. In another case an existed one will be used.

# Services
Services are situated in the package [ru.akhitev.organizer.logic.business.service](https://github.com/aleksei-khitev/it-organizer/tree/ui_based_on_spring_mvc/it-organizer-business-logic/src/main/java/ru/akhitev/organizer/logic/business/service)
The aim of service is to provide give, remove and save DTOs and VOs.
A service uses converters, repositories and other services.
No one else should use data base layer.
ProjectService and TicketService have activeProject and activeTicket fields, which are used ti show and save correctly subobjects.


