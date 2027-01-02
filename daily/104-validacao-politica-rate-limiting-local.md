# Dia 104 — Validação local de política de limitação de requisições

## Objetivo

Sem limites declarados, uma aplicação pode aceitar requisições em volume muito acima do esperado para aquele endpoint, dificultando o atendimento legítimo e a investigação posterior. Revisar offline uma política declarativa ajuda a encontrar campos ausentes, valores incoerentes ou exceções amplas demais antes de aplicá-la. Este exemplo valida um pequeno arquivo JSON local com janela, teto de requisições, rajada e ação ao exceder o limite. Não envia requisições, não testa endpoints, não gera carga e não altera nenhuma configuração.

## Exemplo seguro em Python

Salve como `validar_rate_limiting.py`. A entrada usa valores fictícios e deve conter exatamente os campos ilustrados:

```json
{
  "enabled": true,
  "window_seconds": 60,
  "max_requests_per_window": 300,
  "burst_limit": 60,
  "action_on_limit": "reject_with_retry_after",
  "apply_to_login": true,
  "exempt_wildcard": false
}
```

```python
#!/usr/bin/env python3
"""Valida offline uma política JSON fictícia de limitação de requisições."""
import json
import sys
from pathlib import Path

MAX_BYTES = 16 * 1024
EXPECTED_KEYS = {
    "enabled",
    "window_seconds",
    "max_requests_per_window",
    "burst_limit",
    "action_on_limit",
    "apply_to_login",
    "exempt_wildcard",
}
ALLOWED_ACTIONS = {"reject_with_retry_after", "reject"}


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
        print("ERRO: esquema inesperado; confira os sete campos documentados", file=sys.stderr)
        return 2

    issues = []

    if type(policy["enabled"]) is not bool:
        issues.append("enabled deve ser booleano")
    elif policy["enabled"] is not True:
        issues.append("enabled deve ser true para a política avaliada")

    window = policy["window_seconds"]
    window_ok = type(window) is int and 1 <= window <= 3600
    if not window_ok:
        issues.append("window_seconds deve ser inteiro entre 1 e 3600")

    max_requests = policy["max_requests_per_window"]
    max_ok = type(max_requests) is int and 1 <= max_requests <= 100000
    if not max_ok:
        issues.append("max_requests_per_window deve ser inteiro entre 1 e 100000")

    burst = policy["burst_limit"]
    burst_ok = type(burst) is int and 0 <= burst <= 100000
    if not burst_ok:
        issues.append("burst_limit deve ser inteiro entre 0 e 100000")
    elif max_ok and burst > max_requests:
        issues.append("burst_limit não deve exceder max_requests_per_window")

    if window_ok and max_ok and window == 1 and max_requests > 1000:
        issues.append(
            "janela de 1 segundo com teto alto concentra requisições; revise os valores"
        )

    action = policy["action_on_limit"]
    if not isinstance(action, str):
        issues.append("action_on_limit deve ser texto")
    elif action not in ALLOWED_ACTIONS:
        issues.append(
            "action_on_limit deve ser reject_with_retry_after ou reject"
        )

    if type(policy["apply_to_login"]) is not bool:
        issues.append("apply_to_login deve ser booleano")
    elif policy["apply_to_login"] is not True:
        issues.append("apply_to_login deve ser true para a política avaliada")

    if type(policy["exempt_wildcard"]) is not bool:
        issues.append("exempt_wildcard deve ser booleano")
    elif policy["exempt_wildcard"] is not False:
        issues.append(
            "exempt_wildcard deve ser false; exceções amplas exigem revisão explícita"
        )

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

Crie um arquivo temporário com o JSON fictício mostrado e execute `python3 validar_rate_limiting.py politica.json`; espera-se código de saída `0`. Depois altere `burst_limit` para um valor maior que `max_requests_per_window`, defina `enabled` ou `apply_to_login` como `false`, use uma ação fora da lista permitida ou defina `exempt_wildcard` como `true`; espera-se código `1` e apenas mensagens indicando os aspectos a revisar. JSON inválido, esquema inesperado, arquivo inexistente, link simbólico ou maior que 16 KiB devem resultar em código `2`. Confirme que o utilitário apenas leu a entrada e não a modificou.

## Limitações éticas e técnicas

Use somente exemplos fictícios, uma política local ou configuração que você esteja autorizado a revisar. O script é offline e somente leitura: não envia requisições, não testa endpoints, não gera carga, não acessa serviços e não altera nenhuma aplicação. Ele verifica um esquema mínimo inventado para demonstração: não confirma que o sistema aplica esses valores, não avalia distribuição por IP ou usuário, sincronização entre instâncias, armazenamento de contadores, resposta `429` real, cabeçalho `Retry-After` nem comportamento sob tráfego legítimo. Os limites adotados (janela de até 3600 segundos e teto de até 100000 requisições) são pontos de partida para discussão, não valores universais; ajuste-os conforme tipo de endpoint, perfil de uso esperado, capacidade do serviço e aprovação dos responsáveis. Endpoints de autenticação e outras rotas sensíveis merecem limites próprios e revisão separada. Uma validação positiva não prova que a limitação está ativa ou eficaz em produção. Nunca inclua endereços internos, identificadores de usuários, tokens, segredos ou dados reais no exemplo, na saída ou no repositório.

## Checklist

- [ ] Confirme autorização e use uma fixture local fictícia ou política aprovada.
- [ ] Defina janela, teto e rajada conforme o tipo de endpoint e o uso legítimo esperado.
- [ ] Verifique se a rajada não excede o teto da janela e se concentrações em janelas muito curtas foram revisadas.
- [ ] Exija limite explícito para login e revise qualquer exceção ampla com os responsáveis pelo serviço.
- [ ] Escolha uma ação ao exceder o limite entre as opções documentadas e registre a decisão.
- [ ] Teste política válida, limites fora da faixa, incoerência entre rajada e teto, campos extras e JSON malformado.
- [ ] Confirme os códigos de saída: `0` aprovado, `1` requer revisão, `2` entrada/uso inválido.
- [ ] Verifique que o script não envia requisições, não gera carga e não altera a amostra.
- [ ] Faça validação operacional somente por procedimento aprovado e com responsáveis pelo sistema.
- [ ] Não publique endereços internos, identificadores, dados pessoais, segredos ou detalhes desnecessários.
