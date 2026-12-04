# Laboratório AWS — Sistema de Arquivos Compartilhado com Amazon EFS e FileGator

Projeto de aprendizado prático sobre **armazenamento compartilhado** na AWS. O laboratório demonstra como usar o **Amazon EFS** como camada central de arquivos para múltiplas instâncias **Amazon EC2**, com acesso administrativo via **AWS Systems Manager Session Manager** e uma aplicação web **FileGator** para validar upload/download e sincronização entre servidores.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras e não reproduz texto protegido do material original. As imagens incluídas foram fornecidas/autorizadas para uso neste registro público, conforme confirmação do autor do repositório.

## Objetivos

- Compreender a diferença entre armazenamento em bloco (EBS) e sistema de arquivos de rede (EFS).
- Criar Security Groups com regra encadeada para acesso NFS.
- Usar IAM Role com `AmazonSSMManagedInstanceCore` para acesso via Session Manager, sem chave SSH/porta 22.
- Criar e montar um sistema de arquivos EFS em instâncias EC2 em AZs diferentes.
- Instalar Apache/PHP e configurar o FileGator para persistir arquivos no EFS.
- Validar compartilhamento de arquivos em tempo real entre duas instâncias.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **Amazon EFS** | Sistema de arquivos NFS regional, elástico e compartilhado |
| **Mount targets** | Pontos de montagem por sub-rede/AZ com Security Group dedicado |
| **Security Group chaining** | NFS (2049) permitido apenas para instâncias com SG da aplicação |
| **SSM Session Manager** | Acesso seguro ao shell sem expor SSH |
| **LAMP + FileGator** | Aplicação web usando diretório compartilhado no EFS |
| **Symlink Linux** | Repositório do FileGator apontando para `/mnt/efs/arquivos` |
| **Permissões POSIX** | Ajustes de `chown/chmod` para operação do Apache/PHP |

## Arquitetura

![Arquitetura do laboratório EFS + FileGator](images/01-arquitetura.png)

## Pré-requisitos

- Conta/ambiente AWS com acesso a EC2, EFS, IAM e Systems Manager.
- VPC com sub-redes públicas em AZs distintas (ou Default VPC do lab).
- Navegador para acessar o console AWS e a aplicação FileGator.
- Conhecimentos básicos de Linux e redes.

## Passo a passo (resumo da prática)

### 1) Security Groups

- **SG-EC2**: permitir entrada HTTP (80) de `0.0.0.0/0` para acesso web.
- **SG-EFS**: permitir entrada NFS (2049) **apenas** a partir do SG-EC2 (referenciamento de grupo).

![Criação do Security Group](images/02-sg-ec2-criar.png)

![Regra HTTP no SG da EC2](images/03-sg-ec2-regra-http.png)

![Regra NFS encadeada no SG do EFS](images/04-sg-efs-regra-nfs.png)

### 2) IAM Role para SSM

- Criar role para serviço EC2 com política gerenciada `AmazonSSMManagedInstanceCore`.
- Associar a role às instâncias para acesso via Session Manager.

![Role IAM para SSM](images/05-iam-role-ssm.png)

![Entidade confiável EC2](images/06-iam-entidade-confiavel.png)

![Permissão AmazonSSMManagedInstanceCore](images/07-iam-permissoes-ssm.png)

### 3) Amazon EFS

- Criar EFS regional (ex.: `EFS-<nome>`), sem lifecycle para o lab.
- Configurar mount targets nas AZs/sub-redes, removendo SG default e aplicando `SG-EFS`.
- Aguardar status `Available`.

![Criação do EFS](images/08-efs-criar.png)

![Mount targets com SG do EFS](images/09-efs-mount-targets-sg.png)

### 4) Instâncias EC2

- Criar duas instâncias Amazon Linux 2023 (ex.: `t2.micro`) em sub-redes/AZs diferentes.
- Sem key pair; usar IAM Role de SSM.
- Anexar o EFS no armazenamento com mount point `/mnt/efs` e auto-mount via user data.
- Associar o `SG-EC2`.

![Configuração do EFS no armazenamento da EC2](images/10-ec2-storage-efs-mount.png)

### 5) Acesso via Session Manager e validação do mount

- Conectar pela aba **Session Manager** no console EC2.
- Validar montagem: `df -h | grep efs`.
- Criar diretório compartilhado: `sudo mkdir -p /mnt/efs/arquivos`.

![Conectar à instância EC2](images/11-ssm-conectar-instancia.png)

![Session Manager conectado](images/12-ssm-session-manager.png)

### 6) Instalar Apache/PHP e FileGator

- Atualizar pacotes e instalar `httpd`, PHP e extensões necessárias.
- Baixar e extrair o FileGator em `/var/www/filegator`.
- Substituir `repository` local por symlink para `/mnt/efs/arquivos`.
- Ajustar proprietários/permissões e configurar VirtualHost do Apache na porta 80.

![Validação do symlink para o EFS](images/13-symlink-validacao.png)

### 7) Teste multi-instância

- Acessar o FileGator pelo IP público da EC2-01, fazer login inicial e enviar arquivo.
- Configurar a EC2-02 com a mesma integração EFS/FileGator.
- Acessar pelo IP da EC2-02 e confirmar que o arquivo aparece (sincronização via EFS).

![Validação do compartilhamento entre instâncias](images/14-validacao-multi-instancia.png)

## Evidências / referências visuais

As imagens em `images/` documentam os principais pontos do fluxo: arquitetura, SGs, IAM Role/SSM, EFS/mount targets, montagem na EC2, conexão SSM, symlink e validação multi-instância.

## Boas práticas

- Não expor porta 22; preferir Session Manager para acesso administrativo.
- Restringir NFS ao Security Group das instâncias, não a CIDRs amplos.
- Em produção, evitar `777`; aplicar princípio do menor privilégio em arquivos e IAM.
- Habilitar criptografia, backups e lifecycle do EFS conforme necessidade/custo.
- Usar AMI personalizada ou automação (IaC/user data) para padronizar instalações.

## Limpeza / encerramento

- Encerrar instâncias EC2 criadas para o lab.
- Desregistrar AMIs personalizadas e excluir snapshots associados (se criados).
- Remover EFS/mount targets após desmontar/desassociar recursos.
- Excluir Security Groups e IAM Role criados para o laboratório.

![Encerramento e limpeza dos recursos](images/15-finalizar-laboratorio.png)

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    ├── 01-arquitetura.png
    ├── 02-sg-ec2-criar.png
    ├── 03-sg-ec2-regra-http.png
    ├── 04-sg-efs-regra-nfs.png
    ├── 05-iam-role-ssm.png
    ├── 06-iam-entidade-confiavel.png
    ├── 07-iam-permissoes-ssm.png
    ├── 08-efs-criar.png
    ├── 09-efs-mount-targets-sg.png
    ├── 10-ec2-storage-efs-mount.png
    ├── 11-ssm-conectar-instancia.png
    ├── 12-ssm-session-manager.png
    ├── 13-symlink-validacao.png
    ├── 14-validacao-multi-instancia.png
    └── 15-finalizar-laboratorio.png
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

O **FileGator** é um projeto open source de terceiros usado como ferramenta de demonstração no laboratório; direitos e licença pertencem aos seus autores. Projeto oficial: https://filegator.io/

---

**Data da atividade:** 09 de outubro de 2026.
