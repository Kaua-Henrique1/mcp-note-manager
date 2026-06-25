# Lab Semana 9 — Notes Server MCP
## Explorando Tools, Resources e Prompts com Operações de Arquivo

> **Disciplina:** Engenharia de Software com Inteligência Artificial  
> **SDK:** MCP Python SDK v1.28.0 · Validado em 23/06/2026  
> **Duração:** 75 minutos  
> **Pré-requisitos:** Python 3.10+, ambiente virtual ativo, `mcp[cli]` instalado, Claude Desktop instalado

---

## Objetivo

Construir um **servidor MCP de notas em texto** que demonstra as três primitivas do protocolo na prática:

| Primitiva | O que o servidor expõe | Operação real |
|-----------|------------------------|---------------|
| **Tool** | `create_note`, `append_to_note`, `delete_note`, `list_notes_tool` | Escrita e exclusão de arquivos `.txt` |
| **Resource** | `notes://index`, `notes://{title}` | Leitura de arquivos `.txt` |
| **Prompt** | `resumir_nota`, `revisar_todas_as_notas` | Template de instrução com conteúdo real do arquivo |

Ao final, o mesmo servidor estará conectado ao **Claude Desktop** e ao **VS Code** — demonstrando que um servidor MCP funciona com qualquer Host compatível sem modificação.

---

## Visão Geral da Arquitetura

```
┌─────────────────────────────────────┐   ┌──────────────────────────────────────┐
│         Claude Desktop              │   │       VS Code + GitHub Copilot       │
│  ┌──────────────────────────────┐   │   │  ┌───────────────────────────────┐   │
│  │       MCP Client             │   │   │  │        MCP Client             │   │
│  └──────────────┬───────────────┘   │   │  └──────────────┬────────────────┘   │
└─────────────────│───────────────────┘   └─────────────────│────────────────────┘
                  │ JSON-RPC / stdio                        │ JSON-RPC / stdio
                  └──────────────────┬──────────────────────┘
                                     │
               ┌─────────────────────▼───────────────────────┐
               │           notes_server.py                   │
               │                                             │
               │  Tools     → cria/edita/remove arquivos     │
               │  Resources → lê arquivos (somente-leitura)  │
               │  Prompts   → templates com conteúdo real    │
               │                                             │
               │  ~/mcp_notas/*.txt  ← arquivos no disco     │
               └─────────────────────────────────────────────┘
```

> **Observação Arquitetural:** O servidor Python não muda. Apenas a configuração do Host muda. Isso é o MCP em ação.

---

## Passo 1 — Preparar o Ambiente

### 1.1 Criar a pasta do projeto

**macOS / Linux:**
```bash
mkdir -p ~/projetos/mcp-notes
cd ~/projetos/mcp-notes
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Path "$env:USERPROFILE\projetos\mcp-notes" -Force
cd "$env:USERPROFILE\projetos\mcp-notes"
```

### 1.2 Criar e ativar o ambiente virtual

**macOS / Linux:**
```bash
python -m venv .venv
source .venv/bin/activate
```

**Windows:**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 1.3 Instalar o MCP SDK e uv

```bash
pip install "mcp[cli]" uv
```

### 1.4 Verificar

```bash
mcp version
# MCP version 1.28.0
```

---

## Passo 2 — Criar o Servidor

Crie o arquivo `notes_server.py` dentro de `~/projetos/mcp-notes`:

