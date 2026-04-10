# Программы для работы с git 
- [GitHub Desktop](https://github.com/apps/desktop)
- [GitKraken](https://www.gitkraken.com/)

## Добавим все файлы проекта в нам будующий commit
git add .
## Или так
git add --all

## Если хотим добавить конкретный файл то можно так
git add <имя_файла> 

## Теперь создаем commit. Обязательно указываем комментарий.
## И не забываем про кавычки
git commit -m "<комментарий>"

## Добавление нвоой ветки
git branch [name]

## Переключение ветки 
git checkout [name]

## Создание и переключение ветки 
git checkout -b [name]

## Слияние ветки
git merge [name]
