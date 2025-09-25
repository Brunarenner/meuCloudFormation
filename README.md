📄  Introdução e Exemplo de AWS CloudFormation
Este README serve como uma introdução concisa ao AWS CloudFormation e apresenta exemplos de templates básicos.

🌟 O que é AWS CloudFormation?
CloudFormation é um serviço da AWS que permite modelar e provisionar recursos da AWS e de terceiros de maneira fácil, repetível e previsível, usando a abordagem de Infraestrutura como Código (IaC).

Serviço Gratuito: O CloudFormation em si é gratuito. Atenção: Você será cobrado pelos recursos provisionados (EC2, S3, RDS, etc.).

Conceitos Chave
Conceito	Descrição
Modelo (Template)	É um arquivo de texto no formato JSON ou YAML que descreve os recursos da AWS que você deseja.
Pilha (Stack)	É a implementação de um Modelo. É o conjunto de recursos criados e gerenciados em conjunto pelo CloudFormation a partir de um único template.
Conjunto de Alterações (Change Set)	Permite que você visualize as alterações que serão feitas nos recursos da sua Stack antes de aplicá-las.

Exportar para as Planilhas


💻 Estrutura de um Template (Modelo)
Os templates são a base do CloudFormation e contêm a seção Resources (Recursos), onde definimos os serviços da AWS que queremos provisionar.

Exemplo: Criação de uma Instância EC2 (YAML)
Este exemplo demonstra um template YAML simples para provisionar uma Instância EC2 com um Volume EBS.

YAML

AWSTemplateFormatVersion: 2010-09-09
Description: Template de Exemplo para Instância EC2
Resources:
  MyEC2Instance:
    Type: 'AWS::EC2::Instance'
    Properties:
      # Valores precisam ser atualizados para a sua região e Key Pair
      ImageId: ami-0ff8a91507f77f867 # Exemplo de AMI
      InstanceType: t2.micro
      KeyName: testkey
      BlockDeviceMappings:
        - DeviceName: /dev/sdm
          Ebs:
            VolumeType: io1
            Iops: 200
            DeleteOnTermination: false
            VolumeSize: 20
JSON vs. YAML: O CloudFormation aceita ambos os formatos. O YAML é geralmente preferido por ser mais limpo e conciso.

🚀 Como Implantar (Criar a Stack)
Para usar o template e provisionar os recursos, você deve criar uma Stack.

Via AWS Console
Acesse o serviço CloudFormation no console da AWS.

Clique em "Criar stack" e selecione "Com recursos novos (padrão)".

Faça o upload do arquivo de template (.yaml ou .json).

Siga as etapas, fornecendo um Nome para a Stack e quaisquer Parâmetros exigidos pelo template.

Confirme e clique em "Criar stack".

🧹 Limpeza (Remoção da Stack)
É crucial remover a Stack para evitar cobranças, já que os recursos da AWS continuarão rodando enquanto a Stack existir.

Via AWS Console
Acesse o serviço CloudFormation.

Selecione a Stack que você deseja remover (Ex: MeuCloudFormation-EC2).

Clique em "Excluir".

Atenção: A exclusão da Stack tentará remover TODOS os recursos que ela provisionou. Verifique se não há dependências externas que possam impedir a exclusão.

Clique em "Excluir".
