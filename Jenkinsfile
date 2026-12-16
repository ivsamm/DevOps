node {
    def ansibleDir = "${WORKSPACE}/ansible"

    stage('Подготовка окружения') {
        echo 'Этап 1: Установка Docker/Docker Compose и синхронизация репозиториев'
        sh """
            export ANSIBLE_CONFIG=${ansibleDir}/ansible.cfg
            export ANSIBLE_HOST_KEY_CHECKING=False
            ansible-playbook -i ${ansibleDir}/inventory/hosts.ini ${ansibleDir}/playbook.yml --tags install,clone
        """
    }

    stage('Запуск приложений') {
        echo 'Этап 2: Сборка образов и запуск микросервисов v2.0 через Docker Compose'
        sh """
            export ANSIBLE_CONFIG=${ansibleDir}/ansible.cfg
            export ANSIBLE_HOST_KEY_CHECKING=False
            ansible-playbook -i ${ansibleDir}/inventory/hosts.ini ${ansibleDir}/playbook.yml --tags start
        """
    }
}