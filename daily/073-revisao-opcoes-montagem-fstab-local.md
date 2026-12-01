# Dia 073 — Revisão local de opções de montagem em `fstab`

## Objetivo

Opções como `nodev` e `nosuid` reduzem riscos em pontos de montagem temporários, pois evitam interpretar dispositivos especiais e ignoram bits set-user-ID/set-group-ID nesses sistemas de arquivos. Uma revisão periódica pode comparar as opções declaradas em um arquivo `fstab` sob sua administração com a política local. A decisão sobre `noexec` depende do uso previsto: aplicá-la indiscriminadamente pode interromper fluxos legítimos.

## Exemplo seguro em Python

O validador abaixo lê somente o arquivo local passado como argumento. Para `/tmp`, `/var/tmp` e `/dev/shm`, verifica a presença de `nodev` e `nosuid`; não exige `noexec`, apenas recomenda avaliar essa opção conforme compatibilidade e política. Não executa comandos privilegiados, não consulta o estado ativo do sistema, não altera arquivos e não acessa a rede.

```python
#!/usr/bin/env python3
import argparse
import sys
from pathlib import Path

ALVOS = {"/tmp", "/var/tmp", "/dev/shm"}
OBRIGATORIAS = {"nodev", "nosuid"}


def revisar(caminho: Path) -> tuple[list[str], list[str]]:
    encontrados: dict[str, set[str]] = {}
    erros: list[str] = []
    for numero, linha in enumerate(caminho.read_text(encoding="utf-8").splitlines(), 1):
        conteudo = linha.split("#", 1)[0].strip()
        if not conteudo:
            continue
        campos = conteudo.split()
        if len(campos) < 4:
            erros.append(f"linha {numero}: formato incompleto; revisar manualmente")
            continue
        ponto = campos[1]
        if ponto in ALVOS:
            if ponto in encontrados:
                erros.append(f"linha {numero}: entrada duplicada para {ponto}")
                continue
            encontrados[ponto] = set(campos[3].split(","))

    achados: list[str] = []
    for ponto in sorted(ALVOS):
        if ponto not in encontrados:
            achados.append(f"REVISAR {ponto}: não há entrada correspondente no arquivo")
            continue
        faltantes = OBRIGATORIAS - encontrados[ponto]
        if faltantes:
            achados.append(
                f"REVISAR {ponto}: opções ausentes: {', '.join(sorted(faltantes))}"
            )
        else:
            achados.append(f"OK {ponto}: nodev e nosuid declaradas")
        if "noexec" not in encontrados[ponto]:
            achados.append(
                f"AVALIAR {ponto}: noexec não declarada; confira compatibilidade e política"
            )
    return achados, erros


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Revisa opções declaradas em um fstab local, sem alterar o sistema."
    )
    parser.add_argument("arquivo", help="caminho de um fstab que você administra")
    args = parser.parse_args()
    try:
        achados, erros = revisar(Path(args.arquivo))
    except (OSError, UnicodeError) as exc:
        print(f"Não foi possível ler o arquivo: {exc}", file=sys.stderr)
        return 2
    for item in achados:
        print(item)
    for erro in erros:
        print(f"REVISAR: {erro}")
    return 2 if erros else (1 if any(item.startswith("REVISAR") for item in achados) else 0)


if __name__ == "__main__":
    raise SystemExit(main())
```

Teste com uma amostra fictícia criada em diretório temporário. Ao executar o validador contra essa amostra, o código de saída 1 é esperado, pois a entrada sintética de `/var/tmp` omite `nosuid`:

```bash
python3 revisar_fstab.py /tmp/fstab-ficticio
```

Conteúdo sintético sugerido para `/tmp/fstab-ficticio`:

```text
# Exemplo de laboratório — não é uma configuração operacional
UUID=exemplo-a /tmp     ext4 defaults,nodev,nosuid,noexec 0 2
UUID=exemplo-b /var/tmp ext4 defaults,nodev              0 2
UUID=exemplo-c /dev/shm tmpfs defaults,nodev,nosuid      0 0
```

Salve o código como `revisar_fstab.py` e o conteúdo de demonstração em `/tmp/fstab-ficticio` antes de executar. O exemplo não deve ser aplicado como configuração: valores `UUID=exemplo-*` são fictícios.

## Checklist

- [ ] Confirme que o arquivo revisado pertence a um sistema que você administra e que a análise foi autorizada.
- [ ] Use primeiro uma cópia sanitizada ou a amostra fictícia; não publique UUIDs, nomes internos ou caminhos operacionais.
- [ ] Compare as opções com o padrão aprovado para cada ponto de montagem.
- [ ] Avalie `noexec` com os responsáveis pelos aplicativos; não presuma que seja compatível.
- [ ] Investigue entradas ausentes, duplicadas ou malformadas manualmente antes de concluir.
- [ ] Não altere `fstab`, não remonte volumes e não use privilégios elevados com este exemplo.
- [ ] Registre apenas os achados necessários e encaminhe divergências pelo processo de mudança autorizado.

## Limitações éticas e técnicas

Use somente arquivos de configuração de sistemas sob sua administração ou com autorização explícita. Este validador analisa as opções declaradas no arquivo informado, não o estado efetivo das montagens; diferenças podem existir por alterações posteriores, configuração de inicialização, unidades do sistema, opções padrão ou particularidades da distribuição. A análise simplificada divide campos por espaços e não decodifica escapes de espaços no formato `fstab`; entradas com escapes devem ser revisadas manualmente. Opções recomendadas dependem da função do volume e podem afetar aplicações. O programa é somente leitura, não avalia ACLs, dispositivos, conteúdo dos volumes nem substitui uma revisão de hardening ou um teste controlado. Nunca use a saída como autorização para modificar um sistema de produção.
