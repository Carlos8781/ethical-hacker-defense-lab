# Dia 074 — Revisão local de arquivos TAR antes da restauração

## Objetivo

Antes de restaurar um backup TAR, faça uma inspeção estática dos metadados para identificar caminhos absolutos ou com `..`, links e tipos especiais, além de limites excessivos de quantidade de itens ou tamanho declarado. Essa triagem pode evitar gravações fora do destino pretendido e ajudar a detectar arquivos inesperados antes de qualquer extração.

## Exemplo seguro em Python

O script abaixo abre somente um arquivo TAR local que você administra. Ele lista apenas um resumo, não imprime nomes de membros, não extrai conteúdo, não altera o arquivo e não acessa a rede. Os limites de quantidade e tamanho são exemplos conservadores que devem ser adaptados à política e ao tamanho normal dos seus backups.

```python
#!/usr/bin/env python3
import argparse
import sys
import tarfile
from pathlib import Path, PurePosixPath

MAX_ITENS = 10_000
MAX_TAMANHO_DECLARADO = 2 * 1024**3  # 2 GiB


def revisar(arquivo: Path) -> tuple[int, list[str]]:
    problemas: list[str] = []
    total = 0
    try:
        with tarfile.open(arquivo, mode="r:*") as tar:
            for quantidade, membro in enumerate(tar, start=1):
                if quantidade > MAX_ITENS:
                    problemas.append("quantidade de itens acima do limite")
                    break

                nome = membro.name
                caminho = PurePosixPath(nome)
                if (
                    not nome
                    or "\\" in nome
                    or caminho.is_absolute()
                    or ".." in caminho.parts
                ):
                    problemas.append("caminho de membro suspeito")

                if not (membro.isfile() or membro.isdir()):
                    problemas.append("link ou tipo especial encontrado")

                if membro.size < 0:
                    problemas.append("tamanho declarado inválido")
                else:
                    total += membro.size
                    if total > MAX_TAMANHO_DECLARADO:
                        problemas.append("tamanho declarado total acima do limite")
                        break
    except (OSError, tarfile.TarError, EOFError) as exc:
        raise ValueError("arquivo TAR ilegível ou inválido") from exc

    # Elimina mensagens repetidas sem revelar nomes de arquivos.
    return total, list(dict.fromkeys(problemas))


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Inspeciona metadados de um TAR local sem extrair arquivos."
    )
    parser.add_argument("arquivo", type=Path, help="arquivo TAR sob sua administração")
    args = parser.parse_args()

    try:
        total, problemas = revisar(args.arquivo)
    except ValueError as exc:
        print(f"REVISAR: {exc}", file=sys.stderr)
        return 2

    if problemas:
        for problema in problemas:
            print(f"REVISAR: {problema}")
        return 1

    print(f"OK: metadados revisados; tamanho declarado total: {total} bytes")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Teste primeiro com arquivos TAR sintéticos em um diretório temporário. O comando abaixo apenas lê o arquivo informado:

```bash
python3 revisar_tar.py /caminho/para/backup-local.tar
```

Para criar amostras, use um script de teste local com nomes fictícios como `relatorios/resumo.txt` e, em outro arquivo separado, `../fora.txt`. O primeiro deve ser aceito se estiver nos limites; o segundo deve produzir `REVISAR`. Não inclua dados reais ou sensíveis nas amostras compartilhadas.

## Checklist

- [ ] Confirme que o arquivo foi obtido de uma origem autorizada e é um backup que você administra.
- [ ] Execute a inspeção em uma cópia local ou amostra sintética, sem privilégios elevados.
- [ ] Investigue qualquer caminho absoluto, componente `..`, link ou tipo especial antes de restaurar.
- [ ] Confirme que quantidade de itens e tamanho declarado estão dentro da política do ambiente.
- [ ] Use ferramenta de restauração confiável, atualizada e configurada para impedir escrita fora do destino.
- [ ] Faça restauração de teste em diretório isolado e validado, nunca diretamente sobre dados de produção sem o processo aprovado.
- [ ] Registre somente o resumo necessário; não publique nomes internos, conteúdo, metadados sensíveis ou segredos.

## Limitações éticas e técnicas

Use o exemplo somente em arquivos locais que você possui ou tem autorização explícita para revisar. Ele lê metadados, mas não valida o conteúdo dos arquivos, a origem ou autenticidade do backup, assinaturas, ACLs, permissões completas, colisões de nomes, arquivos esparsos, dados compactados em formatos aninhados ou vulnerabilidades da ferramenta de restauração. Tamanho declarado no cabeçalho não garante o uso real de disco nem a segurança de um extrator. A biblioteca Python e ferramentas de restauração devem estar atualizadas. Os limites fixos podem sinalizar incorretamente backups legítimos grandes; ajuste-os de modo controlado e documentado. Este script não extrai, corrige nem autoriza a restauração, e não substitui uma revisão manual ou testes de recuperação isolados.
