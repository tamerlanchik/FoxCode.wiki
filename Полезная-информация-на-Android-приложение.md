### Структура файлов проекта
Все полезные основные файлы каждого проекта Android находятся в `%project_name%/app/src/main/`:
* `res/` - файлы стилей, строк, картинки, assets и т.д. - ресурсы
* `java/` - код Java
* `cpp/` - код на C/C++

Тесты находятся в `%project_name%/app/src/`:
* `androidTest/` - интеграционные тесты -эмуляция действий пользователя на экране. Выполняются на устройстве/эмуляторе. На данный момент используется фреймворк _Espresso._
* `test/` - юнит-тесты модулей приложения. Выполняются непосредственно в среде разработки без участия устройства.

Создано несколько Android-проектов. 
* FoxMap-Java_1 - чисто на Java для разработки и отладки GUI **(Неактуально)**
* FoxMapNative_1 - основной на данный момент проект.
* OpenGL-Tests - десктопный вариант рисовательного модуля. Как оказалось, сразу на андроиде отлаживать OpenGL жутко долго и муторно. Все обновления графики сначала здесь.

### Схема приложения 
_(Схемы периодически обновляются в процессе разработки)_
* [Общая UML-диаграмма.](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.drawio#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Ftamerlanchik%2FFoxCode%2FAndreid%2FAndroid%2520App%2FUntitled%2520Diagram.drawio)
[Описание.](https://github.com/tamerlanchik/FoxCode/blob/Andreid/Android%20App/UML-Description.txt)

* Подробные диаграммы блоков База Данных, Поисковик маршрута, Сетевика - [см. здесь](https://github.com/tamerlanchik/FoxCode/wiki/%D0%94%D0%B8%D0%B0%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D1%8B)

### Полезные материалы
* Разработка под Android:
    * [Книжка-самоучитель](http://mirknig.su/knigi/programming/190298-android-programmirovanie-dlya-professionalov-3-e-izdanie.html) по общей разработке. На Java. Есть всё.
    * [Самоучитель](http://clc.am/dvOLEw) по разработке на NDK (C/C++).
* OpenGL-ES
    * [предыдущий пункт].
    * Краткий цикл [статей](https://startandroid.ru/ru/uroki/vse-uroki-spiskom/398-urok-169-opengl-shejdery.html) с простейшими примерами. Отличные пояснения. Код на Java.
    * [Репозиторий](https://github.com/googlesamples/android-ndk/tree/master/) примеров для NDK. Самый простой для понимания пример - [sensor-graph](https://github.com/googlesamples/android-ndk/tree/master/sensor-graph).
    * Цикл [статей](https://habr.com/ru/post/310790/) по общей теории OpenGL.