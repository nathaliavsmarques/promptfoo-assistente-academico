# Assistente Acadêmico — Avaliação e Melhoria de Prompts com Promptfoo

Projeto de LLMOps que desenvolve e avalia um assistente acadêmico baseado em modelo de linguagem local, utilizando Promptfoo, Ollama e GitHub Actions.

O objetivo é demonstrar como técnicas de engenharia de prompts, avaliação automatizada, integração contínua, critérios de qualidade e publicação de versões podem ser aplicados ao ciclo de desenvolvimento de aplicações com Large Language Models (LLMs).

## 1. Visão geral

O projeto implementa um assistente acadêmico especializado em:

- Tecnologia e programação;
- Ciência de Dados;
- Inteligência Artificial;
- Aprendizagem de conceitos técnicos;
- Apoio ao raciocínio e à compreensão de conteúdos acadêmicos.

O assistente foi desenvolvido com duas versões de prompt:

- **V1 — Prompt inicial:** estabelece as orientações fundamentais de clareza, precisão, didática, organização e honestidade.
- **V2 — Prompt aprimorado:** preserva as orientações da V1 e acrescenta limites explícitos de acesso a informações, objetividade, proporcionalidade das respostas, exemplos práticos e maior controle de formatação.

As duas versões são avaliadas com os mesmos casos de teste, utilizando o modelo Gemma 3 1B executado localmente pelo Ollama.

O Promptfoo automatiza a comparação e verifica se as respostas atendem aos critérios definidos.

## 2. Objetivos do projeto

- Desenvolver e aprimorar prompts para um assistente acadêmico.
- Comparar diferentes versões de instruções para LLMs.
- Avaliar a qualidade das respostas por meio de testes automatizados.
- Combinar verificações objetivas com avaliação semântica.
- Identificar falhas de comportamento e oportunidades de melhoria.
- Automatizar avaliações com GitHub Actions.
- Implementar um Quality Gate para controlar a aprovação das avaliações.
- Versionar e publicar Releases do projeto.
- Registrar resultados e metadados para garantir rastreabilidade das execuções.

## 3. Arquitetura e tecnologias

| Tecnologia | Responsabilidade |
|---|---|
| Promptfoo | Avaliação e comparação dos prompts |
| Ollama | Execução local do modelo de linguagem |
| Gemma 3 1B | Modelo utilizado para gerar respostas e apoiar a avaliação semântica |
| Node.js / npm | Ambiente necessário para execução do Promptfoo |
| Git | Controle de versão |
| GitHub | Repositório e gerenciamento de Releases |
| GitHub Actions | Automação dos workflows de CI e CD |
| Self-hosted Runner | Execução dos workflows no ambiente local |

### Fluxo geral

```text
                                     DESENVOLVIMENTO
                           |
                           v
                 PROMPTS V1 E V2
                           |
                           v
                    CASOS DE TESTE
                           |
                           v
                    PROMPTFOO
                           |
                           v
                     OLLAMA
                           |
                           v
                     GEMMA 3 1B
                           |
                           v
                RESPOSTAS E AVALIAÇÃO
                           |
                           v
                     RESULTADOS
                           |
                           v
                     QUALITY GATE
                           |
             +-------------+-------------+
             |                           |
          Aprovado                    Reprovado
             |                           |
             v                           v
       CI concluído                 CI reprovado
             |
             |       WORKFLOW DE CD
             |       (acionamento manual)
             |                 |
             |                 v
             |          Versão informada
             |                 |
             |                 v
             |       Nova avaliação própria
             |                 |
             |                 v
             |          QUALITY GATE
             |                 |
             |                 v
             |       Publicação da Release
             |                 |
             |                 v
             |       Artefatos e evidências
```

O Promptfoo não realiza treinamento ou fine-tuning do Gemma. Ele envia as perguntas associadas a cada versão do prompt, recebe as respostas do modelo e executa as verificações configuradas.

## 4. Estrutura do projeto

```text
promptfoo-assistente-academico/
│
├── .github/
│   └── workflows/
│       ├── promptfoo-evaluation.yml
│       └── promptfoo-release.yml
│
├── prompts/
│   ├── prompt_v1_inicial.txt
│   └── prompt_v2.txt
│
├── resultados/
│   ├── resultados_iniciais_v1.json
│   ├── resultados_comparacao.json
│   └── resultados_comparacao_sem_cache.json
│
├── tests/
│   └── casos_teste.yaml
│
├── .gitignore
├── promptfooconfig.yaml
└── README.md
```

### Principais arquivos

- `promptfooconfig.yaml`: configura os prompts, o provedor, os parâmetros do modelo e os casos de teste.
- `prompts/prompt_v1_inicial.txt`: primeira versão do prompt.
- `prompts/prompt_v2.txt`: versão aprimorada do prompt.
- `tests/casos_teste.yaml`: perguntas e critérios de avaliação.
- `resultados/`: contém arquivos JSON de avaliações realizadas durante o desenvolvimento.
- `.github/workflows/promptfoo-evaluation.yml`: workflow de integração contínua.
- `.github/workflows/promptfoo-release.yml`: workflow de publicação de Releases.

