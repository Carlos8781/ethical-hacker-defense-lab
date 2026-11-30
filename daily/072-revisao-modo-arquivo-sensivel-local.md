# Dia 072 — Revisão local do modo de arquivos sensíveis

## Objetivo

Permissões excessivas em arquivos que contêm configurações ou dados internos podem expô-los a outras contas locais. Esta revisão verifica, sem alterar nada, se um arquivo que você administra tem permissões restritas no sistema de arquivos POSIX. Use-a em um laboratório local ou em um arquivo sob sua responsabilidade e siga a política da sua equipe.

## Exemplo seguro em Python

O programa abaixo consulta apenas o caminho local explicitamente informado. Ele rejeita links simbólicos, não abre nem imprime o conteúdo, não percorre diretórios e não modifica permissões. O modo esperado é informado em octal; por exemplo, `600` significa leitura e gravação somente pelo proprietário.

```python
#!/usr/bin/env python3
import argparse
import os
import stat
import sys


def main():
    parser = argparse.ArgumentParser(
        description="Compara as permissões POSIX de um arquivo local, sem alterá-lo."
    )
    parser.add_argument("arquivo", help="caminho de um arquivo que você administra")
    parser.add_argument(
        "--esperado", default="600",
        help="modo POSIX esperado em octal, sem prefixo (padrão: 600)",
    )
    args = parser.parse_args()

    if len(args.esperado) != 3 or any(c not in "01234567" for c in args.esperado):
        parser.error("--esperado deve conter exatamente três dígitos octais, como 600")

    try:
        info = os.lstat(args.arquivo)
    except OSError as exc:
        print(f"Não foi possível consultar o caminho: {exc}", file=sys.stderr)
        return 2

    if stat.S_ISLNK(info.st_mode):
        print("REVISÃO INCONCLUSIVA: links simbólicos não são aceitos.")
        return 2
    if not stat.S_ISREG(info.st_mode):
        print("REVISÃO INCONCLUSIVA: o caminho não é um arquivo regular.")
        return 2

    atual = stat.S_IMODE(info.st_mode)
    esperado = int(args.esperado, 8)
    print(f"Modo atual: {atual:04o}; modo esperado: {esperado:04o}")
    if atual == esperado:
        print("OK: o modo corresponde ao valor informado.")
        return 0
    print("REVISAR: confirme a política aplicável com o responsável pelo sistema.")
    return 1


if __name__ == "__main__":
    raise SystemExit(main())
```

Teste em um arquivo fictício criado por você:

```bash
umask 077
printf 'dado fictício\n' > /tmp/arquivo-teste-permissoes.txt
python3 revisar_modo.py /tmp/arquivo-teste-permissoes.txt --esperado 600
rm /tmp/arquivo-teste-permissoes.txt
```

Salve o código como `revisar_modo.py` para executar o exemplo, ou adapte-o em um ambiente de testes. O exemplo não usa rede, não tenta elevar privilégios e não corrige automaticamente divergências.

## Checklist

- [ ] Confirme que o arquivo pertence ao escopo que você administra e que a revisão foi autorizada.
- [ ] Consulte a política local para determinar o modo esperado; `600` é apenas um exemplo, não uma regra universal.
- [ ] Execute em uma cópia fictícia ou em um arquivo de teste antes de avaliar dados operacionais.
- [ ] Investigue divergências com o proprietário do sistema antes de qualquer alteração.
- [ ] Registre somente o caminho e o resultado necessários; não copie conteúdo sensível para relatórios.
- [ ] Se for necessária uma correção, use o processo de mudança aprovado, com backup quando aplicável, e valide depois.

## Limitações éticas e técnicas

Use somente arquivos locais sob sua administração ou com autorização explícita. A saída não prova que o conteúdo esteja protegido contra processos executados pela mesma conta, cópias, backups, ACLs, permissões do diretório pai ou controles específicos do sistema operacional. O modo POSIX pode não representar toda a política de acesso em Windows, sistemas de arquivos de rede ou ambientes com ACLs. A consulta é uma fotografia momentânea e não impede mudanças concorrentes. O script é deliberadamente somente leitura: não corrige permissões nem inspeciona arquivos em massa.
