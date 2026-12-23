# Dia 094 — Revisão local de `umask` em scripts de backup sensíveis

## Objetivo

O `umask` limita as permissões padrão de arquivos e diretórios criados por um processo. Em scripts que geram backups sensíveis, uma máscara fraca ou ausente pode deixar cópias acessíveis a outros usuários locais. Esta revisão estática sinaliza diretivas `umask` explícitas mais permissivas que `077` e sua ausência em um arquivo local. Ela não executa o script nem altera arquivos.

## Exemplo seguro em Python

Salve como `revisar_umask_backup.py` e use apenas em um script local que você administra ou está autorizado a revisar. O programa informa somente números de linha e nunca imprime o conteúdo:

```python
#!/usr/bin/env python3
import re
import sys
from pathlib import Path

PADRAO = re.compile(r"^\s*umask\s+(['\"]?)([0-7]{3,4})\1(?:\s|$)")


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} SCRIPT_LOCAL", file=sys.stderr)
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

    diretivas = []
    for numero, linha in enumerate(linhas, start=1):
        correspondencia = PADRAO.match(linha)
        if correspondencia:
            valor = correspondencia.group(2)[-3:]
            diretivas.append((numero, int(valor, 8)))

    sinalizadas = [(numero, valor) for numero, valor in diretivas if (valor & 0o077) != 0o077]
    if not diretivas:
        print("REVISAR: nenhuma diretiva umask literal simples foi encontrada")
        return 1

    if sinalizadas:
        for numero, valor in sinalizadas:
            print(f"REVISAR linha={numero} umask={valor:03o}")
        print("Ajuste somente após revisão humana e validação no ambiente pretendido.")
        return 1

    print("DIRETIVAS_UMASK_LITERAL_COM_GRUPO_E_OUTROS_RESTRITOS")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### Teste local com dados fictícios

Em uma pasta temporária sua, crie um arquivo fictício contendo `umask 077`; o programa deve retornar 0. Teste também `umask 027`, que deve retornar 1 e indicar apenas a linha e o valor, e um arquivo sem diretiva literal, que deve retornar 1 com aviso de revisão. Um caminho inválido deve retornar 2. Confirme que nenhuma linha de conteúdo é impressa e que o arquivo não é alterado. Apague os dados temporários ao terminar.

## Limitações éticas e técnicas

Use a ferramenta somente em arquivos que você administra ou tem autorização explícita para revisar. Uma máscara adequada depende da política e do fluxo de trabalho: `077` restringe permissões de grupo e outros em criações afetadas, mas não corrige arquivos existentes, ACLs, cópias posteriores, permissões do diretório pai, configurações do processo nem destinos remotos. A análise reconhece somente diretivas literais simples; não interpreta variáveis, condicionais, outras formas de sintaxe, comandos incluídos ou o comportamento do shell. Um resultado sem sinalizações não prova proteção efetiva. Não execute o script analisado, não altere permissões automaticamente e não publique caminhos internos ou conteúdo sensível.

## Checklist

- [ ] Confirme propriedade ou autorização explícita para revisar o arquivo local.
- [ ] Teste somente com scripts fictícios em pasta temporária própria.
- [ ] Confirme os códigos de saída 0, 1 e 2 e que o analisador não executa nem modifica arquivos.
- [ ] Verifique que a saída contém apenas números de linha e valores de `umask`, nunca o conteúdo do script.
- [ ] Revise manualmente sintaxe, fluxo, permissões de diretório, ACLs e política operacional.
- [ ] Não use privilégios elevados nem exponha caminhos ou dados sensíveis.
- [ ] Revise o diff e publique somente esta lição e sua entrada no índice.
