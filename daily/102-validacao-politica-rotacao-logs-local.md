# Dia 102 — Validação local de política de rotação de logs

## Objetivo

Logs sem rotação podem consumir espaço de armazenamento; retenção curta demais pode prejudicar investigações e requisitos internos. Uma revisão offline de uma política declarativa ajuda a encontrar configurações incompletas antes de aplicá-las. Este exemplo valida um pequeno arquivo JSON local com limites explícitos. Não acessa serviços, não executa comandos de rotação e não modifica arquivos.

## Exemplo seguro em Python

Salve como `validar_rotacao.py`. A entrada usa valores fictícios e deve conter exatamente os campos ilustrados:

```json
{
  "max_size_mb": 100,
  "retained_files": 14,
  "compress": true,
  "create_mode": "0640"
}
```

```python
#!/usr/bin/env python3
"""Valida offline uma política JSON fictícia de rotação de logs."""
import json
import re
import sys
from pathlib import Path

MAX_BYTES = 16 * 1024
EXPECTED_KEYS = {"max_size_mb", "retained_files", "compress", "create_mode"}


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} POLITICA.json", file=sys.stderr)
        return 2

    path = Path(sys.argv[1]).expanduser()
    try:
        if path.is_symlink() or not path.is_file() or path.stat().st_size > MAX_BYTES:
            raise ValueError
        raw = path.read_bytes()
        if len(raw) > MAX_BYTES:
            raise ValueError
        policy = json.loads(raw)
    except (OSError, ValueError, json.JSONDecodeError):
        print("ERRO: arquivo local inválido, inacessível ou acima do limite", file=sys.stderr)
        return 2

    if not isinstance(policy, dict) or set(policy) != EXPECTED_KEYS:
        print("ERRO: esquema inesperado; confira os quatro campos documentados", file=sys.stderr)
        return 2

    issues = []
    size = policy["max_size_mb"]
    if type(size) is not int or not 1 <= size <= 10240:
        issues.append("max_size_mb deve ser inteiro entre 1 e 10240")
    retained = policy["retained_files"]
    if type(retained) is not int or not 1 <= retained <= 365:
        issues.append("retained_files deve ser inteiro entre 1 e 365")
    if type(policy["compress"]) is not bool or policy["compress"] is not True:
        issues.append("compress deve ser true para a política avaliada")
    mode = policy["create_mode"]
    if not isinstance(mode, str) or not re.fullmatch(r"0[0-7]{3}", mode):
        issues.append("create_mode deve ser modo octal de quatro caracteres, como 0640")
    elif int(mode, 8) & 0o007:
        issues.append("create_mode concede acesso ao grupo 'outros'; revisar")

    if issues:
        for issue in issues:
            print(f"REVISAR: {issue}")
        return 1
    print("OK: política local atende às verificações declaradas")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### Teste em laboratório local

Crie um arquivo temporário com o JSON fictício mostrado e execute `python3 validar_rotacao.py politica.json`; espera-se código de saída `0`. Depois altere `create_mode` para `0666` ou defina `compress` como `false`; espera-se código `1` e apenas uma mensagem indicando o aspecto a revisar. JSON inválido, esquema inesperado, arquivo inexistente ou maior que 16 KiB devem resultar em código `2`. Confirme que o utilitário apenas leu a entrada e não a modificou.

## Limitações éticas e técnicas

Use somente exemplos fictícios, uma política local ou configuração que você esteja autorizado a revisar. O script é offline, somente leitura e não executa `logrotate`, shell ou comandos privilegiados. Ele verifica um esquema mínimo inventado para demonstração: não analisa a sintaxe real de `logrotate`, a política efetiva do sistema, permissões de diretórios, espaço disponível, requisitos legais, conteúdo sensível, sincronização, backup ou capacidade de restauração. Os limites e a compressão não são universais; ajuste-os com responsáveis pelo serviço, requisitos de retenção e plano de resposta. Uma validação positiva não prova que logs estão sendo rotacionados ou protegidos. Nunca inclua logs reais, caminhos internos, dados pessoais, tokens ou segredos no exemplo, na saída ou no repositório.

## Checklist

- [ ] Confirme autorização e use uma fixture local fictícia ou política aprovada.
- [ ] Defina tamanho máximo e retenção conforme capacidade, risco e requisitos aplicáveis.
- [ ] Revise compressão, permissões de criação e acesso dos operadores autorizados.
- [ ] Teste política válida, limites fora da faixa, modo permissivo, campos extras e JSON malformado.
- [ ] Confirme os códigos de saída: `0` aprovado, `1` requer revisão, `2` entrada/uso inválido.
- [ ] Verifique que o script não executa comandos, não faz conexões e não altera a amostra.
- [ ] Faça validação operacional somente por procedimento aprovado e com responsáveis pelo sistema.
- [ ] Não publique logs reais, dados pessoais, segredos ou detalhes internos desnecessários.
