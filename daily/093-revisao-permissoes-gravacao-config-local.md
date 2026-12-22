# Dia 093 — Revisão local de permissões de gravação em configurações

## Objetivo

Permissões que permitem a usuários além do proprietário alterar arquivos de configuração podem facilitar mudanças não autorizadas em um sistema. Esta revisão local sinaliza arquivos regulares com bits de gravação para grupo ou outros em uma pasta escolhida. O verificador é somente leitura: não muda permissões, não segue links simbólicos, não acessa rede e não executa os arquivos examinados.

## Exemplo seguro em Python

Salve como `revisar_gravacao_config.py` e use somente em uma pasta local que você administra ou tem autorização explícita para revisar:

```python
#!/usr/bin/env python3
import os
import stat
import sys
from pathlib import Path


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} DIRETORIO_LOCAL", file=sys.stderr)
        return 2

    raiz = Path(sys.argv[1]).expanduser()
    if raiz.is_symlink() or not raiz.is_dir():
        print("ERRO: informe um diretório local existente, não um link simbólico", file=sys.stderr)
        return 2

    sinalizados = []
    try:
        for atual, diretorios, arquivos in os.walk(raiz, followlinks=False):
            # Não percorra diretórios que sejam links simbólicos.
            base = Path(atual)
            diretorios[:] = [nome for nome in diretorios if not (base / nome).is_symlink()]
            for nome in arquivos:
                caminho = base / nome
                try:
                    info = caminho.lstat()
                except OSError:
                    print("ERRO: não foi possível inspecionar todos os itens", file=sys.stderr)
                    return 2
                if stat.S_ISREG(info.st_mode) and info.st_mode & (stat.S_IWGRP | stat.S_IWOTH):
                    sinalizados.append((caminho.relative_to(raiz), stat.S_IMODE(info.st_mode)))
    except OSError:
        print("ERRO: não foi possível inspecionar o diretório", file=sys.stderr)
        return 2

    if not sinalizados:
        print("NENHUM_ARQUIVO_REGULAR_GRAVAVEL_POR_GRUPO_OU_OUTROS")
        return 0

    for relativo, modo in sorted(sinalizados):
        print(f"REVISAR caminho={relativo} modo={modo:04o}")
    print("Sinalizações exigem revisão contextual; nenhum arquivo foi alterado.")
    return 1


if __name__ == "__main__":
    raise SystemExit(main())
```

### Teste local com dados fictícios

Em um diretório temporário próprio, crie um arquivo fictício com permissão `0600` e confirme retorno 0. Crie outro arquivo fictício com permissão `0664` e confirme retorno 1 com indicação do caminho relativo e modo, sem alteração dos arquivos. Um argumento ausente ou que não seja um diretório deve resultar em retorno 2. Remova o diretório de teste ao terminar. O verificador não requer privilégios elevados.

## Limitações éticas e técnicas

Execute apenas em diretórios locais sob sua responsabilidade ou com autorização explícita. Uma permissão gravável por grupo/outros pode ser intencional; avalie identidade do grupo, finalidade do arquivo, controles do sistema e política aplicável antes de qualquer correção. Este utilitário apenas sinaliza bits de modo POSIX e não avalia ACLs, permissões efetivas em todos os sistemas, montagens, identidade dos usuários, atributos estendidos nem conteúdo. Pode haver alterações concorrentes durante a leitura. Ausência de sinalizações não prova que o diretório está seguro. Não use os resultados para acessar ou alterar arquivos de terceiros; não publique caminhos internos ou dados sensíveis.

## Checklist

- [ ] Confirme propriedade ou autorização explícita para revisar o diretório local.
- [ ] Teste apenas com arquivos fictícios e permissões controladas (0600 e 0664).
- [ ] Confirme os códigos de saída 0, 1 e 2 e que a execução não modifica arquivos.
- [ ] Revise os caminhos sinalizados manualmente; não presuma que cada caso é vulnerável.
- [ ] Considere limitações de ACLs e permissões efetivas específicas do sistema operacional.
- [ ] Não execute com privilégios elevados, não exponha caminhos sensíveis e não publique segredos.
- [ ] Revise o diff e publique somente esta lição e sua entrada no índice.
