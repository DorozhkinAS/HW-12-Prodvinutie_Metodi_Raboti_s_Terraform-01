# Домашнее задание "Продвинутые методы работы с Terraform" - Дорожкин Артем

### Задание 1

1. Возьмите из [демонстрации к лекции готовый код](https://github.com/netology-code/ter-homeworks/tree/main/04/demonstration1) для создания ВМ с помощью remote модуля.
2. Создайте 1 ВМ, используя данный модуль. В файле cloud-init.yml необходимо использовать переменную для ssh ключа вместо хардкода. Передайте ssh-ключ в функцию template_file в блоке vars ={} .

### Ответ

```
variable "ssh-authorized-keys" {
  description = "ssh"
  type        = list(string)
  default     = ["~/.ssh/id_rsa.pub"]
}
```
   
Воспользуйтесь [**примером**](https://oneuptime.com/blog/post/2026-03-02-how-to-use-cloud-init-with-terraform-for-ubuntu-provisioning/view). Обратите внимание что ssh-authorized-keys принимает в себя список, а не строку!
3. Добавьте в файл cloud-init.yml установку nginx.

### Ответ

```
#cloud-config
users:
  - name: ubuntu
    groups: sudo
    shell: /bin/bash
    sudo: ['ALL=(ALL) NOPASSWD:ALL']
    ssh_authorized_keys:
      - ${ssh-authorized-keys} 
package_update: true
package_upgrade: false
packages:
 - vim
 - nginx
```

4. Предоставьте скриншот подключения к консоли и вывод команды ```sudo nginx -t```.

<img width="536" height="138" alt="11111" src="https://github.com/user-attachments/assets/6decb5a7-1bfe-4787-8315-e88128c5a598" />

------

### Задание 2

1. Напишите локальный модуль vpc, который будет создавать 2 ресурса: **одну** сеть и **одну** подсеть в зоне, объявленной при вызове модуля, например: ```ru-central1-a```.

### Ответ 

```

resource "yandex_vpc_network" "develop" {
  name = var.env_name
}

resource "yandex_vpc_subnet" "develop" {
  name           = "${var.env_name}-${var.zone}"
  zone           = var.zone
  network_id     = yandex_vpc_network.develop.id
  v4_cidr_blocks = [var.cidr]
}

```

2. Вы должны передать в модуль переменные с названием сети, zone и v4_cidr_blocks.

### Ответ 

```
variable "env_name" {
  type    = string
  description = "name"
}

variable "zone" {
  type    = string
  description = "zone"
}

variable "cidr" {
  type    = string
  description = "CIDR"
}
```

3. Модуль должен возвращать в root module с помощью output информацию о yandex_vpc_subnet. Пришлите скриншот информации из terraform console о своем модуле. Пример: > module.vpc_dev

### Ответ 

![](https://github.com/teplodizain/-Terraform/blob/main/jpg/terraform/terraform_4.2.3.png)

4. Замените ресурсы yandex_vpc_network и yandex_vpc_subnet созданным модулем. Не забудьте передать необходимые параметры сети из модуля vpc в модуль с виртуальной машиной.

### Ответ 

```
module "test-vm" {
  source          = "git::https://github.com/udjin10/yandex_compute_instance.git?ref=main"
  env_name        = "develop"
  network_id      = module.network.vpc_network  
  subnet_zones    = ["ru-central1-a"]
  subnet_ids      = [ module.network.vpc_subnet ]
  instance_name   = "web"
  instance_count  = 1
  image_family    = "ubuntu-2004-lts"
  public_ip       = true
  
  metadata = {
      user-data          = data.template_file.cloudinit.rendered #Р”Р»СЏ РґРµРјРѕРЅСЃС‚СЂР°С†РёРё в„–3
      serial-port-enable = 1
  }

}

```

5. Откройте terraform console и предоставьте скриншот содержимого модуля. Пример: > module.vpc_dev.

### Ответ 

![](https://github.com/teplodizain/-Terraform/blob/main/jpg/terraform/terraform_4.2.5.png)

6. Сгенерируйте документацию к модулю с помощью terraform-docs.

### Ответ 

![](https://github.com/teplodizain/-Terraform/blob/main/jpg/terraform/terraform_4.2.6.png)
 
 
Пример вызова

```
module "vpc_dev" {
  source       = "./vpc"
  env_name     = "develop"
  zone = "ru-central1-a"
  cidr = "10.0.1.0/24"
}
```

### Задание 3
1. Выведите список ресурсов в стейте.

### Ответ

```
terraform state list
```

![](https://github.com/teplodizain/-Terraform/blob/main/jpg/terraform/terraform_4.2.7.png)

2. Полностью удалите из стейта модуль vpc.
 
### Ответ

```
terraform state rm 'module.network'
```

![](https://github.com/teplodizain/-Terraform/blob/main/jpg/terraform/terraform_4.3.3.png)

3. Полностью удалите из стейта модуль vm.

### Ответ

```
terraform state rm 'module.test-vm'
```

![](https://github.com/teplodizain/-Terraform/blob/main/jpg/terraform/terraform_4.3.1.png)

4. Импортируйте всё обратно. Проверьте terraform plan. Изменений быть не должно.

### Ответ

```
terraform import 'module.test-vm.yandex_compute_instance.vm[0]' fhms0kbhl1rs46vuoan2 #<VM.ID>
```

![](https://github.com/teplodizain/-Terraform/blob/main/jpg/terraform/terraform_4.3.4.png)

```
terraform import 'module.network.yandex_vpc_network.develop' enpes5n3j2ifjs92gj4b  #<VM.ID>
```

![](https://github.com/teplodizain/-Terraform/blob/main/jpg/terraform/terraform_4.3.5.png)

```
terraform import 'module.network.yandex_vpc_subnet.develop ' e9bj9po0gg05kut3eu89  #<VM.ID>
```

![](https://github.com/teplodizain/-Terraform/blob/main/jpg/terraform/terraform_4.3.6.png)
   
Приложите список выполненных команд и скриншоты процессы.

[Домашнее задание 4 в git](https://github.com/teplodizain/teplodizain/tree/main/terraform/04/demonstration1)