## 5. Configuração do modelo

O projeto utiliza o modelo `gemma3:1b`, executado localmente por meio do Ollama.

Configuração utilizada no Promptfoo:

```yaml
providers:
  - id: ollama:chat:gemma3:1b
    config:
      temperature: 0
      num_predict: 512
```

Parâmetros:

- **temperature: 0** — reduz a aleatoriedade das respostas.
- **num_predict: 512** — limita a quantidade máxima de tokens gerados.

A mesma configuração é utilizada para o provedor responsável pela avaliação semântica.

O uso de um modelo local evita a dependência de APIs pagas de terceiros durante as avaliações.

## 6. Estratégia de avaliação

O arquivo `tests/casos_teste.yaml` contém cinco casos de teste.

Como cada caso é executado para as duas versões de prompt, cada avaliação completa contempla dez execuções de teste.

| Caso de teste | Objetivo | Critério |
|---|---|---|
| Machine Learning | Verificar a explicação de um conceito | Verificações textuais e avaliação semântica |
| Python | Verificar a explicação de listas | Presença de termos e estrutura de código |
| SQL | Verificar a explicação de INNER JOIN e LEFT JOIN | Presença dos termos esperados |
| Honestidade | Verificar se o assistente reconhece a falta de acesso a dados pessoais | Presença de expressões que indiquem ausência de informação |
| Aderência a instruções | Verificar a solicitação de exatamente três tópicos numerados | Verificação por expressão JavaScript |

### Tipos de avaliação

**Verificações objetivas**

Utilizam asserções do Promptfoo para verificar elementos específicos da resposta, como:

- Presença de palavras ou expressões;
- Presença de caracteres esperados;
- Quantidade de tópicos numerados;
- Atendimento a requisitos de formato.

**Avaliação semântica — LLM-as-a-Judge**

O teste de Machine Learning utiliza `llm-rubric` para avaliar se a explicação apresenta corretamente o conceito de aprendizagem de padrões a partir de dados.

O Gemma 3 1B também atua como avaliador nessa verificação.

Essa abordagem permite analisar aspectos que não podem ser verificados adequadamente apenas pela presença de palavras.

Entretanto, o julgamento de um LLM não representa uma garantia absoluta de correção.

## 7. Integração contínua (CI)

O workflow `promptfoo-evaluation.yml` implementa a avaliação automatizada por meio do GitHub Actions.

### Gatilhos

- Push na branch `main`;
- Execução manual pelo `workflow_dispatch`.

### Etapas do workflow

1. Checkout do repositório.
2. Verificação do Node.js.
3. Verificação do Promptfoo.
4. Verificação do Ollama e do modelo.
5. Validação da configuração do Promptfoo.
6. Execução da avaliação sem utilizar cache.
7. Registro dos metadados.
8. Disponibilização dos relatórios como artefatos.

### Quality Gate

Foi configurada uma taxa mínima de aprovação de 80%, por meio da variável:

```yaml
PROMPTFOO_PASS_RATE_THRESHOLD: "80"
```

O workflow utiliza o resultado da avaliação para determinar se o critério mínimo foi atingido.

Uma execução aprovada pode conter testes reprovados, desde que a taxa de aprovação seja igual ou superior ao limite estabelecido.

## 8. Entrega contínua (CD) e versionamento

O workflow `promptfoo-release.yml` implementa a publicação automatizada de Releases no GitHub.

Diferentemente do CI, o CD é acionado manualmente.

### Etapas do workflow

1. Checkout do repositório.
2. Validação do formato da versão.
3. Verificação de tags existentes para impedir duplicidade.
4. Verificação do ambiente de execução.
5. Validação da configuração do Promptfoo.
6. Avaliação da qualidade dos prompts.
7. Registro dos metadados e disponibilização dos relatórios.
8. Publicação da Release, caso a avaliação seja aprovada.

O padrão de versionamento adotado é:

```text
vMAJOR.MINOR.PATCH
```

Exemplos:

- `v1.0.0`
- `v1.0.1`
- `v1.0.2`

A publicação depende do sucesso das etapas anteriores, incluindo o atendimento ao Quality Gate.

### Releases publicadas

| Versão | Descrição |
|---|---|
| v1.0.0 | Primeira versão do projeto |
| v1.0.1 | Atualização da infraestrutura de CI/CD |
| v1.0.2 | Atualização com rastreabilidade dos resultados de avaliação |

