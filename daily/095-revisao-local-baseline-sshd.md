# Dia 095 — Revisão local de diretivas de hardening do OpenSSH

## Objetivo

Uma revisão periódica do arquivo de configuração do servidor OpenSSH pode ajudar a localizar diretivas explícitas que merecem conferência, como autenticação por senha ou encaminhamentos habilitados. O exemplo abaixo é um verificador estático e somente de leitura: examina um único arquivo local autorizado, não inicia nem controla `sshd`, não acessa a rede, não altera configurações e não imprime valores nem linhas do arquivo.

## Exemplo seguro em Python

Salve como `revisar_baseline_sshd.py`. Execute somente sobre um arquivo de configuração local que você administra ou tem autorização para revisar. A lista de diretivas sinalizadas é um ponto de partida para revisão humana, não uma recomendação universal de configuração:

```python
#!/usr/bin/env python3
import shlex
import sys
from pathlib import Path

# Valores explícitos "yes" que devem ser comparados com a política local.
REVISAR_SE_SIM = {
    "allowagentforwarding",
    "allowtcpforwarding",
    "gatewayports",
    "passwordauthentication",
    "permitrootlogin",
    "permitemptypasswords",
    "x11forwarding",
}


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} ARQUIVO_SSHD_CONFIG", file=sys.stderr)
        return 2

    arquivo = Path(sys.argv[1]).expanduser()
    if arquivo.is_symlink() or not arquivo.is_file():
        print("ERRO: informe um arquivo local regular, não um link simbólico", file=sys.stderr)
        return 2

    try:
        linhas = arquivo.read_text(encoding="utf-8").splitlines()
    except (OSError, UnicodeError):
        print("ERRO: não foi possível ler o arquivo como texto UTF-8", file=sys.stderr)
        return 2

    achados = []
    erros_sintaxe = 0
    for numero, linha in enumerate(linhas, start=1):
        # sshd_config usa # para comentários; valores e o texto original nunca são exibidos.
        conteudo = linha.split("#", 1)[0].strip()
        if not conteudo:
            continue
        try:
            campos = shlex.split(conteudo, comments=False, posix=True)
        except ValueError:
            print(f"REVISAR linha={numero} sintaxe_nao_interpretada")
            erros_sintaxe += 1
            continue
        if len(campos) >= 2 and campos[0].casefold() in REVISAR_SE_SIM:
            if campos[1].casefold() == "yes":
                achados.append((numero, campos[0].casefold()))

    for numero, diretiva in achados:
        print(f"REVISAR linha={numero} diretiva={diretiva} valor=yes")

    if achados or erros_sintaxe:
        print("Compare os achados com a política aprovada e com a configuração efetiva.")
        return 1

    print("NENHUMA_DIRETIVA_EXPLICITA_DA_LISTA_COM_VALOR_YES")
    print("Isso não confirma a configuração efetiva; faça revisão humana.")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### Teste local com dados fictícios

Crie arquivos temporários sob uma pasta sua. Um arquivo fictício com `PasswordAuthentication no` e `PermitRootLogin no` deve retornar 0. Um arquivo com `PasswordAuthentication yes` deve retornar 1 e informar apenas número de linha, nome da diretiva e o valor literal `yes`. Um arquivo vazio também retorna 0, mas a saída esclarece que isso não valida a configuração efetiva. Um caminho inexistente, diretório ou link simbólico deve retornar 2. Confirme que os arquivos permanecem inalterados e que valores arbitrários e comentários não aparecem na saída; remova os arquivos temporários ao terminar.

## Limitações éticas e técnicas

Use o exemplo apenas em arquivos que você administra ou tem autorização explícita para revisar. Não teste contra hosts, endereços ou serviços de terceiros. Esta verificação textual não interpreta toda a gramática do OpenSSH, diretivas `Include`, contexto e precedência de blocos `Match`, padrões de usuário/endereço, opções da linha de comando, valores padrão ou diferenças entre versões. Um resultado sem achados não prova que a configuração efetiva seja segura; um achado tampouco significa automaticamente que a opção seja inadequada ao serviço. Valide a política aprovada, examine a configuração efetiva por procedimento administrativo autorizado e planeje mudanças com revisão, janela e acesso de recuperação. Não desative mecanismos nem aplique alterações automaticamente. Não compartilhe o arquivo completo: ele pode conter nomes internos ou outros dados operacionais.

## Checklist

- [ ] Confirme propriedade ou autorização explícita sobre o arquivo local.
- [ ] Use somente arquivos fictícios em pasta temporária própria para testar.
- [ ] Verifique os códigos de saída 0, 1 e 2, incluindo arquivo vazio, diretório e link simbólico.
- [ ] Confirme que o analisador é somente de leitura e nunca conecta à rede ou executa `sshd`.
- [ ] Confira que a saída não revela conteúdo, caminhos nem valores diferentes de `yes`.
- [ ] Trate achados como sinais para revisão humana da política e da configuração efetiva.
- [ ] Não altere serviços automaticamente nem examine sistemas sem autorização.
- [ ] Revise o diff e publique apenas esta lição e sua entrada no índice.