```python
"""
Notes Server — Semana 9
Disciplina: Engenharia de Software com Inteligência Artificial

Demonstra as três primitivas do MCP com operações reais de arquivo:
  Tools     → criar, atualizar, remover notas (escrita)
  Resources → índice e leitura de notas (leitura)
  Prompts   → templates com conteúdo real das notas
"""

from pathlib import Path
from datetime import datetime
import json
from mcp.server.fastmcp import FastMCP
from mcp.types import PromptMessage, TextContent


# ── Configuração ──────────────────────────────────────────────────────────────

NOTES_DIR = Path.home() / "mcp_notas"
NOTES_DIR.mkdir(exist_ok=True)

#  Streamable HTTP
mcp = FastMCP(
    name="notes-server",
    instructions="Servidor MCP de notas em texto. Permite criar, ler, atualizar e listar notas persistidas em disco.",
    host="127.0.0.1",
    port=8000,
)


# ── Utilitário interno ────────────────────────────────────────────────────────

def _note_path(title: str) -> Path:
    """Converte um título em caminho seguro de arquivo .txt."""
    safe = title.strip().replace(" ", "_").replace("/", "-").replace("\\", "-")
    return NOTES_DIR / f"{safe}.txt"


# ── TOOLS ─────────────────────────────────────────────────────────────────────
# Tools representam ações com efeito colateral — aqui, escrita e exclusão de arquivos.

@mcp.tool()
def create_note(title: str, content: str) -> str:
    """
    Cria uma nova nota em arquivo de texto.

    Args:
        title:   Título da nota. Vira o nome do arquivo (espaços viram underscores).
        content: Conteúdo inicial da nota.

    Returns:
        JSON confirmando a criação, ou erro se a nota já existir.
    """
    path = _note_path(title)

    if path.exists():
        return json.dumps(
            {"erro": f"Nota '{title}' já existe. Use append_to_note para adicionar conteúdo."},
            ensure_ascii=False,
        )

    metadata = (
        f"Título: {title}\n"
        f"Criado em: {datetime.now().strftime('%d/%m/%Y %H:%M')}\n"
        f"{'-' * 40}\n"
    )
    path.write_text(metadata + content, encoding="utf-8")

    return json.dumps(
        {"status": "criado", "arquivo": path.name, "titulo": title},
        ensure_ascii=False,
    )


@mcp.tool()
def append_to_note(title: str, content: str) -> str:
    """
    Adiciona conteúdo ao final de uma nota existente.

    Args:
        title:   Título da nota a ser atualizada.
        content: Conteúdo a ser acrescentado.

    Returns:
        JSON confirmando a atualização, ou erro se a nota não existir.
    """
    path = _note_path(title)

    if not path.exists():
        return json.dumps(
            {"erro": f"Nota '{title}' não encontrada. Use create_note para criar."},
            ensure_ascii=False,
        )

    timestamp = datetime.now().strftime("%d/%m/%Y %H:%M")
    with path.open("a", encoding="utf-8") as f:
        f.write(f"\n\n[Atualizado em {timestamp}]\n{content}")

    return json.dumps({"status": "atualizado", "titulo": title}, ensure_ascii=False)


@mcp.tool()
def delete_note(title: str) -> str:
    """
    Remove permanentemente uma nota existente.

    Args:
        title: Título da nota a ser removida.

    Returns:
        JSON confirmando a remoção, ou erro se a nota não existir.
    """
    path = _note_path(title)

    if not path.exists():
        return json.dumps(
            {"erro": f"Nota '{title}' não encontrada."},
            ensure_ascii=False,
        )

    path.unlink()
    return json.dumps({"status": "removido", "titulo": title}, ensure_ascii=False)


@mcp.tool()
def list_notes_tool() -> str:
    """
    Lista todas as notas salvas no servidor.

    Returns:
        JSON com a lista de notas, nomes de arquivos e tamanhos em bytes.
    """
    notes = sorted(NOTES_DIR.glob("*.txt"))

    if not notes:
        return json.dumps(
            {"notas": [], "total": 0, "mensagem": "Nenhuma nota encontrada."},
            ensure_ascii=False,
        )

    result = [
        {
            "titulo": p.stem.replace("_", " "),
            "arquivo": p.name,
            "tamanho_bytes": p.stat().st_size,
        }
        for p in notes
    ]
    return json.dumps({"notas": result, "total": len(result)}, ensure_ascii=False)


# ── RESOURCES ─────────────────────────────────────────────────────────────────
# Resources representam dados somente-leitura expostos com URI único e tipado.

@mcp.resource(
    "notes://index",
    mime_type="application/json",
    description="Índice de todas as notas disponíveis, com URIs para leitura individual.",
)
def notes_index() -> str:
    """Retorna um catálogo JSON de todas as notas com seus URIs de acesso."""
    notes = sorted(NOTES_DIR.glob("*.txt"))
    result = [
        {
            "titulo": p.stem.replace("_", " "),
            "uri": f"notes://{p.stem}",
            "tamanho_bytes": p.stat().st_size,
        }
        for p in notes
    ]
    return json.dumps({"total": len(result), "notas": result}, ensure_ascii=False, indent=2)


@mcp.resource(
    "notes://{title}",
    mime_type="text/plain",
    description="Conteúdo completo de uma nota identificada pelo título.",
)
def read_note_resource(title: str) -> str:
    """Retorna o texto integral de uma nota específica, incluindo metadados."""
    path = _note_path(title)
    if not path.exists():
        return (
            f"Nota '{title}' não encontrada. "
            f"Consulte notes://index para ver as notas disponíveis."
        )
    return path.read_text(encoding="utf-8")


# ── PROMPTS ───────────────────────────────────────────────────────────────────
# Prompts são templates reutilizáveis que o servidor entrega ao LLM já renderizados
# com o conteúdo real — neste caso, o texto dos arquivos em disco.

@mcp.prompt(description="Solicita um resumo estruturado de uma nota específica.")
def resumir_nota(title: str) -> list[PromptMessage]:
    """
    Gera um prompt para resumir e analisar uma nota.

    Args:
        title: Título da nota a resumir (use o nome do arquivo sem extensão).
    """
    path = _note_path(title)

    if path.exists():
        content = path.read_text(encoding="utf-8")
        text = (
            f"Leia o conteúdo da nota abaixo e forneça:\n"
            f"1. Um resumo em 2 a 3 frases.\n"
            f"2. Os principais pontos identificados.\n"
            f"3. Uma sugestão de continuação ou aprofundamento.\n\n"
            f"---\n{content}"
        )
    else:
        text = (
            f"A nota '{title}' não foi encontrada no servidor. "
            f"Use list_notes_tool para ver as notas disponíveis e tente novamente."
        )

    return [PromptMessage(role="user", content=TextContent(type="text", text=text))]


@mcp.prompt(description="Solicita revisão comparativa e consolidação de todas as notas.")
def revisar_todas_as_notas() -> list[PromptMessage]:
    """Gera um prompt que compila todas as notas para análise consolidada."""
    notes = sorted(NOTES_DIR.glob("*.txt"))

    if not notes:
        text = (
            "Nenhuma nota foi encontrada no servidor. "
            "Crie notas com create_note e tente novamente."
        )
    else:
        notas_texto = "\n\n".join(
            f"=== {p.stem.replace('_', ' ')} ===\n{p.read_text(encoding='utf-8')}"
            for p in notes
        )
        text = (
            f"Revise as seguintes {len(notes)} nota(s) e identifique:\n"
            f"1. Temas em comum entre as notas.\n"
            f"2. Notas que podem ser consolidadas em uma só.\n"
            f"3. Lacunas de informação que merecem ser preenchidas.\n\n"
            f"{notas_texto}"
        )

    return [PromptMessage(role="user", content=TextContent(type="text", text=text))]


# ── Entrypoint ────────────────────────────────────────────────────────────────

if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

---

## Passo 3 — Inspecionar com MCP Inspector

Antes de conectar a qualquer Host, use o Inspector para verificar cada primitiva.

### 3.1 Iniciar o servidor

```bash
# Na pasta do projeto, com o venv ativo:
# mcp dev notes_server.py   

