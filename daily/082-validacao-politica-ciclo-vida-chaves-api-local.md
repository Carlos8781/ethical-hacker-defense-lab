# Dia 082 — Validação local de política do ciclo de vida de chaves de API

## Objetivo

Uma política de ciclo de vida define quem responde por uma integração, quando suas chaves devem ser renovadas e como a revogação é testada. Este exemplo valida apenas metadados fictícios em um JSON local. Não lê, gera, testa, transmite nem armazena chaves ou tokens.

## Exemplo seguro em Python

Salve como `validar_politica_chaves.py`. Os prazos de 90 dias para rotação e 180 dias para um teste de revogação são critérios didáticos. Ajuste-os à política aprovada e aos requisitos do serviço.

```python
#!/usr/bin/env python3
import json
import sys
from pathlib import Path

CAMPOS = {
    "owner_role",
    "max_key_age_days",
    "revocation_test_days_ago",
}
PAPEIS_PERMITIDOS = {"service-owner", "security-team"}


def validar(documento):
    if not isinstance(documento, dict):
        return ["raiz deve ser um objeto JSON"]
    if set(documento) != CAMPOS:
        return ["use exatamente os três campos documentados"]

    erros = []
    papel = documento["owner_role"]
    if not isinstance(papel, str) or papel not in PAPEIS_PERMITIDOS:
        erros.append("owner_role deve ser service-owner ou security-team")

    idade = documento["max_key_age_days"]
    if type(idade) is not int or not 1 <= idade <= 90:
        erros.append("max_key_age_days deve ser inteiro entre 1 e 90")

    teste = documento["revocation_test_days_ago"]
    if type(teste) is not int or not 0 <= teste <= 180:
        erros.append("revocation_test_days_ago deve ser inteiro entre 0 e 180")
    return erros


def main():
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} politica.json", file=sys.stderr)
        return 2
    try:
        conteudo = Path(sys.argv[1]).read_text(encoding="utf-8")
        documento = json.loads(conteudo)
    except (OSError, UnicodeError, json.JSONDecodeError):
        print("REVISAR: arquivo inacessível ou JSON inválido")
        return 2

    erros = validar(documento)
    if erros:
        print("REVISAR: política fora dos critérios didáticos")
        for erro in erros:
            print(f"- {erro}")
        return 1
    print("OK: metadados atendem aos critérios didáticos")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Crie `politica-ficticia.json` com estes valores inventados:

```json
{
  "owner_role": "service-owner",
  "max_key_age_days": 60,
  "revocation_test_days_ago": 45
}
```

Execute `python3 validar_politica_chaves.py politica-ficticia.json`. O exemplo retorna `OK` e código 0. Para testar uma reprovação, use uma cópia fictícia e defina `max_key_age_days` como `120`; o programa retorna `REVISAR` e código 1. JSON inválido ou arquivo inacessível retorna código 2. Apague os arquivos de teste ao concluir.

## Limitações éticas e técnicas

Use o validador somente para políticas locais que você administra ou está autorizado a revisar. Ele avalia declarações do JSON, não confirma quando uma chave real foi criada, se ainda está ativa, quem consegue usá-la ou se a revogação funciona. Não cole valores de chaves, tokens, hashes, nomes de clientes ou identificadores internos no arquivo, no terminal ou no repositório. Os prazos são exemplos, não uma norma universal. Um resultado `OK` não comprova a segurança da integração nem substitui revisão humana e testes autorizados do processo de revogação. Se escopo ou autorização forem incertos, interrompa e consulte o responsável.

## Checklist

- [ ] Confirme autorização para revisar a política local.
- [ ] Use somente metadados fictícios; não use chaves, tokens ou identificadores reais.
- [ ] Execute como usuário comum, sem conexão de rede.
- [ ] Revise o papel responsável, o prazo de rotação e a data do último teste de revogação segundo a política aprovada.
- [ ] Teste um documento válido, um prazo fora do limite e JSON inválido.
- [ ] Interprete `OK` apenas como validação dos campos e limites deste exemplo.
- [ ] Não gere, revele, teste, revogue ou altere credenciais com este programa.
- [ ] Apague arquivos temporários e confira que nenhum segredo foi incluído antes de publicar.
