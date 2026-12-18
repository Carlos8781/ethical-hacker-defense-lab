# Dia 090 — Revisão local de configurações Git de hooks e filtros

## Objetivo

Hooks Git e filtros de conteúdo podem executar comandos durante operações locais do Git. Uma revisão periódica da configuração local ajuda a identificar chaves que merecem validação, sem executar hooks, filtros ou valores configurados. Este exemplo consulta apenas os nomes de chaves da configuração local de um repositório e nunca imprime seus valores, que poderiam conter dados sensíveis.

## Exemplo seguro em Python

Salve como `revisar_config_git.py`. O script usa `git config` em modo de consulta, sem shell, sem rede e sem executar comandos configurados. Informe explicitamente o caminho de um repositório local que você administra:

```python
#!/usr/bin/env python3
import subprocess
import sys
from pathlib import Path


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} DIRETORIO_DO_REPOSITORIO", file=sys.stderr)
        return 2

    repositorio = Path(sys.argv[1]).expanduser()
    if not repositorio.is_dir():
        print("ERRO: informe um diretório local existente", file=sys.stderr)
        return 2

    try:
        resultado = subprocess.run(
            ["git", "-C", str(repositorio), "config", "--local", "--name-only", "--list"],
            check=False,
            capture_output=True,
            text=True,
            timeout=10,
        )
    except (OSError, subprocess.TimeoutExpired):
        print("ERRO: não foi possível consultar a configuração Git local", file=sys.stderr)
        return 2

    if resultado.returncode != 0:
        print("ERRO: diretório sem configuração local Git consultável", file=sys.stderr)
        return 2

    chaves = sorted({linha.strip().lower() for linha in resultado.stdout.splitlines() if linha.strip()})
    sinalizadas = [
        chave for chave in chaves
        if chave == "core.hookspath"
        or (chave.startswith("filter.") and chave.rsplit(".", 1)[-1] in {"clean", "smudge", "process"})
    ]

    if sinalizadas:
        for chave in sinalizadas:
            print(f"REVISAR_CHAVE: {chave}")
        print("Revise os valores localmente por um procedimento confiável; não os compartilhe.")
        return 1

    print("NENHUMA_CHAVE_DE_HOOK_OU_FILTRO_LOCAL_DETECTADA")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Teste somente em uma cópia descartável. Crie um diretório temporário, execute `git init`, rode o script nesse diretório e confirme o resultado sem sinalizações. Em seguida, acrescente uma configuração fictícia com `git -C DIRETORIO config --local core.hooksPath .hooks-lab` e rode novamente: o script deve sinalizar `core.hookspath` e retornar código 1. O valor fictício não é executado. Apague o diretório temporário ao terminar.

## Limitações éticas e técnicas

Use somente repositórios locais que você possui ou tem autorização explícita para revisar. A ferramenta lê apenas nomes das chaves da configuração local; não mostra valores, não examina o conteúdo de hooks e filtros, não os executa e não altera o repositório. Não acrescente valores reais de comandos, caminhos sensíveis, credenciais ou tokens a exemplos ou saídas compartilhadas.

A análise cobre apenas a configuração local consultada pelo Git. Ela não audita configurações globais ou de sistema, arquivos de configuração incluídos, atributos `.gitattributes`, hooks presentes no disco, conteúdo dos programas apontados nem outras formas de execução. Uma chave sinalizada não prova comportamento malicioso, e a ausência de sinalização não garante segurança. Faça a revisão de valores e arquivos por um processo autorizado e confiável. Se o escopo ou a autorização forem incertos, pare.

## Checklist

- [ ] Confirme autorização e selecione explicitamente um repositório local de teste.
- [ ] Use uma cópia descartável e valores fictícios; não exponha conteúdo da configuração.
- [ ] Verifique que o comando consulta somente chaves e não invoca shell, hooks ou filtros.
- [ ] Teste o caminho sem chaves sinalizadas e o caso fictício `core.hooksPath`.
- [ ] Revise sinalizações manualmente, sem executar os valores encontrados.
- [ ] Lembre-se de que configurações globais/sistema, arquivos incluídos e hooks no disco estão fora do escopo.
- [ ] Não publique valores, caminhos internos, credenciais nem dados sensíveis.
- [ ] Revise o diff e publique somente esta lição e sua entrada no índice.
