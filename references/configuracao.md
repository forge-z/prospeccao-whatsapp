# Configuração e integração

Esta referência mostra o que deve existir no ambiente privado antes de o agente operar sozinho. Nenhum identificador, segredo, contato ou texto do roteiro real pertence a este repositório.

## Política da operação

| Campo | O que registrar |
|---|---|
| Identidade | Empresa, remetente verdadeiro, apresentação e canal de atendimento humano |
| Público | Perfil de cliente, território, critérios de elegibilidade e exclusões |
| Origem permitida | Como os contatos chegaram, por que podem receber esta finalidade e onde está a evidência ou decisão do responsável |
| Remetente técnico | Integração e conta autorizadas; dispositivo ou sessão que pode ser usado |
| Roteiro | Versão ativa e textos completos: saudação, oferta, respostas, follow-up, acolhimento e encaminhamento |
| Ofertas e materiais | Catálogo, link e demais arquivos oficiais, versão, validade e regra de envio |
| Ritmo | Fuso e horário local, dias ativos, intervalo mínimo, teto diário e ritmo inicial |
| Registro | Fonte da verdade, estados, campos preservados, prefixo do canal e chave de idempotência |
| Encerramento | Quem atende objeções, preços, pedidos, visitas e reclamações; para onde avisar |
| Retenção | Dados mínimos guardados, prazo e regra de exclusão |

Mantenha valores particulares no ambiente da operação. Segredos devem permanecer no gerenciador seguro da integração e nunca passar pelo chat, pelo repositório ou por um arquivo do agente.

## Ativação e mudança de política

A primeira ativação exige revisão e confirmação explícita do responsável. Valem como política ativa os campos aprovados. A partir daí, o agente pode enviar as mensagens rotineiras cobertas por eles sem nova aprovação.

Peça decisão humana antes de ampliar público ou fontes, trocar o material ou o texto, alterar preços, ofertas, horários ou limites, ou usar outra conta. Também peça decisão quando o roteiro não cobrir o caso. Uma pausa do responsável interrompe novos envios imediatamente. Não presuma que uma pausa expirou.

## Capacidades, não comandos fixos

Descubra as ferramentas disponíveis no ambiente e valide os contratos antes de usar. Os nomes abaixo são capacidades; a integração concreta fica na configuração privada.

| Capacidade | Resultado esperado |
|---|---|
| Verificar sessão | Conta e dispositivo corretos, conexão utilizável e estado somente leitura |
| Ler agenda e política | Versão do roteiro, limites, público e validade das ofertas |
| Consultar cadastro e supressões | Quem pode receber, quem pediu para sair e qual é o estado atual |
| Ler conversa autorizada | Histórico necessário para decidir, com identificação da conversa e da mensagem |
| Consultar fonte comercial | Produto, disponibilidade e informações vigentes; sem preço para o agente quando a regra exigir encaminhamento |
| Enviar mensagem ou material aprovado | Um turno por conversa, com confirmação do provedor e identificador para idempotência |
| Atualizar CRM ou planilha | Leitura, conferência e gravação de uma linha por vez |
| Encaminhar ao responsável | Pedido de decisão com contexto suficiente e situação pendente até a resposta humana |

Se o ambiente só permitir leitura, não há autorização técnica para enviar: registre o que faria e informe a limitação. Não substitua a integração por outra conta ou outro canal para contornar uma falha.

## Esquema de registro sugerido

- ID interno do contato e da conta comercial responsável.
- Contato no armazenamento protegido: número normalizado, país e fuso.
- Origem e finalidade: fonte, data, critério de elegibilidade e eventual instrução de não contato.
- Estado do funil e último contato, preservando outros canais que compartilhem a mesma linha.
- Próximo passo e vencimento, incluindo se há follow-up previsto ou uma exceção aberta.
- ID da última mensagem, versão do material, resultado do provedor e chave de idempotência.
- Resumo mínimo do que foi tratado, sem guardar a conversa inteira quando não for necessário.

Grave após retornar do provedor. Se a resposta for ambígua, marque `envio incerto` e reconcilie o histórico antes de qualquer nova tentativa. Em caso de conflito, leitura alterada por outro responsável, registro indisponível ou dúvida, segure aquela conversa.

## Checklist de início

1. Monte a política e o roteiro em ambiente privado; use dados fictícios na revisão.
2. Confirme conexão, remetente, conta e dispositivo autorizados.
3. Simule os casos de [validação](cenarios.md), incluindo remoção, preço, resposta automática e falha do provedor.
4. Ative a política com o responsável e comece com um lote pequeno, dentro da capacidade de atendimento.
5. Acompanhe os primeiros ciclos: confirme registros, respostas encaminhadas, eventuais envios incertos e opt-outs.
6. Amplie o ritmo somente por decisão do responsável. A autonomia cobre a rotina, não a mudança da política.

## Sinais de que o ciclo deve parar

Sessão desconectada, dispositivo errado, política ou registro indisponível, modelo obrigatório rejeitado, bloqueio do canal, aumento anormal de falhas, envio incerto sem reconciliação, conflito de responsável ou dúvida sobre remoção. Registre o motivo e avise; não tente reconnectar, alterar credenciais ou trocar de ferramenta por conta própria.
