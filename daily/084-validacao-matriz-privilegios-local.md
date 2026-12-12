# Dia 084 — Validação local de matriz de privilégios mínimos

## Objetivo

Uma matriz de autorização documenta quais permissões cada função de uma aplicação deve ter. Uma revisão periódica pode identificar concessões acima do necessário antes que se tornem configuração efetiva. Este exemplo valida um pequeno JSON didático contra uma matriz permitida escrita no próprio código. Não consulta usuários, serviços, diretórios, nuvem ou sistemas de autorização.

## Exemplo seguro em Python

Salve como `validar_matriz.py`. Os papéis e permissões abaixo são fictícios. A lista permitida é apenas uma demonstração; substitua-a somente com base em uma política aprovada que você administra.

```python
#!/usr/bin/env python3
import json
import sys
from pathlib import Path

# Matriz demonstrativa, não uma recomendação universal.
PERMISSOES_POR_PAPEL = {
    "viewer": {"report.read"},
    "operator": {"report.read", "job.start"},
    "administrator": {"report.read", "job.start", "policy.manage"},
}


def validar(documento):
    if not isinstance(documento, dict) or set(documento) != {"assignments"}:
        return ["raiz deve conter somente a propriedade assignments"]

    atribuicoes = documento["assignments"]
    if not isinstance(atribuicoes, list) or not atribuicoes:
        return ["assignments deve ser uma lista não vazia"]

    erros = []
    papeis_vistos = set()
    for indice, item in enumerate(atribuicoes):
        local = f"assignments[{indice}]"
        if not isinstance(item, dict) or set(item) != {"role", "permissions"}:
            erros.append(f"{local} deve conter somente role e permissions")
            continue

        papel = item["role"]
        if not isinstance(papel, str) or papel not in PERMISSOES_POR_PAPEL:
            erros.append(f"{local}.role não pertence à matriz didática")
            continue
        if papel in papeis_vistos:
            erros.append(f"{local}.role está duplicado")
        papeis_vistos.add(papel)

        permissoes = item["permissions"]
        if not isinstance(permissoes, list) or any(not isinstance(p, str) for p in permissoes):
            erros.append(f"{local}.permissions deve ser uma lista de strings")
            continue
        if len(permissoes) != len(set(permissoes)):
            erros.append(f"{local}.permissions contém duplicatas")
        if "*" in permissoes:
            erros.append(f"{local} não pode usar permissão curinga")
        excedentes = set(permissoes) - PERMISSOES_POR_PAPEL[papel]
        if excedentes:
            erros.append(f"{local} contém permissões fora da matriz permitida")

    return erros


def main():
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} matriz.json", file=sys.stderr)
        return 2
    try:
        documento = json.loads(Path(sys.argv[1]).read_text(encoding="utf-8"))
    except (OSError, UnicodeError, json.JSONDecodeError):
        print("REVISAR: arquivo inacessível ou JSON inválido")
        return 2

    erros = validar(documento)
    if erros:
        print("REVISAR: matriz fora dos critérios didáticos")
        for erro in erros:
            print(f"- {erro}")
        return 1
    print("OK: matriz atende aos critérios didáticos")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Crie um arquivo local `matriz-ficticia.json`:

```json
{
  "assignments": [
    {"role": "viewer", "permissions": ["report.read"]},
    {"role": "operator", "permissions": ["report.read", "job.start"]}
  ]
}
```

Execute `python3 validar_matriz.py matriz-ficticia.json`. A matriz demonstrativa válida retorna `OK` e código 0. Para testar uma concessão acima do exemplo, adicione `policy.manage` ao papel `operator`; a validação retorna `REVISAR` e código 1. Papel desconhecido, curinga ou JSON malformado também deve ser rejeitado. Caminho inacessível ou JSON inválido retorna código 2. Use somente dados fictícios durante os testes.

## Limitações éticas e técnicas

Use a validação somente para revisar uma política que você administra ou tem autorização explícita para avaliar. O script verifica dados locais contra uma matriz didática codificada no exemplo; não descobre permissões efetivas, herança, grupos, controles de acesso ou a configuração de qualquer produto. Não o conecte a APIs nem inclua nomes reais, identificadores internos, tokens ou dados de usuários. Os papéis e permissões permitidos precisam ser definidos e aprovados pelos responsáveis do sistema. `OK` confirma somente que o JSON coincide com esta pequena matriz, não que a política seja segura ou esteja corretamente aplicada. Se o escopo ou a autorização forem incertos, interrompa e consulte o responsável.

## Checklist

- [ ] Confirme autorização para revisar a matriz sob sua responsabilidade.
- [ ] Use papéis e permissões fictícios no exemplo e nos testes.
- [ ] Execute localmente, como usuário comum, sem conexão de rede.
- [ ] Compare cada concessão com a matriz aprovada e investigue permissões excessivas por processo autorizado.
- [ ] Teste um caso permitido, uma permissão excedente, um papel desconhecido, curinga e JSON inválido.
- [ ] Interprete `OK` apenas como validação estrutural contra a matriz demonstrativa.
- [ ] Não tente alterar contas, contornar controles ou consultar sistemas de terceiros.
- [ ] Apague os arquivos temporários e confirme que nenhum segredo ou dado pessoal será publicado.
