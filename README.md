1. Зависимости из репозитория успешно скачаны

2. Файл .gitignore изучен, конфиденциальные данные допустимо сохранять в файле personal.auto.tfvars

3. "result": "vQ7Lqch8vxne0kEj"

4. Найденные ошибки исправлены:

5. Исправленный код:

terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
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

resource "docker_image" "nginx" { # пропущен nginx 
  name         = "nginx:latest"
  keep_locally = true
}

resource "docker_container" "nginx" { # лишний символ "1" в nginx
  image = docker_image.nginx.image_id
  name  = "example_${random_password.random_string.result}" # лишний _FAKE, в атрибуте result "Т" верхнего регистра 

  ports {
    internal = 80
    external = 9090
  }
}

Вывод команды docker ps

CONTAINER ID   IMAGE          COMMAND                  CREATED              STATUS              PORTS                  NAMES
027a2274dfff   6a3df739b631   "/docker-entrypoint.…"   About a minute ago   Up About a minute   0.0.0.0:9090->80/tcp   example_vQ7Lqch8vxne0kEj

Вывод команды docker ps после перенаименования

CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS         PORTS                  NAMES
a32788528b6a   6a3df739b631   "/docker-entrypoint.…"   10 seconds ago   Up 9 seconds   0.0.0.0:9090->80/tcp   hello_world

Использования ключа -auto-approve может привести к некорректным изменениям в окружении или даже к удалению окружения, в виду отсутствия подтверждения пользователем применямых изменений.

Использование ключа -auto-approve может быть полезно при автоматизации, при выолнения изменений без участия пользователя

7. Содержимое файла terraform.tfstate:

{
  "version": 4,
  "terraform_version": "1.17.3",
  "serial": 11,
  "lineage": "a05aa3db-7f37-7d79-a1ef-80e00197e068",
  "outputs": {},
  "resources": [],
  "check_results": null
}

8. nginx:latest не был удалён из-за параметра keep_locally = true
keep_locally (Boolean) If true, then the Docker image won't be deleted on destroy operation. If this is false, it will delete the image from the docker local storage on destroy operation.
 