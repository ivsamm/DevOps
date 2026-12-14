pipeline {
    agent any

    environment {
        ANSIBLE_CONFIG = "${WORKSPACE}/ansible/ansible.cfg"
        INVENTORY_PATH = "${WORKSPACE}/ansible/inventory/hosts.ini"
        PLAYBOOK_PATH  = "${WORKSPACE}/ansible/playbook.yml"
        ANSIBLE_HOST_KEY_CHECKING = "False"
    }

    stages {
        stage('Подготовка окружения') {
            steps {
                echo 'Этап 1: Установка Docker/Docker Compose (3.2.1) и синхронизация репозиториев (3.2.2)'
                ansiblePlaybook(
                    installation: 'ansible-default',
                    playbook: "${PLAYBOOK_PATH}",
                    inventory: "${INVENTORY_PATH}",
                    tags: 'install,clone',
                    colorized: true
                )
            }
        }

        stage('Запуск приложений') {
            steps {
                echo 'Этап 2: Сборка образов и запуск микросервисов v2.0 через Docker Compose (3.2.3)'
                ansiblePlaybook(
                    installation: 'ansible-default',
                    playbook: "${PLAYBOOK_PATH}",
                    inventory: "${INVENTORY_PATH}",
                    tags: 'start',
                    colorized: true
                )
            }
        }
    }

    post {
        success {
            echo 'Пайплайн успешно выполнен: окружение подготовлено, микросервисы v2.0 запущены.'
        }
        failure {
            echo 'Ошибка при выполнении пайплайна. Проверьте логи этапов Ansible.'
        }
    }
}
