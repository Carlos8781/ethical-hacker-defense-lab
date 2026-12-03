# Dia 075 — Verificação local da atualidade de backups

## Objetivo

Uma cópia de segurança íntegra pode ainda ser inútil se estiver desatualizada. Este guia mostra como verificar, em um arquivo local sob sua administração, se o backup mais recente está dentro do prazo definido pela política de recuperação. A verificação serve como sinal operacional para investigação, não como prova de que o backup pode ser restaurado.

## Exemplo seguro em Python

O script abaixo consulta apenas metadados de um caminho local fornecido, sem abrir ou alterar seu conteúdo e sem acessar a rede. Recusa links simbólicos, diretórios e arquivos que não sejam regulares. A idade máxima é configurável e deve refletir o RPO aprovado; o padrão de 24 horas é somente ilustrativo.

```python
#!/usr/bin/env python3
import argparse
import os
import stat
import sys
import time
from pathlib import Path


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Verifica a idade de um arquivo de backup local."
    )
    parser.add_argument("arquivo", type=Path, help="arquivo local autorizado")
    parser.add_argument(
        "--max-idade-horas", type=float, default=24.0,
        help="idade máxima permitida em horas (padrão: 24)",
    )
    args = parser.parse_args()

    if args.max_idade_horas <= 0:
        parser.error("--max-idade-horas deve ser maior que zero")

    try:
        info = args.arquivo.lstat()  # não segue links simbólicos
    except OSError:
        print("REVISAR: caminho ausente ou metadados inacessíveis", file=sys.stderr)
        return 2

    if not stat.S_ISREG(info.st_mode):
        print("REVISAR: o caminho não é um arquivo regular", file=sys.stderr)
        return 2

    idade_segundos = time.time() - info.st_mtime
    if idade_segundos < 0:
        print("REVISAR: horário de modificação está no futuro", file=sys.stderr)
        return 2

    idade_horas = idade_segundos / 3600
    if idade_horas > args.max_idade_horas:
        print(
            f"REVISAR: backup com {idade_horas:.1f} h; "
            f"limite configurado: {args.max_idade_horas:g} h"
        )
        return 1

    print(
        f"OK: backup com {idade_horas:.1f} h; "
        f"limite configurado: {args.max_idade_horas:g} h"
    )
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Execute sem privilégios elevados, apontando somente para uma cópia local autorizada:

```bash
python3 verificar_backup.py /caminho/administrado/backup.dat --max-idade-horas 36
```

Teste primeiro em um diretório temporário com arquivos fictícios: um arquivo recém-criado deve resultar em `OK`; um arquivo com horário de modificação artificialmente antigo (por exemplo, ajustado com `os.utime` em um teste local) deve resultar em `REVISAR`. Remova os artefatos de teste ao terminar.

## Checklist

- [ ] Confirme autorização para consultar os metadados do caminho e que ele aponta para o backup esperado.
- [ ] Defina o limite de idade conforme RPO e política documentados; não trate o padrão do exemplo como universal.
- [ ] Rode o teste com arquivos fictícios em diretório temporário, sem privilégios elevados.
- [ ] Investigue alertas usando o procedimento aprovado, sem expor caminhos internos em logs públicos.
- [ ] Confirme também integridade criptográfica, retenção, isolamento e restauração de teste; idade, sozinha, não comprova recuperabilidade.
- [ ] Registre o resultado mínimo necessário e não inclua conteúdo de backups, dados pessoais ou segredos.

## Limitações éticas e técnicas

Use o exemplo somente em arquivos locais que você possui ou cuja revisão foi explicitamente autorizada. Ele consulta apenas metadados do caminho indicado e não enumera diretórios, acessa sistemas externos, lê o conteúdo ou altera o backup. O `lstat` impede seguir o link simbólico no instante da consulta, mas não elimina condições de corrida se outro processo puder substituir o caminho; execute em diretório controlado. Horários de arquivo podem estar incorretos por diferenças de relógio, cópia, restauração ou configuração do sistema, e não comprovam criação bem-sucedida, integridade, criptografia nem possibilidade de restauração. O resultado não substitui alertas do sistema de backup, validação de hashes, revisão de logs ou exercícios de recuperação autorizados.
