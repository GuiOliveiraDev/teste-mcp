# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Propósito do Projeto

Este é um projeto de **estudos progressivos** com Claude Code. O objetivo é aprender sobre MCP (Model Context Protocol), Claude Code, e ferramentas de desenvolvimento enquanto avançamos juntos.

**Regra principal:** A cada novo assunto ou tarefa realizada, Claude deve:

1. Ensinar o conceito ao usuário de forma clara e didática
2. Atualizar o arquivo `aprendizado/progresso.md` com o que foi aprendido
3. Manter este CLAUDE.md atualizado com novos contextos relevantes

---

## MCP Configuration

O projeto usa `mcp.json` para configurar servidores MCP que estendem as capacidades do Claude:

### Servidores Configurados

1. **Filesystem** (`@modelcontextprotocol/server-filesystem`)
   - Acesso ampliado ao sistema de arquivos
   - Caminho `/path/to/folder` precisa ser atualizado para um diretório real

2. **GitHub** (`@modelcontextprotocol/server-github`)
   - Integração com GitHub (PRs, issues, repos)
   - Requer `GITHUB_TOKEN` definido em `.claude/settings.json`

### Variáveis de Ambiente

- `GITHUB_TOKEN`: Token pessoal do GitHub (configurado em `.claude/settings.json`)

---

## Estrutura do Projeto

```
teste-mcp/
├── .claude/
│   └── settings.json          # Configurações do projeto (ignorado pelo git)
├── aprendizado/
│   └── progresso.md           # Diário de aprendizado - atualizado a cada sessão
├── .gitignore                 # Protege dados sensíveis
├── mcp.json                   # Configuração dos servidores MCP
└── CLAUDE.md                  # Este arquivo
```

---

## Setup

### Pré-requisitos

- Node.js (para comandos npx)
- Conta GitHub (para o servidor GitHub MCP)
- Claude Code com suporte a MCP

### Habilitar Servidores MCP

1. Configurar servidores em `mcp.json`
2. Definir variáveis de ambiente em `.claude/settings.json`
3. Substituir `"SEU_TOKEN_AQUI"` pelo token real do GitHub

---

## Tópicos Já Estudados

- Comandos básicos de arquivo (listar, criar, ler)
- Busca de arquivos no sistema
- Leitura de conteúdo web (WebFetch)
- O que é MCP e como funciona
- Configuração de servidores MCP (Filesystem e GitHub)
- Diferença entre ferramentas nativas do Claude e servidores MCP
- Configuração de settings.json (global vs projeto)
- Boas práticas de segurança (.gitignore, variáveis de ambiente)

---

## Referências

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Claude Code Docs](https://github.com/anthropics/claude-code)
