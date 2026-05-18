# Superbadge: Screen Flow Fundamentals

![Trailhead Superbadges](doc/imagem/trailhead_superbadges.png)

Projeto Salesforce DX com a solução do **Superbadge: Screen Flow Fundamentals**, focado na configuração do fluxo de tela `Resource Management` para coleta, criação e atualização de recursos comunitários no contexto da Hive Foundation.

**Autor:** Leandro da Silva Stampini

## Visão Geral

Este repositório documenta a implementação dos requisitos do superbadge, incluindo:

- Tela inicial com mensagem de boas-vindas, logotipo da Hive Foundation e seleção entre novo recurso ou edição de recurso existente.
- Componentes de tela para captura de contato, e-mail, título, descrição, conta, público-alvo e tipo do recurso.
- Seção condicional de detalhes de evento com data e hora de início/fim e validação.
- Assignments para popular o record variable `resource`.
- Tela de edição com valores padrão vindos do registro existente.
- Ajustes necessários para o Trailhead Challenge Checker reconhecer a configuração correta.

![Salesforce](doc/imagem/salesforce.png)

## Estrutura Principal

```text
force-app/main/default/
├── flows/
│   └── Resource_Management.flow-meta.xml
├── objects/
│   └── Resource__c/
│       ├── Resource__c.object-meta.xml
│       └── fields/
└── staticresources/
    ├── Hive_Foundation_Logo.png
    └── Hive_Foundation_Logo.resource-meta.xml
```

## Pré-Requisitos

- Salesforce CLI instalado.
- Org Developer Edition especial do superbadge conectada ao Trailhead.
- CLI autenticado na org:

```bash
sf org login web --alias screenflow-superbadge
```

Neste projeto, a org usada durante a validação foi:

```text
leandro_stampini@lss.com
```

## Passo a Passo da Solução

![Badge](doc/imagem/badge.png)

### 1. Configurar a Tela Resource Management

No fluxo `Resource Management`, a primeira tela foi criada entre o Start e o assignment `Assign Resource Name`.

Configurações principais:

- Screen API Name: `Resource_Management`
- Label: `Resource Management`
- Display Text API Name: `Welcome`
- Image API Name: `hive_logo`
- Static Resource: `Hive_Foundation_Logo`
- Radio Buttons API Name: `resource_input`
- Text input API Name: `it_resource_name`
- Dynamic Flow Progress API Name: `Dynamic_Progress_Start`

Observação importante: o logotipo deve ser um componente nativo de imagem do Flow (`flowruntime:image`), não um `DisplayText` com HTML.

### 2. Atualizar o Assignment Inicial

O elemento `Assign Resource Name` deve receber os valores informados na tela inicial:

- `resource_name = it_resource_name`
- `create_or_edit = resource_input`

### 3. Configurar a Tela S2 New Resource Request

Foram adicionados os componentes necessários para criar um novo recurso:

- Lookup de Account:
  - API Name: `lu_account`
  - Object API Name: `Resource__c`
  - Field API Name: `Account__c`
- Multi-select picklist:
  - API Name: `mspl_target_audience`
  - Choices: `choiceset_resource_audience_type`
- Picklist:
  - API Name: `pl_resource_type`
  - Choices: `choiceset_resource_type`

Ponto crítico validado pelo Trailhead:

```xml
<assignToReference>resource.Account__c</assignToReference>
<value>
    <elementReference>lu_account.recordId</elementReference>
</value>
```

O Account ID precisa vir de `lu_account.recordId`.

### 4. Configurar Event Details

A seção condicional `Event_Details` aparece apenas quando o tipo do recurso é `Event`.

Componentes:

- Start Date and Time: `idt_Start_Date_and_Time`
- End Date and Time: `idt_End_Date_and_Time`

Validação usada:

```text
{!idt_Start_Date_and_Time} < {!idt_End_Date_and_Time}
```

### 5. Atualizar Assign Resource Details

O assignment `Assign Resource Details` preenche o record variable `resource` com:

- Primary Contact Name
- Primary Contact Email
- Resource Title
- Description
- Account
- Target Audience
- Resource Type
- Primary Contact
- Start Date
- End Date

### 6. Configurar a Tela S3 Edit Resource Request

Na tela de edição, os textos placeholders foram substituídos por valores reais do record variable `resource`:

- Primary Contact Name: `{!resource.Primary_Contact_Name__c}`
- Type: `{!resource.Type__c}`
- Account Name: `{!resource.Account__r.Name}`

O campo de email foi configurado como somente leitura, usando:

```text
resource.Primary_Contact_Email__c
```

Os campos editáveis recebem valores padrão do registro:

- Resource Title: `resource.Resource_Title__c`
- Description: `{!resource.Description__c}`

Ponto crítico validado pelo Trailhead: para a descrição, o default foi salvo como merge field literal:

```xml
<defaultValue>
    <stringValue>{!resource.Description__c}</stringValue>
</defaultValue>
```

## Deploy

Para fazer deploy do fluxo para a org autenticada:

```bash
sf project deploy start \
  --source-dir force-app/main/default/flows/Resource_Management.flow-meta.xml \
  --target-org leandro_stampini@lss.com \
  --test-level NoTestRun \
  --wait 10
```

Para conferir o status do deploy:

```bash
sf project deploy report --job-id <DEPLOY_ID>
```

![Challenge Points](doc/imagem/challenge_points.png)

## Dicas de Troubleshooting

- Se o Trailhead não encontrar a imagem, use o componente nativo de imagem do Flow em vez de HTML dentro de Display Text.
- Se o Trailhead não determinar o Account ID, confirme que o assignment usa `lu_account.recordId`.
- Se o Trailhead não encontrar a descrição padrão, configure o default da descrição como `{!resource.Description__c}`.
- Evite manter arquivos `.bak` dentro de `force-app/main/default/flows`, pois o Salesforce CLI pode interpretá-los como metadata duplicado.

## Resultado

O superbadge foi concluído com sucesso após os ajustes no Flow `Resource Management`.

![Mascote](doc/imagem/mascote.png)

## Licença

Este projeto está licenciado sob os termos da licença MIT. Consulte o arquivo [LICENSE](LICENSE).
