# Dia 081 — Validação local de política de autenticação

## Objetivo

Uma política de autenticação documenta controles esperados, mas sua existência não prova que um serviço os aplica. Este exemplo valida um JSON local fictício com requisitos mínimos de senha e autenticação multifator (MFA). Ele não recebe senhas, tenta logins, conecta-se a serviços nem altera configurações.

## Exemplo seguro em Python

Salve como `validar_politica_auth.py`. Os valores são critérios didáticos: comprimento mínimo de 15 caracteres, MFA obrigatório e bloqueio de senhas conhecidas como comprometidas. Adapte os requisitos com a equipe responsável e às normas aplicáveis.

```python
#!/usr/bin/env python3
import json
import sys
from pathlib import Path

CAMPOS = {
    "minimum_password_length",
    "mfa_required",
    "block_compromised_passwords",
}


def validar(politica):
    erros = []
    if not isinstance(politica, dict):
        return ["raiz deve ser um objeto JSON"]
    if set(politica) != CAMPOS:
        return ["campos devem ser exatamente os três requisitos documentados"]

    tamanho = politica["minimum_password_length"]
    if type(tamanho) is not int or tamanho < 15:
        erros.append("minimum_password_length deve ser inteiro >= 15")
    if politica["mfa_required"] is not True:
        erros.append("mfa_required deve ser true")
    if politica["block_compromised_passwords"] is not True:
        erros.append("block_compromised_passwords deve ser true")
    return erros


def main():
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} politica.json", file=sys.stderr)
        return 2
    try:
        politica = json.loads(Path(sys.argv[1]).read_text(encoding="utf-8"))
    except (OSError, UnicodeError, json.JSONDecodeError):
        print("REVISAR: arquivo inacessível ou JSON inválido")
        return 2

    erros = validar(politica)
    if erros:
        print("REVISAR: política fora dos critérios didáticos")
        for erro in erros:
            print(f"- {erro}")
        return 1
    print("OK: campos atendem aos critérios didáticos")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Crie `politica-teste.json` com valores fictícios:

```json
{
  "minimum_password_length": 15,
  "mfa_required": true,
  "block_compromised_passwords": true
}
```

Execute como usuário comum: `python3 validar_politica_auth.py politica-teste.json`. O exemplo retorna `OK` e código 0. Em uma cópia fictícia, mude `mfa_required` para `false` ou reduza o comprimento mínimo; o programa retorna `REVISAR` e código 1. JSON inválido ou arquivo inacessível retorna código 2. Apague os arquivos temporários ao concluir.

## Limitações éticas e técnicas

Use o validador apenas para políticas locais que você administra ou tem autorização para revisar. Os campos são declarações no JSON; o programa não confirma a configuração efetiva de contas, provedores de identidade ou aplicações. Não avalia mecanismos de autenticação, não verifica senhas nem testa controles. Os limites são exemplos, não uma política universal. Um resultado `OK` não certifica a segurança do serviço e não substitui revisão humana. Não inclua senhas, hashes, tokens, dados pessoais ou informações internas no arquivo ou no repositório. Se o escopo ou a autorização forem incertos, interrompa e consulte o responsável.

## Checklist

- [ ] Confirme autorização para revisar a política local.
- [ ] Use somente um JSON fictício, sem senhas, hashes ou identificadores reais.
- [ ] Execute sem privilégios elevados e sem conexão de rede.
- [ ] Confira o comprimento mínimo, a exigência de MFA e o bloqueio de senhas comprometidas conforme a política aprovada.
- [ ] Teste uma política válida, um requisito desativado e JSON inválido.
- [ ] Trate `OK` como validação dos campos, não como prova de aplicação dos controles.
- [ ] Não tente autenticar usuários nem alterar configurações com este exemplo.
- [ ] Apague os arquivos temporários e confira a ausência de segredos antes de publicar.
