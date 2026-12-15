# Dia 087 — Validação local de baseline TLS declarativo

## Objetivo

Uma configuração declarativa pode aparentar exigir TLS moderno enquanto deixa a validação do certificado ou do nome do servidor desativada. Este exemplo verifica um pequeno arquivo JSON local que representa uma política fictícia de cliente TLS. Ele não abre sockets, consulta servidores, altera arquivos ou instala dependências. A validação ajuda a identificar opções declaradas incompatíveis com o baseline da equipe antes de uma revisão humana.

## Exemplo seguro em Python

Salve como `validar_tls.py`. O validador aceita somente TLS 1.2 ou TLS 1.3 como versão mínima declarada, exige verificação de certificado e de nome do host habilitadas, e relata apenas erros de política — não imprime o conteúdo do arquivo.

```python
#!/usr/bin/env python3
import json
import sys
from pathlib import Path

VERSOES_ACEITAS = {"TLSv1.2", "TLSv1.3"}


def validar(caminho: Path) -> int:
    try:
        with caminho.open("r", encoding="utf-8") as arquivo:
            politica = json.load(arquivo)
    except (OSError, UnicodeError, json.JSONDecodeError):
        print("ERRO: não foi possível ler um JSON válido do arquivo indicado")
        return 2

    if not isinstance(politica, dict):
        print("REVISAR: a raiz da política deve ser um objeto JSON")
        return 1

    problemas = []
    versao = politica.get("min_tls_version")
    if versao not in VERSOES_ACEITAS:
        problemas.append("min_tls_version deve ser TLSv1.2 ou TLSv1.3")
    if politica.get("verify_certificate") is not True:
        problemas.append("verify_certificate deve ser true")
    if politica.get("verify_hostname") is not True:
        problemas.append("verify_hostname deve ser true")

    if problemas:
        print("REVISAR: baseline TLS declarativo não atende aos critérios:")
        for problema in problemas:
            print(f"- {problema}")
        return 1

    print("OK: os campos declarativos atendem aos critérios didáticos")
    return 0


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} politica.json", file=sys.stderr)
        return 2
    return validar(Path(sys.argv[1]))


if __name__ == "__main__":
    raise SystemExit(main())
```

Crie `politica-lab.json` com dados fictícios:

```json
{
  "min_tls_version": "TLSv1.2",
  "verify_certificate": true,
  "verify_hostname": true
}
```

Execute `python3 validar_tls.py politica-lab.json`. O resultado esperado é `OK` e código de saída 0. Em uma cópia descartável, experimente definir `verify_hostname` como `false` ou a versão mínima como `TLSv1.1`; o programa deve indicar a revisão necessária e terminar com código 1. O código 2 representa erro de uso ou leitura.

## Limitações éticas e técnicas

Use somente arquivos locais de política que você administra ou tem autorização explícita para revisar. Não use este exemplo contra serviços, endpoints ou sistemas de terceiros; ele não realiza conexões e não tenta validar um servidor real. Prefira arquivos sintéticos e não inclua certificados privados, chaves, tokens, nomes internos ou outros segredos no exemplo, na saída ou no controle de versão. Os três campos e versões são critérios didáticos, não substituem os requisitos da organização nem determinam por si só a segurança de uma implementação TLS. Bibliotecas e aplicações podem interpretar configurações de maneiras diferentes, e o script não verifica protocolos negociados, cifras, cadeia de confiança, revogação ou comportamento em execução. Resultado `OK` significa apenas que os campos examinados passaram; confirme o efeito real por revisão autorizada da documentação e dos testes do próprio sistema. Se o escopo ou a autorização forem incertos, pare e consulte o responsável.

## Checklist

- [ ] Confirme autorização, finalidade e escopo do arquivo local.
- [ ] Use um JSON fictício ou minimizado, sem segredos nem dados de produção.
- [ ] Confirme que o script não faz chamadas de rede nem modifica a política.
- [ ] Teste uma política aprovada e casos com versão fraca, verificação de certificado desativada e verificação de hostname desativada.
- [ ] Revise manualmente se os nomes de campos e a baseline correspondem à aplicação administrada.
- [ ] Não trate o resultado como prova de configuração efetiva ou garantia de segurança TLS.
- [ ] Antes de publicar, verifique o diff e confirme que contém apenas esta lição e seu link no índice.
