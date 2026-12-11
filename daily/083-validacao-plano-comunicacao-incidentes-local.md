# Dia 083 — Validação local de plano de comunicação de incidentes

## Objetivo

Um plano de comunicação ajuda a equipe a saber quais funções devem ser notificadas e em que ordem durante um incidente. Este exemplo valida a estrutura de um JSON didático com nomes de funções, canais genéricos e prazos. Ele não envia mensagens, resolve endereços, acessa contatos ou se conecta à rede.

## Exemplo seguro em Python

Salve como `validar_plano.py`. O validador espera uma lista ordenada de etapas. Cada etapa contém somente uma função fictícia, um canal organizacional genérico e um prazo em minutos. Os prazos são ilustrativos: confirme a política com os responsáveis antes de adotar valores reais.

```python
#!/usr/bin/env python3
import json
import sys
from pathlib import Path

CANAIS_PERMITIDOS = {"internal-ticket", "approved-chat", "phone-tree"}


def validar(documento):
    if not isinstance(documento, dict) or set(documento) != {"steps"}:
        return ["raiz deve conter somente a propriedade steps"]

    etapas = documento["steps"]
    if not isinstance(etapas, list) or not etapas:
        return ["steps deve ser uma lista não vazia"]

    erros = []
    papeis_vistos = set()
    for indice, etapa in enumerate(etapas, start=1):
        prefixo = f"steps[{indice - 1}]"
        if not isinstance(etapa, dict) or set(etapa) != {"role", "channel", "notify_within_minutes"}:
            erros.append(f"{prefixo} deve conter role, channel e notify_within_minutes")
            continue

        papel = etapa["role"]
        if not isinstance(papel, str) or not papel.strip() or len(papel) > 60:
            erros.append(f"{prefixo}.role deve ser uma função não vazia de até 60 caracteres")
        elif papel in papeis_vistos:
            erros.append(f"{prefixo}.role está duplicada")
        else:
            papeis_vistos.add(papel)

        canal = etapa["channel"]
        if not isinstance(canal, str) or canal not in CANAIS_PERMITIDOS:
            erros.append(f"{prefixo}.channel deve ser um canal genérico permitido")

        prazo = etapa["notify_within_minutes"]
        if type(prazo) is not int or not 1 <= prazo <= 1440:
            erros.append(f"{prefixo}.notify_within_minutes deve ser inteiro entre 1 e 1440")

    return erros


def main():
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} plano.json", file=sys.stderr)
        return 2
    try:
        texto = Path(sys.argv[1]).read_text(encoding="utf-8")
        documento = json.loads(texto)
    except (OSError, UnicodeError, json.JSONDecodeError):
        print("REVISAR: arquivo inacessível ou JSON inválido")
        return 2

    erros = validar(documento)
    if erros:
        print("REVISAR: plano fora dos critérios didáticos")
        for erro in erros:
            print(f"- {erro}")
        return 1
    print("OK: estrutura atende aos critérios didáticos")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Crie um arquivo local `plano-ficticio.json` com dados não pessoais:

```json
{
  "steps": [
    {"role": "incident-coordinator", "channel": "internal-ticket", "notify_within_minutes": 15},
    {"role": "security-team", "channel": "approved-chat", "notify_within_minutes": 30}
  ]
}
```

Execute `python3 validar_plano.py plano-ficticio.json`. O exemplo válido retorna `OK` e código 0. Para verificar a rejeição, faça uma cópia fictícia e altere o canal para `personal-email`; o resultado será `REVISAR` e código 1. JSON inválido, caminho incorreto ou arquivo inacessível retorna código 2. Apague os arquivos temporários após o exercício.

## Limitações éticas e técnicas

Use o validador somente para um plano que você administra ou tem autorização explícita para revisar. Ele verifica apenas os campos e limites didáticos; não confirma se funções, canais, prazos ou procedimentos estão corretos, disponíveis ou aprovados. Não inclua nomes de pessoas, telefones, endereços de e-mail, dados de incidentes reais, tokens ou informações internas. O programa não envia notificações nem testa sistemas de comunicação. Um resultado `OK` não certifica a prontidão operacional e não substitui um exercício autorizado com a equipe responsável. Se escopo ou autorização forem incertos, interrompa e consulte o responsável.

## Checklist

- [ ] Confirme autorização para revisar o plano sob sua responsabilidade.
- [ ] Use apenas funções, canais e dados fictícios; não inclua contatos pessoais ou detalhes de incidentes.
- [ ] Execute localmente, como usuário comum, sem conexão de rede.
- [ ] Confirme os canais e prazos com a política aprovada; os valores deste exemplo são apenas didáticos.
- [ ] Teste um JSON válido, um canal não permitido, um prazo inválido e JSON malformado.
- [ ] Interprete `OK` somente como validação estrutural, não como comprovação de prontidão.
- [ ] Não envie mensagens nem altere canais ou procedimentos com este exemplo.
- [ ] Apague os arquivos de teste e verifique se nenhum segredo ou dado sensível será publicado.
