# Dia 098 — Revisão local de permissões de arquivos de configuração

## Objetivo

Arquivos de configuração podem conter parâmetros operacionais ou referências sensíveis e não devem ser graváveis por usuários além do necessário. Este exemplo examina um único arquivo regular local, informa seu modo Unix e alerta se grupo ou outros têm permissão de gravação. É somente leitura: não altera permissões, não percorre diretórios, não lê o conteúdo e não acessa rede.

## Exemplo seguro em Python

Salve como `revisar_permissoes_config.py` e passe um caminho para um arquivo de configuração local que você administra. O limite de segurança é deliberadamente simples: a política deste exemplo considera permissões de gravação para grupo ou outros como motivo para revisão humana; não aplica correções automaticamente.

```python
#!/usr/bin/env python3
"""Sinaliza bits Unix de gravação em um arquivo local; não altera nada."""
import os
import stat
import sys
from pathlib import Path


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} ARQUIVO_CONFIG", file=sys.stderr)
        return 2

    caminho = Path(sys.argv[1]).expanduser()
    try:
        info = caminho.lstat()  # Não segue links simbólicos.
    except OSError:
        print("ERRO: não foi possível consultar o caminho local", file=sys.stderr)
        return 2

    if stat.S_ISLNK(info.st_mode) or not stat.S_ISREG(info.st_mode):
        print("ERRO: informe um arquivo regular, não um link ou diretório", file=sys.stderr)
        return 2

    modo = stat.S_IMODE(info.st_mode)
    print(f"modo_octal={modo:04o}")
    gravavel_grupo_ou_outros = modo & (stat.S_IWGRP | stat.S_IWOTH)
    if gravavel_grupo_ou_outros:
        print("REVISAR: grupo ou outros podem gravar; confirme a política e o acesso efetivo")
        return 1

    print("OK: bits Unix não concedem gravação a grupo ou outros")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### Teste em laboratório local

Use uma pasta temporária sua e crie arquivos vazios fictícios, sem configurações nem segredos reais. Em Unix, aplique `chmod 600` a um arquivo regular e execute o script: espera-se retorno 0 e `modo_octal=0600`. Aplique `chmod 664`: espera-se retorno 1 e mensagem para revisão. Um caminho inexistente, diretório ou link simbólico deve retornar 2. Confirme que o script não modifica o modo nem o conteúdo. Remova os arquivos temporários ao final.

## Limitações éticas e técnicas

Execute apenas sobre arquivos e sistemas locais que você possui ou tem autorização explícita para revisar. O exemplo não lê dados, não percorre caminhos, não altera permissões, não tenta contornar controles e não acessa sistemas remotos. A checagem cobre apenas os bits Unix básicos do próprio arquivo; não avalia ACLs, permissões efetivas em todos os sistemas de arquivos, diretórios ancestrais, identidade dos usuários, contêineres, montagem, políticas MAC ou requisitos da aplicação. O modo observado não é prova suficiente de confidencialidade nem de configuração segura. Alguns sistemas não Unix podem não implementar esses bits da mesma forma. Faça a interpretação humana conforme política aprovada; não cole conteúdo de configuração em relatórios e não automatize mudanças sem revisão e plano de reversão.

## Checklist

- [ ] Confirme autorização e limite a execução a um arquivo local conhecido.
- [ ] Use arquivos vazios e fictícios nos testes; nunca inclua segredos.
- [ ] Verifique os retornos 0, 1 e 2, incluindo caminho inexistente, diretório e link simbólico.
- [ ] Confirme que modo e conteúdo permanecem inalterados.
- [ ] Trate qualquer permissão de gravação inesperada como ponto de revisão, não como prova de incidente.
- [ ] Considere ACLs, diretórios ancestrais e a política efetiva por meio de revisão autorizada adicional.
- [ ] Não ajuste permissões automaticamente nem tente obter acesso a sistemas alheios.
- [ ] Revise o diff e publique somente esta lição e sua entrada no índice.
