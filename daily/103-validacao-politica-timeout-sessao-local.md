# Dia 103 — Validação local de política de timeout de sessão

## Objetivo

Sessões que nunca expiram mantêm acesso válido por tempo indeterminado se um dispositivo for esquecido, compartilhado ou comprometido. Uma revisão offline de uma política declarativa ajuda a encontrar valores ausentes ou incoerentes antes de aplicá-los. Este exemplo valida um pequeno arquivo JSON local com limites explícitos para inatividade, vida absoluta e reautenticação em ações privilegiadas. Não cria sessões, não faz conexões, não lê cookies reais e não altera nenhuma configuração.

## Exemplo seguro em Python

Salve como `validar_timeout_sessao.py`. A entrada usa valores fictícios e deve conter exatamente os campos ilustrados:

```json
{
  "idle_timeout_minutes": 15,
  "absolute_lifetime_hours": 12,
  "renew_on_activity": false,
  "reauthenticate_privileged": true
}
```

```python
#!/usr/bin/env python3
"""Valida offline uma política JSON fictícia de timeout de sessão."""
import json
import sys
from pathlib import Path

MAX_BYTES = 16 * 1024
EXPECTED_KEYS = {
    "idle_timeout_minutes",
    "absolute_lifetime_hours",
    "renew_on_activity",
    "reauthenticate_privileged",
}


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
    idle = policy["idle_timeout_minutes"]
    idle_ok = type(idle) is int and 1 <= idle <= 60
    if not idle_ok:
        issues.append("idle_timeout_minutes deve ser inteiro entre 1 e 60")

    absolute = policy["absolute_lifetime_hours"]
    absolute_ok = type(absolute) is int and 1 <= absolute <= 24
    if not absolute_ok:
        issues.append("absolute_lifetime_hours deve ser inteiro entre 1 e 24")

    if idle_ok and absolute_ok and absolute * 60 <= idle:
        issues.append(
            "absolute_lifetime_hours deve ser maior que o timeout de inatividade"
        )

    if type(policy["renew_on_activity"]) is not bool:
        issues.append("renew_on_activity deve ser booleano")
    elif policy["renew_on_activity"] is True and idle_ok and idle > 30:
        issues.append(
            "com renovação por atividade, revise idle_timeout_minutes acima de 30"
        )

    if type(policy["reauthenticate_privileged"]) is not bool:
        issues.append("reauthenticate_privileged deve ser booleano")
    elif policy["reauthenticate_privileged"] is not True:
        issues.append("reauthenticate_privileged deve ser true para a política avaliada")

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

Crie um arquivo temporário com o JSON fictício mostrado e execute `python3 validar_timeout_sessao.py politica.json`; espera-se código de saída `0`. Depois altere `idle_timeout_minutes` para `120`, defina `reauthenticate_privileged` como `false` ou reduza `absolute_lifetime_hours` para um valor menor ou igual ao timeout de inatividade convertido em horas; espera-se código `1` e apenas mensagens indicando os aspectos a revisar. JSON inválido, esquema inesperado, arquivo inexistente, link simbólico ou maior que 16 KiB devem resultar em código `2`. Confirme que o utilitário apenas leu a entrada e não a modificou.

## Limitações éticas e técnicas

Use somente exemplos fictícios, uma política local ou configuração que você esteja autorizado a revisar. O script é offline e somente leitura: não cria, lê ou revoga sessões, não acessa cookies, tokens ou contas e não altera a aplicação. Ele verifica um esquema mínimo inventado para demonstração: não confirma que o sistema aplica esses valores, não avalia expiração no servidor, armazenamento de sessão, sincronização entre instâncias, comportamento em dispositivos compartilhados nem requisitos regulatórios específicos. Os limites adotados (inatividade de até 60 minutos e vida absoluta de até 24 horas) são pontos de partida para discussão, não valores universais; ajuste-os conforme risco, tipo de conta, jornada dos usuários e aprovação dos responsáveis. Uma validação positiva não prova que sessões reais estão expirando corretamente. Nunca inclua identificadores de sessão reais, cookies, caminhos internos, dados pessoais, tokens ou segredos no exemplo, na saída ou no repositório.

## Checklist

- [ ] Confirme autorização e use uma fixture local fictícia ou política aprovada.
- [ ] Defina timeout de inatividade e vida absoluta conforme risco, tipo de conta e requisitos aplicáveis.
- [ ] Verifique se a vida absoluta é maior que o timeout de inatividade e se a renovação por atividade foi decisão explícita.
- [ ] Exija reautenticação para ações privilegiadas e revise exceções com os responsáveis pelo serviço.
- [ ] Teste política válida, limites fora da faixa, incoerência entre inatividade e vida absoluta, campos extras e JSON malformado.
- [ ] Confirme os códigos de saída: `0` aprovado, `1` requer revisão, `2` entrada/uso inválido.
- [ ] Verifique que o script não cria sessões, não faz conexões e não altera a amostra.
- [ ] Faça validação operacional somente por procedimento aprovado e com responsáveis pelo sistema.
- [ ] Não publique identificadores de sessão, cookies, dados pessoais, segredos ou detalhes internos desnecessários.