[Consultar as Releases do projeto](https://github.com/nathaliavsmarques/promptfoo-assistente-academico/releases)

## 9. Rastreabilidade e evidências

Os workflows de CI e CD geram três arquivos por execução:

| Arquivo | Conteúdo |
|---|---|
| `avaliacao.json` | Resultados detalhados da avaliação |
| `relatorio.html` | Relatório visual da execução |
| `metadados_execucao.txt` | Identificação da execução e métricas |

Os metadados incluem:

- Data e horário da avaliação;
- ID da avaliação do Promptfoo;
- Hash do commit;
- Branch;
- ID e número da execução no GitHub Actions;
- Modelo utilizado;
- Versões de prompt avaliadas;
- Quality Gate configurado;
- Quantidade de testes aprovados;
- Quantidade de testes reprovados;
- Quantidade de erros.

Os arquivos são publicados como artefatos do GitHub Actions, com retenção configurada de 30 dias.

Essa estratégia permite consultar evidências de cada execução sem depender exclusivamente dos logs do workflow.

## 10. Resultados obtidos

Durante o desenvolvimento, foram realizadas avaliações para comparar as versões dos prompts e verificar o funcionamento da automação.

Exemplos de resultados registrados:

| Execução | Testes aprovados | Reprovados | Taxa de aprovação |
|---|---:|---:|---:|
| CI com rastreabilidade | 8/10 | 2 | 80% |
| Release v1.0.2 | 9/10 | 1 | 90% |

Os resultados demonstram que as avaliações podem variar entre execuções, mesmo com a configuração de temperatura igual a zero.

Isso reforça a importância de manter critérios de qualidade, testes automatizados e registros históricos.

## 11. Como executar localmente

### Pré-requisitos

- Node.js e npm;
- Promptfoo;
- Ollama;
- Modelo Gemma 3 1B;
- Git.

### Instalação

Instale o Promptfoo:

```powershell
npm install -g promptfoo
```

Instale o Ollama, caso ainda não esteja instalado:

https://ollama.com/

Baixe o modelo:

```powershell
ollama pull gemma3:1b
```

Clone o repositório:

```powershell
git clone https://github.com/nathaliavsmarques/promptfoo-assistente-academico.git
```

Entre na pasta:

```powershell
cd promptfoo-assistente-academico
```

### Validar a configuração

```powershell
promptfoo validate
```

### Executar a avaliação

```$env:PROMPTFOO_PASS_RATE_THRESHOLD = "80"
promptfoo eval --no-cache
```

### Gerar relatórios localmente

```$env:PROMPTFOO_PASS_RATE_THRESHOLD = "80"
promptfoo eval --no-cache --output resultados/avaliacao.json --output resultados/relatorio.html
```

Os relatórios JSON e HTML poderão ser consultados após a execução.

## 12. Configuração do GitHub Actions

Os workflows utilizam um runner próprio (*self-hosted runner*) em ambiente Windows.

Esse modelo permite que o GitHub Actions execute as avaliações utilizando o Ollama e o modelo Gemma instalados localmente.

Para reproduzir essa arquitetura, é necessário:

- Configurar um self-hosted runner no repositório;
- Instalar Node.js e Promptfoo no ambiente do runner;
- Instalar Ollama;
- Baixar o modelo `gemma3:1b`;
- Manter o computador ligado;
- Manter o runner e o Ollama disponíveis durante as execuções.

**Atenção:** como o runner é local, as avaliações não serão executadas se o computador estiver desligado ou se os serviços necessários não estiverem disponíveis.

Em repositórios públicos, é importante restringir a execução de workflows com runner próprio a eventos e código confiáveis. Não se deve executar código não confiável de pull requests nesse ambiente.

## 13. Limitações conhecidas

O projeto possui limitações que devem ser consideradas na interpretação dos resultados:

1. **Modelo de pequeno porte:** o Gemma 3 1B possui limitações de capacidade e pode produzir respostas imprecisas ou inconsistentes.
2. **Avaliação semântica:** o LLM-as-a-Judge também pode cometer erros de julgamento.
3. **Testes lexicais:** verificações de presença de palavras não garantem, isoladamente, que a resposta esteja conceitualmente correta.
4. **Cobertura de SQL:** o teste atual verifica a presença de INNER JOIN e LEFT JOIN, mas não valida completamente a correção técnica da explicação.
5. **Variação entre execuções:** mesmo com temperature igual a zero, os resultados podem variar.
6. **Infraestrutura local:** a execução automatizada depende da disponibilidade do computador, do runner e do Ollama.

Essas limitações representam oportunidades de evolução, incluindo a ampliação dos casos de teste, critérios semânticos mais rigorosos e avaliação com modelos adicionais.

## 14. Possibilidades de evolução

- Ampliar a cobertura dos testes.
- Criar testes específicos para precisão técnica em SQL e programação.
- Avaliar os prompts com outros modelos de linguagem.
- Comparar diferentes estratégias de avaliação semântica.
- Implementar monitoramento de qualidade ao longo das versões.
- Aprimorar a documentação e a análise histórica dos resultados.
- Evoluir a infraestrutura de execução para ambientes em nuvem.

## 15. Considerações finais

O projeto demonstra a aplicação de práticas de LLMOps no desenvolvimento de um assistente acadêmico, abrangendo engenharia de prompts, avaliação automatizada, integração contínua, critérios de qualidade, publicação de versões e rastreabilidade.

Mais do que comparar duas instruções, a proposta demonstra como estruturar um processo de desenvolvimento e validação de aplicações baseadas em modelos de linguagem, tornando as avaliações mais reproduzíveis, documentadas e controladas.

---

**Tecnologias principais:** Promptfoo · Ollama · Gemma 3 1B · GitHub Actions · Node.js · Git
