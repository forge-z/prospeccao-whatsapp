# Prospecção comercial autônoma pelo WhatsApp

Uma Agent Skill em português para um agente de prospecção que executa ciclos de conversa pelo WhatsApp dentro de uma política definida pelo responsável. Depois de configurada e ativada, a rotina de abertura, resposta, material e follow-up acontece sem pedir aprovação a cada mensagem. Decisões comerciais e exceções continuam com uma pessoa.

> **82% de índice de resposta em um teste real do procedimento original.**
>
> Resultado informado pelo responsável pelo teste. É uma observação de campo, não uma garantia de desempenho nem uma estimativa de vendas. O tamanho da amostra, o período, a composição do público e a definição exata de resposta não foram divulgados; a versão pública foi generalizada e não foi reavaliada em campo. O resultado não garante o mesmo desempenho em operação autônoma.

O ponto central é simples: abrir espaço para conversa com uma saudação curta, oferecer o material depois da resposta e transferir qualquer decisão comercial para o responsável.

## O que a skill faz

- Trabalha somente com o público, as fontes de contato, o roteiro e os limites autorizados na ativação.
- Executa ciclos autônomos: consulta a sessão, lê respostas novas, envia aberturas e materiais previstos, faz um único follow-up quando devido e atualiza o funil.
- Controla intervalo entre contatos, teto diário, exclusões e conversas já atendidas para não abordar ninguém duas vezes.
- Reconhece respostas humanas, automáticas, pedidos de remoção e sinais que precisam de revisão.
- Encaminha preço, cotação, pedido, visita, reclamação, conteúdo sem texto e casos ambíguos para uma pessoa.
- Mantém o registro auditável e não reenvia quando o resultado do provedor é incerto.
- Respeita opt-out, limitações do canal e as regras definidas para a operação.

Os textos literais do roteiro privado, ofertas, links, materiais, contatos e credenciais não fazem parte deste repositório. A skill descreve o comportamento esperado; valores concretos ficam no ambiente de cada operação.

## Instalação

Este repositório segue o formato aberto [Agent Skills](https://agentskills.io/specification). Não depende de um modelo, CRM, ferramenta de automação ou provedor de WhatsApp específico.

Clone a pasta em um ambiente de trabalho do agente:

```bash
git clone https://github.com/forge-z/prospeccao-whatsapp.git
```

Importe a pasta como skill no agente compatível ou copie a pasta inteira para o diretório de skills documentado pelo seu agente. Mantenha os arquivos de referência junto de `SKILL.md`. Este repositório contém instruções e exemplos; não instala nem conecta contas automaticamente.

## Primeiro uso

Informe ao agente os acessos já autorizados e a política da operação: identidade comercial, público e origem dos contatos, roteiro, materiais vigentes, horários, limites, registro e responsável pelas exceções. Não salve credenciais, contatos reais ou conversas no repositório. Comece com uma simulação e uma quantidade pequena de contatos.

Prompt inicial:

> Use a skill prospeccao-whatsapp. Configure a operação comigo usando os acessos, o roteiro e os limites que eu informar. Faça uma simulação primeiro. Depois da minha ativação, execute os ciclos autonomamente dentro dessa política, sem pedir aprovação para cada mensagem. Encaminhe as exceções e registre os resultados. Não envie nada antes de eu confirmar a configuração inicial.

A confirmação da configuração vale para a política descrita. O agente deve pedir decisão quando aparecer uma situação fora dela; não deve ampliar público, limites, roteiro, materiais ou acessos por conta própria.

## Fluxo

```text
Configuração e simulação
  -> ativação pelo responsável
  -> ciclos autônomos
       -> sessão e registro conferidos
       -> respostas e exceções tratadas primeiro
       -> follow-up previsto, se devido
       -> abertura de contato elegível dentro do limite
       -> registro do resultado
  -> pausa, revisão de política ou exceção encaminhada
```

A autorização da operação não cria permissão do destinatário nem substitui a base legal aplicável. Não use a skill para disparos indiscriminados, listas compradas ou contorno de bloqueios. Use integrações autorizadas e siga a política vigente do [WhatsApp Business](https://business.whatsapp.com/policy) e a lei aplicável.

## Documentação

- [SKILL.md](SKILL.md): comportamento do agente autônomo e roteiro genérico.
- [Configuração e ferramentas](references/configuracao.md): política permanente, integrações e registro.
- [Métricas](references/metricas.md): como medir sem confundir automação com resposta humana.
- [Cenários de validação](references/cenarios.md): exercícios fictícios sem envio real.

## Contribuições

Sugestões para melhorar as instruções e os cenários são bem-vindas. Nunca envie dados da operação, contatos, números, links privados ou o roteiro concreto. Em resultados divulgados, preserve a privacidade e informe como a taxa foi calculada.
