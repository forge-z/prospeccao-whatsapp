# Configuração e integração

Este documento é uma referência para o agente. Nenhum identificador ou segredo de produção faz parte da skill.

## Campos mínimos do ambiente

| Campo | Exemplo fictício / instrução |
|---|---|
| empresa | nome comercial configurado pelo operador |
| remetente | identidade verdadeira da equipe |
| finalidade | material comercial solicitado ou aceito |
| atendimento humano | responsável interno e canal oficial |
| horários | horário comercial e fuso dos contatos |
| volume | limite aprovado proporcional à capacidade de atendimento e política do provedor |
| materiais | URL pública oficial ou arquivo autorizado, revisão, vencimento |
| carteira | exclusões, responsáveis, contatos já atendidos |
| retenção | período mínimo necessário e regra de exclusão |
| modo | simulação por padrão; execução somente após aprovação |

Mantenha valores particulares no ambiente do usuário, nunca na documentação compartilhada. Segredos devem permanecer no gerenciador seguro da integração.

## Capacidades, não comandos fixos

Descubra as ferramentas concretas no ambiente. Leia a descrição das operações e valide a conta antes de usar.

| Capacidade | Resultado esperado |
|---|---|
| Verificar sessão | conta correta e conexão utilizável |
| Consultar cadastro e consentimento | elegibilidade e finalidade verificáveis |
| Ler conversa autorizada | últimas interações e identificador correto |
| Consultar fonte comercial | dado verificável, validade e versão |
| Preparar mensagens | rascunhos e destinatários para aprovação |
| Enviar mensagem/modelo aprovado | status e ID de mensagem ou erro |
| Atualizar CRM/planilha | leitura e gravação auditáveis |
| Encaminhar para humano | responsável e pedido registrado |

Se o ambiente só permite leitura, encerre com os rascunhos. Não declare um envio realizado. Use modelos aprovados onde exigidos; confira a política atual do [WhatsApp Business](https://business.whatsapp.com/policy). 

## Esquema de registro sugerido

- ID interno pseudonimizado.
- Empresa e responsável comercial.
- Contato no armazenamento protegido: número normalizado e fuso.
- Permissão: status, fonte, momento de obtenção, empresa, finalidade e eventual revogação.
- Estado do funil e último contato por canal.
- Próximo passo planejado e vencimento (se aplicável).
- ID da última mensagem, resultado de entrega e chave local de idempotência.
- Histórico mínimo: horário, tipo/intent da interação e encaminhamento.
- Controle de supressão para opt-out ou número incorreto.

Antes de gravar, releia o contato e confirme que o histórico não mudou. Em caso de concorrência, conflito ou estado incerto, suspenda a rodada até reconciliar. Se outra pessoa ou agente estiver atendendo, não assuma a conversa sem coordenação.

## Checklist de início em produção

1. Simule com exemplos fictícios.
2. Faça revisão humana dos critérios de elegibilidade e das mensagens.
3. Confirme políticas, modelos, conta e permissões.
4. Execute uma pequena rodada aprovada, com capacidade de atendimento.
5. Confira os registros e trate respostas antes de ampliar a rotina.
