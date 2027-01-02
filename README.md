# Ethical Hacker Defense Lab

Projeto educacional de **hacking ético defensivo**: um novo guia prático por dia para ajudar pessoas e pequenas equipes a proteger seus sistemas usando Python, Node.js e ferramentas abertas.

## Princípios de segurança

- Use os exemplos apenas em sistemas, arquivos, domínios e redes que você possui ou para os quais tem autorização explícita.
- O projeto não ensina invasão, roubo de credenciais, evasão de controles, exploração de terceiros ou acesso não autorizado.
- Faça backup antes de testar scripts que alterem arquivos.
- Revise cada exemplo em ambiente de testes e adapte-o à sua política de segurança.

## Conteúdo

- `daily/`: um guia prático por dia, com explicação, checklist e código defensivo.
- `python/`: utilitários locais de auditoria e integridade.
- `node/`: exemplos de verificação de dependências e boas práticas.
- `CONTRIBUTING.md`: como sugerir melhorias com responsabilidade.

## Primeiros exemplos

```bash
python3 python/file_integrity.py --help
node node/dependency-audit.js --help
```

Os scripts são deliberadamente limitados a verificações locais e a alvos autorizados.

## Guias diários

- [Dia 001 — Integridade de arquivos](daily/001-integridade-de-arquivos.md)
- [Dia 002 — Detecção local de segredos](daily/002-detectando-segredos-locais.md)
- [Dia 003 — Auditoria local de dependências](daily/003-auditoria-dependencias-locais.md)
- [Dia 004 — Cabeçalhos de segurança locais](daily/004-cabecalhos-seguranca-local.md)
- [Dia 005 — Integridade de backups locais](daily/005-verificacao-integridade-backup-local.md)
- [Dia 006 — Auditoria de permissões locais](daily/006-auditoria-permissoes-locais.md)
- [Dia 007 — Triagem de logs locais](daily/007-triagem-logs-locais.md)
- [Dia 008 — Baseline de configuração local](daily/008-verificacao-baseline-config-local.md)
- [Dia 009 — Revisão da cobertura de MFA](daily/009-revisao-cobertura-mfa-local.md)
- [Dia 010 — Revisão local do ciclo de atualizações](daily/010-revisao-local-ciclo-atualizacoes.md)
- [Dia 011 — Exercício de mesa para resposta a incidentes](daily/011-exercicio-mesa-resposta-incidentes.md)
- [Dia 012 — Minimização de dados em logs locais](daily/012-minimizacao-dados-logs-locais.md)
- [Dia 013 — Revisão local de testes de restauração de backups](daily/013-revisao-local-testes-restauracao.md)
- [Dia 014 — Revisão local de acessos privilegiados](daily/014-revisao-acessos-privilegiados-local.md)
- [Dia 015 — Verificação local da integridade de exportações de logs](daily/015-verificacao-integridade-logs-locais.md)
- [Dia 016 — Revisão de baseline de hardening SSH local](daily/016-revisao-baseline-ssh-local.md)
- [Dia 017 — Revisão defensiva de arquivos ZIP antes da restauração](daily/017-revisao-segura-arquivos-zip-locais.md)
- [Dia 018 — Revisão local da validade de certificados TLS](daily/018-revisao-validade-certificados-tls-locais.md)
- [Dia 019 — Revisão local de permissões de arquivos sensíveis](daily/019-revisao-permissoes-arquivo-sensivel.md)
- [Dia 020 — Verificação local da atualidade de um backup](daily/020-verificacao-atualidade-backup-local.md)
- [Dia 021 — Revisão local de retenção e rotação de logs](daily/021-revisao-retencao-logs-local.md)
- [Dia 022 — Validação local de política de backup](daily/022-validacao-politica-backup-local.md)
- [Dia 023 — Revisão local de alertas de autenticação](daily/023-revisao-alertas-autenticacao-local.md)
- [Dia 024 — Manifesto local de evidências para revisão autorizada](daily/024-manifesto-evidencias-locais.md)
- [Dia 025 — Verificação local de hash de artefatos](daily/025-verificacao-hash-artefatos-locais.md)
- [Dia 026 — Revisão local da consistência temporal de logs](daily/026-revisao-consistencia-temporal-logs.md)
- [Dia 027 — Validação local de restauração de backup](daily/027-validacao-restauracao-backup-local.md)
- [Dia 028 — Revisão local de regras de exclusão Git](daily/028-revisao-regras-exclusao-git-local.md)
- [Dia 029 — Revisão local da cobertura de eventos de auditoria](daily/029-revisao-cobertura-logs-auditoria-local.md)
- [Dia 030 — Revisão local de minimização de dados em logs](daily/030-revisao-minimizacao-dados-logs.md)
- [Dia 031 — Revisão local de permissões de diretório de backup](daily/031-revisao-permissoes-diretorio-backup.md)
- [Dia 032 — Revisão local de política CORS](daily/032-revisao-politica-cors-local.md)
- [Dia 033 — Revisão local da consistência temporal de logs JSONL](daily/033-revisao-integridade-temporal-logs-jsonl.md)
- [Dia 034 — Revisão local de hardening de unidades systemd](daily/034-revisao-hardening-systemd-local.md)
- [Dia 035 — Revisão local de versões fixadas em dependências Python](daily/035-revisao-fixacao-versoes-python-local.md)
- [Dia 036 — Revisão local de privacidade em configurações de logging](daily/036-revisao-privacidade-config-logging-local.md)
- [Dia 037 — Revisão local da completude de um inventário CycloneDX (SBOM)](daily/037-revisao-completude-sbom-local.md)
- [Dia 038 — Validação offline de cadeia de certificados TLS](daily/038-validacao-offline-cadeia-certificados.md)
- [Dia 039 — Revisão local da configuração de sincronização de horário](daily/039-revisao-sincronizacao-horario-local.md)
- [Dia 040 — Revisão local de permissões de configuração](daily/040-revisao-permissoes-config-local.md)
- [Dia 041 — Revisão local de baseline do firewall UFW](daily/041-revisao-baseline-firewall-ufw-local.md)
- [Dia 042 — Revisão local de hardening de Dockerfile](daily/042-revisao-hardening-dockerfile-local.md)
- [Dia 043 — Revisão local de permissões em workflows GitHub Actions](daily/043-revisao-permissoes-workflows-actions-local.md)
- [Dia 044 — Revisão local de referências imutáveis em GitHub Actions](daily/044-revisao-refs-imutaveis-actions-local.md)
- [Dia 045 — Revisão local de artefatos de CI](daily/045-revisao-artefatos-ci-local.md)
- [Dia 046 — Verificação local de isolamento de ambientes Python](daily/046-verificacao-isolamento-python-local.md)
- [Dia 047 — Revisão local de hardening do Docker Compose](daily/047-revisao-hardening-compose-local.md)
- [Dia 048 — Revisão local de permissões de arquivos](daily/048-revisao-permissoes-arquivos-locais.md)
- [Dia 049 — Validação estrita de opções de segurança em JSON local](daily/049-validacao-estrita-configuracao-json-local.md)
- [Dia 050 — Resumo minimizado de eventos de incidentes](daily/050-relatorio-minimizado-incidentes-jsonl.md)
- [Dia 051 — Revisão local da cobertura de eventos de auditoria JSONL](daily/051-revisao-cobertura-eventos-auditoria-jsonl-local.md)
- [Dia 052 — Verificação local de integridade de um banco SQLite](daily/052-verificacao-integridade-sqlite-local.md)
- [Dia 053 — Arquivos temporários privados para auditoria local](daily/053-arquivos-temporarios-privados-auditoria-local.md)
- [Dia 054 — Revisão local de atributos de cookies](daily/054-revisao-atributos-cookies-local.md)
- [Dia 055 — Validação local de checklist de resposta a incidentes](daily/055-validacao-checklist-resposta-incidentes.md)
- [Dia 056 — Revisão local de cache para conteúdo sensível](daily/056-revisao-cache-conteudo-sensivel-local.md)
- [Dia 057 — Revisão local de links simbólicos em área de restauração](daily/057-revisao-links-simbolicos-restauracao-local.md)
- [Dia 058 — Revisão local de arquivos sensíveis no staging do Git](daily/058-revisao-arquivos-sensiveis-staging-git-local.md)
- [Dia 059 — Validação local de `security.txt`](daily/059-validacao-local-security-txt.md)
- [Dia 060 — Revisão offline de proteção de branch](daily/060-revisao-protecao-branch-json-local.md)
- [Dia 061 — Validação local de objetivos de recuperação (RTO/RPO)](daily/061-validacao-local-rto-rpo.md)
- [Dia 062 — Validação local de manifesto de backup](daily/062-validacao-manifesto-backup-local.md)
- [Dia 063 — Revisão local de contas de serviço sem uso recente](daily/063-revisao-contas-servico-inativas-local.md)
- [Dia 064 — Revisão local de permissões efetivas de arquivos](daily/064-revisao-permissoes-efetivas-local.md)
- [Dia 065 — Validação local de digests de imagens de contêiner](daily/065-validacao-digests-imagens-container-local.md)
- [Dia 066 — Revisão local de divergências em inventário de serviços](daily/066-revisao-inventario-servicos-local.md)
- [Dia 067 — Revisão local de ações de resposta a incidentes](daily/067-revisao-acoes-incidentes-local.md)
- [Dia 068 — Validação local de política de capacidade para logs](daily/068-validacao-politica-capacidade-logs-local.md)
- [Dia 069 — Verificação local de integridade de arquivos gzip de logs](daily/069-validacao-integridade-arquivos-gzip-logs.md)
- [Dia 070 — Revisão local da configuração de core dumps](daily/070-revisao-config-core-dumps-local.md)
- [Dia 071 — Revisão local de auditoria do PowerShell](daily/071-revisao-logging-powershell-local.md)
- [Dia 072 — Revisão local do modo de arquivos sensíveis](daily/072-revisao-modo-arquivo-sensivel-local.md)
- [Dia 073 — Revisão local de opções de montagem em `fstab`](daily/073-revisao-opcoes-montagem-fstab-local.md)
- [Dia 074 — Revisão local segura de arquivo TAR antes da restauração](daily/074-revisao-segura-arquivo-tar-local.md)
- [Dia 075 — Verificação local da atualidade de backups](daily/075-verificacao-atualidade-backup-local.md)
- [Dia 076 — Validação local de política de criptografia de backups](daily/076-validacao-politica-criptografia-backup-local.md)
- [Dia 077 — Validação local de prontidão para exercício de resposta a incidentes](daily/077-validacao-prontidao-exercicio-incidentes-local.md)
- [Dia 078 — Validação local de política de upload](daily/078-validacao-politica-upload-local.md)
- [Dia 079 — Revisão local de hardening de manifesto de Pod](daily/079-revisao-hardening-manifesto-pod-local.md)
- [Dia 080 — Validação local de política de retenção de backups](daily/080-validacao-politica-retencao-backups-local.md)
- [Dia 081 — Validação local de política de autenticação](daily/081-validacao-politica-autenticacao-local.md)
- [Dia 082 — Validação local de política do ciclo de vida de chaves de API](daily/082-validacao-politica-ciclo-vida-chaves-api-local.md)
- [Dia 083 — Validação local de plano de comunicação de incidentes](daily/083-validacao-plano-comunicacao-incidentes-local.md)
- [Dia 084 — Validação local de matriz de privilégios mínimos](daily/084-validacao-matriz-privilegios-local.md)
- [Dia 085 — Revisão local de exceções de segurança](daily/085-revisao-excecoes-seguranca-local.md)
- [Dia 086 — Validação local de logs JSONL sem expor eventos](daily/086-validacao-logs-jsonl-local.md)
- [Dia 087 — Validação local de baseline TLS declarativo](daily/087-validacao-baseline-tls-local.md)
- [Dia 088 — Verificação local de manifesto de evidências](daily/088-verificacao-manifesto-evidencias-local.md)
- [Dia 089 — Revisão local de permissões em cópias de backup](daily/089-revisao-permissoes-backup-local.md)
- [Dia 090 — Revisão local de configurações Git de hooks e filtros](daily/090-revisao-configuracoes-hooks-filtros-git-local.md)
- [Dia 091 — Revisão estática de chamadas sensíveis em Python local](daily/091-revisao-estatica-chamadas-python-locais.md)
- [Dia 092 — Revisão offline de scripts de ciclo de vida do npm](daily/092-revisao-scripts-ciclo-vida-npm-local.md)
- [Dia 093 — Revisão local de permissões de gravação em configurações](daily/093-revisao-permissoes-gravacao-config-local.md)
- [Dia 094 — Revisão local de `umask` em scripts de backup sensíveis](daily/094-revisao-umask-backups-sensiveis-local.md)
- [Dia 095 — Revisão local de diretivas de hardening do OpenSSH](daily/095-revisao-local-baseline-sshd.md)
- [Dia 096 — Verificação local de validade de certificado PEM](daily/096-revisao-local-validade-certificado-pem.md)
- [Dia 097 — Revisão local de exclusões de segredos no `.dockerignore`](daily/097-revisao-dockerignore-segredos-local.md)
- [Dia 098 — Revisão local de permissões de arquivos de configuração](daily/098-revisao-permissoes-config-segura-local.md)
- [Dia 099 — Validação local de política CORS declarativa](daily/099-validacao-politica-cors-local.md)
- [Dia 100 — Validação local de integridade de evidências de incidente](daily/100-validacao-integridade-evidencias-incidente-local.md)
- [Dia 101 — Validação offline de cabeçalhos de segurança HTTP](daily/101-validacao-cabecalhos-seguranca-http-local.md)
- [Dia 102 — Validação local de política de rotação de logs](daily/102-validacao-politica-rotacao-logs-local.md)
- [Dia 103 — Validação local de política de timeout de sessão](daily/103-validacao-politica-timeout-sessao-local.md)
- [Dia 104 — Validação local de política de limitação de requisições](daily/104-validacao-politica-rate-limiting-local.md)

## Licença

MIT. Consulte também os avisos de uso autorizado em cada guia.
