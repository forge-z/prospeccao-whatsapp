# Prospecção comercial pelo WhatsApp

Uma Agent Skill em português para transformar contatos comerciais pelo WhatsApp em conversas, com autorização do destinatário, acompanhamento e aprovação humana antes de cada rodada de envio.

> **82% de índice de resposta em um teste real do procedimento original.**
>
> Resultado informado pelo responsável pelo teste. É uma observação de campo, não uma garantia de desempenho nem uma estimativa de vendas. O tamanho da amostra, o período, a composição do público e a definição exata de resposta não foram divulgados; a versão pública foi generalizada e não foi reavaliada em campo.

O ponto central é simples: abrir espaço para uma conversa, entender a resposta e só então apresentar o material comercial. O agente auxilia na execução, não substitui as decisões comerciais.

## O que a skill faz

- Organiza uma fila de contatos elegíveis e evita abordagens duplicadas.
- Prepara mensagens curtas, contextualizadas e identificadas.
- Interpreta respostas e diferencia interesse real de notificações automáticas.
- Compartilha catálogos e links oficiais quando solicitados ou aceitos.
- Sugere follow-ups pontuais e encaminha negociações para uma pessoa.
- Mantém o funil atualizado e permite medir respostas, interesse e conversão separadamente.
- Respeita consentimento, opt-out e a aprovação humana antes de enviar.

## Instalação

Este repositório segue o formato aberto [Agent Skills](https://agentskills.io/specification). Não depende de um modelo, CRM, ferramenta de automação ou provedor de WhatsApp específico.

Clone a pasta em um ambiente de trabalho do agente:

```bash
git clone https://github.com/forge-z/prospeccao-whatsapp.git
```

Importe a pasta como skill no seu agente compatível ou copie a pasta inteira para o diretório de skills documentado pelo seu agente. Mantenha os arquivos de referência junto de `SKILL.md`. Este repositório contém instruções e exemplos; não instala nem conecta contas automaticamente.

## Primeiro uso

Peça ao agente para identificar quais ferramentas autorizadas estão disponíveis e configurar a operação com você. Informe identidade comercial, público, registro de consentimento, materiais válidos, limites e destino do registro. Não salve credenciais, contatos reais ou conversas no repositório.

Prompt inicial:

> Use a skill prospeccao-whatsapp. Mapeie os contatos que já consentiram com as comunicações da nossa empresa pelo WhatsApp. Confira o histórico, proponha uma pequena rodada e apresente os textos exatos para minha aprovação. Não envie nada até que eu aprove a rodada.

## Fluxo

```text
Consentimento e validação
  -> abertura identificada
  -> resposta humana
  -> autorização para compartilhar material
  -> conversa / material
  -> follow-up pontual ou encaminhamento
  -> registro do resultado
```

A aprovação da equipe não substitui o consentimento da pessoa destinatária. Não serve para disparos indiscriminados, extração de listas ou contorno de bloqueios. Use canais autorizados e as regras aplicáveis do [WhatsApp Business](https://business.whatsapp.com/policy).

## Documentação

- [SKILL.md](SKILL.md): instruções para o agente.
- [Configuração e ferramentas](references/configuracao.md): integração e registros.
- [Métricas](references/metricas.md): como medir e comparar desempenho.
- [Cenários de validação](references/cenarios.md): exercícios fictícios sem envio real.

## Contribuições

Sugestões para melhorar as instruções e os cenários são bem-vindas. Ao compartilhar resultados, preserve a privacidade dos contatos e das operações e informe como a taxa foi calculada.
