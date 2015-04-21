# Инструкция по сборке документации на Windows

Перечисленные ниже действия помогут собрать(скомпилировать) документацию к PostgreSQL на платформе Windows.
Использовались PostgreSQL 9.3.1 и Windows7

## Действия
1. Скачать исходники [PostgreSQL 9.3.1](http://www.postgresql.org/ftp/source/v9.3.1/)

2. Распаковать в папку, например `с:\postgresql-9.3.1`  
Далее: `%PG_HOME%`

3. Установить [ActiveState Perl](http://www.activestate.com)

4. Распаковать docbook софт в одну папку (далее `c:\docroot`) согласно разделу [16.1.6. Building the Documentation](http://www.postgresql.org/docs/9.3/static/install-windows-full.html#AEN26341)
, а именно:
 * OpenJade 1.3.1-2 в поддиректорию `c:\docroot\openjade-1.3.1`
 * DocBook DTD 4.2 в поддиректорию `c:\docroot\docbook`
 * DocBook DSSSL 1.79 в поддиректорию `c:\docroot\docbook-dsssl-1.79`
 * ISO character entities в поддиректорию `c:\docroot\docbook`

5. Создать файл `%PG_HOME%\doc\src\sgml\version.sgml`  
Содержание файла:  
    ```
    <!ENTITY version "9.3.1">
    <!ENTITY majorversion "9.3">
    ```  
Этот файл должен создаваться в процессе сборки postgresql, но т.к. нас интересует только работа с документацией, то создаем самостоятельно.

6. Создать файл `%PG_HOME%\src\tools\msvc\buildenv.pl`  
Содержание файла:
    ```
    $ENV{DOCROOT}='c:\docroot';
    $ENV{SP_ENCODING}='utf-8';
    ```  
Переменная `SP_ENCODING` нужна, чтобы корректно отображались ссылки с навигацией docbook (смотри далее п.8)

7. В файле `%PG_HOME%\doc\src\sgml\stylesheet.dsl`  
    Найти и заменить:  
    ```
    charset=ISO-8859-1
    ```
    на:  
    ```
    charset=utf-8
    ```
    Именно после этой замены генерируемые html файлы будут содержать  
   ```
    <META HTTP-EQUIV="Content-Type" CONTENT="text/html; charset=utf-8">
    ```
    и браузер сможет корректно отображать русские буквы

8. В файле `%PG_HOME%\doc\src\sgml\postgres.sgml`  
    Найти и заменить:  
    ```
    <book id="postgres">
    ```
    на:  
    ```
    <book id="postgres" lang="ru">
    ```
    DOCBOOK поддреживает русский язык и добавление `lang="ru"` позволит перевести ссылки со встроенной навигацией: Содержание, Пред., След., Глава, Начало, Уровень выше и т.д.

9. Переименовать исходный каталог с html документацией  
    ```
    %PG_HOME%\doc\src\sgml\html` -> `%PG_HOME%\doc\src\sgml\html.orig
    ```

10. Внести изменения в исходные файлы документации  
(`%PG_HOME%\doc\src\sgml\*.sgml`)  
Кодировка файлов: UTF-8

11. Скомпилировать html документацию:  
    ```
    %PG_HOME%\src\tools\msvc\builddoc.bat html
    ```

12. Полная сборка документации может занимать продолжительное время (у меня около минуты). Для ускорения процесса можно закомментировать исходные sgml-файлы, сборка которых не требуется. Это делается в файле  
`%PG_HOME%\doc\src\sgml\filelist.sgml`  

13. Смотрим результат в файле:
    `%PG_HOME%\doc\src\sgml\html\index.html`  
