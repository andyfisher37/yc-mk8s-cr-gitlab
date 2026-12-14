# Непрерывное развертывание контейнеризованных приложений в кластере Yandex Managed Service for Kubernetes® с помощью GitLab

Вы можете:

* Развертывать приложения из контейнера в кластере [Managed Service for Kubernetes®](https://yandex.cloud/ru/docs/managed-kubernetes) через GitLab с помощью инструментов Yandex Cloud. См. [практическое руководство](https://yandex.cloud/ru/docs/managed-gitlab/tutorials/gitlab-containers).
* Сканировать уязвимости Docker-образов в [Yandex Cloud Registry](https://yandex.cloud/ru/docs/cloud-registry) при непрерывном развертывании приложений Managed Service for Kubernetes® через GitLab. См. [практическое руководство](https://yandex.cloud/ru/docs/managed-gitlab/tutorials/cr-scanner-with-k8s-and-gitlab).

Подготовка инфраструктуры для Managed Service for Kubernetes® и Cloud Registry через Terraform описана в практических руководствах. Необходимые для настройки конфигурационные файлы [k8s-and-registry-for-gitlab.tf](k8s-and-registry-for-gitlab.tf) и [k8s-and-registry-for-gitlab.auto.tfvars](k8s-and-registry-for-gitlab.auto.tfvars) расположены в этом репозитории.

Перед применением конфигурации укажите значения переменных в файле `k8s-and-registry-for-gitlab.auto.tfvars`.

**Примечание.** Terraform-провайдер Yandex Cloud не поддерживает создание API-ключей сервисных аккаунтов, а Cloud Registry принимает для доступа из GitLab только API-ключи (авторизованный ключ возвращает ошибку 401). После применения конфигурации создайте API-ключ вручную:

```
yc iam api-key create \
  --service-account-name <имя_сервисного_аккаунта> \
  --scopes yc.cloud-registry.artifacts.push,yc.cloud-registry.artifacts.pull
```

Подробнее см. [документацию по управлению API-ключами](https://yandex.cloud/ru/docs/iam/operations/authentication/manage-api-keys).
