# Dia 076 — Validação local de política de criptografia de backups

## Objetivo

Uma política de backup deve explicitar se a criptografia está habilitada, qual padrão foi aprovado e como a gestão e a recuperação das chaves são revisadas. Este exemplo valida somente um pequeno arquivo JSON local de política, sem abrir backups, acessar cofres de chaves ou fazer conexões de rede. O documento de exemplo contém apenas valores fictícios e não é uma configuração operacional.

## Exemplo seguro em Python

Salve como `validar_politica_backup.py`. O script lê um arquivo JSON informado pelo operador, verifica campos básicos e emite somente resultados genéricos — nunca imprime o conteúdo do arquivo. O conjunto de algoritmos e o limite de rotação são exemplos a adaptar à política formal da organização.

```python
#!/usr/bin/env python3
import argparse
import json
import sys
from pathlib import Path

# Lista ilustrativa. A equipe deve alinhar os valores à política criptográfica aprovada.
ALGORITMOS_APROVADOS = {"AES-256-GCM", "ChaCha20-Poly1305"}


def validar(documento: object, max_rotacao_dias: int) -> list[str]:
    problemas: list[str] = []
    if not isinstance(documento, dict):
        return ["estrutura JSON deve ser um objeto"]

    criptografia = documento.get("encryption")
    if not isinstance(criptografia, dict):
        return ["bloco de criptografia ausente ou inválido"]

    if criptografia.get("enabled") is not True:
        problemas.append("criptografia não está explicitamente habilitada")

    algoritmo = criptografia.get("algorithm")
    if algoritmo not in ALGORITMOS_APROVADOS:
        problemas.append("algoritmo ausente ou fora da lista ilustrativa aprovada")

    rotacao = criptografia.get("key_rotation_days")
    # bool é subtipo de int em Python; excluí-lo explicitamente.
    if isinstance(rotacao, bool) or not isinstance(rotacao, int) or rotacao <= 0:
        problemas.append("intervalo de rotação deve ser um inteiro positivo")
    elif rotacao > max_rotacao_dias:
        problemas.append("intervalo de rotação excede o limite configurado")

    if documento.get("key_access_reviewed") is not True:
        problemas.append("revisão autorizada de acesso às chaves não está confirmada")
    if documento.get("restore_tested") is not True:
        problemas.append("teste de restauração não está confirmado")
    return problemas


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Valida campos de uma política JSON local de criptografia de backup."
    )
    parser.add_argument("politica", type=Path, help="arquivo JSON local autorizado")
    parser.add_argument(
        "--max-rotacao-dias", type=int, default=90,
        help="limite definido pela organização (padrão ilustrativo: 90 dias)",
    )
    args = parser.parse_args()
    if args.max_rotacao_dias <= 0:
        parser.error("--max-rotacao-dias deve ser maior que zero")

    try:
        documento = json.loads(args.politica.read_text(encoding="utf-8"))
    except (OSError, UnicodeError, json.JSONDecodeError):
        print("REVISAR: arquivo inacessível ou JSON inválido")
        return 2

    problemas = validar(documento, args.max_rotacao_dias)
    if problemas:
        print("REVISAR: política não passou nas verificações")
        for problema in problemas:
            print(f"- {problema}")
        return 1

    print("OK: campos obrigatórios da política passaram nas verificações")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Crie uma política fictícia local chamada `politica-teste.json`:

```json
{
  "encryption": {
    "enabled": true,
    "algorithm": "AES-256-GCM",
    "key_rotation_days": 60
  },
  "key_access_reviewed": true,
  "restore_tested": true
}
```

Execute com Python 3, sem privilégios elevados, usando apenas esse arquivo de teste:

```bash
python3 validar_politica_backup.py politica-teste.json --max-rotacao-dias 90
```

O exemplo fictício deve retornar `OK`. Para validar o caminho de alerta, faça uma cópia do JSON, altere `enabled` para `false` ou aumente o intervalo além do limite e confirme que o resultado é `REVISAR`. Não use material de produção para esses testes.

## Limitações éticas e técnicas

Use o script somente em arquivos locais sob sua administração ou com autorização explícita. Ele não acessa rede, serviços de armazenamento, backups ou chaves criptográficas; não prova que os dados estão cifrados, que o algoritmo foi implementado corretamente nem que a chave pode ser recuperada. O nome do algoritmo, intervalo e confirmações são metadados declarados e podem estar incorretos. A lista e o limite são ilustrações, não recomendações universais: valide-os com a política criptográfica, requisitos legais e responsáveis da organização. Nunca inclua segredos, chaves, identificadores sensíveis ou dados reais no JSON ou em saídas públicas. Para mudança de política ou teste de restauração real, siga o processo de aprovação e use ambiente controlado.

## Checklist

- [ ] Confirme autorização e use um JSON fictício em diretório temporário local.
- [ ] Compare os algoritmos e o limite configurados com a política aprovada da organização.
- [ ] Confirme que criptografia e revisão de acesso às chaves estão declaradas como habilitadas/revisadas.
- [ ] Verifique que a rotação é positiva e dentro do limite definido localmente.
- [ ] Teste casos válidos e inválidos sem acessar chaves nem dados de backup.
- [ ] Trate `OK` como validação de campos, não como evidência de criptografia efetiva ou restauração bem-sucedida.
- [ ] Não publique segredos; apague os arquivos fictícios temporários após o exercício.
