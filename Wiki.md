# Соглашения при разработке backend'а

## Оглавление

- [GIT](#git)
    * [История гита](#история-гита)
    * [Pull request](#pull-request)
- [БД и миграции](#бд-и-миграции)
    * [Именование объектов БД](#именование-объектов-бд)
    * [Организация файлов миграций](#организация-файлов-миграций)
    * [Работа с разными схемами](#работа-с-разными-схемами)
        + [JPA](#jpa)
- [CRUD](#crud)
    * [Контроллеры](#контроллеры)
        + [Права пользователя](#права-пользователя)
        + [Иерархическая таблица на клиенте](#иерархическая-таблица-на-клиенте)
        + [Получение доступных сущностей](#получение-доступных-сущностей)
    * [Репозитории](#репозитории)
    * [Вьюшки](#вьюшки)
    * [Валидация](#валидация)
    * [Репозиторий](#репозиторий)
    * [Работа с файлами](#работа-с-файлами)
    * [Работа со словарями](#работа-со-словарями)
        + [Системный словарь](#системный-словарь)
        + [Редактируемый словарь](#редактируемый-словарь)

## GIT

### История гита

- Используем [соглашения о commit'ах]([https://www.conventionalcommits.org/ru/v1.0.0/](https://www.conventionalcommits.org/ru/v1.0.0/))
- По возможности отдаем предпочтение **rebase**, а не **merge**, чтобы без необходимости не создавать commit о слиянии

### Pull request

Работа в команде реализована через Pull request'ы (далее PR) и их Code Review (далее CR).

Алгоритм работы:

1. Создать ветку от `develop`, новую ветку назвать исходя из предполагаемых изменений, например `add-new-entity`,
   `fix-load-files` или `refactor-entity-controller`
2. Вся работа с задачей ведется в новой ветке
3. После завершения работы оформить PR через интерфейс Gogs'а, в _base_ указать ветку `develop`, а в _compare_ ветку с
   изменениями
4. Ожидать CR
5. После согласования изменений при необходимости нужно почистить историю commit'ов (squash и force push своей ветки) и
   актуализировать ветку, если есть конфликты (слить `develop` ветку в свою)
6. Ожидать, пока проводящий CR сольет PR и `develop` ветку

**Для успешного прохождения Code Review, нужно придерживаться следующих правил:**

1. **При создании PR давать внятное название и описание**. Это позволяет проводить CR тем, кто не знаком с контекстом
   задачи.
2. **История изменений содержит атомарные commit'ы**, т.е. одно изменение - один commit. Например, отрефакторил класс и
   исправил баг это два разных commit'а.

В итоге наименование и описание PR должны отвечать на вопрос **"Зачем сделано?"**, а история commit'ов поможет ответить
на вопрос **"Что сделано?"**.

## БД и миграции

***ВСЕ ИЗМЕНЕНИЯ БАЗЫ ДАННЫХ ТОЛЬКО ЧЕРЕЗ МИГРАЦИИ***

### Именование объектов БД

- Все именования должны быть написаны в `snake_case`
- Первичные ключи всегда `id`
- Вторичные ключи `<название таблицы>_id`
- Таблицы именуются в единственном числе
- Для словарей добавляется префикс `dic_<название таблицы>`
- Комментируем все объекты БД по возможности
- Атрибут *примечание* называем `note`
- Атрибут *Площадь* называем `area`
- ВременнЫе атрибуты именуем `<название атрибута>_date`, `<название атрибута>_time`
- Логические атрибуты именуем `is_<название атрибута>`, `can_<название атрибута>`, `has_<название атрибута>`

### Организация файлов миграций

Структура:

```
db.changelog
│   db.changelog-master.xml // файл со всеми ссылками на файлы миграций    
│
└───2022                    // директория года
│   │
│   └───09                  // директория месяца
│       │   06.sql          // файл дня, работа структурой БД
│       │   06-data.sql     // файл дня, работы с содержимым таблиц
│       │   ...
│   
└───2023
    │
    │   ...
```

Каждый `day.sql` файл начинается со строчки `-- liquibase formatted sql`.

Changeset'ы отделяются друг от друга пустой строкой.

Используем следующий шаблон для написания changeset'а:

```postgresql  
-- changeset <username>:<YYYY-MM-DD>-<название changeset'а>  
-- comment: <человекочитаемый комментарий>  
<sql scripts>  
```

После создания миграций нужно указать ссылку на них в файле `db.changelog-master.xml` и поставить
в `application.properties` проекта:

```properties
spring.liquibase.enabled=true
```

### Работа с разными схемами

В БД есть множество схем, у каждой схемы есть свой набор таблиц и прав доступа. По умолчанию они закрыты друг от друга,
если нам нужно поменять это поведение, то необходимо выдать нужные права.

**Пример**: нам нужно создать таблицу `new_table` в схеме `pikzu`, которая будет ссылаться на таблицу `old_table` в
схеме `investment`.

Для этого сначала нужно выдать права на чтение и создание внешних ключей. Добавим changeset с правами в
**gazprom-service** и **выполним миграцию**. После выполненной миграции можно будет писать миграции для `new_table`
в `gazprom-pikzu-service`.

```postgresql
-- changeset username:YYYY-MM-DD-old_table-missing-grant-for-pikzu-user
-- comment: недостающие права для пользователя пикзу для таблицы old_table
GRANT SELECT ON TABLE investment.old_table TO pikzu; -- права на чтение
GRANT REFERENCES ON TABLE investment.old_table TO pikzu; -- права на создание внешних ключей
```

#### JPA

Для работы с таблицей другой схемы, нужно повесить следующие аннотации на сущность:

```java
@Entity
@Table(name = "my_table", schema = "investment")
public class MyTable {
    ...
}
```

## CRUD

Классы для работы с доменными сущностями находятся в пакете `.../gazprom/domain/<название сущности слитно>`.

### Контроллеры

Для endpoint'ов используем следующий шаблон:

```http
/<родительская сущность>/{<родительская сущность>Id}/<дочерняя сущность>
```

Пример:

```http
/investment-project/{investmentProjectId}/confirmation-document
```

Шаблон базовых методов, где Entity - сущность контроллера, а ParentEntity - родительская сущность:

```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/parent-entity/{parentEntityId}/entity")
@FieldDefaults(level = AccessLevel.PRIVATE, makeFinal = true)
public class EntityController {

    EntityService entityService;

    @PostMapping
    public EntityNoCollection create(
            @PathVariable Long parentEntityId,
            @Valid @RequestBody EntityNoCollection view
    ) {
        return entityService.create(parentEntityId, view);
    }

    @GetMapping
    public Page<EntityNoCollection> read(
            @PathVariable Long parentEntityId,
            @FilterParam(cls = Entity.class) BooleanExpression filter,
            Pageable pageable
    ) {
        return entityService.read(parentEntityId, mainDocumentId, filter, pageable);
    }

    // Если нужно клиенту передавать список доступных объектов
    @GetMapping("/available/название-доступной-сущности")
    public Page<EntityNoCollection> readAvailableEntities(
            @PathVariable Long parentEntityId,
            @FilterParam(cls = Entity.class) BooleanExpression filter,
            Pageable pageable
    ) {
        return entityService.readAvailableEntities(parentEntityId, id, filter, pageable);
    }

    @GetMapping("/{id}")
    public EntityNoCollection read(
            @PathVariable Long parentEntityId,
            @PathVariable Long id
    ) {
        return entityService.read(parentEntityId, id);
    }

    @PutMapping("/{id}")
    public EntityNoCollection update(
            @PathVariable Long parentEntityId,
            @PathVariable Long id,
            @Valid @RequestBody EntityNoCollection view
    ) {
        return entityService.update(parentEntityId, id, view);
    }

    @DeleteMapping("/{id}")
    public void delete(
            @PathVariable Long parentEntityId,
            @PathVariable Long id
    ) {
        entityService.delete(parentEntityId, id);
    }
}
```

#### Права пользователя

> TODO: написать пример работы с правами пользователя

#### Иерархическая таблица на клиенте

Для работы с иерархическим представлением данных, клиент использует компонент `treeList`. Для правильной работы
компонента ему необходимо предоставить параметр запроса `parentId`.

Пример:

```java
@GetMapping
public Page<EntityNoCollection> read(
        @PathVariable Long investmentProjectId,
        @RequestParam(required = false) Long parentId,
        @FilterParam(cls = Entity.class) BooleanExpression filter,
        Pageable pageable
){
    ...
}
```

#### Получение доступных сущностей

При необходимости отдать клиенту доступные сущности для добавления/изменения/прикрепления и пр., нужно создать GET метод контроллера, endpoint которого должен выглядеть следующим образом:

```plaintext
@GetMapping("/available/entity")

или

@GetMapping("/{id}/available/entity")
```

### Репозитории
Прячем всякие манипуляции с QueryDSL предикатами в репозитории, e.g. ```WaterBodyRepository::findAllByLandParcelId```.
Если у вас получается так, что вы создаете несколько предикатов для одной сущности, которые вам необходимо комбинировать
(e.g: предикат на актуальные сущности, предикат на сущности из одного проекта), то вы можете выставить сервису методы ```getXPredicate```, которые они уже сами будут комбинировать.

### Вьюшки

Основные вьюшки:

- `EntityNoCollection` - содержит все поля сущности, кроме коллекций
- `EntityBasic` - содержит только примитивные поля и ссылки на словари

Вьюшки по ситуации:

- `EntityRich` - содержит все поля сущности и коллекции
- `EntityNoCollectionFetch<Название другой сущности>` - содержит вложенный `NoCollection`]

### Валидация

Для валидации обязательности заполнения полей используем Bean
Validation ([хорошая статья]([https://reflectoring.io/bean-validation-with-spring-boot/](https://reflectoring.io/bean-validation-with-spring-boot/)))
.

Основные моменты:

- Аннотации валидации вешаем на `NoCollection` вьюшки, если случай не требует обратного.
- Ставим аннотацию `@Valid` на аргументы методов контроллера, которые нужно проверить.
- Ставим аннотацию `@NotBlank` для строковых полей, чтобы не пропускать пустые строки.
- Для всего остального `@NotNull`.
- Для количественных атрибутов нужно ставить аннотацию `@Min(0)`, если он не может быть отрицательным.
- Сообщения при провале валидации используют следующий шаблон: **"Название_сущности должно быть указано"**.

> TODO: описать сложные случаи валидации, требующие создания своих аннотаций

### Репозиторий

Для реализации базовых методов работы с БД, нужно создать интерфейс репозитория, который наследуется от `JpaRepository`
и `QuerydslPredicateExecutor` (последний для query DSL).

Шаблон репозитория:

```java
public interface EntityRepository extends JpaRepository<Entity, Long>, QuerydslPredicateExecutor<Entity> {
}
```

### Работа с файлами

Для создания методов работы с файлами нужно в контроллере унаследоваться от `FileBaseController`, переопределить его
методы и в сущности, участвующей в работе с файлами, реализовать интерфейс `FileIdentifiable`.

Шаблон:

```java
public class EntityController
        extends FileBaseController<Entity, EntityRepository> {

    @Override
    protected void checkViewAccess(Entity object) throws RuntimeException {
        //TODO: права  
    }

    @Override
    protected void checkEditAccess(Entity object) throws RuntimeException {
        //TODO: права  
    }
}
```

```java
public class MyEntity implements FileIdentifiable {  
  
    ...

    @Override
    public String getObjectType() {
        return "myEntity"; // тут пишем название класса, менять потом нельзя  
    }
}
```

### Работа со словарями

Словари находятся в пакете `.../gazprom/domain/dictionaries`.

В шаблонах вместо `dictionary` нужно подставить ваш словарь

#### Системный словарь

Если пользователь не может вносить изменения в словарь, то такой словарь называется системным.

Для системного словаря необходимо создать перечисление и в классе сущности указать необходимые аннотации:

```java
/**
 * НАЗВАНИЕ СЛОВАРЯ
 *
 * @author username, создавшего класс, не обязательно, у нас есть git blame ;)  
 */
@Getter
@RequiredArgsConstructor
@FieldDefaults(level = AccessLevel.PRIVATE, makeFinal = true)
public enum Dictionary {

    VALUE_ONE("Название записи"),
    VALUE_TWO("Название записи"),
    SOME_VALUE("Название записи"),
    OTHER("Название записи");

    String value;
}
```

```java
public class MyEntity {  
  
    ...

    /**
     * НАЗВАНИЕ СЛОВАРЯ 
     */
    @Enumerated(EnumType.STRING)
    @Column(name = "dictionary")
    Dictionary dictionary;
}
```

**Не создавать** перечисления, которые ссылаются на другие перечисления, если они будут показываться на клиенте, так как
нельзя будет культурно реализовать фильтрацию и сортировку этих полей. Вместо этого лучше создать таблицу, с запретом на
редактирование записей (флаг `is_read_only = true`).

#### Редактируемый словарь

Если пользователь может менять содержание словаря, то такие словари называются редактируемыми.

Для редактируемого словаря необходимо создать сущность, репозиторий, контроллер и унаследовать их от абстрактных
классов:

```java
/**
 * НАЗВАНИЕ СЛОВАРЯ
 *
 * @author username, создавшего класс, не обязательно, у нас есть git blame ;)  
 */
@Getter
@Setter
@Entity(name = "dic_dictionary")
public class Dictionary extends AbstractDictionary {
}
```

```java
@RestController
@RequestMapping("/dictionary")
@Transactional
public class DictionaryController extends DictionaryBaseController<DictionaryRepository, Dictionary> {
    protected DictionaryController(DictionaryRepository repo) {
        super(repo);
    }
}
```