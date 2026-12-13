# Dia 085 — Revisão local de exceções de segurança

## Objetivo

Exceções temporárias a controles de segurança podem permanecer esquecidas se não tiverem responsável, justificativa e data de revisão. Um registro mínimo e uma revisão periódica ajudam a tornar essas decisões explícitas e a encaminhar itens vencidos para avaliação. Este exemplo valida um arquivo JSON local com dados inteiramente fictícios; não aplica políticas nem acessa serviços.

## Exemplo seguro em Python

Salve como `revisar_excecoes.py`. O script usa apenas a biblioteca padrão, lê um JSON local e informa registros inválidos, vencidos ou próximos da revisão. A data de referência é fornecida explicitamente na linha de comando para tornar a avaliação reproduzível.

```python
#!/usr/bin/env python3
import json
import re
import sys
from datetime import date
from pathlib import Path

CAMPOS = {"id", "controle", "justificativa", "responsavel", "revisar_ate"}
PADRAO_ID = re.compile(r"^[A-Z0-9-]{1,32}$")


def validar(documento, hoje):
    if not isinstance(documento, dict) or set(documento) != {"exceptions"}:
        return ["a raiz deve conter somente a propriedade exceptions"]
    itens = documento["exceptions"]
    if not isinstance(itens, list):
        return ["exceptions deve ser uma lista"]

    avisos = []
    ids = set()
    for indice, item in enumerate(itens):
        local = f"exceptions[{indice}]"
        if not isinstance(item, dict) or set(item) != CAMPOS:
            avisos.append(f"{local}: campos ausentes ou não permitidos")
            continue
        identificador = item["id"]
        if not isinstance(identificador, str) or not PADRAO_ID.fullmatch(identificador):
            avisos.append(f"{local}: id inválido")
        elif identificador in ids:
            avisos.append(f"{local}: id duplicado")
        else:
            ids.add(identificador)

        for campo in ("controle", "justificativa", "responsavel"):
            valor = item[campo]
            if not isinstance(valor, str) or not valor.strip():
                avisos.append(f"{local}: {campo} deve ser preenchido")
        try:
            revisar_ate = date.fromisoformat(item["revisar_ate"])
            if revisar_ate < hoje:
                avisos.append(f"{local}: revisão vencida em {revisar_ate.isoformat()}")
            elif (revisar_ate - hoje).days <= 7:
                avisos.append(f"{local}: revisão vence em até 7 dias ({revisar_ate.isoformat()})")
        except (TypeError, ValueError):
            avisos.append(f"{local}: revisar_ate deve ser uma data ISO válida (AAAA-MM-DD)")
    return avisos


def main():
    if len(sys.argv) != 3:
        print(f"Uso: {Path(sys.argv[0]).name} registro.json AAAA-MM-DD", file=sys.stderr)
        return 2
    try:
        hoje = date.fromisoformat(sys.argv[2])
        documento = json.loads(Path(sys.argv[1]).read_text(encoding="utf-8"))
    except (OSError, UnicodeError, json.JSONDecodeError, ValueError):
        print("REVISAR: arquivo inacessível, JSON inválido ou data incorreta")
        return 2

    avisos = validar(documento, hoje)
    if avisos:
        print("REVISAR: registro requer atenção")
        for aviso in avisos:
            print(f"- {aviso}")
        return 1
    print("OK: nenhum problema encontrado pelas verificações didáticas")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Crie um arquivo temporário `registro-ficticio.json`:

```json
{
  "exceptions": [
    {
      "id": "LAB-001",
      "controle": "retenção de logs",
      "justificativa": "exercício didático em laboratório local",
      "responsavel": "equipe-ficticia",
      "revisar_ate": "2027-01-15"
    }
  ]
}
```

Execute `python3 revisar_excecoes.py registro-ficticio.json 2026-12-13`. O exemplo não contém dados reais e, em relação a essa data, deve retornar `OK` e código 0. Mude a data de revisão para o passado para testar o aviso de vencimento; use data inválida, campo ausente ou ID duplicado para testar entradas que exigem revisão. O código de saída 1 indica atenção e 2 indica erro de entrada/uso.

## Limitações éticas e técnicas

Use o método somente para exceções de controles sob sua responsabilidade ou com autorização explícita. O exemplo lê apenas o arquivo indicado e não consulta contas, sistemas, tickets ou políticas corporativas, nem aprova, concede ou remove exceções. A lista de campos e a janela de sete dias são demonstrações, não uma política universal. Não inclua nomes pessoais, topologia, detalhes exploráveis, credenciais, tokens ou justificativas confidenciais no arquivo de teste ou neste repositório. Uma saída `OK` significa apenas que os campos passaram por verificações simples; não prova que a exceção seja necessária, segura, aprovada ou implementada corretamente. Confirme decisões com os responsáveis e encerre exceções conforme o processo autorizado. Se autorização ou escopo estiverem incertos, interrompa a revisão.

## Checklist

- [ ] Confirme que o registro revisado pertence à sua equipe e que você está autorizado a avaliá-lo.
- [ ] Teste com dados sintéticos em arquivo temporário e sem conexão de rede.
- [ ] Verifique responsável, justificativa, controle afetado, identificador único e data de revisão.
- [ ] Encaminhe itens vencidos ou próximos do vencimento aos responsáveis por canais aprovados; não altere controles automaticamente.
- [ ] Confirme que `OK` não está sendo interpretado como aprovação ou atestado de segurança.
- [ ] Não inclua dados pessoais, informação operacional sensível nem segredos em exemplos, logs ou commits.
- [ ] Apague os arquivos temporários de teste e confirme que apenas a lição pretendida será publicada.
