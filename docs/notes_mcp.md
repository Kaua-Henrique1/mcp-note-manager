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

# NOTES_DIR = Path.home() / "mcp_notes"  # Diretório de notas persistidas
NOTES_DIR = Path.cwd() / "mcp_notas"  # Diretório de notas persistidas
NOTES_DIR.mkdir(exist_ok=True)

#  STDIO
# mcp = FastMCP(
#     name="notes-server",
#     instructions="Servidor MCP de notas em texto. Permite criar, ler, atualizar e listar notas persistidas em disco.",
# )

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

    print(f"Creating note: {path}")  # Debugging output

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

    print(f"Updating note: {path}")  # Debugging output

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

    print(f"Deleting note: {path}")  # Debugging output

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
    # mcp.run(transport="stdio")
    mcp.run(transport="streamable-http")