# Subir o servidor em um terminal
python.exe notes_server.py

# Rodar o inspector
npx @modelcontextprotocol/inspector
```

#### 3.1.1 Configurar o MCP Inspector para Streamable HTTP

- Campo Transport: Streamable HTTP
- Campo URL: http://127.0.0.1:8000/mcp

Abra **http://localhost:6274** ou clique no ___link que foi gerado___ para você no terminal e clique em **Connect**. 

---

### 3.2 Inspecionar Tools

Clique em **Tools** no menu superior e em seguida no botão `List Tools`. Você deve ver 4 tools listadas:

```
create_note       append_to_note     delete_note     list_notes_tool
```

**Exercício 1 — Criar uma nota:**

Criar uma nota com a tool `create_note`.

| Campo | Valor |
|-------|-------|
| `title` | `Aula MCP` |
| `content` | `Estudando o Model Context Protocol na disciplina de ES com IA.` |

Clique em **Run Tool** e observe:
- O JSON retornado com `"status": "criado"`
- Na aba **History**: o par `tools/call` → `result` em JSON-RPC

Verifique no terminal do sistema operacional que o arquivo foi criado:
```bash
ls ~/mcp_notas/
# Aula_MCP.txt
cat ~/mcp_notas/Aula_MCP.txt
```

**Exercício 2 — Atualizar a nota:**

Atualizar uma nota com a tool `append_to_note`.

| Campo | Valor |
|-------|-------|
| `title` | `Aula MCP` |
| `content` | `Primitivas: Tools para ações, Resources para dados, Prompts para templates.` |

Observe o timestamp de atualização no arquivo.

**Exercício 3 — Listar notas:**

Execute `list_notes_tool` sem argumentos. Visualize a aba **History** e observe o JSON de resposta com `"total": 1`.

---

### 3.3 Inspecionar Resources

Clique em **Resources** no menu superior. Você deve ver:

```
notes://index           → estático, cataloga todas as notas
notes://{title}         → template, lê uma nota específica
```

> **Observação:** O Resource `notes://{title}` é um *Resource Template* — o URI contém um parâmetro dinâmico `{title}`. O Inspector mostrará que ele é um template, não um resource instanciado.

