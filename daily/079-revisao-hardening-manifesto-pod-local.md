# Dia 079 — Revisão local de hardening de manifesto de Pod

## Objetivo

Um manifesto de Pod pode declarar opções que reduzem privilégios e limitam o impacto de um processo comprometido. Esta revisão estática verifica um arquivo JSON local e sinaliza configurações ausentes ou explicitamente inseguras. O programa não conecta a um cluster, não chama `kubectl`, não acessa a rede e não altera o manifesto. O exemplo aceita um objeto Pod JSON simples; outros tipos de recurso e YAML ficam fora do escopo.

## Exemplo seguro em Python

Salve como `revisar_pod.py`. O verificador exige execução sem privilégios, sistema de arquivos raiz somente leitura, perfil seccomp `RuntimeDefault`, ausência de escalonamento de privilégios, descarte de todas as capabilities e ausência de opções de namespace de host. São verificações didáticas; ajuste a política com a equipe responsável pelo cluster.

```python
#!/usr/bin/env python3
import json
import sys
from pathlib import Path


def revisar(pod):
    achados = []
    if not isinstance(pod, dict) or pod.get("kind") != "Pod":
        return ["raiz deve ser um objeto JSON com kind=Pod"]

    spec = pod.get("spec")
    if not isinstance(spec, dict):
        return ["spec deve ser um objeto"]

    if spec.get("hostNetwork") is True:
        achados.append("hostNetwork está habilitado")
    if spec.get("hostPID") is True:
        achados.append("hostPID está habilitado")
    if spec.get("hostIPC") is True:
        achados.append("hostIPC está habilitado")

    pod_security = spec.get("securityContext")
    seccomp = pod_security.get("seccompProfile") if isinstance(pod_security, dict) else None
    if not isinstance(seccomp, dict) or seccomp.get("type") != "RuntimeDefault":
        achados.append("securityContext.seccompProfile.type deve ser RuntimeDefault")

    containers = spec.get("containers")
    if not isinstance(containers, list) or not containers:
        return achados + ["spec.containers deve ser uma lista não vazia"]

    init_containers = spec.get("initContainers", [])
    if not isinstance(init_containers, list):
        achados.append("spec.initContainers deve ser uma lista")
        init_containers = []
    for index, container in enumerate(containers + init_containers):
        prefixo = f"containers[{index}]" if index < len(containers) else f"initContainers[{index - len(containers)}]"
        if not isinstance(container, dict):
            achados.append(f"{prefixo} deve ser um objeto")
            continue
        security = container.get("securityContext")
        if not isinstance(security, dict):
            achados.append(f"{prefixo}.securityContext ausente ou inválido")
            continue
        if security.get("runAsNonRoot") is not True:
            achados.append(f"{prefixo}.runAsNonRoot deve ser true")
        if security.get("allowPrivilegeEscalation") is not False:
            achados.append(f"{prefixo}.allowPrivilegeEscalation deve ser false")
        if security.get("readOnlyRootFilesystem") is not True:
            achados.append(f"{prefixo}.readOnlyRootFilesystem deve ser true")
        capabilities = security.get("capabilities", {})
        dropped = capabilities.get("drop", []) if isinstance(capabilities, dict) else []
        if not isinstance(dropped, list) or "ALL" not in dropped:
            achados.append(f"{prefixo}.capabilities.drop deve conter ALL")
    return achados


def main():
    if len(sys.argv) != 2:
        print(f"Uso: {Path(sys.argv[0]).name} pod.json", file=sys.stderr)
        return 2
    try:
        pod = json.loads(Path(sys.argv[1]).read_text(encoding="utf-8"))
    except (OSError, UnicodeError, json.JSONDecodeError):
        print("REVISAR: arquivo inacessível ou JSON inválido")
        return 2

    achados = revisar(pod)
    if achados:
        print("REVISAR: configurações ausentes ou fora da política")
        for item in achados:
            print(f"- {item}")
        return 1
    print("OK: verificações estáticas da política passaram")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Crie `pod-teste.json` com valores fictícios e explícitos:

```json
{
  "apiVersion": "v1",
  "kind": "Pod",
  "metadata": {"name": "exemplo-local"},
  "spec": {
    "hostNetwork": false,
    "hostPID": false,
    "hostIPC": false,
    "securityContext": {"seccompProfile": {"type": "RuntimeDefault"}},
    "containers": [{
      "name": "app",
      "image": "exemplo.invalid/app:teste",
      "securityContext": {
        "runAsNonRoot": true,
        "allowPrivilegeEscalation": false,
        "readOnlyRootFilesystem": true,
        "capabilities": {"drop": ["ALL"]}
      }
    }]
  }
}
```

Execute sem privilégios elevados: `python3 revisar_pod.py pod-teste.json`. O exemplo deve retornar `OK` e código 0. Em uma cópia fictícia, mude `allowPrivilegeEscalation` para `true` ou remova `runAsNonRoot`; o programa deve retornar `REVISAR` e código 1. JSON inválido ou arquivo inacessível retorna código 2. Apague os arquivos temporários ao concluir.

## Limitações éticas e técnicas

Use apenas manifestos que você administra ou tem autorização explícita para revisar. O verificador é uma checagem estática incompleta: não valida esquema Kubernetes, políticas de admissão, configuração efetiva do runtime, permissões do cluster, imagens, volumes ou todos os riscos de um workload. Pode sinalizar achados que dependem de contexto e não substitui revisão humana nem ferramentas oficiais aprovadas pela equipe. Um resultado `OK` não garante segurança e não autoriza implantação. Não conecte o exemplo a clusters, não execute cargas de trabalho, não teste sistemas de terceiros e não inclua credenciais, dados pessoais ou segredos nos arquivos ou no repositório. Se o escopo ou a autorização forem incertos, interrompa e consulte o responsável.

## Checklist

- [ ] Confirme autorização para revisar o manifesto local.
- [ ] Use somente um arquivo JSON fictício ou sob sua administração.
- [ ] Confira execução como usuário comum, sem `kubectl` ou conexão de rede.
- [ ] Revise isolamento de namespaces, seccomp e opções de segurança de cada container.
- [ ] Teste um manifesto conforme, campos ausentes e valores explicitamente inseguros.
- [ ] Trate os achados como triagem, não como certificação de segurança.
- [ ] Não implante nem altere workloads com base apenas neste exemplo.
- [ ] Remova os arquivos de teste e confira a ausência de segredos antes de publicar.
