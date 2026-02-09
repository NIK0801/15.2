# Домашнее задание к занятию «Вычислительные мощности. Балансировщики нагрузки»
## Задание 1. Yandex Cloud
Что нужно сделать

1. Создать бакет Object Storage и разместить в нём файл с картинкой:
- Создать бакет в Object Storage с произвольным именем (например, имя_студента_дата).
-  Положить в бакет файл с картинкой.
-   Сделать файл доступным из интернета.
2.  здать группу ВМ в public подсети фиксированного размера с шаблоном LAMP и веб-страницей, содержащей ссылку на картинку из бакета:
-  здать Instance Group с тремя ВМ и шаблоном LAMP. Для LAMP рекомендуется использовать image_id = fd827b91d99psvq5fjit.
-   Для создания стартовой веб-страницы рекомендуется использовать раздел user_data в meta_data.
-  Разместить в стартовой веб-странице шаблонной ВМ ссылку на картинку из бакета.
- Настроить проверку состояния ВМ.
3. Подключить группу к сетевому балансировщику:
- Создать сетевой балансировщик.
- Проверить работоспособность, удалив одну или несколько ВМ.
4. (дополнительно)* Создать Application Load Balancer с использованием Instance group и проверкой состояния.

  # Выполнение задания 1

  
Готовим окружение (результаты в src)
```
https://github.com/Spardoks/Terraform.-Yandex-Cloud
https://github.com/Spardoks/TerraformIntro
https://github.com/Spardoks/cloud_network_configuration
# Terraform v1.11.4
# debian 12
# sa-profile admin for folder
```
Разворачиваем инфраструктуру

```
ssh-keygen -t ed25519 -f ./ed25519 -N ""
yc config profile activate sa-profile
export YC_TOKEN=$(yc iam create-token)
export YC_CLOUD_ID=$(yc config get cloud-id)
export YC_FOLDER_ID=$(yc config get folder-id)
cp .terraformrc ~/.terraformrc
cat > personal.auto.tfvars << EOF
token        = "${YC_TOKEN}"
cloud_id     = "${YC_CLOUD_ID}"
folder_id    = "${YC_FOLDER_ID}"
EOF
terraform init
terraform validate
terraform plan
terraform apply
```
<img width="673" height="508" alt="image" src="https://github.com/user-attachments/assets/3dc8e038-5265-4c7f-a1ca-3c7ce9e27972" />

Проверяем доступность, в том числе после удаления одной из машин

```
wget "https://storage.yandexcloud.net/spardoks/picture.jpg"
curl "http://84.252.135.252/index.html"
yc compute instance list
yc compute instance stop --id fhm79b1rffojpfrq7ibp
curl "http://84.252.135.252/index.html"
yc compute instance list
```
<img width="808" height="352" alt="image" src="https://github.com/user-attachments/assets/6b174931-a63a-4db0-8c80-28d9d9b8f8a8" />
<img width="774" height="315" alt="image" src="https://github.com/user-attachments/assets/15b41fdc-46d2-47d5-9e0b-e3e5abe41ad7" />

