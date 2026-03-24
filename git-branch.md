
```php
# Просмотр веток
git branch             # какие ветки есть. Выводит список веток
git branch –a          # --all показать все имеющиеся ветки (в т.ч. на удаленных репозиториях)
git branch -v          # список веток и последний коммит в каждой
git branch -l          # --list локальные ветки по маске. git branch -l "task-*"
git branch -r          # --remotes

# создание ветки
git switch --create new_branch       # альтернативный способ создания ветки и переход на нее -с
git branch new_branch                #Создает ветку но не переключается на нее
git checkout -b new_branch           #Создает ветку и тут же на нее переключается. new_f - название ветки
git checkout -b new-branch  5589877  #создать ветку new-branch, начинающуюся с коммита 5589877

# переключение
git switch master                    # переключиться
git checkout f_3                     #Перейти в указанную ветку. Переключение между ветками. Переход на f_3
git checkout b9533bb                 #переключиться на коммит с указанным хешем
git checkout master                  #вернуться к последнему коммиту в указанной ветке
git switch --detach origin/main      # переключение на удаленную ветку, если было сделано git fetch

# операции с ветками. Переименование/удаление/просмотр
git branch -m [<старое-название-ветки>] <новое-название-ветки>  # переименование ветки
git branch -m new_branch_name        #переименовать локально ТЕКУЩУЮ ветку в new_branch_name 
git branch -d hotfix                 # --delete удалить ветку hotfix 
git branch --delete --force hotfix   # удал. без слияния
git push -d origin hotfix            # --delete удал. на удаленном репозитории

git branch --merged    # показать ветки, уже слитые с активной (их можно удалять)
git branch --no-merged # показать ветки, не слитые с активной
git push origin :old_branch_name new_branch_name  #применить переименование в удаленном репозитории
git branch --unset-upstream          #завершить процесс переименования
git checkout origin/github_branch   
# посмотреть ветку, скачанную с удалённого репозитория (локальной редактируемой копии не создаётся! если нужно редактировать, придётся влить)
git checkout --track origin/github_branch  
# создать локальную ветку github_branch (данные взять из удалённого репозитория с сокр. именем origin, ветка github_branch) и переключиться на неё
```
