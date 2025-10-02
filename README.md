## **Задача 1: Установка необходимого ПО**

### Шаги:

1. **Установка VirtualBox**  
   На Ubuntu 20.04 можно установить из официальных репозиториев:
   ```bash
   sudo apt update
   sudo apt install virtualbox virtualbox-ext-pack
   ```

2. **Установка Vagrant**  
   Рекомендуется версия 2.3.4. Скачайте и установите её:
   ```bash
   wget https://releases.hashicorp.com/vagrant/2.3.4/vagrant_2.3.4-1_amd64.deb
   sudo dpkg -i vagrant_2.3.4-1_amd64.deb
   ```

3. **Установка Packer**  
   Установите версию 1.9.x:
   ```bash
   wget https://releases.hashicorp.com/packer/1.9.4/packer_1.9.4_linux_amd64.zip
   sudo unzip packer_1.9.4_linux_amd64.zip -d /usr/local/bin/
   ```

4. **Установка Yandex Cloud CLI**  
   Следуйте инструкции:
   ```bash
   curl -sSL https://storage.yandexcloud.net/yandexcloud-yc/install.sh | bash
   source ~/.bashrc
   yc init
   ```

5. **Установка плагина Packer для Yandex Cloud**  
   Выполните:
   ```bash
   packer plugins install github.com/hashicorp/yandex
   ```

---

## **Задача 2: Работа с Vagrant и VirtualBox**

### Шаги:

1. **Проверка SSH-ключа**  
   Выполните:
   ```bash
   ls ~/.ssh/id_ed25519
   ```
   Если файла нет — создайте:
   ```bash
   ssh-keygen -t ed25519
   ```

2. **Создание ВМ с помощью Vagrant**  
   Перейдите в папку `src` и выполните:
   ```bash
   vagrant up
   ```

3. **Проверка установки Docker**  
   Подключитесь к ВМ:
   ```bash
   vagrant ssh
   ```
   И выполните:
   ```bash
   docker version && docker compose version
   ```

4. **Если возникает ошибка 404**  
   Скачайте образ вручную с [Vagrant Cloud](https://app.vagrantup.com/bento/boxes/ubuntu-20.04), затем:
   ```bash
   vagrant box add bento/ubuntu-20.04 /path/to/downloaded/file.box
   ```

---

## **Задача 3: Сборка образа с Packer для Yandex Cloud**

### Шаги:

1. **Редактирование файла Packer**  
   Откройте `mydebian.json.pkr.hcl` или `mydebian.json` и добавьте в секцию `provisioners` установку Docker, htop и tmux.

   Пример для `mydebian.json.pkr.hcl`:
   ```hcl
   provisioner "shell" {
     inline = [
       "sudo apt-get update",
       "sudo apt-get install -y apt-transport-https ca-certificates curl gnupg",
       "curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg",
       "echo 'deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian bullseye stable' | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null",
       "sudo apt-get update",
       "sudo apt-get install -y docker-ce docker-ce-cli containerd.io htop tmux"
     ]
   }
   ```

2. **Сборка образа**  
   Выполните:
   ```bash
   packer build mydebian.json.pkr.hcl
   ```

3. **Поиск образа в веб-консоли**  
   - Залогиньтесь в [Yandex Cloud Console](https://console.cloud.yandex.ru).
   - Перейдите в раздел **Compute Cloud** → **Images**.
   - Найдите свой образ по имени.

4. **Поиск образа через yc cli**  
   Выполните:
   ```bash
   yc compute image list
   ```

5. **Создание ВМ из образа**  
   Используйте команду:
   ```bash
   yc compute instance create \
     --name new-vm \
     --image-id <ID_ВАШЕГО_ОБРАЗА> \
     --ssh-key ~/.ssh/id_ed25519.pub
   ```

6. **Проверка установки Docker**  
   Подключитесь к ВМ:
   ```bash
   ssh debian@<IP_ВАШЕЙ_ВМ>
   ```
   И выполните:
   ```bash
   docker --version
   ```

7. **Удаление ВМ и образа**  
   Удалите ВМ:
   ```bash
   yc compute instance delete new-vm
   ```
   Удалите образ:
   ```bash
   yc compute image delete <ID_ВАШЕГО_ОБРАЗА>
   ```

---

### **Примечания:**
- Если вы работаете на Windows, обратите внимание на рекомендации по отключению Hyper-V.
- Если вложенная виртуализация недоступна, можно ограничиться сборкой образа Packer без запуска ВМ в VirtualBox.
