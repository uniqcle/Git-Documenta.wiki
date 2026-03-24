### ```git config```

```php 
git --version                              #Узнать последнюю версию
system                                     # All users
global                                     # All repos of the current user
local                                      # The current repo
git config --global user.name "uniqcle"    #Настройка пользователя и емейл. 
git config --global user.email uniqcle@yandex.ru
git config --global core.editor "code --wait"   //VS Code by default
git config --global -e                          //open config file

git config --global core.autocrlf true   //on Windows
git config --global core.autocrlf input  //on Linux/Mac
git config –-list                          #Выдает список конфигурации 
#Если что-то одно нужно показать 
git config user.name                   
git config user.email     
git config --system init.defaultBranch master # изменения названия ветки по умолчанию
                 
git config –-unset-all –-global user.email #Удаление определенной настройки 
git init                                   #создать новый проект в текущей папке 
git init folder-name                       #создать новый проект в указанной папке
git config --list --global --show-origin   # путь до настроек --local --global --system
git status --short                         # -s о статусах файлов в укороченном формате

git config --global core.autocrlf true
```
