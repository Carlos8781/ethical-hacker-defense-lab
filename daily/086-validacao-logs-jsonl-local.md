# Dia 086 — Validação local de logs JSONL sem expor eventos

## Objetivo

Uma revisão defensiva de logs pode confirmar a presença de campos mínimos, timestamps com fuso horário, níveis conhecidos e identificadores únicos sem exibir mensagens ou outros dados do evento. Este exemplo processa somente um arquivo JSONL local indicado pelo operador e apresenta contagens agregadas e números de linha problemáticos. Use-o para testar um conjunto sintético ou logs que você administra e está autorizado a revisar.

## Exemplo seguro em Python

Salve como `validar_logs.py`. O programa usa apenas a biblioteca padrão, não faz conexões de rede, não modifica o arquivo e não imprime valores de campos. Cada linha válida deve ser um objeto JSON com `timestamp`, `event_id`, `severity` e `source`. O timestamp precisa incluir um fuso horário. Identificadores devem ser únicos dentro do arquivo.

```python
#!/usr/bin/env python3
import json
import sys
from collections import Counter
from datetime import datetime
from pathlib import Path

NIVEIS = {"DEBUG", "INFO", "WARNING", "ERROR", "CRITICAL"}
CAMPOS = {"timestamp", "event_id", "severity", "source"}


def validar(caminho):
    totais = Counter()
    ids = set()
    problemas = []
    try:
        arquivo = caminho.open("r", encoding="utf-8")
    except OSError:
        print("ERRO: não foi possível abrir o arquivo indicado")
        return 2

    with arquivo:
        for numero, linha in enumerate(arquivo, 1):
            totais["linhas"] += 1
            try:
                evento = json.loads(linha)
            except (json.JSONDecodeError, UnicodeError):
                problemas.append((numero, "JSON inválido"))
                continue
            if not isinstance(evento, dict) or not CAMPOS.issubset(evento):
                problemas.append((numero, "campos obrigatórios ausentes"))
                continue

            timestamp = evento["timestamp"]
            try:
                data = datetime.fromisoformat(
                    timestamp[:-1] + "+00:00" if isinstance(timestamp, str) and timestamp.endswith("Z") else timestamp
                )
                if data.utcoffset() is None:
                    raise ValueError("timezone ausente")
            except (TypeError, ValueError):
                problemas.append((numero, "timestamp inválido ou sem fuso horário"))
                continue

            event_id = evento["event_id"]
            severity = evento["severity"]
            source = evento["source"]
            if not isinstance(event_id, str) or not event_id.strip():
                problemas.append((numero, "event_id vazio ou inválido"))
                continue
            if event_id in ids:
                problemas.append((numero, "event_id duplicado"))
                continue
            if not isinstance(severity, str) or severity not in NIVEIS:
                problemas.append((numero, "severity não reconhecida"))
                continue
            if not isinstance(source, str) or not source.strip():
                problemas.append((numero, "source vazio ou inválido"))
                continue

            ids.add(event_id)
            totais["válidas"] += 1
            totais[f"nível_{severity}"] += 1

    print(f"Linhas: {totais['linhas']}; válidas: {totais['válidas']}; com problemas: {len(problemas)}")
    for nivel in sorted(NIVEIS):
        if totais[f"nível_{nivel}"]:
            print(f"{nivel}: {totais[f'nível_{nivel}']}")
    for numero, motivo in problemas:
        print(f"Linha {numero}: {motivo}")
    return 1 if problemas else 0


def main():
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} arquivo.jsonl", file=sys.stderr)
        return 2
    return validar(Path(sys.argv[1]))


if __name__ == "__main__":
    raise SystemExit(main())
```

Teste em um diretório temporário com dados fictícios, por exemplo:

```jsonl
{"timestamp":"2026-12-14T12:00:00Z","event_id":"LAB-001","severity":"INFO","source":"servico-ficticio"}
{"timestamp":"2026-12-14T12:01:00+00:00","event_id":"LAB-002","severity":"WARNING","source":"servico-ficticio"}
```

Salve as linhas em `amostra.jsonl` e execute `python3 validar_logs.py amostra.jsonl`; o resultado esperado são duas linhas válidas, sem problemas e sem imprimir conteúdo bruto dos eventos. Para testar a detecção, use uma cópia descartável com JSON inválido, timestamp sem fuso horário ou `event_id` repetido. Código de saída 0 indica que as verificações didáticas passaram; 1 indica linhas para revisão; 2 indica erro de uso ou abertura.

## Limitações éticas e técnicas

Execute somente sobre logs locais que você possui ou está explicitamente autorizado a revisar. Não aponte o exemplo a serviços, endpoints ou sistemas de terceiros; ele não coleta, transmite, corrige ou apaga dados. Embora não imprima os valores dos eventos, o próprio arquivo pode conter dados pessoais, identificadores operacionais ou segredos: proteja-o, minimize cópias e use amostras sintéticas sempre que possível. Os campos e níveis são uma demonstração, não um padrão universal; logs legítimos podem ter esquemas distintos. Um resultado válido não demonstra que os eventos sejam autênticos, completos, imutáveis ou livres de incidentes. Se autorização ou escopo forem incertos, interrompa a revisão e consulte o responsável.

## Checklist

- [ ] Confirme autorização, finalidade e escopo do arquivo local antes de executar.
- [ ] Prefira dados fictícios ou uma cópia minimizada com acesso restrito.
- [ ] Verifique que nenhuma linha bruta, mensagem, credencial ou dado pessoal seja incluído na saída ou no commit.
- [ ] Teste casos válidos, JSON inválido, timestamp sem fuso e identificador duplicado em arquivo descartável.
- [ ] Trate os avisos como sinais para revisão humana, não como prova de incidente nem aprovação de segurança.
- [ ] Preserve os logs originais segundo a política de retenção e não altere evidências.
- [ ] Confira que a alteração publicada contém apenas esta lição e seu link no índice.
