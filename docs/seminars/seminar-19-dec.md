# Учёт ИТ-ресурсов · Семинар 19 декабря 2026 года

**[Выступление группы и ответы на вопросы](team-speech.md)** · [Схема обслуживания сервера](team-speech.md#схема-примера) · [Инспекции](inspections.md) · [Разбор замечаний](actions.md) · [Вопросы заказчику](decisions.md)

Как обслуживание одного сервера затронет два сервиса? По этому примеру можно показать все шесть разделов проекта. В первой графе собраны бизнес-требования, системные требования и требования к ПО. Для показа на семинаре испытания вынесены на отдельные страницы. В спецификациях сохранена графа «Проверка» по действующему стандарту.

## Материалы по разделам

[Общая постановка задачи 0.11](../requirements/problem-statement.md) · [Четыре замечания к общей части](review-problem-statement.md#постановка) · [№58](https://github.com/kosrusal/it_resource_accounting/issues/58)

| Три уровня требований | Проект СПО | Испытания | Проверки | Задачи по ПЗ и ССТ |
|---|---|---|---|---|
| [Учёт ресурсов](requirements-accounting.md) | [СПО-УЧ 0.1](../requirements/sw-accounting.md) | [32](tests-accounting.md) | [Все три документа](review-accounting.md) | [№59](https://github.com/kosrusal/it_resource_accounting/issues/59) и [№65](https://github.com/kosrusal/it_resource_accounting/issues/65) |
| [Свободные мощности](requirements-capacity.md) | [СПО-МОЩ 0.1](../requirements/sw-capacity.md) | [10](tests-capacity.md) | [Все три документа](review-capacity.md) | [№60](https://github.com/kosrusal/it_resource_accounting/issues/60) и [№66](https://github.com/kosrusal/it_resource_accounting/issues/66) |
| [Обслуживание и внедрение](requirements-maintenance.md) | [СПО-РР 0.1](../requirements/sw-maintenance.md) | [16](tests-maintenance.md) | [Все три документа](review-maintenance.md) | [№61](https://github.com/kosrusal/it_resource_accounting/issues/61) и [№67](https://github.com/kosrusal/it_resource_accounting/issues/67) |
| [Предупреждения](requirements-notifications.md) | [СПО-УВД 0.1](../requirements/sw-notifications.md) | [15](tests-notifications.md) | [Все три документа](review-notifications.md) | [№62](https://github.com/kosrusal/it_resource_accounting/issues/62) и [№68](https://github.com/kosrusal/it_resource_accounting/issues/68) |
| [Права доступа](requirements-access-rights.md) | [СПО-ПРВ 0.1](../requirements/sw-access-rights.md) | [15](tests-access-rights.md) | [Все три документа](review-access-rights.md) | [№63](https://github.com/kosrusal/it_resource_accounting/issues/63) и [№69](https://github.com/kosrusal/it_resource_accounting/issues/69) |
| [База знаний](requirements-knowledge-base.md) | [СПО-БЗ 0.1](../requirements/sw-knowledge-base.md) | [14](tests-knowledge-base.md) | [Все три документа](review-knowledge-base.md) | [№64](https://github.com/kosrusal/it_resource_accounting/issues/64) и [№70](https://github.com/kosrusal/it_resource_accounting/issues/70) |

## Что показать преподавателям

1. **Как принимается документ.** Открыть [план разработки, §2](../../process/development-plan.md), [план управления конфигурацией, §6–8](../../process/configuration-management.md), [стандарт разработки требований](../../process/requirements-standard.md) и [порядок проверки](../../process/verification-plan.md). Показать реальный пример [ПЗ-УЧ 0.7](https://github.com/kosrusal/it_resource_accounting/blob/d5119fd90b40e85d5a73802af278a4a3ba04fe59/docs/requirements/accounting.md) → [ПИ-УЧ-08](https://github.com/kosrusal/it_resource_accounting/blob/d5119fd90b40e85d5a73802af278a4a3ba04fe59/docs/verification/pi-accounting-08.md) → [принятая ПЗ-УЧ 1.0](https://github.com/kosrusal/it_resource_accounting/blob/07408589f6031f2ff9aea041e1ea5d5d9340466f/docs/requirements/accounting.md). Сверить проверенную редакцию, вопросы, заключение и подписи. У [текущей ПЗ-УЧ 1.5](../requirements/accounting.md) статус «Черновик».
2. **Как из задачи получается испытание.** В [базе знаний](requirements-knowledge-base.md) пройти от З-10 через БТ-БЗ-06 и СТ-БЗ-07 к ТП-БЗ-07. Затем открыть [И-БЗ-07](tests-knowledge-base.md). Сначала у статьи есть связь только с сервисом А. После выбора А и Б обе связи должны сохраниться. Все [137 цепочек](chains.md) можно проверить в [таблицах прямых и обратных связей](coverage.md).
3. **Как устраняется замечание.** Сопоставить [ПЗ-БЗ 0.9](review-knowledge-base.md#постановка) и [предложение 0.10](proposal-knowledge-base.md). Число отрицательных ответов снизилось с четырёх до двух. [Повторная проверка](review-knowledge-base.md#повторная-проверка) оставила открытыми совмещение ролей и создание статьи из выполняемой работы. Предмет [№64](https://github.com/kosrusal/it_resource_accounting/issues/64) — версия 0.9.

## Что удалось проверить

В первую версию входят 16 из 17 задач заказчика. Изменение прав во внешних сервисах (З-16) отложено. Проверены связи между 72 бизнес-требованиями, 93 системными требованиями и 102 требованиями к ПО. Для каждого требования к ПО описано одно испытание. Испытания ещё не проводились.

| Предварительно проверено | Документов | Вопросов | Ответов «нет» |
|---|---|---|---|
| Общая постановка и шесть разделов | 7 | 234 | 21 |
| Спецификации системных требований (ССТ) | 6 | 168 | 21 |
| Проекты спецификаций требований к ПО (СПО) | 6 | 168 | 12 |
| Всего | 19 | 570 | 54 |

[Рабочие протоколы](inspections.md) содержат полные формулировки вопросов и места замечаний. Для всех 19 документов предварительное заключение — «доработать». [Основания выводов](evidence.md) и [предложения по исправлению](actions.md) вынесены отдельно. Повторная проверка ПЗ-БЗ 0.10 в итог таблицы не входит. По [ПФИ §7](../../process/inspection-procedure.md) предварительная проверка сохраняет статус документа.

## Вопросы к семинару

| Участник | Что обсудить |
|---|---|
| Дмитрий Тихонов | Как зафиксировать проверяемую версию и кто сможет независимо проверить переданные документы? |
| Руслан Косолапов | Какие параметры оборудования обязательны и какие объекты можно обслуживать? Как ответ повлияет на общую часть и ССТ? |
| Кирилл Письмеров | Должен ли идентификатор быть уникальным ([№53](https://github.com/kosrusal/it_resource_accounting/issues/53))? Считать ли свободной станцию, которую не нашли при обходе? |
| Иван Курышкин | В каких случаях допустимо складывать свободные мощности разных серверов? |
| Марсель Байбурин | Можно ли создать работу до выбора дат и когда она становится запланированной? |
| Александр | Включает ли право изменения право чтения? На какие данные сервиса оно распространяется? |
| Арсений Богомолов | Сколько писем отправить, если работу запланировали ровно за час до начала ([№54](https://github.com/kosrusal/it_resource_accounting/issues/54))? |
| Михаил Мигунов | Что видит сотрудник с двумя ролями? Готовы ли специалисты отмечать уровень частей статьи при сохранении ([решение по №55](https://github.com/kosrusal/it_resource_accounting/issues/55#issuecomment-7841835176))? |

## От проекта к принятой спецификации

После итоговых инспекций общей части и разделов постановки нужен анализ связей задач с бизнес-требованиями ([№71](https://github.com/kosrusal/it_resource_accounting/issues/71)). Для проверки ССТ конкретного раздела нужны принятые общая часть и этот раздел. Для ССТ-УЧ, ССТ-УВД и ССТ-БЗ учитываются также решения по №53–55. После принятия всех ССТ требуется анализ связей с бизнес-требованиями ([№72](https://github.com/kosrusal/it_resource_accounting/issues/72)).

Ниже приведены исходные редакции для шести проектов. После принятия соответствующей ССТ можно оформить задачу на выпуск СПО этого раздела. Номера задач в таблице относятся к инспекциям ССТ.

| Источник проекта | Проверка ССТ | Проект на сверку | Требований к ПО | Вопросы с ответом «нет» в СПО |
|---|---|---|---|---|
| [ССТ-УЧ 0.11](../requirements/sys-accounting.md) | [№65](https://github.com/kosrusal/it_resource_accounting/issues/65) | [СПО-УЧ 0.1](../requirements/sw-accounting.md) | 32 | Ф-11, Э-02 |
| [ССТ-МОЩ 0.6](../requirements/sys-capacity.md) | [№66](https://github.com/kosrusal/it_resource_accounting/issues/66) | [СПО-МОЩ 0.1](../requirements/sw-capacity.md) | 10 | Ф-11 |
| [ССТ-РР 0.5](../requirements/sys-maintenance.md) | [№67](https://github.com/kosrusal/it_resource_accounting/issues/67) | [СПО-РР 0.1](../requirements/sw-maintenance.md) | 16 | Ф-11, Э-05 |
| [ССТ-УВД 0.12](../requirements/sys-notifications.md) | [№68](https://github.com/kosrusal/it_resource_accounting/issues/68) | [СПО-УВД 0.1](../requirements/sw-notifications.md) | 15 | Ф-11, Э-05 |
| [ССТ-ПРВ 0.9](../requirements/sys-access-rights.md) | [№69](https://github.com/kosrusal/it_resource_accounting/issues/69) | [СПО-ПРВ 0.1](../requirements/sw-access-rights.md) | 15 | Ф-11, Э-05 |
| [ССТ-БЗ 0.6](../requirements/sys-knowledge-base.md) | [№70](https://github.com/kosrusal/it_resource_accounting/issues/70) | [СПО-БЗ 0.1](../requirements/sw-knowledge-base.md) | 14 | Ф-11, Э-05, Э-07 |

1. Сравнить принятый источник с редакцией в таблице. Проверить автора, версию, формулировки, номера и испытания. [Прежние номера](requirement-numbers.md) сохраняются за прежними требованиями.
2. Передать точную редакцию СПО на независимую проверку. При замечаниях изменить версию и повторить инспекцию. Для принятия нужны все ответы «да», отсутствие открытых замечаний, заключение «принять» и подписи инспектора и ведущего.
3. По принятым документам независимо проверить связи в обе стороны. У каждого СТ должно быть уточнение. Для каждого ТП требуется основание и испытание с исходным состоянием, действием и ожидаемым результатом. Этап завершается после принятия всех СПО и подтверждения покрытия по [ПВР §8](../../process/verification-plan.md).
