# Diário de Aprendizado

Registro progressivo de tudo que foi estudado e praticado neste projeto.

---

## Sessão 1 — 25/03/2026

### 1. Comandos Básicos de Arquivo

**O que fizemos:** Listamos arquivos de uma pasta, criamos `nomes.txt` e `sobrenome.txt`.

**O que aprendemos:**

- Claude Code tem ferramentas nativas para manipular arquivos sem precisar de MCP
- `Glob` → encontra arquivos por padrão (ex: `*.json`)
- `Grep` → busca conteúdo dentro de arquivos
- `Read` → lê o conteúdo de um arquivo
- `Write` → cria ou sobrescreve um arquivo
- `Edit` → edita partes específicas de um arquivo
- `Bash` → executa comandos de terminal (usado quando as ferramentas acima não são suficientes)

---

### 2. Busca de Arquivos no Sistema

**O que fizemos:** Localizamos a pasta `afterWave` e listamos seu conteúdo completo.

**O que aprendemos:**

- É possível buscar arquivos e pastas em qualquer lugar do sistema com o comando `find`
- A pasta `afterWave` continha um projeto web com `index.html`, `style.css`, `script.js` e uma pasta `assets` com imagens

---

### 3. Leitura de Conteúdo Web (WebFetch)

**O que fizemos:** Acessamos uma URL com tutorial de Hello World em C e geramos um arquivo `.md` com o conteúdo.

**O que aprendemos:**

- Claude Code pode acessar páginas web com a ferramenta `WebFetch`
- É possível transformar o conteúdo de uma página em um arquivo Markdown formatado
- Um programa Hello World em C tem esta estrutura:

```c
#include <stdio.h>
int main() {
    printf("Hello, World!");
    return 0;
}
```

- `#include <stdio.h>` → importa a biblioteca de entrada/saída padrão
- `main()` → ponto de entrada do programa
- `printf()` → função para imprimir texto na tela
- `return 0` → indica que o programa terminou com sucesso

---

### 4. O que é MCP (Model Context Protocol)

**O que aprendemos:**

MCP é um protocolo que permite **estender as capacidades do Claude** conectando-o a servidores externos. Pense nele como "plugins" para o Claude.

**Analogia:** As ferramentas nativas do Claude (Read, Write, Bash...) são como as mãos dele. O MCP é como dar a ele acesso a ferramentas especializadas externas — como um banco de dados, o GitHub, ou serviços na nuvem.

**Quando usar MCP vs ferramentas nativas:**

| Situação | Usar |
|----------|------|
| Ler/escrever arquivos locais | Ferramentas nativas |
| Executar comandos no terminal | Ferramentas nativas |
| Acessar banco de dados PostgreSQL | MCP |
| Criar issues/PRs no GitHub | MCP |
| Integrar com Slack, Figma, etc. | MCP |

---

### 5. Configuração de Servidores MCP

**O que fizemos:** Configuramos dois servidores MCP no arquivo `mcp.json`.

**O que aprendemos:**

- `mcp.json` fica na raiz do projeto e define quais servidores MCP estão disponíveis
- Cada servidor tem um `command` (geralmente `npx`) e `args` com o pacote npm
- Credenciais **nunca** devem ficar hardcoded — usar variáveis de ambiente via `env`

**Servidores configurados:**

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/caminho/da/pasta"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

---

### 6. Configuração de settings.json

**O que fizemos:** Criamos `.claude/settings.json` dentro do projeto.

**O que aprendemos:**

Existem dois locais para o `settings.json`:

| Arquivo | Escopo | Quando usar |
|---------|--------|-------------|
| `~/.claude/settings.json` | Global — todos os projetos | Preferências pessoais gerais |
| `.claude/settings.json` | Local — só este projeto | Configurações específicas do projeto |

**Conclusão:** Para tokens e configurações de projeto, o ideal é usar o arquivo local `.claude/settings.json`.

---

### 7. Segurança com .gitignore

**O que fizemos:** Criamos um `.gitignore` para proteger arquivos sensíveis.

**O que aprendemos:**

- `.gitignore` lista arquivos/pastas que o git **não deve versionar**
- Tokens, senhas e chaves de API **nunca** devem ir para o repositório
- `.claude/settings.json` deve estar no `.gitignore` quando contém tokens
- Variáveis de ambiente (`.env`) também devem ser ignoradas

