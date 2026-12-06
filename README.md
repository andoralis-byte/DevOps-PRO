# Итоги выполнения задания

## 1. Загрузка зависимостей

Зависимости из репозитория успешно скачаны.

## 2. Файл `.gitignore`

Файл `.gitignore` изучен. Конфиденциальные данные допустимо сохранять
в файле `personal.auto.tfvars` — он исключён из репозитория.

## 3. Результат генерации

```json
"result": "vQ7Lqch8vxne0kEj"
```

## 4. Найденные и исправленные ошибки

| Ошибка | Исправление |
| --- | --- |
| Пропущено имя образа в `resource "docker_image"` | Добавлен `nginx` |
| Лишний символ `1` в имени ресурса `docker_container` | Убран |
| В значении имени контейнера остался суффикс `_FAKE` | Убран |
| В атрибуте `result` буква `Т` верхнего регистра | Заменена на нижний регистр |

## 5. Исправленный код

```hcl
terraform {
  required_providers {
    docker = {
      source = "kreuzwerker/docker"
    }
  }
  required_version = "~>1.17.0"
}

provider "docker" {}

resource "random_password" "random_string" {
  length      = 16
  special     = false
  min_upper   = 1
  min_lower   = 1
  min_numeric = 1
}

resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = true
}

resource "docker_container" "nginx" {
  image = docker_image.nginx.image_id
  name  = "example_\${random_password.random_string.result}"

  ports {
    internal = 80
    external = 9090
  }
}
```

## 6. Проверка контейнера

Вывод команды `docker ps`:

```
CONTAINER ID   IMAGE          COMMAND                  CREATED              STATUS              PORTS                  NAMES
027a2274dfff   6a3df739b631   "/docker-entrypoint.…"   About a minute ago   Up About a minute   0.0.0.0:9090->80/tcp   example_vQ7Lqch8vxne0kEj
```

Вывод `docker ps` после перенаименования контейнера:

```
CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS         PORTS                  NAMES
a32788528b6a   6a3df739b631   "/docker-entrypoint.…"   10 seconds ago   Up 9 seconds   0.0.0.0:9090->80/tcp   hello_world
```

## 7. Ключ `-auto-approve`

Использование ключа `-auto-approve` может привести к некорректным изменениям
в окружении или даже к его удалению — ввиду отсутствия подтверждения
пользователем применяемых изменений.

При этом ключ полезен при автоматизации, когда изменения выполняются
без участия пользователя.

## 8. Содержимое файла `terraform.tfstate`

```json
{
  "version": 4,
  "terraform_version": "1.17.3",
  "serial": 11,
  "lineage": "a05aa3db-7f37-7d79-a1ef-80e00197e068",
  "outputs": {},
  "resources": [],
  "check_results": null
}
```

## 9. Образ nginx:latest

Образ `nginx:latest` не был удалён из-за параметра `keep_locally = true`.

По документации провайдера:

> `keep_locally` (Boolean) — If true, then the Docker image won't be deleted
> on destroy operation. If this is false, it will delete the image from the
> docker local storage on destroy operation.