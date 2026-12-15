# 2026-12-15 — Montei meu laboratório de pentest 🧪

Primeiro grande marco da jornada: um ambiente de prática **isolado e funcionando**.

## O que montei
- **VMware Workstation** no Windows 11 (notebook com 16 GB de RAM)
- **Kali Linux** — máquina atacante
- **Metasploitable 2** — máquina-alvo, vulnerável de propósito
- **Rede Host-only** — isolada, sem internet

## Passo a passo
1. Verifiquei se o PC aguentava (memória, disco e virtualização).
2. Criei um *snapshot* limpo do Kali.
3. Baixei e extraí o Metasploitable 2.
4. Abri o alvo no VMware.
5. Coloquei as duas VMs em **rede Host-only** (isolada).
6. Liguei as máquinas, descobri o IP do alvo e testei a conexão com `ping`.
7. Confirmei o isolamento: `ping google.com` **falha de propósito** (sem internet = seguro).
8. Tirei *snapshots* limpos das duas máquinas.

## O que aprendi
- Diferença entre **NAT**, **Bridged** e **Host-only**.
- Por que uma máquina vulnerável **nunca** pode tocar a internet.
- Usar `ip a` e `ifconfig` para descobrir endereços de rede.
- Usar `ping` para testar se duas máquinas se enxergam.
- *Snapshots* como rede de segurança para voltar ao estado limpo.

## Próximo passo
Primeiro scan com **Nmap** mirando o alvo, para "enxergar" portas e serviços.

---

⚖️ Ambiente próprio e isolado. As credenciais e os IPs citados são padrão de laboratório e não têm valor fora dele.
