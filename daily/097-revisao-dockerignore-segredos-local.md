# Dia 097 — Revisão local de exclusões de segredos no `.dockerignore`

O contexto de build do Docker pode incluir arquivos locais que não deveriam ser enviados ao builder, como configurações `.env` e chaves privadas. Um `.dockerignore` revisado reduz essa exposição acidental e também pode tornar builds mais previsíveis. Esta lição verifica, de forma textual e somente de leitura, se o arquivo local contém quatro padrões explícitos de exclusão.

O exemplo não constrói imagens, não lê o conteúdo de arquivos secretos, não acessa o daemon Docker, não faz conexões de rede e não altera o arquivo. Ele exibe apenas números de linha e nomes dos padrões ausentes. Execute-o sobre um `.dockerignore` fictício ou de um projeto que você administra.

## Exemplo seguro em Python

Salve como `revisar_dockerignore.py` e informe o caminho do arquivo a revisar:

```python
#!/usr/bin/env python3
"""Confere padrões mínimos no .dockerignore; não altera arquivos nem acessa rede."""
import sys
from pathlib import Path

REQUERIDOS = {"**/.env", "**/.env.*", "**/*.pem", "**/*.key"}


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} CAMINHO/.dockerignore", file=sys.stderr)
        return 2

    arquivo = Path(sys.argv[1]).expanduser()
    if arquivo.is_symlink() or not arquivo.is_file():
        print("ERRO: informe um arquivo local regular, não um link simbólico", file=sys.stderr)
        return 2

    try:
        linhas = arquivo.read_text(encoding="utf-8").splitlines()
    except (OSError, UnicodeError):
        print("ERRO: não foi possível ler o arquivo como texto UTF-8", file=sys.stderr)
        return 2

    encontrados = {}
    for numero, linha in enumerate(linhas, start=1):
        padrao = linha.strip()
        if padrao in REQUERIDOS and not padrao.startswith("#"):
            encontrados.setdefault(padrao, numero)

    ausentes = sorted(REQUERIDOS - encontrados.keys())
    for padrao in sorted(encontrados):
        print(f"PRESENTE linha={encontrados[padrao]} padrão={padrao}")
    for padrao in ausentes:
        print(f"REVISAR padrão_ausente={padrao}")

    if ausentes:
        print("Revise o contexto de build e a política do projeto antes de aprovar.")
        return 1

    print("Os quatro padrões requeridos estão presentes; isso não prova cobertura completa.")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### Teste local com dados fictícios

Crie um arquivo temporário `.dockerignore` com as quatro linhas `**/.env`, `**/.env.*`, `**/*.pem` e `**/*.key`. O programa deve retornar 0. Remova uma linha: deve retornar 1 e identificar apenas o padrão ausente. Um caminho inexistente, diretório ou link simbólico deve retornar 2. Confirme que o arquivo não é modificado e que a saída não revela conteúdo de outros arquivos. Faça os testes em uma pasta temporária sua, sem usar valores ou segredos reais.

## Limitações éticas e técnicas

Use a verificação somente em repositórios e arquivos que você possui ou tem autorização explícita para revisar. Ela compara linhas exatas: não implementa a gramática completa do `.dockerignore`, não determina o contexto real de build e não identifica todos os nomes ou localizações de dados sensíveis. Padrões podem ter comportamento diferente conforme o padrão de diretórios e as regras do builder; valide-os com a documentação e a política aprovadas para o projeto. A presença dos quatro padrões não garante que nenhum segredo será incluído, e sua ausência não prova, por si só, uma exposição. Não copie segredos para testes, não envie contextos de build a serviços externos e não use o resultado como substituto de revisão humana. Este script não tenta corrigir o arquivo automaticamente.

## Checklist

- [ ] Confirme propriedade ou autorização explícita sobre o repositório e o arquivo.
- [ ] Teste apenas com dados fictícios em diretório temporário local.
- [ ] Verifique os códigos de saída 0, 1 e 2, inclusive diretório e link simbólico.
- [ ] Confirme que o script só lê o `.dockerignore`, não acessa rede e não executa Docker.
- [ ] Confira que a saída mostra apenas padrões fixos e números de linha, nunca conteúdo de arquivos.
- [ ] Revise a semântica dos padrões e o contexto de build com a documentação aplicável.
- [ ] Não interprete um resultado positivo como prova de ausência de segredos.
- [ ] Revise o diff e publique somente esta lição e sua entrada no índice.
