# Studio AS - Agendamento Local

Este repositório contém um fluxo de trabalho n8n para atendimento e agendamento local do Studio Amanda Simplício.

## Descrição

O fluxo automatiza o atendimento inicial via webhook, coleta dados do cliente, utiliza IA para conduzir o diálogo e agenda compromissos no Google Calendar quando a resposta indica que o agendamento deve ser criado.

## Arquivo principal

- `Studio AS - Agendamento Local.json`: fluxo de trabalho exportado do n8n.

## Componentes do fluxo

1. **Webhook Studio AS** (`n8n-nodes-base.webhook`)
   - Recebe requisições HTTP `POST` no caminho `studio-as`.
   - Espera dados JSON com, pelo menos, `From` e `Body`.

2. **Dados Cliente** (`n8n-nodes-base.set`)
   - Extrai o telefone do campo `From` e a mensagem original do campo `Body`.
   - Define os dados do cliente no fluxo para uso posterior.

3. **IA Atendimento1** (`n8n-nodes-base.openAi`)
   - Envia o texto para a API OpenAI usando o modelo `gpt-4o-mini`.
   - Prompt de atendimento definido para agir como recepcionista do Studio Amanda Simplício.
   - Fluxo de atendimento inclui:
     - Perguntar nome
     - Perguntar serviço
     - Perguntar data
     - Perguntar horário
   - Resposta configurada para ser curta e profissional.

4. **Switch Agendar** (`n8n-nodes-base.switch`)
   - Avalia se a resposta de IA deve iniciar o agendamento.
   - Verifica o conteúdo retornado em `choices[0].message.content`.

5. **Criar Agendamento** (`n8n-nodes-base.googleCalendar`)
   - Cria um evento no Google Calendar padrão (`primary`).
   - Usa data/hora atual e adiciona 1 hora de duração.
   - Requer credenciais OAuth2 configuradas para o Google Calendar.

## Funcionamento do fluxo

- O webhook recebe a mensagem do cliente.
- O nó `Dados Cliente` prepara os dados extraindo telefone e mensagem.
- `IA Atendimento1` envia as informações para o modelo GPT para conduzir o atendimento.
- `Switch Agendar` analisa a resposta da IA e, se o fluxo indicar agendamento, segue para `Criar Agendamento`.

## Requisitos

- n8n instalado e em execução
- Conta OpenAI configurada no n8n
- Conta Google Calendar configurada no n8n
- Endpoint público ou túnel para expor o webhook `studio-as`

## Configuração

1. Importe o arquivo `Studio AS - Agendamento Local.json` em um ambiente n8n.
2. Configure as credenciais:
   - `OpenAI account` para o nó `IA Atendimento1`
   - `Google Calendar account` para o nó `Criar Agendamento`
3. Publique o webhook `studio-as` e obtenha a URL pública.
4. Encaminhe as requisições de entrada para essa URL.

## Como usar

- Envie uma requisição POST para o webhook com JSON contendo `From` e `Body`.
- Exemplo de payload:

```json
{
  "From": "+5511999999999",
  "Body": "Quero agendar escova na próxima terça-feira"
}
```

- O fluxo deve processar a mensagem, consultar a IA e criar o evento no Google Calendar se o atendimento progredir para agendamento.

## Observações importantes

- O nó `Switch Agendar` atualmente avalia apenas o conteúdo de `choices[0].message.content`.
- Se desejar uma lógica de agendamento mais robusta, ajuste o switch para reconhecer intenções mais específicas.
- O evento criado hoje por padrão usa `start = $now` e `end = $now.plus({hours:1})`. Isso deve ser atualizado para usar a data e horário corretos do cliente.

## Melhorias sugeridas

- Extrair data/hora reais da conversa com o cliente antes de criar o evento.
- Adicionar validação de serviço e disponibilidade de agenda.
- Enviar confirmação ao cliente após criar o compromisso.
- Adicionar logs de falhas e rastreamento de atendimento.

## Licença

Este repositório é provido como exemplo de fluxo n8n para agendamento local. Ajuste conforme necessário para seu ambiente.
