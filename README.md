# configuracao-de-backup-tivit

## Objetivo

Configura a rede de backup e instala o agente do CommVault em uma VM (Linux ou Windows) hospedada no datacenter "SP" (site operado pela Tivit, fornecedor terceirizado de hospedagem): reserva um IP na faixa de backup via IPAM, adiciona uma interface de rede dedicada na VM (vCenter), configura o SO para usá-la e instala/roda o agente do CommVault.

## Como funciona

- `playbook.yml`: fluxo principal. Verifica se a VM já tem interface de backup (`checa_if`), adiciona a rede de backup na VM via vCenter (`rochester01`), detecta se o host é Linux ou Windows (`inventory`) e importa `linux.yml`/`windows.yml` conforme o caso. A instalação do CommVault via `comm_linux.yml`/`comm_windows.yml` está desativada (comentada) no momento.
- `roles/checa_if`: consulta o vCenter e aborta o playbook se a VM já tiver uma interface de rede de backup.
- `roles/rochester01`: identifica a interface de rede de backup (vDS-BACKUP-A) e adiciona a rede via vCenter.
- `roles/ipam`: reserva um IP livre na subnet de backup via API de um IPAM interno.
- `roles/config_linux`/`roles/config_windows`: identificam a interface de rede recém-adicionada pelo MAC, configuram o IP reservado, rotas estáticas e (no Linux) o arquivo `ifcfg`/rota persistente.
- `roles/instala_linux`/`roles/instala_windows`: aplicam políticas de cripto (Linux), baixam e instalam o agente do CommVault a partir de um fileserver interno.
- `comm_linux.yml`/`comm_windows.yml`: playbooks avulsos (não usados pelo fluxo principal atualmente) que autenticam no Commcell do CommVault.

## Requisitos

- Acesso ao vCenter (`community.vmware`).
- Acesso a um IPAM interno via API HTTP.
- Acesso a um fileserver interno para download do instalador do CommVault.
- `group_vars/all.yml` preenchido com as credenciais reais e protegido com `ansible-vault`.

## Uso

```bash
ansible-playbook playbook.yml -e "servidor=NOME-DO-SERVIDOR"
```

## Variáveis

Ver `group_vars/all.example.yml`: `vcenter`, `userd`/`passd` (vCenter e WinRM), `api`/`token` (IPAM), `tower_user_name` (identificação da chamada ao IPAM), `commvault_webserver`/`commvault_auth_token` (autenticação no Commcell, usada por `comm_linux.yml`/`comm_windows.yml`).

## Segurança

- **Um token real de autenticação do CommVault** (`auth_token`) e o IP interno real do Commcell estavam hardcoded em texto plano em `comm_linux.yml`/`comm_windows.yml` — arquivos não incluídos no fluxo principal atualmente, mas ainda presentes no repositório. Convertidos nas variáveis `commvault_auth_token`/`commvault_webserver`. **Recomenda-se rotacionar esse token.**
- Uma role inteira (`roles/sintra01`) era um artefato de cópia-e-cola de outro projeto (`configuracao-de-backup-alphaville`), não referenciada pelo playbook principal (que usa `rochester01`) e ainda continha o nome do datacenter do outro projeto (`Alphaville`) — removida por ser código morto/não utilizado.
- Hostnames internos reais genericizados: o IPAM (`ipam.orizon.com.br`), o domínio de busca de rede de backup (`prod.bkp.orizon.local`), um fileserver usado para distribuir instaladores (`jaen04.orizon.local` → `fileserver3.example.local`) e um fileserver de banco de dados citado em um comentário morto (`servdbhdev.orizon.local` → `dbserver1.example.local`).
- Um nome de pessoa real (`JULIO`), presente em um caminho UNC dentro de uma task comentada (código morto), foi removido/genericizado.
- Dois hostnames reais de media agents do CommVault e seus IPs internos, usados em entradas de `/etc/hosts`, foram genericizados.
- Faixas de IP privadas reais (`172.20.27.x`, `172.16.100.x`, `172.20.10.x`, `172.18.60.x`) genericizadas para `10.x` (mesmos octetos finais). Uma faixa de IP **pública** real (`200.185.5.0/25`) — já vista em outro projeto desta migração — foi genericizada para `203.0.113.0/25` (faixa de documentação RFC 5737).
- Um nome de conexão NetworkManager (`tvt_bkp`, abreviação da Tivit, o fornecedor terceirizado real deste site) foi renomeado para `bkp_net`.
- `group_vars/all.yml`, inteiramente cifrado com Ansible Vault, foi removido do repositório. Copie `group_vars/all.example.yml`, preencha com os valores reais e criptografe com `ansible-vault encrypt` antes do uso.
- O README original era o template padrão do GitLab, ainda não preenchido, e referenciava a URL real do GitLab interno da empresa — substituído por este README com o conteúdo real do projeto.
