# Dia 071 — Revisão local de auditoria do PowerShell
O registro de blocos de script do PowerShell pode apoiar a detecção e a investigação de incidentes em estações e servidores Windows administrados pela organização. A revisão deve confirmar a configuração aprovada e também avaliar acesso, retenção e tratamento dos eventos: conteúdos registrados podem conter dados sensíveis. Este guia valida uma representação JSON sanitizada e fictícia da política; não consulta o Registro do Windows, não habilita auditoria e não envia dados.

## Exemplo seguro em Python
Salve como `validate_powershell_audit.py`. O validador aceita somente três opções booleanas explícitas. `script_block_logging` representa a opção de registro de blocos de script; `module_logging` representa o registro de módulos conforme a política da organização. A necessidade e o escopo de cada opção devem ser definidos por responsáveis autorizados.
```python
import json
import sys
from pathlib import Path

EXPECTED_KEYS = {"script_block_logging", "module_logging", "invocation_logging"}

def validate(path: Path) -> list[str]:
    data = json.loads(path.read_text(encoding="utf-8"))
    if not isinstance(data, dict):
        raise ValueError("a raiz deve ser um objeto JSON")
    if set(data) != EXPECTED_KEYS:
        raise ValueError("informe exatamente as três opções de auditoria esperadas")
    if any(type(value) is not bool for value in data.values()):
        raise ValueError("cada opção deve ser true ou false")

    findings = []
    for key, label in (
        ("script_block_logging", "registro de blocos de script"),
        ("module_logging", "registro de módulos"),
        ("invocation_logging", "registro de invocações"),
    ):
        state = "habilitado" if data[key] else "desabilitado"
        findings.append(f"{label}: {state}; comparar com a política aprovada.")
    return findings

if __name__ == "__main__":
    if len(sys.argv) != 2:
        raise SystemExit("Uso: python3 validate_powershell_audit.py <politica-sanitizada.json>")
    try:
        for finding in validate(Path(sys.argv[1])):
            print(finding)
    except (OSError, UnicodeError, json.JSONDecodeError, ValueError) as exc:
        raise SystemExit(f"Política inválida ou ilegível: {exc}")
```

Exemplo fictício de `politica-demo.json`:
```json
{
  "script_block_logging": true,
  "module_logging": true,
  "invocation_logging": false
}
```
Execute `python3 validate_powershell_audit.py politica-demo.json`. A saída apresenta apenas os estados recebidos; não determina se a política é suficiente nem confirma que os eventos estão sendo coletados ou protegidos.

## Teste local
O teste abaixo usa somente dados sintéticos em diretório temporário e verifica uma configuração válida, valores com tipo incorreto e opções inesperadas. Não acessa Windows nem usa rede.
```bash
python3 - <<'PY'
import json
from pathlib import Path
from tempfile import TemporaryDirectory
from validate_powershell_audit import validate
valid = {
    "script_block_logging": True,
    "module_logging": True,
    "invocation_logging": False,
}
with TemporaryDirectory() as folder:
    path = Path(folder) / "policy.json"
    path.write_text(json.dumps(valid), encoding="utf-8")
    assert len(validate(path)) == 3
    path.write_text(json.dumps({**valid, "module_logging": 1}), encoding="utf-8")
    try:
        validate(path)
    except ValueError as exc:
        assert "true ou false" in str(exc)
    else:
        raise AssertionError("valor numérico deveria ser rejeitado")
    path.write_text(json.dumps({**valid, "extra": False}), encoding="utf-8")
    try:
        validate(path)
    except ValueError as exc:
        assert "exatamente" in str(exc)
    else:
        raise AssertionError("opção inesperada deveria ser rejeitada")
print("Testes sintéticos aprovados.")
PY
```

## Limitações éticas e técnicas
- Use a revisão somente em dispositivos e políticas que você administra ou para os quais tenha autorização explícita. O exemplo analisa apenas um arquivo fictício ou sanitizado, sem rede, alteração de sistema ou acesso a contas.
- Nunca inclua no arquivo de teste scripts reais, conteúdo de eventos, caminhos internos, dados pessoais, tokens ou outras informações confidenciais. O guia não requer nem publica logs reais.
- O registro de blocos e módulos pode capturar conteúdo sensível. Avalie minimização, permissões de leitura, retenção, integridade e acesso aos eventos com a equipe de segurança e privacidade.
- O registro de invocações pode aumentar volume e exposição de dados; habilitá-lo exige justificativa, teste e aprovação conforme a política local. Não altere configurações de produção como consequência automática deste exemplo.
- A validação verifica somente a forma e os valores declarados num JSON. Não lê políticas efetivas do Windows, não prova que o pipeline de logs funciona e não substitui auditoria, teste de alertas ou gestão de mudanças.
- Se encontrar uma divergência, documente-a sem copiar conteúdo sensível e encaminhe-a ao responsável autorizado; não tente contornar controles ou ampliar acesso.

## Checklist
- [ ] Confirme autorização, escopo, proprietário do dispositivo e política aplicável.
- [ ] Comece com JSON sintético; não use eventos ou scripts reais no teste nem no repositório.
- [ ] Execute o validador e confirme a rejeição de tipos ou opções fora do formato esperado.
- [ ] Compare os estados com o padrão aprovado e avalie acesso, retenção, integridade e minimização dos eventos.
- [ ] Avalie separadamente riscos e volume de cada categoria de registro, especialmente invocações e conteúdo de scripts.
- [ ] Encaminhe lacunas à equipe responsável; qualquer mudança exige aprovação, teste controlado e plano de reversão.
- [ ] Não publique logs, políticas internas não sanitizadas, dados pessoais ou segredos.
