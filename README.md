# n8n Workflows

Fluxos experimentais da 11 Consultoria para automação de TI e help desk.

## Triagem de chamados

Importe [helpdesk-ticket-triage.json](workflows/helpdesk-ticket-triage.json) em uma instância de laboratório pelo menu **Import from File**. Execute manualmente e abra a saída de **Route tickets**.

| Entrada de exemplo | Fila | Prioridade | Revisão manual |
| --- | --- | --- | --- |
| connectivity, high | network | high | false |
| other, sem prioridade | helpdesk | normal | true |

O fluxo aceita as categorias `connectivity`, `access` e `workstation`, e as prioridades `low`, `normal` e `high`. Campos inválidos usam os valores padrão e sinalizam revisão. Os exemplos são fictícios. O fluxo funciona com gatilho manual, sem credenciais, webhook ou chamadas externas.

A lógica de classificação foi verificada localmente. A importação e a execução no n8n ficam para a homologação conjunta.

[Documentação de importação e exportação do n8n](https://docs.n8n.io/workflows/export-import/)

## Integrações Chatwoot e GLPI

- [Cadastro e abertura de chamados](docs/chatwoot-glpi.md)
