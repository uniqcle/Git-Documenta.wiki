
```php
git remote                  # показывает какие репозитории уже настроены
git remote –v               # Чтобы посмотреть, какому URL соответствует сокращённое имя в Git. показать список удалённых репозиториев, связанных с этим

# Добавление/Удаление/Переименование удаленного репозитория
git remote add origin git://github.com/schacon/ticgit.git  # Добавляет origin депозиторий
git remote add test git://github.com/paulboone/ticgit.git  # Добавляет новый удалённый git-репозиторий под именем-сокращением, к которому будет проще обращаться, выполните git remote add [сокращение] [url]
git remote set-url origin url-адрес  # обновить URL-адрес, но так, чтобы при этом не удалять локальный псевдоним
git remote set-url --add origin url-адрес  # использовать origin и при этом отправлять изменения в разные удалённые репозитории
git remote get-url origin        # получить URL-адрес удалённого репозитория
git remote set-url --delete origin https://github.com/uniqcle/html-academy.git   # удалим данный репозиторий из origin
git remote remove origin         # убрать привязку удалённого репозитория с сокр. именем origin
git remote rm origin             # удалить привязку удалённого репозитория
git remote rename origin academy # переименуем origin в academy
git remote show origin           # получить данные об удалённом репозитории 

git push –u origin master  # Отправляет наработки в удаленный репозиторий  git push [удал. сервер] [ветка] git push --set-upstream origin main

git pull origin                    # влить изменения с удалённого репозитория (все ветки)
git pull origin master             # влить изменения с удалённого репозитория (только указанная ветка)

git fetch origin           # скачать все ветки с удаленного репозитория, но не сливать  
git fetch origin master   # то же, но скачивается только указанная ветка
```