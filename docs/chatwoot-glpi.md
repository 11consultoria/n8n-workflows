# Integrações Chatwoot e GLPI

Importe os arquivos em um n8n de laboratório com **Import from File**. Os dois workflows estão inativos e usam endereços em `.example.invalid`.

| Workflow | Operação |
| --- | --- |
| [Cadastro](../workflows/chatwoot-glpi-cadastro.json) | Consulta e cadastra usuários no GLPI e gerencia o atendimento no Chatwoot. Usa OpenAI, Redis e um serviço MCP para enviar botões. |
| [Abertura de chamados](../workflows/chatwoot-glpi-chamados.json) | Consulta o contexto no Chatwoot, resolve usuário e entidade no GLPI, cria o chamado, vincula o requerente e registra acompanhamentos. |

## Configuração de laboratório

1. No nó **Webhook** de cada fluxo, associe uma credencial **Header Auth**. Configure o emissor para enviar o mesmo cabeçalho, diretamente ou por um intermediário autorizado, usando HTTPS. Comece pela **Test URL** do nó.
2. Substitua os endereços `.example.invalid` pelos serviços de laboratório. Revise os endereços nos nós HTTP, além das variáveis em **Vars**, **Dados** e **Dados GLPI**. Ajuste os IDs de conta, a entidade raiz e os campos do Chatwoot e do GLPI à configuração do laboratório.
3. Para **Cadastro**, selecione credenciais próprias para Chatwoot, GLPI, OpenAI, Redis e MCP. Configure o formulário no campo `N8N_FORM_URL` e confirme que o serviço MCP oferece a ferramenta `send_buttons`. Use dados fictícios nas conversas processadas pela IA e armazenadas no Redis.
4. Para **Abertura de chamados**, selecione a credencial do Chatwoot no primeiro nó HTTP. Para o GLPI, crie duas credenciais **Custom Auth**. A de **GLPI initSession** precisa dos cabeçalhos `App-Token` e `Authorization` com o esquema `user_token`. Os demais nós GLPI usam uma credencial com `App-Token`. Mantenha o cabeçalho `Session-Token` já configurado nesses nós, que recebe o valor retornado pela abertura da sessão.
5. Use contas de teste com acesso somente às operações necessárias. Envie um evento fictício pelo emissor de laboratório e confira o resultado nos sistemas de destino.

## Critérios de aceite

- Uma chamada sem o cabeçalho correto é rejeitada sem gravar dados.
- No cadastro, verifique a consulta de conta existente, a confirmação de novo cadastro, o tratamento de duplicatas e o encaminhamento a um atendente.
- Na abertura de chamados, verifique o chamado, o vínculo do requerente e os acompanhamentos. Teste também buscas ambíguas e confirme que elas interrompem a gravação.
- Registre a versão do n8n, os serviços usados e o resultado de cada cenário. A importação e a execução integrada ficam para a homologação.

[Webhook do n8n](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/) · [Credenciais de requisição HTTP](https://docs.n8n.io/integrations/builtin/credentials/httprequest/)
