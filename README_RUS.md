# xUnitRevitMod - Revit плагин для запуска тестов на базе xUnit

![xunit2](https://user-images.githubusercontent.com/2679513/88958499-77809980-d298-11ea-84b6-e0749790ffc5.gif)

## Введение

xUnitRevit использует speckle.xunit.runner.wpf, который является форком xunit.runner.wpf, позволяя легко разрабатывать и запускать xUnit тесты в Revit.

### Структура

Этот репозиторий состоит из 2 проектов:

- **xUnitRevitRunner**: собственно надстройка Revit
- **xUnitRevitUtils**: вспомогательная библиотека для передачи данных Revit в библиотеки тестов при их запуске

## Начало работы

Для создания и запуска первых модульных тестов с xUnitRevitMod требуется всего несколько шагов:

1. создайте копию [файла-образца конфигурации](xUnitRevitRunner/xUnitRevitRunnerShared/config_sample.json) и переименуйте копию на `config.json`
2. следуйте инструкциям [здесь](#configuration) для настройки файла конфигурации
2. скомпилируйте/установите xUnitRevitRunner
3. создайте библиотеку тестов
4. запустите Revit, откройте надстройку xUnitRevitRunner и выберите библиотеку тестов

### Компиляция/установка xUnitRevit

После клонирования этого репозитория всё, что вам нужно сделать для запуска xUnitRevitRunner, это скомпилировать проект, соответствующий вашей версии Revit в режиме **Debug**

**Это скомпилирует проект и скопирует его dll-файлы в папку надстроек Revit** `%appdata%\\Autodesk\\Revit\\Addins`.

Вы также можете скомпилировать проект в режиме **Release** и вручную скопировать собранные файлы из `xunit-Revit\\Release`.

### Создание библиотеки тестов

Создание библиотеки тестов довольно простое, мы постарались сделать это максимально простым!

Просто следуйте приведённым ниже шагам для Revit 2021:

- создайте новый проект библиотеки классов .net framework (4.8 для Revit 2021)
- добавьте пакеты NuGet
  - `xunit (2.4.1)`
  - `xUnitRevitUtils.2021`

Вот и всё, теперь мы можем начать добавлять наши тесты.

#### Написание простого теста

Для выполнения почти любой операции с API Revit вам нужна ссылка на активный документ, и здесь в игру вступает xUnitRevitUtils со своим статическим классом `xru`. Код ниже показывает, как его использовать для получения списка стен и проверки их свойств.

Полный код: https://github.com/Speckle-Next/xUnitRevit/blob/master/SampleLibrary/SampleTest.cs

```csharp
  [Fact]
public void WallsHaveVolume()
{
  var testModel = GetTestModel("walls.rvt");
  var doc = xru.OpenDoc(testModel);

  var walls = new FilteredElementCollector(doc).WhereElementIsNotElementType().OfCategory(BuiltInCategory.OST_Walls).ToElements();

  foreach(var wall in walls)
  {
    var volumeParam = wall.get_Parameter(BuiltInParameter.HOST_VOLUME_COMPUTED);
    Assert.NotNull(volumeParam);
    Assert.True(volumeParam.AsDouble() > 0);
  }
  doc.Close(false);
}
```

#### Написание тестов с фиксtures

Для обмена контекстом между тестами xUnit использует [fixtures](https://xunit.net/docs/shared-context). Мы можем использовать фиксtures, например, для открытия модели Revit только один раз и использования её на нескольких тестах.

Давайте посмотрим на пример, полный код: https://github.com/Speckle-Next/xUnitRevit/blob/master/SampleLibrary/TestWithFixture.cs

```csharp
public class DocFixture : IDisposable
{
  public Document Doc { get; set; }
  public IList<Element> Walls { get; set; }


  public DocFixture()
  {
    var testModel = Utils.GetTestModel("walls.rvt");
    Doc = xru.OpenDoc(testModel);

    Walls = new FilteredElementCollector(Doc).WhereElementIsNotElementType().OfCategory(BuiltInCategory.OST_Walls).ToElements();
  }

  public void Dispose()
  {
  }
}
public class TestWithFixture : IClassFixture<DocFixture>
{
  DocFixture fixture; 
  public TestWithFixture(DocFixture fixture)
  {
    this.fixture = fixture;
  }

  [Fact]
  public void CountWalls()
  {
    Assert.Equal(4, fixture.Walls.Count);
  }

  [Fact]
  public void WallOffset()
  {
    var wall = fixture.Doc.GetElement(new ElementId(346573));
    var param = wall.get_Parameter(BuiltInParameter.WALL_BASE_OFFSET);
    var baseOffset = UnitUtils.ConvertFromInternalUnits(param.AsDouble(), param.DisplayUnitType);

    Assert.Equal(2000, baseOffset);
  }
}
```

#### Написание тестов с использованием транзакций Revit

Ещё одной особенностью xUnitRevitUtils является то, что она предлагает вспомогательный метод для запуска транзакций, так что вам не нужно об этом беспокоиться ! Проверьте пример ниже: https://github.com/Speckle-Next/xUnitRevit/blob/master/SampleLibrary/TestWithFixture.cs

```csharp
[Fact]
public void MoveWallsUp()
{
  var walls = fixture.Walls.Where(x => x.Id.IntegerValue != 346573);

  xru.RunInTransaction(() =>
  {
    foreach(var wall in walls)
    {
      var param = wall.get_Parameter(BuiltInParameter.WALL_BASE_OFFSET);
      var baseOffset = UnitUtils.ConvertToInternalUnits(2000, param.DisplayUnitType);
      param.Set(baseOffset);
    }
  }, fixture.Doc)
  .Wait(); // Важно! Подождите завершения действия

  foreach (var wall in walls)
  {
    var param = wall.get_Parameter(BuiltInParameter.WALL_BASE_OFFSET);
    var baseOffset = UnitUtils.ConvertFromInternalUnits(param.AsDouble(), param.DisplayUnitType);
    Assert.Equal(2000, baseOffset);
  }
}
```

![image](https://user-images.githubusercontent.com/2679513/88953549-025d9600-d291-11ea-8ec4-58c85c84c5aa.png)

## Дополнительные примечания

### Конфигурация

Мы добавили несколько дополнительных параметров для таких же ленивых разработчиков, как я, чтобы помочь ускорить частое тестирование библиотеки тестов. Вы увидите `config_sample.json` в корне проекта. Скопируйте файл и переименуйте копию на `config.json` и установите `copy local = true`. Затем вы сможете настроить

- `startupAssemblies`: если установлено, автоматически загружает набор сборок при запуске xUnitRevit
- `autoStart`: если true, автоматически открывает окно xUnitRevit после загрузки Revit

### Блокировка Dll

Dll-файлы, загруженные xUnitRevit, загружаются в AppDomain Revit, поэтому невозможно перекомпилировать их до закрытия Revit (даже если вы видите опцию автоматической перезагрузки в интерфейсе). Но не отчаивайтесь, начиная с Revit 2020 можно *редактировать и продолжать* ваш код во время отладки, поэтому вам не придётся перезапускать Revit каждый раз.
