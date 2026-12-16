node {
    def projectDir = '/home/ivan/NNTU/4course/devOps/DevOps'
    def ansibleDir = "${projectDir}/ansible"

    env.ANSIBLE_CONFIG = "${ansibleDir}/ansible.cfg"
    env.ANSIBLE_HOST_KEY_CHECKING = "False"

    stage('Подготовка окружения') {
        sh 'echo "Этап 1: Установка Docker/Docker Compose и синхронизация репозиториев"'
        ansiblePlaybook(
            installation: 'ansible-default',
            playbook: "${ansibleDir}/playbook.yml",
            inventory: "${ansibleDir}/inventory/hosts.ini",
            tags: 'install,clone',
            colorized: true
        )
    }

    stage('Запуск приложений') {
        sh 'echo "Этап 2: Сборка образов и запуск микросервисов v2.0 через Docker Compose"'
        ansiblePlaybook(
            installation: 'ansible-default',
            playbook: "${ansibleDir}/playbook.yml",
            inventory: "${ansibleDir}/inventory/hosts.ini",
            tags: 'start',
            colorized: true
        )
    }
}