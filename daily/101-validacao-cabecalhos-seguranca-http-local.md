# Dia 101 — Validação offline de cabeçalhos de segurança HTTP

## Objetivo

Uma revisão defensiva pode verificar se uma configuração de cabeçalhos inclui controles comuns sem enviar requisições a um servidor. Este exemplo lê um arquivo JSON local previamente preparado com valores fictícios ou copiados de um sistema que você administra e verifica, de modo limitado, HSTS, prevenção de MIME sniffing, política de referência, proteção contra enquadramento e uma política CSP com `frame-ancestors`. Não faz conexões nem altera arquivos.

## Exemplo seguro em Python

Salve como `validar_cabecalhos.py`. O arquivo de entrada deve ser um objeto JSON com pares nome/valor, por exemplo `{"headers":{"Strict-Transport-Security":"max-age=31536000","X-Content-Type-Options":"nosniff","Referrer-Policy":"no-referrer","Content-Security-Policy":"default-src 'self'; frame-ancestors 'none'"}}`. Use somente dados fictícios ou configuração que você tem autorização para revisar.

```python
#!/usr/bin/env python3
"""Validador offline e somente leitura de uma amostra JSON de cabeçalhos."""
import json
import re
import sys
from pathlib import Path

MAX_INPUT = 64 * 1024
HSTS_MAX_AGE = re.compile(r"(?:^|;)\s*max-age\s*=\s*(\d+)\s*(?:;|$)", re.I)


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} CABECALHOS.json", file=sys.stderr)
        return 2

    source = Path(sys.argv[1]).expanduser()
    try:
        if source.is_symlink() or not source.is_file() or source.stat().st_size > MAX_INPUT:
            raise ValueError
        raw = source.read_bytes()
        if len(raw) > MAX_INPUT:
            raise ValueError
        data = json.loads(raw)
    except (OSError, ValueError, json.JSONDecodeError):
        print("ERRO: arquivo local JSON inválido, indisponível ou acima do limite", file=sys.stderr)
        return 2

    if not isinstance(data, dict) or set(data) != {"headers"} or not isinstance(data["headers"], dict):
        print("ERRO: esperado um objeto contendo somente headers", file=sys.stderr)
        return 2

    headers = {}
    for name, value in data["headers"].items():
        if (not isinstance(name, str) or not isinstance(value, str)
                or not name or "\r" in name or "\n" in name
                or "\r" in value or "\n" in value):
            print("ERRO: nome ou valor de cabeçalho inválido", file=sys.stderr)
            return 2
        key = name.strip().lower()
        if not key or key in headers:
            print("ERRO: nome de cabeçalho vazio ou duplicado", file=sys.stderr)
            return 2
        headers[key] = value.strip()

    issues = []
    hsts = headers.get("strict-transport-security", "")
    match = HSTS_MAX_AGE.search(hsts)
    if not match or int(match.group(1)) < 15_552_000:
        issues.append("Strict-Transport-Security: max-age ausente ou inferior a 180 dias")
    if headers.get("x-content-type-options", "").lower() != "nosniff":
        issues.append("X-Content-Type-Options: valor nosniff ausente")
    if headers.get("referrer-policy", "").lower() not in {
        "no-referrer", "same-origin", "strict-origin", "strict-origin-when-cross-origin"
    }:
        issues.append("Referrer-Policy: valor restritivo recomendado ausente")

    csp = headers.get("content-security-policy", "")
    if not re.search(r"(?:^|;)\s*frame-ancestors\s+[^;]+", csp, re.I):
        issues.append("Content-Security-Policy: diretiva frame-ancestors ausente")
    xfo = headers.get("x-frame-options", "").upper()
    if not re.search(r"(?:^|;)\s*frame-ancestors\s+[^;]+", csp, re.I) and xfo not in {"DENY", "SAMEORIGIN"}:
        issues.append("Proteção contra enquadramento ausente (CSP ou X-Frame-Options)")

    if issues:
        for issue in issues:
            print(f"REVISAR: {issue}")
        return 1
    print("OK: controles avaliados presentes na amostra local")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### Teste em laboratório local

Crie temporariamente um JSON fictício com os cabeçalhos do exemplo e execute `python3 validar_cabecalhos.py amostra.json`: o retorno esperado é `0`. Remova da cópia local um dos cabeçalhos ou reduza o `max-age` e repita: o retorno deve ser `1`, exibindo somente os controles a revisar. Experimente também JSON inválido, nome duplicado com diferença de maiúsculas/minúsculas, valor com quebra de linha e arquivo acima de 64 KiB: entradas inválidas devem retornar `2`. Confirme que o arquivo de entrada não foi modificado. Não registre ou publique cabeçalhos reais que contenham dados internos.

## Limitações éticas e técnicas

Use apenas uma amostra local, dados fictícios ou configuração de um sistema sob sua administração/autorização. O código não acessa alvos, não envia requisições, não explora vulnerabilidades e não altera a configuração. É uma checagem parcial: não interpreta todas as diretivas CSP, não confirma que o servidor realmente entrega esses valores, não avalia a aplicação em navegador nem substitui testes autorizados e revisão especializada. HSTS só se aplica corretamente em contextos HTTPS; adequação de `max-age`, CSP e política de referência depende da aplicação e do risco. A ausência detectada é um convite à revisão, não prova de vulnerabilidade. Nunca inclua tokens, cookies, nomes internos, endereços ou outros segredos nos exemplos ou na saída.

## Checklist

- [ ] Confirme autorização; use fixture fictícia ou configuração local aprovada.
- [ ] Verifique HSTS com `max-age` adequado e adequado ao ambiente HTTPS.
- [ ] Revise `X-Content-Type-Options`, `Referrer-Policy` e proteção contra enquadramento via CSP/X-Frame-Options.
- [ ] Avalie a CSP completa conforme os recursos legítimos da aplicação; não copie uma política genérica sem análise.
- [ ] Teste caminhos OK, controle ausente, valor insuficiente e entrada malformada.
- [ ] Confirme que o script é somente leitura, offline e não revela valores dos cabeçalhos.
- [ ] Valide a configuração efetivamente servida por processo aprovado, sem sondar sistemas de terceiros.
- [ ] Não publique cabeçalhos reais, cookies, tokens, dados pessoais ou segredos.
