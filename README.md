# Guia Completo do Fail2Ban

## O que é Fail2Ban?

O Fail2Ban é um framework de software de prevenção de intrusões (IPS) de código aberto, escrito em Python. Ele atua como um daemon que monitora os arquivos de log do sistema (como `/var/log/auth.log`, `/var/log/apache/access.log`, etc.) em busca de padrões que indiquem atividades maliciosas, como ataques de força bruta, múltiplas falhas de autenticação ou exploração de vulnerabilidades [^1] [^2] [^3].

Quando o Fail2Ban detecta um comportamento suspeito que excede um limite predefinido (por exemplo, 5 tentativas de login falhas em 10 minutos), ele executa uma ação automatizada. A ação mais comum é atualizar as regras do firewall do sistema (como iptables, firewalld ou ufw) para bloquear temporariamente ou permanentemente o endereço IP do invasor [^2] [^4].

### Principais Funcionalidades [^2] [^5]

*   **Monitoramento de Logs**: Analisa logs em tempo real usando expressões regulares (regex) para identificar falhas.
*   **Bloqueio Dinâmico**: Adiciona e remove regras de firewall automaticamente.
*   **Suporte a Múltiplos Serviços**: Pode proteger SSH, Apache, Nginx, Postfix, Dovecot, bancos de dados e qualquer serviço que gere logs.
*   **Ações Personalizáveis**: Além de bloquear IPs, pode enviar alertas por e-mail, notificar serviços externos (como Cloudflare ou AbuseIPDB) ou executar scripts personalizados.
*   **Arquitetura Baseada em Jails**: Utiliza o conceito de "jails" (prisões) para combinar um filtro (o que procurar no log) com uma ação (o que fazer quando encontrar).

## Instalação e Configuração Básica

### Instalação

A instalação do Fail2Ban é simples na maioria das distribuições Linux.

**Debian/Ubuntu:**
```bash
sudo apt update
sudo apt install fail2ban
```

**CentOS/RHEL/Fedora:**
```bash
sudo yum install epel-release
sudo yum install fail2ban
```

**Arch Linux:**
```bash
sudo pacman -S fail2ban
```

### Configuração Inicial

A configuração principal do Fail2Ban reside no diretório `/etc/fail2ban/`. O arquivo de configuração padrão é o `jail.conf`. No entanto, **nunca se deve editar o `jail.conf` diretamente**, pois ele pode ser sobrescrito durante atualizações. A prática recomendada é criar um arquivo `jail.local` ou adicionar configurações no diretório `jail.d/` [^6] [^7].

```bash
# Copiando a configuração padrão para criar o arquivo local
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```

### Estrutura do `jail.local`

O arquivo `jail.local` contém uma seção `[DEFAULT]` que se aplica a todas as jails, seguida por seções específicas para cada serviço (ex: `[sshd]`).

Parâmetros importantes na seção `[DEFAULT]`:

*   `ignoreip`: IPs ou redes que nunca devem ser bloqueados (ex: `127.0.0.1/8 ::1 192.168.1.0/24`).
*   `bantime`: Tempo (em segundos) que um IP ficará bloqueado. Pode usar sufixos como `m` (minutos), `h` (horas), `d` (dias). Ex: `1h`. Um valor de `-1` significa banimento permanente.
*   `findtime`: A janela de tempo na qual as falhas devem ocorrer para acionar um banimento. Ex: `10m`.
*   `maxretry`: O número de falhas permitidas dentro do `findtime` antes de banir o IP.
*   `banaction`: A ação padrão a ser executada (ex: `iptables-multiport`, `ufw`).

Exemplo de configuração básica no `jail.local`:

```ini
[DEFAULT]
ignoreip = 127.0.0.1/8 ::1 10.0.0.5
bantime  = 1h
findtime  = 10m
maxretry = 5
banaction = ufw

[sshd]
enabled = true
port    = ssh
logpath = %(sshd_log)s
backend = %(sshd_backend)s
```

Após qualquer alteração, reinicie o serviço:

```bash
sudo systemctl restart fail2ban
```

## Criando Filtros e Jails Personalizados

O verdadeiro poder do Fail2Ban está na capacidade de criar regras personalizadas para proteger qualquer aplicação.

### 1. Criando o Filtro (Filter)

