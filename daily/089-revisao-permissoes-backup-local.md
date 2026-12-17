# Dia 089 — Revisão local de permissões em cópias de backup

## Objetivo

Uma cópia de backup pode conter dados sensíveis mesmo quando o sistema de origem está protegido. Esta verificação local e somente leitura percorre uma pasta escolhida sem seguir links simbólicos e sinaliza arquivos ou diretórios acessíveis por grupo ou por todos (bits POSIX de leitura, escrita ou execução). Use-a como triagem para identificar permissões que merecem revisão, não como prova de que o backup está protegido ou exposto.

## Exemplo seguro em Python

Salve como `revisar_permissoes_backup.py`. O programa recebe explicitamente uma pasta local, não se conecta à rede, não lê o conteúdo dos arquivos e não altera permissões. Ele ignora links simbólicos e informa apenas caminhos relativos e bits de modo. Execute em uma pasta de laboratório criada por você:

```python
#!/usr/bin/env python3
import os
import stat
import sys
from pathlib import Path


BITS_ACESSIVEIS = stat.S_IRWXG | stat.S_IRWXO


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} PASTA_DE_BACKUP", file=sys.stderr)
        return 2

    raiz = Path(sys.argv[1])
    try:
        raiz = raiz.resolve(strict=True)
        if not raiz.is_dir():
            raise NotADirectoryError
    except (OSError, RuntimeError):
        print("ERRO: informe uma pasta local existente", file=sys.stderr)
        return 2

    problemas = 0
    try:
        for atual, diretorios, arquivos in os.walk(raiz, topdown=True, followlinks=False):
            base = Path(atual)
            # Não entrar em links simbólicos; reportá-los para revisão manual.
            dirs_validos = []
            for nome in diretorios:
                caminho = base / nome
                if caminho.is_symlink():
                    print(f"LINK_PULAR: {caminho.relative_to(raiz)}")
                    problemas += 1
                else:
                    dirs_validos.append(nome)
            diretorios[:] = dirs_validos

            for nome in [".", *arquivos]:
                caminho = base if nome == "." else base / nome
                try:
                    info = caminho.lstat()
                except OSError:
                    print(f"ERRO_LEITURA_METADADOS: {caminho.relative_to(raiz)}")
                    problemas += 1
                    continue
                if stat.S_ISLNK(info.st_mode):
                    print(f"LINK_PULAR: {caminho.relative_to(raiz)}")
                    problemas += 1
                    continue
                modo = stat.S_IMODE(info.st_mode)
                if modo & BITS_ACESSIVEIS:
                    print(f"REVISAR: {caminho.relative_to(raiz)} modo={modo:04o}")
                    problemas += 1
                else:
                    print(f"RESTRITO: {caminho.relative_to(raiz)} modo={modo:04o}")
    except OSError:
        print("ERRO: falha ao enumerar a pasta; revise o acesso local", file=sys.stderr)
        return 2

    print(f"Itens para revisão: {problemas}")
    return 1 if problemas else 0


if __name__ == "__main__":
    raise SystemExit(main())
```

No POSIX, crie uma pasta descartável e um arquivo fictício, por exemplo `mkdir -m 700 laboratorio-backup && printf 'dado ficticio\n' > laboratorio-backup/amostra.txt && chmod 600 laboratorio-backup/amostra.txt`. Execute `python3 revisar_permissoes_backup.py laboratorio-backup`; sem permissões de grupo/outros, a saída deverá indicar `RESTRITO` e retornar código 0. Para testar a detecção, aplique `chmod 644 laboratorio-backup/amostra.txt` ao arquivo fictício; a saída indicará `REVISAR` e código 1. Restaure o modo restrito com `chmod 600 laboratorio-backup/amostra.txt` e remova o laboratório ao terminar. Em sistemas que não implementam modos POSIX, este teste e a interpretação dos bits não se aplicam.

## Limitações éticas e técnicas

Use apenas pastas locais sob sua administração ou com autorização explícita. Não examine backups de terceiros nem copie dados reais para o laboratório. O script não abre conteúdo, mas nomes de arquivos e caminhos podem ser sensíveis; proteja a saída e não a publique se revelar informações. Não inclua senhas, tokens, chaves privadas ou dados pessoais nos exemplos.

Os bits POSIX não representam necessariamente o acesso efetivo: ACLs, grupos, identidade do processo, montagem, criptografia, permissões do armazenamento remoto, políticas da plataforma e controles físicos também influenciam. O resultado não audita ACLs, não verifica criptografia ou retenção, não corrige permissões e pode sofrer alterações concorrentes durante a leitura. Links simbólicos são reportados para revisão, não seguidos. Confirme os resultados com as ferramentas e políticas aprovadas para o sistema operacional e o armazenamento usados. Se a autorização ou o escopo forem incertos, pare.

## Checklist

- [ ] Confirme autorização, escopo e sistema operacional antes da revisão.
- [ ] Use diretório e conteúdo fictícios para testar; evite dados reais e segredos.
- [ ] Rode em uma cópia ou pasta de laboratório; o script deve permanecer somente leitura.
- [ ] Teste um arquivo com modo restrito, um modo acessível a grupo/outros e um link simbólico.
- [ ] Revise a saída com cuidado, pois caminhos e nomes podem expor metadados.
- [ ] Considere ACLs, montagem, criptografia, grupos e controles do armazenamento separadamente.
- [ ] Não trate a triagem como garantia de segurança; encaminhe achados pelo processo autorizado.
- [ ] Revise o diff e publique somente esta lição e sua entrada correspondente no índice.
