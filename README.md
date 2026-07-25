# ☁️ Laboratório AWS - Gerenciamento de Instâncias EC2

> Projeto desenvolvido como parte do desafio da **Digital Innovation One (DIO)** para consolidar os conhecimentos sobre o gerenciamento de instâncias **Amazon EC2** e a integração entre os principais serviços da AWS.

---

# 🎯 Objetivo

Este laboratório teve como objetivo compreender, na prática, como funciona o serviço **Amazon EC2**, além de conhecer outros serviços que trabalham em conjunto para construir soluções escaláveis e modernas na nuvem.

## ✅ Serviços estudados

- ☁️ Amazon EC2
- 💾 Amazon EBS
- 🪣 Amazon S3
- ⚙️ AWS Lambda
- 🗄️ Amazon RDS
- ⚡ Amazon DynamoDB

---

# 🖥️ Amazon EC2

O Amazon EC2 fornece máquinas virtuais na nuvem, permitindo executar aplicações com escalabilidade, segurança e integração com diversos serviços da AWS.

# 💾 Amazon EBS

O Elastic Block Store é um armazenamento em bloco utilizado pelas instâncias EC2. Os dados permanecem armazenados mesmo após a parada da instância.

# 🪣 Amazon S3

Serviço de armazenamento de objetos utilizado para guardar imagens, documentos, backups, vídeos e outros arquivos.

# ⚙️ AWS Lambda

Permite executar código automaticamente em resposta a eventos, sem necessidade de gerenciar servidores.

# 🗄️ Amazon RDS

Serviço de banco de dados relacional gerenciado, compatível com PostgreSQL, MySQL, MariaDB e SQL Server.

# ⚡ Amazon DynamoDB

Banco de dados NoSQL totalmente gerenciado, ideal para aplicações que exigem alta disponibilidade e baixa latência.

---

# 🏗️ Arquiteturas Desenvolvidas

## 📌 Arquitetura 1

> **Imagem:** `images/arquitetura-01.png`

Fluxo:

👤 Usuário → 💾 EBS → 🖥️ EC2 → 🗄️ RDS

A instância EC2 processa os arquivos armazenados em um volume EBS e consulta o banco de dados RDS quando necessário.

---

## 📌 Arquitetura 2

> **Imagem:** `images/arquitetura-02.png`

Fluxo:

📂 Sistema → 🪣 S3 → ⚙️ Lambda → ⚡ DynamoDB

Ao enviar um arquivo ao S3, um evento (Trigger) aciona automaticamente uma função Lambda, responsável por processar os dados e armazená-los no DynamoDB.

---

## 📌 Arquitetura 3

> **Imagem:** `images/arquitetura-03.png`

Fluxo:

📄 Arquivo → 🪣 S3 → ⚙️ Lambda

Sempre que um arquivo é enviado ao S3, uma função Lambda é executada automaticamente para realizar algum processamento.

---

# 📚 Aprendizados

- ✅ Gerenciamento de instâncias EC2.
- ✅ Diferenças entre EBS e S3.
- ✅ Integração entre serviços AWS.
- ✅ Automação utilizando AWS Lambda.
- ✅ Conceitos de arquiteturas tradicionais e Serverless.
- ✅ Documentação técnica utilizando GitHub.

---

# 🚀 Tecnologias

- Amazon EC2
- Amazon EBS
- Amazon S3
- AWS Lambda
- Amazon RDS
- Amazon DynamoDB
- Git
- GitHub

---

# 💡 Conclusão

Este laboratório permitiu compreender como diferentes serviços da AWS podem ser integrados para construir aplicações escaláveis, automatizadas e seguras. A elaboração dos diagramas contribuiu para consolidar o entendimento dos fluxos entre os serviços estudados.
