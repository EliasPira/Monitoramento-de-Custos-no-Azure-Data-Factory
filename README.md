# 📊 Monitoramento de Custos no Azure Data Factory

Este repositório apresenta um guia completo para criação de um **Monitoramento de Custos** utilizando o **Azure Data Factory**, passando pelos conceitos fundamentais da plataforma Microsoft Azure, criação de recursos, organização do portal e boas práticas de governança.

---

## 🧭 Sumário

- [Visão Geral da Microsoft Azure](#visão-geral-da-microsoft-azure)
- [Criar um Recurso no Azure](#criar-um-recurso-no-azure)
- [Meu Dashboard](#meu-dashboard)
- [Criar um Azure Data Factory](#criar-um-azure-data-factory)
- [Revisando o Recurso Criado](#revisando-o-recurso-criado)
- [Como Monitorar Custos no ADF](#como-monitorar-custos-no-adf)
- [Referências](#referências)

---

## ☁️ Visão Geral da Microsoft Azure

O **Microsoft Azure** é a plataforma de computação em nuvem da Microsoft, oferecendo serviços como:

- Processamento (VMs, Functions, Kubernetes)
- Armazenamento (Blob, Data Lake, Files)
- Banco de dados (SQL, CosmosDB, PostgreSQL)
- Integração e orquestração (Data Factory, Synapse, Logic Apps)
- Monitoramento e governança (Cost Management, Azure Monitor)

A plataforma permite criar soluções escaláveis, seguras e com controle de custos, essenciais para ambientes corporativos e acadêmicos.

---

## 🛠 Criar um Recurso no Azure

Para criar qualquer recurso no Azure, siga o fluxo padrão:

1. Acesse o portal: https://portal.azure.com  
2. Clique em **Criar um recurso**
3. Escolha a categoria desejada (Analytics, Storage, Compute etc.)
4. Preencha:
   - Assinatura
   - Grupo de Recursos
   - Região
   - Configurações específicas do serviço
5. Clique em **Revisar + Criar**

Esse processo é comum para todos os serviços, incluindo o Data Factory.

---

## 📊 Meu Dashboard

O Azure permite personalizar o **Dashboard** para facilitar o monitoramento de:

- Custos
- Recursos criados
- Alertas
- Logs
- Métricas de desempenho

Você pode:

- Fixar recursos no dashboard
- Criar painéis personalizados
- Compartilhar dashboards com sua equipe

Essa etapa é essencial para acompanhar o consumo e evitar surpresas na fatura.

---

## 🏭 Criar um Azure Data Factory

O **Azure Data Factory (ADF)** é um serviço de integração e orquestração de dados.  
Para criá-lo:

1. No portal Azure, clique em **Criar um recurso**
2. Pesquise por **Data Factory**
3. Preencha:
   - **Assinatura**
   - **Grupo de Recursos**
   - **Região**
   - **Nome do Data Factory**
   - **Git Integration** (opcional)
4. Clique em **Revisar + Criar**

Após a implantação, você poderá acessar o estúdio do ADF para criar pipelines, triggers e integrações.

---

## 🔍 Revisando o Recurso Criado

Depois de criado, revise:

### ✔ Configurações gerais
- Nome
- Região
- Versão
- Integração com Git

### ✔ Monitoramento
- Execuções de pipelines
- Falhas
- Tempo de execução
- Custos associados

### ✔ Governança
- Controle de acesso (IAM)
- Tags
- Logs e diagnósticos

Essa revisão garante que o recurso está configurado corretamente e pronto para uso.

---

## 📈 Como Monitorar Custos no ADF

O monitoramento de custos no **Azure Data Factory** é essencial para garantir que pipelines e atividades não gerem gastos inesperados. O ADF é cobrado principalmente por:

- Execuções de pipelines  
- Atividades (Copy, Lookup, Data Flow etc.)  
- Tempo de execução do Integration Runtime  
- Movimentação e transformação de dados  

A seguir, um guia prático para acompanhar e controlar esses custos.

---

### 🔍 1. Acessar o Cost Management

No portal Azure:

1. Abra o **Grupo de Recursos** onde o Data Factory está localizado  
2. Clique em **Cost Management**  
3. Acesse:
   - **Cost analysis**
   - **Cost alerts**
   - **Budgets**

Essas ferramentas permitem visualizar gastos históricos e prever consumo.

---

### 💰 2. Criar um Orçamento (Budget)

1. Em **Cost Management → Budgets**
2. Clique em **Create**
3. Defina:
   - Período (mensal, trimestral, anual)
   - Valor máximo permitido
   - Alertas por e-mail

O Azure enviará notificações quando o consumo se aproximar do limite.

---

### 📊 3. Analisar Custos por Recurso

Em **Cost Analysis**, use o filtro **Group by**:

- **Resource**
- **Resource type**
- **Service name**

Assim você identifica:

- Quanto o Data Factory está consumindo  
- Quais pipelines são mais caros  
- Se o Integration Runtime está ativo além do necessário  

---

### 🏭 4. Monitorar Execuções no Data Factory

No **ADF Studio**:

1. Clique em **Monitor**
2. Veja:
   - Execuções de pipelines
   - Atividades concluídas ou com falha
   - Tempo de execução
   - Consumo por atividade

Atividades intensivas (como Data Flow) podem gerar custos maiores.

---

### ⚙️ 5. Otimizar Custos no ADF

Boas práticas:

- Desligar Integration Runtimes Self-Hosted quando não estiverem em uso  
- Evitar triggers desnecessárias  
- Reduzir leituras repetidas em Data Flows  
- Consolidar pipelines  
- Usar Data Flows apenas quando necessário  

---

### 📌 6. Relatórios e Dashboards Personalizados

Você pode fixar gráficos de custo no seu **Dashboard do Azure**:

1. Em **Cost Analysis**, clique em **Pin to dashboard**
2. Escolha seu dashboard personalizado

Isso facilita o monitoramento contínuo.

---

## 📚 Referências

- Documentação oficial da Microsoft:  
  https://learn.microsoft.com/pt-br/training/modules/create-azure-resources-by-using-azure-cli/

---

## 📌 Sobre este repositório

Este repositório foi criado para fins educacionais, demonstrando como configurar e monitorar custos no Azure Data Factory, além de reforçar boas práticas de uso da plataforma Azure.
