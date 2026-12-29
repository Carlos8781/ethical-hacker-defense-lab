# Dia 100 — Validação local de integridade de evidências de incidente

## Objetivo

Uma cópia de trabalho de evidências pode ser alterada acidentalmente durante triagem ou transferência. Um manifesto de hashes SHA-256 permite comparar arquivos locais com valores registrados anteriormente e apontar divergências. O exemplo abaixo lê um manifesto JSON e arquivos no mesmo diretório, sem rede, sem escrever nesses arquivos e sem coletar conteúdo para a saída. Um hash só é útil para comparação com um valor registrado por um processo confiável; calculá-lo depois de uma alteração não comprova a integridade histórica.

## Exemplo seguro em Python

Salve como `verificar_evidencias.py`. O manifesto esperado é `{"files":[{"name":"nota.txt","sha256":"<64 dígitos hexadecimais>"}]}`. Use apenas uma pasta de laboratório com dados fictícios ou evidências cuja revisão você esteja autorizado a realizar. O script limita o tamanho do manifesto a 64 KiB, cada arquivo a 10 MiB e o total a 100 entradas.

```python
#!/usr/bin/env python3
"""Compara hashes de arquivos locais; não faz conexões nem altera entradas."""
import hashlib
import json
import re
import sys
from pathlib import Path

MAX_MANIFEST = 64 * 1024
MAX_FILE = 10 * 1024 * 1024
MAX_TOTAL = 100
SHA256_RE = re.compile(r"[0-9a-fA-F]{64}\Z")


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} MANIFESTO.json", file=sys.stderr)
        return 2

    manifest_path = Path(sys.argv[1]).expanduser()
    try:
        if manifest_path.is_symlink() or not manifest_path.is_file():
            raise ValueError
        if manifest_path.stat().st_size > MAX_MANIFEST:
            raise ValueError
        raw = manifest_path.read_bytes()
        if len(raw) > MAX_MANIFEST:
            raise ValueError
        manifest = json.loads(raw)
    except (OSError, ValueError, json.JSONDecodeError):
        print("ERRO: manifesto local inválido, indisponível ou acima do limite", file=sys.stderr)
        return 2

    if not isinstance(manifest, dict) or set(manifest) != {"files"}:
        print("ERRO: esperado somente o campo files", file=sys.stderr)
        return 2
    entries = manifest["files"]
    if not isinstance(entries, list) or not entries or len(entries) > MAX_TOTAL:
        print("ERRO: files deve conter de 1 a 100 entradas", file=sys.stderr)
        return 2

    base = manifest_path.parent.resolve()
    seen = set()
    results = []
    for entry in entries:
        if not isinstance(entry, dict) or set(entry) != {"name", "sha256"}:
            print("ERRO: formato de entrada inválido", file=sys.stderr)
            return 2
        name, expected = entry["name"], entry["sha256"]
        # Aceita somente nomes simples, sem caminho, traversal ou link simbólico.
        if (not isinstance(name, str) or name in ("", ".", "..")
                or Path(name).name != name or "/" in name or "\\" in name
                or name in seen or not isinstance(expected, str)
                or not SHA256_RE.fullmatch(expected)):
            print("ERRO: nome duplicado/inseguro ou SHA-256 inválido", file=sys.stderr)
            return 2
        seen.add(name)
        target = base / name
        try:
            if target.is_symlink() or not target.is_file():
                raise ValueError
            if target.stat().st_size > MAX_FILE:
                raise ValueError
            digest = hashlib.sha256()
            total = 0
            with target.open("rb") as source:
                for chunk in iter(lambda: source.read(64 * 1024), b""):
                    total += len(chunk)
                    if total > MAX_FILE:
                        raise ValueError
                    digest.update(chunk)
        except (OSError, ValueError):
            results.append(False)
            continue
        results.append(digest.hexdigest().lower() == expected.lower())

    for index, matches in enumerate(results, start=1):
        print(f"Entrada {index}: {'OK' if matches else 'DIVERGENTE ou indisponível'}")
    return 0 if all(results) else 1


if __name__ == "__main__":
    raise SystemExit(main())
```

### Teste em laboratório local

Em uma pasta temporária, crie um arquivo fictício `nota.txt` com conteúdo conhecido e um manifesto contendo seu SHA-256 calculado localmente. O retorno deve ser `0` e a saída deve mostrar `OK`. Altere o conteúdo e repita: o retorno deve ser `1`, sem imprimir o conteúdo nem o hash observado. Teste também nome duplicado, `../fora.txt`, caminho absoluto, digest malformado, arquivo inexistente, manifesto inválido, link simbólico e arquivo acima do limite; entradas malformadas devem retornar `2`, enquanto arquivo ausente/inacessível ou divergente deve produzir estado não-OK e retorno `1`. Confirme que os arquivos de entrada permanecem inalterados pelo script e remova a pasta temporária ao terminar. Não use dados reais para publicar exemplos ou resultados.

## Limitações éticas e técnicas

Use exclusivamente cópias locais sob sua responsabilidade ou autorização explícita; preserve os originais conforme o procedimento formal de resposta a incidentes. O programa não acessa rede, não altera arquivos, não extrai metadados e não cria cadeia de custódia. Ele compara bytes com hashes fornecidos, mas não verifica quem criou o manifesto, quando foi criado, nem se o hash foi obtido antes de uma possível adulteração. Para evidência formal, siga políticas legais e organizacionais, registre custódia em sistema aprovado e valide manifesto por canal confiável. Limites de tamanho e nomes simples reduzem riscos, mas não substituem isolamento de laboratório nem revisão especializada. Nunca inclua dados pessoais, conteúdo de evidências, caminhos sensíveis ou segredos no repositório.

## Checklist

- [ ] Confirme autorização e trabalhe sobre cópias fictícias ou sanitizadas em diretório de laboratório.
- [ ] Registre os hashes de referência por procedimento confiável e anterior à comparação.
- [ ] Teste correspondência válida, divergência, arquivo ausente, digest inválido e tentativa de traversal.
- [ ] Verifique que o script é somente leitura, não acessa a rede e não imprime dados ou hashes.
- [ ] Trate divergências como sinal para revisão humana; não conclua adulteração apenas pelo resultado.
- [ ] Preserve cadeia de custódia e regras aplicáveis quando houver evidência real.
- [ ] Não publique arquivos, nomes sensíveis, evidências, dados pessoais ou segredos.
