# Changelog

## [2.0.2] — 2026-12-14

### Correção de detecção (falso-negativo)
- **SUID incomum / GTFOBins lookup**: `COMMON_SUID`/`COMMON_SUID2` usavam `grep -vE` sem âncora contra o **caminho completo**, então qualquer binário cujo caminho contivesse a substring `su` (ex: `/usr/local/bin/bash_suid`) era silenciosamente excluído da detecção — mesmo não sendo `su` de fato. Corrigido para comparar pelo **nome base exato** via `case` (sem regex, sem subshell extra). Esse bug já existia antes desta sessão.

### Performance
- **Eliminada varredura `find / -perm -4000` triplicada**: a detecção de SUID incomum, o lookup de GTFOBins e a correlação SUID+capabilities cada uma refazia a travessia completa do filesystem. Agora computada uma vez e reutilizada (`_SUID_ALL_FILES`) — elimina ~2 travessias completas de `/` por execução (~20s cada em filesystem típico, medido neste host).
- Removido `eval echo "\$$var"` na leitura de variáveis de proxy — substituído por expansão indireta nativa do bash (`${!var}`), sem fork de subshell.

- **Eliminado `stat -c` por arquivo no cache "find / única passagem"**: o bloco que combinava `-writable -o -perm -4000 -o -perm -2000` reverificava cada arquivo gravável via `stat` em userspace para descobrir se era SUID/SGID — potencialmente milhares de forks em hosts com muitos arquivos graváveis, já que o predicado `-perm` do próprio `find` já garante o bit. Dividido em duas varreduras puras (`_SUID_ALL_FILES` reaproveitado + nova `_SGID_ALL_FILES`), sem `-writable` (nunca era consumido — o cache era descartado logo após gerado) e sem `stat` por arquivo; deduplicação entre SUID/SGID feita por comparação de caminho.

### Robustez
- **Vazamento de trap EXIT corrigido**: dois pontos no script faziam `trap '...' 0` para limpar `$FIND_CACHE_DIR`, o que **sobrescrevia** o trap global `_vipera_cleanup` (registrado para EXIT/INT/TERM/HUP). Se o script saísse via `exit` normal nessa janela, qualquer outro temp file já registrado vazava. Corrigido usando o mecanismo existente `_vipera_register_tmp()`.
- Registrados mais 3 arquivos/diretórios temporários (`temp_file` do monitor de 1 min, `SNAP1_FILE` do diff de processos, `_cg_mount` do teste de release_agent) que não tinham cleanup garantido em caso de SIGTERM (ex: watchdog de `--section-timeout`).
- **Bug funcional no check de `sudo needrestart -c`**: o código criava o arquivo de config via `mktemp` (que sempre cria o arquivo) e depois checava `[ ! -e "$config" ]` antes de prosseguir — essa condição era **sempre falsa** no caminho normal (o arquivo acabara de ser criado), pulando silenciosamente a checagem de autorização em todo host onde `mktemp` funcionasse. Corrigido usando `mktemp -u` (gera nome único sem criar o arquivo), alinhado com o comentário original ("o config nunca é criado").

## [2.0.1] — 2026-12-14

### Correções de testes e detecção
- **capabilities/Dockerfile**: corrigido caminho do tcpdump (`/usr/sbin/tcpdump` → `/usr/bin/tcpdump`) no Debian 12; adicionado `libcap2-bin` e `setcap cap_net_raw+eip` / `cap_sys_ptrace+eip`
- **vipera.sh**: adicionado stub inicial de `extra_hit()` antes das funções `check_dbus_policies` / `check_systemd_user_units` para permitir chamadas dentro do bloco `interesting_perms_files` (antes da definição completa na seção *Extra Checks*)
- **run_tests.sh**: padrões de assert do teste `dbus_systemd` atualizados para corresponder ao output real do vipera (`Allow rules in default context`, `Diretorio.*systemd.*gravavel`)

### Lab
- 2 novos containers: `nfs_escape` e `dbus_systemd`
- Suite de testes atualizada: `test_nfs_escape()` e `test_dbus_systemd()`

---

## [2.0.0] — 2026-12-11

### Novas funcionalidades
- `--sarif=<arquivo>` — relatório SARIF 2.1.0 compatível com GitHub Code Scanning
- `--fail-score=<N>` — gate CI/CD: sai com código 1 se score ≥ N
- `--webhook=<url>` — envia JSON de resultados via POST ao final (bloqueado por `--offline`)
- `--offline` — desabilita todo tráfego externo (TCP, ICMP, DNS, webhook)
- `--reuse-cache` — reutiliza cache de `find` de execução anterior
- `--section-timeout=<seg>` — timeout por seção (10–3600 s, padrão 300)
- `--checkpoint=<arquivo>` / `--resume` — checkpoint e retomada de scans longos
- `~/.vipera.conf` — arquivo de configuração persistente com validação de permissão

### Novas detecções
- NFS `no_root_squash`, `no_all_squash`, `*(rw)` e shares via `showmount -e`
- ACLs perigosas em `/etc/shadow`, `/etc/sudoers`, `/root/.ssh/authorized_keys`
- AppArmor em modo **complain** (não enforce) e domínios SELinux permissivos individuais
- D-Bus policies sem restrição de usuário (`context="default"` + `<allow>`)
- Systemd user unit dirs graváveis (`~/.config/systemd/user/`, `/etc/systemd/user/`)
- SSH agent socket hijacking — sockets de outros usuários com permissão de escrita
- Podman rootless com capabilities perigosas ou containers privilegiados
- PATH gravável no crontab de root — hijack via diretório acessível ao usuário atual
- Variáveis de ambiente com alta entropia de Shannon (possíveis segredos não catalogados)
- Diretórios graváveis em `ld.so.conf` — LD_PRELOAD hijack em binários SUID
- Tagging MITRE ATT&CK nas seções (`print_2title`)

### Correções de segurança
- Deduplicação de findings: `extra_hit()` ignora hits idênticos (mesma seção + mensagem) — evita score inflado em detecções redundantes
- Score final limitado a 0 — mitigações (AppArmor, SELinux, seccomp) não produzem mais score negativo; sumário exibe valor ajustado explicitamente
- `--webhook` rejeita destinos internos/localhost (127.x, 10.x, 192.168.x, 169.254.x, *.local) — previne SSRF via argumento CLI
- Section timeout agora funciona via watchdog em background (`print_2title`), cobrindo subshells e loops internos que escapariam de `timeout` externo
- `--sarif` valida path absoluto e rejeita symlinks
- `--checkpoint` valida path absoluto e rejeita symlinks
- `--reuse-cache` verifica uid e permissões antes de reutilizar cache
- `~/.vipera.conf` ignorado se world-writable ou de dono diferente

### Melhorias de saída
- Sumário de mitigações mostra score ajustado explicitamente
- Relatório HTML com escaping completo (XSS-safe)
- JSON com escaping de caracteres de controle

### Lab
- 5 novos containers: `capabilities`, `path_hijack`, `container_escape`, `nfs_escape`, `dbus_systemd`
- `run_tests.sh`: `test_new_flags()` e `test_new_detections()` cobrindo todos os novos recursos
- Dockerfiles com aviso explícito de misconfigurações intencionais

## [1.x] — versões anteriores (linPEAS fork)

Baseado no [linPEAS / PEASS-ng](https://github.com/peass-ng/PEASS-ng).
