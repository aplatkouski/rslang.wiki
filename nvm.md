# `.nvmrc`

Почитать про `nvm` можно в краткой заметки [Меденджер версий JavaScript](https://guides.hexlet.io/version_managers/).

Подробная инструкция по устанвке [quick-tip-multiple-versions-node-nvm](https://www.sitepoint.com/quick-tip-multiple-versions-node-nvm/)

Кратко:

1. необходимо его установить:

  ```sh
  curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash
  ```

2. Далее в директории с проектом у кторого настроен `nvm` (присутсвует файл `.nvmrc`) выполнить команду:

  ```sh
  nvm use
  ```

## Обновление `nvm`

Для периодического обновления `nvm` можно использовать скрипт:

```sh
#!/bin/sh

set -e

cd ~/.nvm/

git fetch --tags
TAG=$(git describe --tags `git rev-list --tags --max-count=1`)
echo "Checking out tag $TAG..."
git checkout "$TAG"

. ~/.nvm/nvm.sh

```

## Примечание

WebStrom IDE при запуске использует системные настройки (`PATH`) 
и если в IDE запускать скрипты из `package.json` встроенными средствами, то
 будет использовано `nodejs` не из `.nvmrc`, а системная, и это может привести
 к ошибке.

**Решение**: запускать WebStrom следующим способом:

1. Перейти в директорию с проектом
2. Выполнить `nvm use`
3. Запустить WebStrom из текущей директории из командной строки, в противном 
случае IDE будет может использовать _отличную_ версию nodejs