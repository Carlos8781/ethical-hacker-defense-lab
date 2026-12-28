# Dia 099 — Validação local de política CORS declarativa

## Objetivo

Uma política CORS excessivamente permissiva pode permitir que páginas de outras origens leiam respostas de um serviço no contexto do navegador. Este exemplo valida um pequeno arquivo JSON declarativo com origens explicitamente aprovadas. Ele não consulta endpoints, não faz requisições, não altera configurações e não prova que a aplicação realmente aplica essa política.

## Exemplo seguro em Python

Salve como `validar_cors.py`. O formato esperado é `{"allowed_origins": ["https://app.example.test"]}`. Use apenas um arquivo de política fictício ou um arquivo local que você esteja autorizado a revisar; não use dados de produção nem inclua segredos.

```python
#!/usr/bin/env python3
"""Valida uma lista declarativa de origens CORS; sem rede e somente leitura."""
import json
import sys
from pathlib import Path
from urllib.parse import urlsplit

MAX_BYTES = 16 * 1024
MAX_ORIGINS = 50


def valid_origin(value: object) -> bool:
    if not isinstance(value, str) or not value or value == "*":
        return False
    if value != value.strip() or any(ch in value for ch in "\r\n\t"):
        return False
    try:
        parsed = urlsplit(value)
        # Exige origem HTTPS, hostname e nenhum caminho, query, fragmento ou credencial.
        return (
            parsed.scheme == "https"
            and bool(parsed.hostname)
            and parsed.username is None
            and parsed.password is None
            and parsed.path == ""
            and parsed.query == ""
            and parsed.fragment == ""
            and parsed.port != 0
        )
    except ValueError:
        return False


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} ARQUIVO_JSON", file=sys.stderr)
        return 2

    path = Path(sys.argv[1]).expanduser()
    try:
        # Evita seguir link simbólico e recusa arquivos excessivamente grandes.
        if path.is_symlink() or not path.is_file() or path.stat().st_size > MAX_BYTES:
            raise ValueError
        raw = path.read_bytes()
        if len(raw) > MAX_BYTES:
            raise ValueError
        data = json.loads(raw)
    except (OSError, ValueError, json.JSONDecodeError):
        print("ERRO: arquivo JSON local inválido, indisponível ou fora do limite", file=sys.stderr)
        return 2

    if not isinstance(data, dict) or set(data) != {"allowed_origins"}:
        print("ERRO: esperado somente o campo allowed_origins", file=sys.stderr)
        return 2
    origins = data["allowed_origins"]
    if not isinstance(origins, list) or not origins or len(origins) > MAX_ORIGINS:
        print("ERRO: allowed_origins deve conter de 1 a 50 origens", file=sys.stderr)
        return 2

    invalid = [not valid_origin(origin) for origin in origins]
    if any(invalid) or len(set(origins)) != len(origins):
        print("REVISAR: origem inválida, curinga, ou duplicada", file=sys.stderr)
        return 1

    print(f"OK: {len(origins)} origem(ns) HTTPS explícita(s); nenhuma foi consultada")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### Teste em laboratório local

Crie em uma pasta temporária sua um JSON fictício com `{"allowed_origins":["https://app.example.test"]}`; o script deve retornar 0. Teste também `*`, uma origem `http://`, uma entrada com caminho como `https://app.example.test/admin`, uma lista vazia, um campo extra, JSON malformado, arquivo inexistente e link simbólico; devem ser rejeitados (retorno 1 para política inválida e 2 para entrada/formato inválido). Confirme que o arquivo não foi alterado e remova os dados temporários. Não use o exemplo para testar um domínio real.

## Limitações éticas e técnicas

Use apenas políticas locais que você possui ou tem autorização explícita para revisar. O script é uma verificação estática de formato e não estabelece conexão de rede, não testa um navegador, não explora um serviço e não muda permissões ou configurações. A análise pressupõe que cada item deve ser uma origem HTTPS exata; ambientes que legitimamente usem portas, ambientes locais HTTP ou regras mais complexas precisam de uma política revisada e documentada, não de uma flexibilização improvisada. CORS não substitui autenticação, autorização, CSRF ou controles do servidor. O resultado não comprova que a aplicação consome esse arquivo, nem que cabeçalhos, credenciais, métodos ou caches estejam corretos. A validação de hostname é sintática e não verifica DNS, propriedade de domínio ou autorização. Não publique arquivos reais de configuração, tokens, cookies ou dados de usuários.

## Checklist

- [ ] Confirme autorização e use uma cópia local fictícia ou sanitizada da política.
- [ ] Verifique que o script não faz conexões nem altera arquivos.
- [ ] Teste origem HTTPS explícita válida, curinga, HTTP, caminho, lista vazia e JSON malformado.
- [ ] Trate rejeições como necessidade de revisão humana, não como prova de vulnerabilidade.
- [ ] Confirme a política efetivamente aplicada no serviço por processo de revisão autorizado e documentado.
- [ ] Não inclua domínios reais, segredos ou dados de produção no guia, nos testes ou no relatório.
