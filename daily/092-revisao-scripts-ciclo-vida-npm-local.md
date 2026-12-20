# Dia 092 — Revisão offline de scripts de ciclo de vida do npm

Scripts no campo `scripts` de um `package.json` podem ser executados automaticamente em etapas de instalação ou preparação de um pacote. Antes de adicionar uma dependência ou instalar um projeto, uma revisão local pode identificar nomes de scripts de ciclo de vida que merecem análise humana. Esta verificação é apenas um sinal de atenção: não avalia nem executa os comandos.

## Exemplo seguro em Python

O programa abaixo lê somente o arquivo local indicado, analisa JSON e informa apenas nomes de etapas de ciclo de vida presentes — nunca imprime os comandos. Não usa rede, shell, npm, nem executa scripts. Salve como `revisar_scripts_npm.py`:

```python
#!/usr/bin/env python3
import json
import sys
from pathlib import Path

ETAPAS_SENSIVEIS = {
    "preinstall", "install", "postinstall", "prepare", "prepublish",
    "prepublishOnly", "prepack", "postpack", "dependencies",
}


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} CAMINHO/PARA/package.json", file=sys.stderr)
        return 2

    arquivo = Path(sys.argv[1]).expanduser()
    if not arquivo.is_file():
        print("ERRO: informe um package.json local existente", file=sys.stderr)
        return 2

    try:
        dados = json.loads(arquivo.read_text(encoding="utf-8"))
    except (OSError, UnicodeError, json.JSONDecodeError):
        print("ERRO: não foi possível ler um JSON válido", file=sys.stderr)
        return 2

    if not isinstance(dados, dict):
        print("ERRO: o conteúdo JSON deve ser um objeto", file=sys.stderr)
        return 2

    scripts = dados.get("scripts", {})
    if not isinstance(scripts, dict) or any(
        not isinstance(nome, str) or not isinstance(comando, str)
        for nome, comando in scripts.items()
    ):
        print("ERRO: o campo scripts deve mapear nomes para textos", file=sys.stderr)
        return 2

    sinalizadas = sorted(ETAPAS_SENSIVEIS.intersection(scripts))
    if sinalizadas:
        for etapa in sinalizadas:
            print(f"REVISAR_ETAPA: {etapa}")
        print("Revise o pacote por um processo confiável; os comandos não foram exibidos nem executados.")
        return 1

    print("NENHUM_SCRIPT_DE_CICLO_DE_VIDA_SINALIZADO")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Teste em diretório temporário com dados fictícios: um `package.json` contendo `{"scripts":{"test":"echo teste"}}` deve retornar 0. Outro com `{"scripts":{"postinstall":"comando ficticio"}}` deve retornar 1 e mencionar `postinstall`, sem imprimir `comando ficticio`. Um JSON malformado deve retornar 2. Apague os arquivos temporários ao terminar.

## Limitações éticas e técnicas

Use apenas arquivos de projetos que você administra ou tem autorização explícita para revisar. Uma etapa sinalizada não prova que o pacote é malicioso; scripts legítimos também usam hooks de ciclo de vida. A ausência de sinalização não prova segurança: o verificador não interpreta comandos, configurações npm, dependências, código transitivo, eventos executados por outras ferramentas nem conteúdo remoto. Não instale um pacote só para inspecioná-lo e não execute os comandos encontrados como parte desta revisão. Evite compartilhar `package.json` se contiver dados internos; este exemplo deliberadamente não revela valores de scripts.

## Checklist

- [ ] Confirme autorização para revisar o arquivo e mantenha a análise offline.
- [ ] Use dados fictícios para testar resultados 0, 1 e 2.
- [ ] Confirme que o programa não chama npm, shell ou rede e não executa comandos.
- [ ] Trate cada etapa sinalizada como pedido de revisão humana, não como veredito.
- [ ] Não copie comandos, segredos, caminhos internos ou dados proprietários para saídas públicas.
- [ ] Revise o diff e publique apenas esta lição e sua entrada no índice.
