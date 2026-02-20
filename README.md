# Лаба 3 — JavaFX (Преподаватели и Дисциплины)

## Требования
- JDK 23 (JAVA_HOME указывает на JDK 23)
- Maven 3.6+

## Запуск
В cmd в папке проекта:
```bat
set "JAVA_HOME=C:\Program Files\Java\jdk-23"
set "PATH=%JAVA_HOME%\bin;%PATH%"
mvn -q clean javafx:run
```

## Структура
- `src/main/java/{MainApp.java, Teacher.java, TeacherOverviewController.java, RootLayoutController.java}`
- `src/main/resources/view/{RootLayout.fxml, TeacherOverview.fxml}`

Основано на части 1: https://code.makery.ch/ru/library/javafx-tutorial/part1/
