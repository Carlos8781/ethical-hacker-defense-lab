# Dia 091 — Revisão estática de chamadas sensíveis em Python local

## Objetivo

Uma revisão de código pode procurar padrões que merecem análise adicional antes de uma alteração ser integrada. Este exemplo usa a árvore sintática abstrata (AST) do Python para sinalizar chamadas a `eval`, `exec`, `os.system`, `os.popen` e chamadas explícitas a `subprocess` com `shell=True`. Ele lê somente o arquivo indicado, não executa o código analisado, não usa shell nem rede e imprime apenas números de linha e nomes de padrões — nunca as linhas do arquivo.

## Exemplo seguro em Python

Salve como `revisar_chamadas_python.py` e execute em um arquivo-fonte local que você possui ou está autorizado a revisar:

```python
#!/usr/bin/env python3
import ast
import sys
from pathlib import Path


def chamada(node: ast.Call) -> str | None:
    func = node.func
    if isinstance(func, ast.Name) and func.id in {"eval", "exec"}:
        return func.id
    if isinstance(func, ast.Attribute) and isinstance(func.value, ast.Name):
        if (func.value.id, func.attr) in {
            ("os", "system"), ("os", "popen"),
            ("subprocess", "run"), ("subprocess", "Popen"),
            ("subprocess", "call"), ("subprocess", "check_call"),
            ("subprocess", "check_output"),
        }:
            if func.value.id == "os":
                return f"{func.value.id}.{func.attr}"
            if any(
                keyword.arg == "shell"
                and isinstance(keyword.value, ast.Constant)
                and keyword.value.value is True
                for keyword in node.keywords
            ):
                return f"{func.value.id}.{func.attr}(shell=True)"
    return None


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} ARQUIVO_PYTHON_LOCAL", file=sys.stderr)
        return 2
    arquivo = Path(sys.argv[1]).expanduser()
    if not arquivo.is_file() or arquivo.is_symlink():
        print("ERRO: informe um arquivo regular local, não um link simbólico", file=sys.stderr)
        return 2
    try:
        codigo = arquivo.read_text(encoding="utf-8")
        arvore = ast.parse(codigo, filename=arquivo.name)
    except (OSError, UnicodeError, SyntaxError):
        print("ERRO: não foi possível analisar o arquivo Python", file=sys.stderr)
        return 2

    achados = [
        (node.lineno, padrao)
        for node in ast.walk(arvore)
        if isinstance(node, ast.Call) and (padrao := chamada(node))
    ]
    if not achados:
        print("NENHUM_PADRAO_SINALIZADO; isso não comprova segurança")
        return 0
    for linha, padrao in sorted(achados):
        print(f"REVISAR linha={linha} padrão={padrao}")
    print("Revise o contexto manualmente; nenhum código foi executado.")
    return 1


if __name__ == "__main__":
    raise SystemExit(main())
```

Teste sem dados sensíveis em um diretório temporário: crie um arquivo fictício com `print('ok')` e confirme a saída sem sinalizações; depois crie outro com `subprocess.run(['echo', 'teste'], shell=True)` e confirme a sinalização, sem executar o arquivo de teste. O próprio verificador deve retornar 0 no primeiro caso, 1 no segundo e 2 para argumento inválido. Remova os arquivos temporários ao terminar.

## Limitações éticas e técnicas

Use apenas arquivos locais que você possui ou tem autorização explícita para revisar. O script lê o arquivo como texto e analisa sua sintaxe; não importa módulos nem roda o código analisado. Os padrões sinalizados são indicadores para revisão, não prova de vulnerabilidade: usos podem ser legítimos e depender de validação e contexto. Ausência de sinalização não prova segurança.

A análise é deliberadamente simples e pode deixar de reconhecer aliases, funções reexportadas, chamadas construídas dinamicamente, argumentos posicionais para `shell`, wrappers ou outros padrões perigosos. Não substitui revisão humana, testes, ferramentas de análise de dependências ou controles do ambiente. O arquivo pode conter dados confidenciais: não compartilhe o conteúdo, não rode o analisado e não publique caminhos internos ou segredos. Se a autorização for incerta, pare.

## Checklist

- [ ] Confirme autorização e selecione um arquivo Python local de teste.
- [ ] Use somente arquivos fictícios no teste e não execute o código analisado.
- [ ] Verifique os três resultados esperados: sem sinalização (0), padrão fictício (1) e argumento inválido (2).
- [ ] Confirme que a saída contém apenas linha e padrão, nunca o conteúdo do arquivo.
- [ ] Trate cada sinalização como convite à revisão contextual, não como diagnóstico automático.
- [ ] Considere aliases e outros falsos negativos; complemente com revisão humana autorizada.
- [ ] Não compartilhe arquivos, caminhos internos, credenciais ou dados sensíveis.
- [ ] Revise o diff e publique somente esta lição e sua entrada no índice.