---

### 8. CLAUDE.md e /init

**O que fizemos:** Geramos o arquivo `CLAUDE.md` com o comando `/init`.

**O que aprendemos:**

- `CLAUDE.md` é um arquivo especial lido pelo Claude Code no início de cada sessão
- Ele fornece contexto sobre o projeto: estrutura, comandos, regras e convenções
- É como um "manual de instruções" para o Claude sobre como trabalhar neste repositório
- O comando `/init` analisa o projeto automaticamente e gera um CLAUDE.md inicial

---

---

## Sessão 2 — 25/03/2026

### 9. Testando o MCP do GitHub na prática

**O que fizemos:** Configuramos o servidor MCP do GitHub e criamos um repositório no GitHub diretamente pelo Claude.

**Problemas encontrados e o que aprendemos:**

#### JSON exige aspas em strings
Valores em JSON **sempre** precisam de aspas duplas. Sem aspas, o JSON é inválido e a configuração não funciona:
```json
// ❌ Errado
"GITHUB_TOKEN": ghp_abc123

// ✅ Correto
"GITHUB_TOKEN": "ghp_abc123"
```

#### Como funciona a interpolação `${VAR}` no `.mcp.json`
A interpolação **não lê** do `settings.json` nem de arquivo `.env` — ela lê da **variável de ambiente do shell** (o processo que iniciou o Claude Code). Isso causou horas de confusão!

#### O `settings.json` não é para variáveis de ambiente
O `.claude/settings.json` serve para **permissões e configurações** do Claude Code, não para guardar tokens ou variáveis de ambiente.

#### Como apps GUI no Linux não herdam variáveis do shell
Ferramentas como `direnv` funcionam no terminal, mas o Cursor (app GUI) é iniciado pelo sistema operacional e **não herda** variáveis do shell. Por isso `direnv` e `export` no `~/.bashrc` não funcionaram.

#### Solução final: `dotenv` + `NODE_OPTIONS`
A solução correta para injetar variáveis de ambiente em um processo Node.js externo (sem modificar seu código):

```json
// .mcp.json
"env": {
  "NODE_OPTIONS": "--require dotenv/config",
  "DOTENV_CONFIG_PATH": "/caminho/absoluto/para/.env"
}
```

- **`NODE_OPTIONS`**: variável especial do Node.js que injeta flags antes de qualquer código rodar
- **`--require dotenv/config`**: carrega o módulo `dotenv` que lê o `.env` e injeta as variáveis
- **`DOTENV_CONFIG_PATH`**: diz ao dotenv onde encontrar o arquivo `.env`

#### Formato correto do `.env`
O `dotenv` usa sintaxe própria — **sem** a palavra `export`:
```bash
# ❌ Errado (sintaxe bash)
export GITHUB_PERSONAL_ACCESS_TOKEN=ghp_abc123

# ✅ Correto (sintaxe dotenv)
GITHUB_PERSONAL_ACCESS_TOKEN=ghp_abc123
```

#### Segurança: o que vai e o que não vai pro git
| Arquivo | Vai pro git? | Por quê |
|---------|-------------|---------|
| `.mcp.json` | ✅ Sim | Não contém segredos |
| `.env` | ❌ Não | Contém o token |
| `.claude/settings.json` | ❌ Não | Pode conter dados sensíveis |

#### `direnv` vs `dotenv`
| | `direnv` | `dotenv` |
|---|---|---|
| Onde roda | No shell (terminal) | Dentro do processo Node.js |
| Apps GUI | ❌ Não funciona | ✅ Funciona |
| Arquivo | `.envrc` | `.env` |
| Sintaxe | `export VAR=valor` | `VAR=valor` |

### 10. Criando um repositório no GitHub via MCP

**O que fizemos:** Criamos o repositório `GuiOliveiraDev/teste-mcp` diretamente pelo Claude usando o servidor MCP do GitHub.

**O que aprendemos:**

- O MCP do GitHub usa a ferramenta `mcp__github__create_repository`
- É possível criar repositórios sem abrir o navegador
- O servidor MCP se autentica via `GITHUB_PERSONAL_ACCESS_TOKEN` (nome de convenção obrigatório)

---

## Próximos Passos Sugeridos

- [ ] Explorar outros servidores MCP disponíveis
- [ ] Criar um projeto real usando o que foi aprendido