Os filtros definem as expressões regulares (regex) usadas para encontrar falhas nos logs. Eles são armazenados em `/etc/fail2ban/filter.d/`.

Vamos criar um filtro para bloquear requisições HTTP 404 repetidas (possível varredura de vulnerabilidades). Crie o arquivo `/etc/fail2ban/filter.d/apache-404.conf`:

```ini
[Definition]
# A tag <HOST> é usada pelo Fail2Ban para extrair o IP
failregex = ^<HOST> - .* "(GET|POST|HEAD).*HTTP.*" 404 .*$
ignoreregex =
```

### 2. Criando a Jail

A jail conecta o filtro ao log e define a ação. Adicione o seguinte ao seu `/etc/fail2ban/jail.local` (ou crie um arquivo em `/etc/fail2ban/jail.d/apache-404.conf`):

```ini
[apache-404]
enabled  = true
port     = http,https
filter   = apache-404
logpath  = /var/log/apache2/access.log
maxretry = 10
findtime = 1m
bantime  = 24h
```

Esta configuração bloqueará por 24 horas qualquer IP que gerar 10 erros 404 em 1 minuto.

## Comandos de Gerenciamento (fail2ban-client)

O utilitário `fail2ban-client` é usado para interagir com o daemon do Fail2Ban [^8].

| Comando | Descrição |
|---|---|
| `sudo fail2ban-client status` | Mostra o status geral e a lista de jails ativas. |
| `sudo fail2ban-client status <nome_da_jail>` | Mostra o status detalhado de uma jail específica (ex: `sshd`), incluindo a lista de IPs banidos. |
| `sudo fail2ban-client set <nome_da_jail> banip <IP>` | Bane manualmente um IP em uma jail específica. |
| `sudo fail2ban-client set <nome_da_jail> unbanip <IP>` | Desbane manualmente um IP de uma jail específica. |
| `sudo fail2ban-client unban --all` | Desbane todos os IPs de todas as jails. |
| `sudo fail2ban-client reload` | Recarrega a configuração sem parar o serviço. |
| `sudo fail2ban-client reload <nome_da_jail>` | Recarrega a configuração de uma jail específica. |

### Testando Filtros (fail2ban-regex)

Antes de ativar uma nova jail, é crucial testar a expressão regular do filtro contra o seu arquivo de log usando o `fail2ban-regex` [^9].

```bash
sudo fail2ban-regex /var/log/apache2/access.log /etc/fail2ban/filter.d/apache-404.conf
```

Este comando mostrará quantas linhas no log correspondem à sua regex, ajudando a evitar falsos positivos.

## Conclusão

O Fail2Ban é uma camada de segurança indispensável para servidores expostos à internet. Ao automatizar a resposta a comportamentos anômalos, ele reduz significativamente o risco de comprometimento por ataques de força bruta e varreduras automatizadas. A compreensão de sua estrutura de jails e filtros permite adaptar a proteção para praticamente qualquer serviço.

## Referências

[^1]: [Fail2ban - Wikipedia](https://en.wikipedia.org/wiki/Fail2ban)
[^2]: [How Fail2Ban Works to Protect Services on a Linux Server - DigitalOcean](https://www.digitalocean.com/community/tutorials/how-fail2ban-works-to-protect-services-on-a-linux-server)
[^3]: [Fail2Ban: The Essential Security Tool for Preventing Attacks - DEV Community](https://dev.to/axisinfo_0a61830e06c3c950/fail2ban-the-essential-security-tool-for-preventing-attacks-on-linux-servers-1gkf)
[^4]: [Linux security: Protect your systems with fail2ban - Red Hat](https://www.redhat.com/en/blog/protect-systems-fail2ban)
[^5]: [Fail2ban - ArchWiki](https://wiki.archlinux.org/title/Fail2ban)
[^6]: [How to configure Fail2Ban for common services - Webdock](https://webdock.io/en/docs/how-guides/security-guides/how-configure-fail2ban-common-services)
[^7]: [Fail2ban Server Security Guide: Installation & Configuration - Plesk](https://www.plesk.com/blog/various/using-fail2ban-to-secure-your-server/)
[^8]: [Basic Fail2ban commands - Bornoe.org](https://bornoe.org/blog/2023/09/basic-fail2ban-commands/)
[^9]: [Developing Filters — Fail2Ban documentation](http://fail2ban.readthedocs.org/en/latest/filters.html)
