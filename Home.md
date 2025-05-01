Bem-vindo ao DockerAguiarInformatica Wiki!
Este Wiki é o seu recurso para guias, tutoriais e melhores práticas relacionadas ao Docker e administração de sistemas na AguiarInformatica. Se você estiver configurando o Docker, gerenciando contêineres ou explorando configurações avançadas, encontrará as informações necessárias aqui.

Instalando o Docker no Ubuntu Server
Esta seção fornece um script passo a passo para instalar o Docker em um servidor Ubuntu (testado no Ubuntu 20.04 LTS e 22.04 LTS). O script automatiza o processo de instalação, garantindo que o Docker e o Docker Compose estejam configurados corretamente.

Pré-requisitos
Servidor Ubuntu (20.04 ou 22.04 recomendado)
Privilégios raiz ou sudo
Conexão internet
Script de Instalação
Copie e cole o seguinte script em um terminal ou salve-o como install_docker.com. Execute-o com sudo bash install_docker.com.

#!/bin/bash

# Update the package index
sudo apt-get update

# Install required packages for HTTPS repository access
sudo apt-get install -y apt-transport-https ca-certificates curl software-properties-common

# Add Docker’s official GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Add Docker repository to APT sources
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Update package index again
sudo apt-get update

# Install Docker Engine and CLI
sudo apt-get install -y docker-ce docker-ce-cli containerd.io

# Install Docker Compose (latest version)
DOCKER_COMPOSE_VERSION=$(curl -s https://api.github.com/repos/docker/compose/releases/latest | grep 'tag_name' | cut -d\" -f4)
sudo curl -L "https://github.com/docker/compose/releases/download/${DOCKER_COMPOSE_VERSION}/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Add current user to the docker group (to run Docker without sudo)
sudo usermod -aG docker $USER

# Enable and start Docker service
sudo systemctl enable docker
sudo systemctl start docker

# Verify installation
docker --version
docker-compose --version

echo "Docker and Docker Compose installed successfully! Log out and back in to use Docker without sudo."

Como Usar o Script
Salve o script como install_docker.com.
Torná-lo executável: chmod +x install_docker.com.
Execute-o com sudo: sudo bash install_docker.com.
Saia e faça login novamente para aplicar as alterações do grupo Docker.
Teste o Docker executando docker executar hello-world.
Solução de problemas
Erro: Comando Docker não encontrado: Certifique-se de que o script foi concluído com êxito e verifique se /usr/bin/docker existe.
Permissão negada: Verifique se o usuário está no docker grupo (grupos comando) ou execute comandos do Docker com sudo.
Problemas de repositório: Confirme sua conexão com a internet e que a versão do Ubuntu é suportada.
Recursos Adicionais
[Documentação Oficial do Docker](https://docs.docker.com/engine/install/ubuntu/)
[Documentação do Docker Compose](https://docs.docker.com/compose/install/)
Contribuindo para a Wiki
Sinta-se à vontade para adicionar novos guias, scripts ou dicas a esta Wiki. Contribuir:

Crie uma nova página ou edite uma já existente.
Siga as diretrizes de formatação da Wiki.
Envie suas alterações para revisão.
Feliz conteinerização! 🚀