# MemoryBoy — registro de tarefas e estado dos agentes

Arquivo de anotação dos agentes de IA que trabalham neste repositório (ver `AGENTS.md`).
Cada agente registra aqui onde está mexendo, o progresso e o estado do workspace.

## Formato de anotação

```
Agente: <modelo>
Data: <dd Mmm aaaa> ás HH:MMh (fuso horário Brasil)
Tarefa: <o que está fazendo>
Progresso: Iniciado / Em Andamento / Finalizado
Estado: Exclusivo / Compartilhado
```

- **Estado: Exclusivo** — ninguém mais deve mexer no workspace/arquivos em uso por este agente.
- **Estado: Compartilhado** — outros agentes podem trabalhar em paralelo, sem tocar em libs/dependências compartilhadas.
- Antes de começar, checar o "Progresso" e o "Estado" dos outros agentes para evitar colisões.

## Registros - # WARNING # CUIDADO AO LER A PARTIR DAQUI, LER OS ÚLTIMOS 10 ESTADOS SE NÃO TIVER PEDIDO ESPECÍFICO DO AGENTE, O ARQUIVO PODE FICAR COM MAIS DE 10MB DE TEXTO, ESTOURANDO COTAS E TOKENS DE INPUT DE AGENTES DE IA.

<!-- Adicione novas anotações abaixo, mais recentes no topo. -->

Agente: GitHub Copilot (Copilot SDK no VS Code)
Data: 18 Dez 2026 ás 14:01h (fuso horário Brasil)
Tarefa: Criar MemoryBoy.md com o protocolo de status dos agentes
Progresso: Finalizado
Estado: Compartilhado