**Exercício 4 — Ler o índice:**

Clique em **Read Resource** em `notes://index`. Observe:
- O JSON com `"total": 1` e o URI `notes://Aula_MCP` para acesso individual
- O `mime_type: application/json` declarado no servidor

**Exercício 5 — Ler uma nota específica:**

No Inspector, acesse `notes://Aula_MCP` (use o URI retornado no índice). Observe:
- O conteúdo do arquivo `.txt` retornado como `text/plain`
- A diferença de comportamento entre o Resource estático e o template

> **Diferença Tools vs Resources:** A tool `list_notes_tool` também lista notas, mas é uma *ação* — o LLM a invoca quando quer executar algo. O resource `notes://index` é *dado* — o Host pode injetá-lo no contexto sem o LLM precisar chamar nada.

---

### 3.4 Inspecionar Prompts

Clique em **Prompts** no menu superior. Você deve ver:

```
resumir_nota             revisar_todas_as_notas
```

**Exercício 6 — Usar o prompt de resumo:**

| Campo | Valor |
|-------|-------|
| `title` | `Aula_MCP` |

Clique em **Get Prompt** e observe:
- A lista de `PromptMessage` retornada
- O conteúdo do arquivo `.txt` já embutido no texto do prompt
- O `role: "user"` — o servidor preparou uma mensagem pronta para o LLM

**Exercício 7 — Usar o prompt de revisão:**

Execute `revisar_todas_as_notas` sem argumentos. Observe o texto compilado de todas as notas. Crie mais uma nota antes com `create_note` para ver a diferença.

> **Diferença Prompts vs Tools:** Uma Tool executa algo e retorna um resultado. Um Prompt **prepara uma instrução** — entrega ao LLM um contexto já montado para que ele gere uma resposta. O servidor controla o que o LLM recebe; o LLM controla o que responde.

---

## Passo 4 — Conectar ao Claude Desktop

### 4.1 Identificar o caminho do Python no venv

**macOS / Linux:**
```bash
which python
# Ex: /Users/seu_usuario/projetos/mcp-notes/.venv/bin/python
```

**Windows:**
```powershell
(Get-Command python).Source
# Ex: C:\Users\seu_usuario\projetos\mcp-notes\.venv\Scripts\python.exe
```

### 4.2 Editar `claude_desktop_config.json`

| SO | Caminho |
|----|---------|
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |

**macOS / Linux:**
```json
{
  "mcpServers": {
    "notes-server": {
      "command": "/Users/seu_usuario/projetos/mcp-notes/.venv/bin/python",
      "args": ["/Users/seu_usuario/projetos/mcp-notes/notes_server.py"]
    }
  }
}
```

**Windows:**
```json
{
  "mcpServers": {
    "notes-server": {
      "command": "C:\\Users\\seu_usuario\\projetos\\mcp-notes\\.venv\\Scripts\\python.exe",
      "args": ["C:\\Users\\seu_usuario\\projetos\\mcp-notes\\notes_server.py"]
    }
  }
}
```

### 4.3 Reiniciar o Claude Desktop

- **macOS:** `Cmd+Q` e reabrir
- **Windows:** bandeja do sistema → Quit e reabrir

Procure o ícone de ferramentas (🔌) no campo de entrada do Claude Desktop.

### 4.4 Roteiro de testes no Claude Desktop

Execute cada prompt abaixo em sequência e observe o comportamento:

