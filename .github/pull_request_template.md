## Resumo

<!-- Uma ou duas frases: o que esta PR faz e por quê. -->

## ELI5

<!-- Explique como se eu tivesse 5 anos: sem jargão, o que muda para quem usa
     e por que importa. É o que o gestor, a área de negócio e o revisor de
     outro time leem primeiro. -->

## Motivação

<!-- Qual problema resolve. Se há issue, o link já basta. -->

Closes #

## O que mudou

<!-- Liste por área. Se houver decisão não óbvia, diga o porquê — é o que o
     revisor não consegue deduzir do diff. -->

| Arquivo / área | Mudança |
|---|---|
|  |  |

## Como testar

<!-- Passos para outra pessoa reproduzir. Comandos copiáveis, os do repositório
     (veja o AGENTS.md ou o README dele). -->

```bash
<comando de validação do repositório>
```

## Comandos executados localmente

> Cole os comandos do repositório que você executou e o resultado real. Se o
> repositório não tem CI ligado, esta tabela é a única prova de validação.
> Se algo falhou ou não foi executado, diga: um "não rodei" é informação útil;
> um "passou" falso custa caro.

| Comando | Resultado |
|---|---|
| `<comando de validação>` |  |

## Evidências

<!-- Saída de teste, print, log, resposta de endpoint. O que prova que funciona. -->

<!--
  ⚠️ MUDOU FRONTEND? O PRINT É OBRIGATÓRIO e bloqueia o merge.
  Arraste a imagem para esta caixa de texto — o GitHub hospeda sozinho.
    · mudou estado ou interação → antes E depois
    · mexeu em layout responsivo → desktop E mobile
  Diff de frontend não mostra o que o usuário vê. Sem print, quem revisa
  aprova no escuro.
-->

## Impactos

<!-- Contrato REST, schema, comportamento observável, performance, outros módulos. -->

## Riscos

<!-- O que pode dar errado e o que você fez para mitigar. "Nenhum" é resposta
     válida, mas pense antes. -->

## Rollback

<!-- Como desfazer. Se há migration: ela é reversível? -->

---

## Checklist

Marque **apenas** o que você realmente fez.

- [ ] Executei os testes relevantes localmente e colei o resultado acima
- [ ] Rodei a validação do repositório e passou
- [ ] Revisei o meu próprio diff antes de pedir review
- [ ] Não deixei secrets, credenciais, token ou dado pessoal real
- [ ] Documentação atualizada quando necessário
- [ ] Breaking changes documentados (contrato REST, schema, comportamento)
- [ ] Migration e rollback avaliados, quando aplicável
- [ ] Escopo pequeno e compreensível — ou justifiquei o tamanho acima

<!--
Sobre threads de review: comentário não resolvido é tarefa pendente. Responda
ao thread quando corrigir e só então resolva. Vale para pessoas e para agentes
de IA. Detalhes no guia de contribuição do repositório.
-->

<!--
Metadados legíveis por máquina: quando houver revisão feita por agente, o bloco
meta:revisao (comentário HTML iniciado por "meta:revisao") abre o comentário de
revisão no PR, antes do texto do relatório. Não coloque o bloco neste corpo.
-->
