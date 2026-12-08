# Dia 080 — Validação local de política de retenção de backups

## Objetivo

Uma política documentada de backup deve definir retenção, redundância, cópias fora do ambiente principal, criptografia e testes de restauração. Este exemplo valida um pequeno arquivo JSON local com metadados fictícios; não lista, lê, copia, apaga ou restaura backups e não acessa serviços, sistemas de arquivos remotos ou a rede.

## Exemplo seguro em Python

Salve como `validar_politica.py`. A política didática exige pelo menos 30 dias de retenção, três cópias, uma cópia fora do ambiente principal, criptografia declarada e teste de restauração nos últimos 90 dias. Ajuste os limites com a equipe responsável e os requisitos aplicáveis.

```python
#!/usr/bin/env python3
import json
import sys
from pathlib import Path


def validar(documento):
    erros = []
    if not isinstance(documento, dict):
        return ["raiz deve ser um objeto JSON"]

    retencao = documento.get("retention_days")
    if type(retencao) is not int or retencao < 30:
        erros.append("retention_days deve ser inteiro >= 30")

    copias = documento.get("copy_count")
    if type(copias) is not int or copias < 3:
        erros.append("copy_count deve ser inteiro >= 3")

    if documento.get("offsite_copy") is not True:
        erros.append("offsite_copy deve ser true")
    if documento.get("encryption_enabled") is not True:
        erros.append("encryption_enabled deve ser true")

    teste = documento.get("restore_test_days_ago")
    if type(teste) is not int or not 0 <= teste <= 90:
        erros.append("restore_test_days_ago deve estar entre 0 e 90")
    return erros


def main():
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} politica.json", file=sys.stderr)
        return 2
    try:
        dados = json.loads(Path(sys.argv[1]).read_text(encoding="utf-8"))
    except (OSError, UnicodeError, json.JSONDecodeError):
        print("REVISAR: arquivo inacessível ou JSON inválido")
        return 2

    erros = validar(dados)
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

Crie localmente `politica-teste.json` apenas com dados fictícios:

```json
{
  "retention_days": 45,
  "copy_count": 3,
  "offsite_copy": true,
  "encryption_enabled": true,
  "restore_test_days_ago": 20
}
```

Execute como usuário comum: `python3 validar_politica.py politica-teste.json`. O exemplo retorna `OK` e código 0. Para testar a rejeição, use uma cópia fictícia e altere `copy_count` para `1`; a saída será `REVISAR` e o código 1. JSON inválido ou arquivo inacessível retorna código 2. Remova os arquivos temporários ao terminar.

## Limitações éticas e técnicas

Use a validação apenas para políticas que você administra ou tem autorização explícita para revisar. Os campos são declarações fornecidas no JSON; o programa não comprova que cópias existem, são independentes, estão criptografadas ou podem ser restauradas. Não analisa conteúdo, chaves, credenciais, destinos, logs ou configurações de fornecedores. Os limites são exemplos e podem não atender obrigações legais ou operacionais. Um resultado `OK` não certifica os backups nem substitui teste controlado de restauração e revisão humana. Não inclua informações reais de infraestrutura, nomes sensíveis ou segredos no arquivo, no código ou no repositório. Se autorização ou escopo forem incertos, interrompa e consulte o responsável.

## Checklist

- [ ] Confirme autorização para revisar a política de backup.
- [ ] Use apenas metadados fictícios ou não sensíveis em um JSON local.
- [ ] Execute sem privilégios elevados e sem conexão de rede.
- [ ] Verifique retenção, número de cópias, cópia fora do ambiente principal, criptografia e teste de restauração.
- [ ] Teste um exemplo conforme, um valor fora do limite e JSON inválido.
- [ ] Trate `OK` como validação sintática dos campos, não como prova da existência ou recuperabilidade dos backups.
- [ ] Não abra, copie, altere ou restaure backups reais por meio deste exemplo.
- [ ] Apague os arquivos temporários e confira a ausência de segredos antes de publicar.
