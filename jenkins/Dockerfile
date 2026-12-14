FROM jenkins/jenkins:lts

USER root

RUN apt-get update && apt-get install -y --no-install-recommends \
    ansible \
    rsync \
    sshpass \
    openssh-client \
    && rm -rf /var/lib/apt/lists/*

USER jenkins

RUN ansible-galaxy collection install ansible.posix community.docker
