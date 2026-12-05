# Dia 077 — Validação local de prontidão para exercício de resposta a incidentes

## Objetivo

Uma equipe pode validar a presença de pré-requisitos de um exercício de mesa sem executar ações técnicas contra sistemas. Este exemplo verifica um pequeno arquivo JSON com confirmações fictícias: responsável designado, canal de comunicação alternativo, escopo aprovado, ambiente de teste isolado e procedimento de encerramento. O script apenas lê o arquivo local e informa quais campos estão faltando ou não estão confirmados; não inicia um exercício nem contata pessoas ou sistemas.

## Exemplo seguro em Python

Salve como `validar_prontidao.py`. O script não imprime valores do JSON, que poderiam conter nomes ou outros dados pessoais. Use exclusivamente o documento fictício abaixo; não inclua nomes, telefones, endereços, detalhes operacionais ou informações reais de incidentes.

```python
#!/usr/bin/env python3
import argparse
import json
from pathlib import Path

CAMPOS_OBRIGATORIOS = (
    "owner_assigned",
    "alternate_channel_confirmed",
    "scope_approved",
    "isolated_test_environment",
    "stop_procedure_defined",
)


def validar(documento: object) -> list[str]:
    if not isinstance(documento, dict):
        return ["documento deve ser um objeto JSON"]
    return [
        campo for campo in CAMPOS_OBRIGATORIOS
        if documento.get(campo) is not True
    ]


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Valida metadados fictícios de prontidão de exercício local."
    )
    parser.add_argument("arquivo", type=Path, help="JSON local sob sua administração")
    args = parser.parse_args()

    try:
        documento = json.loads(args.arquivo.read_text(encoding="utf-8"))
    except (OSError, UnicodeError, json.JSONDecodeError):
        print("REVISAR: arquivo inacessível ou JSON inválido")
        return 2

    pendentes = validar(documento)
    if pendentes:
        print("REVISAR: pré-requisitos não confirmados")
        for campo in pendentes:
            print(f"- {campo}")
        return 1

    print("OK: campos obrigatórios estão confirmados")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Crie `prontidao-teste.json` com dados somente ilustrativos:

```json
{
  "owner_assigned": true,
  "alternate_channel_confirmed": true,
  "scope_approved": true,
  "isolated_test_environment": true,
  "stop_procedure_defined": true
}
```

Execute sem privilégios elevados:

```bash
python3 validar_prontidao.py prontidao-teste.json
```

O exemplo deve retornar `OK`. Para verificar a condição de alerta, altere um campo para `false` no arquivo fictício; a execução deve retornar `REVISAR` e código de saída 1. Um JSON inválido ou inacessível retorna código 2. Apague o arquivo temporário ao concluir.

## Limitações éticas e técnicas

Use o script apenas em arquivos locais que você administra ou tem autorização explícita para revisar. Ele não valida a identidade dos responsáveis, a qualidade do plano, a aprovação formal nem o isolamento real de um ambiente; apenas verifica declarações booleanas presentes no JSON. `OK` não autoriza nenhuma atividade operacional. Planeje exercícios dentro do escopo aprovado, com participantes informados, regras de interrupção claras e supervisão adequada. Nunca inclua segredos, dados pessoais, credenciais, informações reais de incidentes ou detalhes de sistemas no arquivo ou em repositório público. Se houver dúvida sobre autorização ou escopo, não execute o exercício e procure o responsável designado.

## Checklist

- [ ] Confirme que o exercício é autorizado e que o escopo está documentado.
- [ ] Use somente JSON fictício em diretório temporário local.
- [ ] Verifique que há responsável designado, canal alternativo e procedimento de parada.
- [ ] Confirme que qualquer ambiente de teste é isolado antes de um exercício operacional.
- [ ] Teste os caminhos `OK`, campo pendente e JSON inválido sem dados reais.
- [ ] Trate o resultado como verificação de campos, não como aprovação ou garantia técnica.
- [ ] Remova os arquivos fictícios e não publique segredos ou dados pessoais.