**Teste de Tool (escrita):**
```
Crie uma nota chamada "Arquitetura de Software" com o seguinte conteúdo:
"Estudamos os padrões MVC, Clean Architecture e Microservices na disciplina."
```
→ Claude invoca `create_note`. Verifique o arquivo em `~/mcp_notas/`.

**Teste de Tool (atualização):**
```
Adicione à nota "Arquitetura de Software" o seguinte:
"MCP usa o padrão Host/Client/Server para separar responsabilidades."
```
→ Claude invoca `append_to_note`. Abra o arquivo e confirme o novo conteúdo.

**Teste de Resource:**
```
Leia o índice de notas disponíveis no servidor e me diga quantas notas existem.
```
→ Claude lê `notes://index`. Observe que ele **não usa uma tool** — ele acessa o Resource diretamente.

**Teste de Prompt:**
```
Use o prompt de resumo para analisar minha nota sobre Arquitetura de Software.
```
→ Claude executa o Prompt `resumir_nota`, que injeta o conteúdo do arquivo como contexto e gera a análise.

**Teste de Prompt composto:**
```
Crie mais uma nota chamada "DevOps e MLOps" com o conteúdo:
"Pipeline CI/CD, Docker, Kubernetes e monitoramento de modelos em produção."
Depois use o prompt de revisão geral para comparar todas as minhas notas.
```
→ Claude encadeia `create_note` + `revisar_todas_as_notas`. Observe as **duas invocações diferentes** de primitivas na mesma conversa.

---

## Passo 5 — Conectar ao VS Code (Demonstração de Multi-Host)

> **Objetivo pedagógico:** Mostrar que o mesmo servidor funciona com hosts diferentes sem qualquer modificação no código.

### 5.1 Requisitos

- VS Code versão **1.102 ou superior** (suporte MCP GA)
- Extensão **GitHub Copilot** instalada e autenticada

### 5.2 Criar o arquivo de configuração

Na raiz do projeto, crie `.vscode/mcp.json`:

**macOS / Linux:**
```json
{
  "servers": {
    "notesServer": {
      "type": "stdio",
      "command": "${workspaceFolder}/.venv/bin/python",
      "args": ["${workspaceFolder}/notes_server.py"]
    }
  }
}
```

**Windows:**
```json
{
  "servers": {
    "notesServer": {
      "type": "stdio",
      "command": "${workspaceFolder}\\.venv\\Scripts\\python.exe",
      "args": ["${workspaceFolder}\\notes_server.py"]
    }
  }
}
```

> **Diferenças críticas em relação ao Claude Desktop:**
> - Chave raiz: `"servers"` (não `"mcpServers"`)
> - Campo `"type": "stdio"` obrigatório
> - Variável `${workspaceFolder}` disponível para caminhos relativos ao projeto

### 5.3 Iniciar o servidor no VS Code

Ao salvar o `mcp.json`, o VS Code exibe um botão **▶ Start** inline no editor. Clique nele.

Alternativamente, via Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`):
```
MCP: List Servers
```

### 5.4 Testar no Agent Mode

1. Abra o Copilot Chat (`Ctrl+Alt+I` / `Cmd+Option+I`)
2. Mude para **Agent Mode** (seletor no topo do chat)
3. Clique em **Tools** para confirmar que `notes-server` está listado
4. Execute:

```
Liste todas as notas disponíveis no servidor e mostre o conteúdo da nota sobre MCP.
```

O VS Code exibirá uma caixa de confirmação antes de executar cada tool — comportamento padrão de segurança da plataforma.

### 5.5 Comparar os dois Hosts

| Aspecto | Claude Desktop | VS Code |
|---------|---------------|---------|
| Arquivo de config | `claude_desktop_config.json` | `.vscode/mcp.json` |
| Chave raiz | `"mcpServers"` | `"servers"` |
| Campo `type` | não exigido | obrigatório: `"stdio"` |
| Escopo | global | workspace (versionável) |
| LLM usado | Claude Sonnet | GitHub Copilot (modelo configurável) |
| Onde tools aparecem | toda conversa | Agent Mode apenas |
| **Servidor Python** | **idêntico** | **idêntico** |

> **Discussão:** O que essa tabela nos diz sobre o valor arquitetural do MCP? Qual é o impacto disso para equipes que usam ferramentas diferentes?

---

## Passo 6 — Verificar os Arquivos no Disco

Após os testes, inspecione os arquivos criados:

```bash
# Listar notas criadas
ls -lh ~/mcp_notas/

