# Dia 096 — Verificação local de validade de certificado PEM

## Objetivo

Um inventário de certificados pode ajudar a evitar interrupções causadas por certificados expirados ou próximos do vencimento. Este exemplo consulta somente a data `notAfter` de um certificado PEM local usando o comando `openssl x509`; não abre conexões, não modifica arquivos e não lê nem imprime chaves privadas ou o conteúdo completo do certificado. O limite de dias é explícito e a saída informa apenas o resultado e a data.

## Exemplo seguro em Python

Salve como `verificar_validade_certificado.py`. Requer Python 3 e o executável OpenSSL instalado. Passe um único caminho para um certificado público PEM local que você administra ou tem autorização para revisar; opcionalmente, informe o limite de alerta em dias (padrão: 30).

```python
#!/usr/bin/env python3
import re
import subprocess
import sys
from datetime import datetime, timezone
from pathlib import Path


def main() -> int:
    if len(sys.argv) not in (2, 3):
        print(f"Uso: {Path(sys.argv[0]).name} CERTIFICADO_PEM [DIAS_ALERTA]", file=sys.stderr)
        return 2

    try:
        dias_alerta = int(sys.argv[2]) if len(sys.argv) == 3 else 30
    except ValueError:
        print("ERRO: DIAS_ALERTA deve ser um inteiro não negativo", file=sys.stderr)
        return 2
    if not 0 <= dias_alerta <= 3650:
        print("ERRO: DIAS_ALERTA deve estar entre 0 e 3650", file=sys.stderr)
        return 2

    certificado = Path(sys.argv[1]).expanduser()
    if certificado.is_symlink() or not certificado.is_file():
        print("ERRO: informe um arquivo PEM local regular, não um link simbólico", file=sys.stderr)
        return 2

    try:
        resultado = subprocess.run(
            ["openssl", "x509", "-in", str(certificado), "-noout", "-enddate"],
            capture_output=True, text=True, check=False, timeout=10,
        )
    except (OSError, subprocess.TimeoutExpired):
        print("ERRO: OpenSSL indisponível ou a consulta local excedeu o tempo limite", file=sys.stderr)
        return 2
    if resultado.returncode != 0:
        print("ERRO: arquivo não reconhecido como certificado PEM válido", file=sys.stderr)
        return 2

    correspondencia = re.fullmatch(r"notAfter=(.+)\s*", resultado.stdout)
    if not correspondencia:
        print("ERRO: não foi possível interpretar a data do certificado", file=sys.stderr)
        return 2
    try:
        validade = datetime.strptime(correspondencia.group(1), "%b %d %H:%M:%S %Y %Z").replace(tzinfo=timezone.utc)
    except ValueError:
        print("ERRO: formato de data inesperado", file=sys.stderr)
        return 2

    agora = datetime.now(timezone.utc)
    restante = (validade - agora).total_seconds()
    print(f"notAfter_utc={validade:%Y-%m-%dT%H:%M:%SZ}")
    if restante <= 0:
        print("ALERTA: certificado expirado; confirme o estado e siga o processo de renovação aprovado")
        return 1
    if restante <= dias_alerta * 86400:
        print(f"ALERTA: validade restante inferior ou igual a {dias_alerta} dias")
        return 1
    print(f"OK: validade restante superior a {dias_alerta} dias")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### Teste em laboratório local

Em uma pasta temporária própria, gere um certificado autoassinado exclusivamente fictício com validade curta usando OpenSSL (`openssl req -x509 -newkey rsa:2048 -nodes -keyout chave-temporaria.pem -out certificado-temporario.pem -days 1 -subj /CN=lab.invalid`). Execute o script sobre `certificado-temporario.pem` com alerta de 30 dias: deve retornar 1 e mostrar a data `notAfter`. Use um certificado de teste com validade superior ao limite para verificar o retorno 0; um caminho inexistente, diretório, link simbólico, PEM inválido, OpenSSL indisponível e limite não numérico devem produzir erro e retorno 2. Remova imediatamente certificado e chave fictícios ao terminar; jamais use chaves ou certificados de produção para esses testes.

## Limitações éticas e técnicas

Use apenas certificados locais sob sua administração ou autorização explícita. O exemplo não se conecta a hosts ou serviços e não testa certificados remotos. Ele verifica somente a data `notAfter` declarada pelo certificado; não valida cadeia de confiança, emissor, revogação, nome do host, algoritmo, uso pretendido, configuração TLS do serviço ou sincronização do relógio. Um certificado ainda válido pode ser inadequado; um resultado OK não é uma avaliação completa de segurança. Não forneça chave privada ao script, não publique material de certificado interno, e trate a renovação por processo aprovado com plano de reversão.

## Checklist

- [ ] Confirme a autorização e use um arquivo público PEM local, nunca uma chave privada.
- [ ] Teste somente com certificados e chaves fictícios em pasta temporária.
- [ ] Verifique os retornos 0, 1 e 2, além de arquivo inválido, caminho inexistente e link simbólico.
- [ ] Confirme que o comando é somente leitura, local, limitado por timeout e não acessa rede.
- [ ] Confira que a saída contém apenas a data de validade e um resultado, sem conteúdo do certificado.
- [ ] Trate o resultado como uma verificação parcial; use revisão autorizada para cadeia, nomes e configuração efetiva.
- [ ] Não automatize substituição de certificados nem compartilhe dados internos.
- [ ] Revise o diff e publique somente esta lição e sua entrada no índice.
