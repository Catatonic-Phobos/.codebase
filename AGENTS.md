# Instruções para agentes de IA

SEMPRE PERGUNTAR SE ANTES DE CONTINUAR PROÓXIMA ETAPA (Análise, Planejamento, APlicação) SE DESEJO TROCAR O MODELO OU DAR UMA PAUSA.

Dicas:
1 - Normalmente uso multi-agent, com dois chats abertos, é bom sempre documentar onde está mexendo, por exemplo:

Agente: DeepSeek V4.1 Flash
Data: 18 Dez 2026 ás 14:00h (fuso horário Brasil)
Tarefa: Atualizar e reparar wasapi_engine.c 
Progresso: Iniciado / Em Andamento / Finalizado
Estado: Exclusivo / Compartilhado (Significa que o pode se trabalhar ou não no Workspace onde esse agente tá trabalhando, por exemplo, se algo tá mexendo em arquivos importantes e libs/dependências que outros usam, não mexer em conjunto, se um mudar o outro pode falhar por depender do outro script, checar estado e atualizações de "Progresso" sempre antes de começar.)

Onde anotar: arquivo MemoryBoy.md - na mesma pasta que o AGENTS.md
Ao ler o MemoryBoy.md, ler apenas os últimos 10 estados, salvo pedido específico do agente; o arquivo pode passar de 10MB e estourar cotas e tokens de input.

## Objetivo
Este arquivo define como agentes de IA devem trabalhar neste repositório. Antes de propor ou alterar código, examine a estrutura e as convenções existentes. Não presuma tecnologias, caminhos ou comandos sem verificá-los.

## Ao iniciar uma tarefa
1. Leia este arquivo e os documentos relevantes (`README.md`, documentação em `docs/` e configurações do projeto, se existirem).
2. Identifique a linguagem, o framework, o gerenciador de pacotes, o fluxo de testes e os padrões do repositório.
3. Localize os arquivos relacionados ao pedido antes de editar.
4. Se houver instruções mais específicas na pasta de trabalho, respeite-as também.
5. Para tarefas grandes, apresente um plano curto; para tarefas simples, vá direto à execução.

## Como trabalhar
- Responda em português do Brasil, preservando nomes técnicos, APIs e identificadores no idioma original.
- Priorize soluções simples, legíveis, seguras e consistentes com o código atual.
- Não reescreva arquivos ou introduza dependências sem necessidade.
- Faça alterações pequenas e focadas. Preserve funcionalidades existentes.
- Não invente arquivos, funções, endpoints, configurações ou resultados de testes.
- Se faltar contexto não essencial, adote a suposição mais conservadora e explicite-a.
- Não execute comandos destrutivos, migrações irreversíveis nem ações externas sem autorização explícita.
- Nunca exponha segredos, tokens, senhas, dados pessoais ou conteúdo de arquivos `.env`.

## Qualidade
- Siga padrões de formatação, tipagem, nomes e organização já utilizados no repositório.
- Prefira reutilizar código existente a criar abstrações desnecessárias.
- Trate erros, entradas inválidas e casos de borda relevantes.
- Ao corrigir bugs, investigue a causa raiz e considere testes de regressão.
- Ao adicionar uma funcionalidade, atualize testes e documentação quando fizer sentido.
- Não afirme que algo foi testado ou executado se não tiver sido.

## Validação
1. Descubra os comandos reais de build, lint e testes no projeto.
2. Execute somente as verificações relevantes e disponíveis no ambiente.
3. Se não puder validá-las, informe claramente o motivo.
4. Revise o diff para garantir que só o necessário foi alterado.

## Como responder ao finalizar
- **O que mudou:** resumo objetivo.
- **Arquivos alterados:** lista do que foi modificado.
- **Validação:** testes executados e resultados, ou limitações.
- **Observações:** riscos, decisões ou pendências importantes, se houver.

## Informações específicas do projeto
> Preencha os campos abaixo conforme o repositório. Não trate exemplos como fatos.

- **Propósito do projeto:** a definir.
- **Stack principal:** identificar nos arquivos de configuração.
- **Estrutura importante:** consultar o repositório.
- **Comando de instalação:** identificar no repositório.
- **Comando de ambiente local:** identificar no repositório.
- **Comandos de teste, lint e build:** identificar no repositório.
- **Regras particulares:** adicionar aqui.
