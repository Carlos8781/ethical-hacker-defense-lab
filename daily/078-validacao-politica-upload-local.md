# Dia 078 — Validação local de política de upload

## Objetivo

Aplicações que aceitam arquivos devem definir limites explícitos de tamanho e tipos permitidos, em vez de confiar em valores implícitos ou em nomes fornecidos por quem envia os arquivos. Este guia apresenta uma verificação offline de um pequeno JSON fictício de configuração. O código não recebe uploads, abre conexões, altera arquivos nem verifica sistemas: apenas valida os campos de uma política local.

## Exemplo seguro em Python

Salve como `validar_politica_upload.py`. A política de exemplo é fictícia. Os tipos aceitos são extensões simples em minúsculas; o validador rejeita diretivas desconhecidas e valores fora de limites definidos pelo próprio exemplo.

```python
#!/usr/bin/env python3
import argparse
import json
import re
from pathlib import Path

CAMPOS = {"max_bytes", "allowed_extensions"}
EXTENSAO = re.compile(r"\.[a-z0-9]{1,10}\Z")
MAX_BYTES_EXEMPLO = 10 * 1024 * 1024


def validar(politica: object) -> list[str]:
    erros = []
    if not isinstance(politica, dict):
        return ["raiz deve ser um objeto JSON"]
    if set(politica) != CAMPOS:
        return ["campos devem ser exatamente max_bytes e allowed_extensions"]

    limite = politica["max_bytes"]
    if isinstance(limite, bool) or not isinstance(limite, int):
        erros.append("max_bytes deve ser um inteiro")
    elif not 1 <= limite <= MAX_BYTES_EXEMPLO:
        erros.append("max_bytes deve estar entre 1 e 10485760")

    extensoes = politica["allowed_extensions"]
    if (not isinstance(extensoes, list) or not extensoes
            or any(not isinstance(item, str) or not EXTENSAO.fullmatch(item)
                   for item in extensoes)):
        erros.append("allowed_extensions deve ser lista não vazia de extensões simples")
    elif len(set(extensoes)) != len(extensoes):
        erros.append("allowed_extensions não deve conter duplicatas")
    return erros


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Valida localmente uma política fictícia de upload em JSON."
    )
    parser.add_argument("arquivo", type=Path, help="arquivo JSON local sob sua administração")
    args = parser.parse_args()
    try:
        politica = json.loads(args.arquivo.read_text(encoding="utf-8"))
    except (OSError, UnicodeError, json.JSONDecodeError):
        print("REVISAR: arquivo inacessível ou JSON inválido")
        return 2

    erros = validar(politica)
    if erros:
        print("REVISAR: política inválida")
        for erro in erros:
            print(f"- {erro}")
        return 1
    print("OK: estrutura e limites da política são válidos")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Crie `politica-teste.json` somente com dados ilustrativos:

```json
{
  "max_bytes": 1048576,
  "allowed_extensions": [".pdf", ".png"]
}
```

Execute sem privilégios elevados:

```bash
python3 validar_politica_upload.py politica-teste.json
```

O exemplo deve retornar `OK`. Em cópia fictícia separada, teste um limite zero, extensão com caminho (por exemplo, `../arquivo`) e uma propriedade adicional; cada caso deve retornar `REVISAR` com código 1. JSON inválido ou arquivo inacessível retorna código 2. Remova os arquivos temporários ao terminar.

## Limitações éticas e técnicas

Use o exemplo somente com configurações locais que você administra ou tem autorização explícita para revisar. O limite de 10 MiB é uma escolha didática, não uma recomendação universal. Uma extensão não comprova o formato real do conteúdo, não impede conteúdo malicioso e não substitui validação segura no servidor, autenticação/autorização, armazenamento isolado, proteção contra abuso ou revisão da arquitetura. O validador não recebe nem inspeciona arquivos. Não teste serviços públicos ou de terceiros, não envie arquivos reais e nunca inclua credenciais, dados pessoais ou segredos na configuração ou no repositório. Um resultado `OK` não autoriza upload nem garante segurança; se o escopo ou a autorização forem incertos, interrompa e consulte o responsável.

## Checklist

- [ ] Confirme autorização para revisar a configuração local.
- [ ] Use apenas JSON fictício e diretório temporário.
- [ ] Defina limites de tamanho adequados ao caso de uso e à capacidade do serviço.
- [ ] Mantenha lista de tipos permitidos mínima, explícita e sem duplicatas.
- [ ] Teste configuração válida, valores inválidos, campos extras e JSON malformado.
- [ ] Não interprete extensão como validação do conteúdo do arquivo.
- [ ] Não faça upload, varredura de rede nem testes contra sistemas de terceiros.
- [ ] Exclua os arquivos de teste e confira a ausência de segredos antes de publicar.
