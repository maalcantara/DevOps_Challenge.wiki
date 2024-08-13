Este repositório possui duas pipelines yaml configuradas utilizando GitHub Actions para **automatizar** o processo de provisionamento, gerenciamento da infraestrutura, build da aplicação e criação de uma imagem docker a partir deste build.

### 🧱 'terraform.yml': 
A pipeline realiza as seguintes etapas: 

1. Verifica a existência do resource group e, se existente, o destrói para evitar conflitos.
2. Inicializa o Terraform.
3. Valida a configuração do Terraform.
4. Gera e aplica o plano de execução do Terraform, criando todos os recursos detalhados no script.
5. Definir e exportar outputs (variáveis de saída), permitindo que sejam utilizadas em outros jobs, como na pipeline de build da aplicação.

### 🛠️ 'dotnet-build.yml': 
Com a adição do evento `workflow_run`, essa pipeline é executada após o êxito da 'terraform.yml', e realiza os seguintes passos:

#### 1° Job: build-dotnet
1. Configura o SDK do .NET Core.
2. Instala e executa o linting do código C# usando `dotnet-format`.
3. Analisa a qualidade do código com SonarCloud.
4. Realiza o build e publica o projeto .NET
5. Faz o upload do artefato de build.

#### 2° Job: build-docker-acr
6. Faz login no ACR, utilizando os outputs do Terraform.
7. Constrói a imagem Docker.
8. Salva a imagem Docker em um arquivo tar.
9. Realiza o upload do artefato da imagem Docker no actions.
10. Faz o envio (push) da imagem Docker para o ACR.

#### 3° Job: deploy-aks
11. Obtém as credenciais para acessar o cluster AKS que foi criado.
12. Faz o deploy da aplicação (contida na imagem Docker) no cluster AKS.
13. Expõe a aplicação para ser acessada externamente - atráves de um IP público.