# Ver conteúdo completo com histórico de atualizações
cat ~/mcp_notas/Aula_MCP.txt
```

Saída esperada:
```
Título: Aula MCP
Criado em: 23/06/2026 14:35
----------------------------------------
Estudando o Model Context Protocol na disciplina de ES com IA.

[Atualizado em 23/06/2026 14:38]
Primitivas: Tools para ações, Resources para dados, Prompts para templates.
```

> Observe que cada atualização via `append_to_note` registra automaticamente o timestamp — comportamento implementado na Tool, não pelo LLM.

---

## Troubleshooting

| Sintoma | Causa | Solução |
|---------|-------|---------|
| `Module 'mcp' not found` ao iniciar | Python do sistema usado em vez do venv | Usar caminho absoluto do Python do `.venv` |
| Tools não aparecem no Claude Desktop | Processo não reiniciado completamente | `Cmd+Q` / Quit na bandeja e reabrir |
| Tools não aparecem no VS Code | Agent Mode não ativo | Mudar para Agent Mode no seletor do chat |
| `mcp dev` retorna HTML | `uv` não instalado (dependência interna) | Usar `npx @modelcontextprotocol/inspector python notes_server.py` |
| Resource template não instancia | URI com espaços ou caracteres especiais | Usar o `p.stem` retornado pelo `notes://index` |
| Arquivo `.txt` com encoding errado | Falta `encoding="utf-8"` | Verificar todas as chamadas de leitura e escrita |
| JSON inválido no config do VS Code | Uso de `\\` incorreto no Windows | Validar em jsonlint.com antes de salvar |

---

## Desafio — Estender o Servidor

Implemente uma quinta Tool e um terceiro Prompt:

### Tool: `rename_note`

```python
@mcp.tool()
def rename_note(old_title: str, new_title: str) -> str:
    """
    Renomeia uma nota existente.

    Args:
        old_title: Título atual da nota.
        new_title: Novo título desejado.

    Returns:
        JSON confirmando a renomeação, ou erro se a nota não existir
        ou se o novo título já estiver em uso.
    """
    # Implemente usando Path.rename()
    ...
```

### Prompt: `planejar_nota`

```python
@mcp.prompt(description="Sugere uma estrutura para criar uma nota sobre um tema.")
def planejar_nota(tema: str, contexto: str) -> list[PromptMessage]:
    """
    Gera um prompt pedindo ao LLM que sugira o conteúdo ideal
    para uma nova nota sobre o tema fornecido, considerando
    as notas já existentes no servidor.
    """
    # Leia notes://index para incluir as notas existentes no contexto
    # e pedir ao LLM que sugira conteúdo complementar, não repetido
    ...
```

Após implementar:
1. Reinicie o Claude Desktop
2. Teste: `"Renomeie minha nota sobre MCP para 'Model Context Protocol'"`
3. Teste: `"Use o prompt planejar_nota para o tema 'Testes de Software'"`

---

## Entregável

Ao final do laboratório, cada aluno deve ter:

- [ ] `notes_server.py` funcionando com 4 Tools, 2 Resources e 2 Prompts
- [ ] Pasta `~/mcp_notas/` com pelo menos 2 arquivos `.txt` gerados durante os testes
- [ ] Screenshot do MCP Inspector mostrando as 3 abas: **Tools**, **Resources** e **Prompts**
- [ ] Screenshot do Claude Desktop usando `create_note` e `resumir_nota` na mesma conversa
- [ ] (Bônus) Screenshot do VS Code em Agent Mode usando o mesmo servidor

---

## Conexão com os Conceitos da Aula Teórica

| Conceito do Slide | Onde aparece neste lab |
|-------------------|------------------------|
| **Slide 3** — Problema de integração fragmentada | Um servidor, dois Hosts (Claude Desktop + VS Code) sem modificar código |
| **Slide 4** — Arquitetura Host/Client/Server | Configurações diferentes por Host; servidor idêntico |
| **Slide 5** — Três primitivas (Tools/Resources/Prompts) | Cada primitiva demonstrada com comportamento distinto |
| **Slide 6** — MCP vs REST vs Function Calling | Resource passivo vs Tool ativa; sem OpenAPI, sem adapter customizado |
| **Slide 7** — Ciclo de vida da sessão | Inspector mostra `initialize → list_tools → call_tool` em tempo real |

