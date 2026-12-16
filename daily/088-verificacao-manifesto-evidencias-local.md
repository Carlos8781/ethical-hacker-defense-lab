# Dia 088 — Verificação local de manifesto de evidências

## Objetivo

Durante uma revisão autorizada, um manifesto SHA-256 pode ajudar a identificar se arquivos locais de evidência mudaram desde a criação do manifesto. Este exemplo apenas lê um manifesto JSON e arquivos dentro de uma pasta escolhida. Ele não percorre diretórios automaticamente, não acessa a rede e não altera os arquivos verificados.

O manifesto deve ser criado por um processo confiável e armazenado separadamente dos arquivos que descreve. Se alguém puder alterar tanto os arquivos quanto o manifesto, os hashes não provam autenticidade. Preserve também registros de custódia e proteja cópias de referência conforme a política da organização.

## Exemplo seguro em Python

Salve como `verificar_manifesto.py`. O JSON contém um objeto `files`, com caminhos relativos e hashes SHA-256 em hexadecimal. O programa rejeita caminhos absolutos, caminhos que escapam da pasta selecionada e links simbólicos. A saída contém somente os nomes relativos e o estado de cada arquivo.

```python
#!/usr/bin/env python3
import hashlib
import json
import re
import sys
from pathlib import Path

HASH = re.compile(r"^[0-9a-fA-F]{64}$")


def sha256(caminho: Path) -> str:
    digest = hashlib.sha256()
    with caminho.open("rb") as arquivo:
        for bloco in iter(lambda: arquivo.read(1024 * 1024), b""):
            digest.update(bloco)
    return digest.hexdigest()


def main() -> int:
    if len(sys.argv) != 3:
        print(f"Uso: {Path(sys.argv[0]).name} PASTA MANIFESTO.json", file=sys.stderr)
        return 2

    raiz = Path(sys.argv[1]).resolve()
    manifesto = Path(sys.argv[2])
    if not raiz.is_dir():
        print("ERRO: a pasta indicada não existe", file=sys.stderr)
        return 2

    try:
        dados = json.loads(manifesto.read_text(encoding="utf-8"))
    except (OSError, UnicodeError, json.JSONDecodeError):
        print("ERRO: não foi possível ler um manifesto JSON válido", file=sys.stderr)
        return 2

    arquivos = dados.get("files") if isinstance(dados, dict) else None
    if not isinstance(arquivos, dict) or not arquivos:
        print("ERRO: 'files' deve ser um objeto JSON não vazio", file=sys.stderr)
        return 2

    resultado = 0
    for nome, hash_esperado in sorted(arquivos.items()):
        relativo = Path(nome) if isinstance(nome, str) else Path(".")
        if (not isinstance(nome, str) or relativo.is_absolute()
                or not isinstance(hash_esperado, str) or not HASH.fullmatch(hash_esperado)):
            print(f"INVALIDO: {nome}")
            resultado = 1
            continue

        candidato = raiz / relativo
        componentes = [candidato, *candidato.parents]
        if any(componente.is_symlink() for componente in componentes if componente != raiz):
            print(f"AUSENTE_OU_NAO_REGULAR: {nome}")
            resultado = 1
            continue

        alvo = candidato.resolve()
        try:
            alvo.relative_to(raiz)
        except ValueError:
            print(f"INVALIDO: {nome}")
            resultado = 1
            continue
        if not alvo.is_file():
            print(f"AUSENTE_OU_NAO_REGULAR: {nome}")
            resultado = 1
            continue

        if sha256(alvo).lower() == hash_esperado.lower():
            print(f"OK: {nome}")
        else:
            print(f"DIVERGENTE: {nome}")
            resultado = 1

    return resultado


if __name__ == "__main__":
    raise SystemExit(main())
```

Crie um laboratório descartável com um arquivo fictício, por exemplo `printf 'evento de teste\n' > laboratorio/evento.txt`. Obtenha seu hash localmente com `sha256sum laboratorio/evento.txt` e crie `manifesto.json` com o resultado:

```json
{
  "files": {
    "evento.txt": "COLE_AQUI_64_CARACTERES_HEXADECIMAIS_DO_SHA256"
  }
}
```

Execute `python3 verificar_manifesto.py laboratorio manifesto.json`. Com o hash correto, o programa imprime `OK` e termina com código 0. Altere uma cópia do arquivo para exercitar `DIVERGENTE`; use um hash fictício, pois o hash mostrado não é dado sensível. Caminhos como `../fora.txt` devem resultar em `INVALIDO`. Códigos 1 indicam divergência ou entrada inválida; código 2 indica erro de uso ou leitura.

## Limitações éticas e técnicas

Use somente arquivos locais que você administra ou tem autorização explícita para revisar. Não aponte o exemplo para compartilhamentos, dispositivos ou dados de terceiros sem autorização. Use dados fictícios ou minimizados, nunca credenciais, tokens, chaves privadas, dados pessoais desnecessários ou conteúdo confidencial em exemplos e saídas.

SHA-256 detecta diferenças em relação ao valor fornecido, mas não prova quem criou o manifesto nem quando. Uma pessoa com acesso de escrita pode substituir ambos. Para preservar evidências, siga o procedimento aprovado de cadeia de custódia, controle de acesso, carimbo de tempo e armazenamento de cópias. O script não verifica assinaturas, permissões, metadados, conteúdo malicioso ou a confiabilidade do sistema operacional. Ele também não é uma ferramenta forense certificada. Pare se o escopo ou a autorização não estiverem claros.

## Checklist

- [ ] Confirme autorização, finalidade e pasta local incluída no escopo.
- [ ] Use arquivos fictícios ou minimizados e exclua segredos do manifesto e da saída.
- [ ] Confira a origem e a proteção do manifesto por um canal separado.
- [ ] Teste hash correspondente, hash divergente, arquivo ausente e caminho que tenta sair da pasta.
- [ ] Confirme que o código não faz conexões de rede nem modifica os arquivos verificados.
- [ ] Preserve registros de custódia conforme o procedimento da organização; não trate hash isolado como prova de autenticidade.
- [ ] Revise o diff e publique somente a lição e o link correspondente no índice.
