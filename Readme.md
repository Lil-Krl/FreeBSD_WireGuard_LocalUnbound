# FreeBSD VPN-шлюз с принудительным DNS через WireGuard + Unbound DoT + pf

Задание:

> ОС: FreeBSD 14.2  
> VPN: WireGuard (модуль ядра из портов)  
> DNS-защита: Local Unbound (DoT-резолвер)  
> Задание: Настроить FreeBSD как VPN-шлюз. Весь DNS-трафик VPN-клиентов принудительно направлять в Unbound с TLS-пересылкой (Cloudflare/Quad9). Блокировать обычные DNS-запросы (порт 53) вне туннеля с помощью pf.

---

## Схема сети

```
[FreeBSD-Client]  10.10.0.2
        |
        |  WireGuard туннель (UDP 51820, зашифрованно)
        |
[FreeBSD-Gateway]  10.10.0.1 / 192.168.100.1 / NAT
        |
        |  DoT (TCP 853, зашифрованно)
        |
[Cloudflare 1.1.1.1 / Quad9 9.9.9.9]
        |
   [Интернет]
```

**Что происходит с DNS-запросом клиента:**

1. Клиент отправляет DNS-запрос (на любой сервер — 8.8.8.8, 1.1.1.1 или любой другой)
2. Шлюз перехватывает запрос правилом `rdr` в pf — клиент не может обойти это
3. Запрос уходит в локальный Unbound (127.0.0.1:53)
4. Unbound пересылает запрос зашифрованно через DoT на Cloudflare (порт 853)
5. Ответ возвращается клиенту — клиент думает что общался с 8.8.8.8, но реально с Unbound

---

## Этап 0. Настройка виртуальных машин в VirtualBox

В работе использовались две виртуальные машины на базе FreeBSD 14.2.

### FreeBSD-Gateway (шлюз)

Два сетевых адаптера:

| Адаптер | Тип                         | Назначение       |
| ------- | --------------------------- | ---------------- |
| em0     | NAT                         | Выход в интернет |
| em1     | Internal Network (`intnet`) | Связь с клиентом |

### FreeBSD-Client (клиент)

Один сетевой адаптер:

| Адаптер | Тип                         | Назначение      |
| ------- | --------------------------- | --------------- |
| em0     | Internal Network (`intnet`) | Связь со шлюзом |

> ⚠️ Имя `intnet` должно быть одинаковым на обеих машинах — это виртуальный кабель между ними.

**![настройки сети шлюза в VirtualBox](images/adaptersGW.png)**

**![настройки сети клиента в VirtualBox](images/adapterClient.png)**

---

## Этап 1. Настройка шлюза (FreeBSD-Gateway)

### 1.1 Настройка сетевых интерфейсов

После установки FreeBSD настраиваем второй интерфейс `em1` для связи с клиентами и включаем IP-форвардинг:

```sh
echo 'ifconfig_em1="inet 192.168.100.1 netmask 255.255.255.0"' >> /etc/rc.conf
echo 'gateway_enable="YES"' >> /etc/rc.conf
service netif restart
sysctl net.inet.ip.forwarding=1
```

Проверяем результат:

```sh
ifconfig em1
```

**![вывод ifconfig em1 с адресом 192.168.100.1](images/ifconfigEm1.png)**

### 1.2 Установка необходимых пакетов

```sh
pkg update
pkg install -y wireguard-tools nano ldns-utils
```

### 1.3 Загрузка модуля WireGuard

```sh
kldload if_wg
echo 'if_wg_load="YES"' >> /boot/loader.conf
kldstat | grep wg
```

**![вывод kldstat с модулем if_wg](images/kldstat.png)**

---

## Этап 2. Настройка WireGuard

### 2.1 Генерация ключей

Генерируем пары ключей для шлюза и клиента:

```sh
mkdir -p /usr/local/etc/wireguard
chmod 700 /usr/local/etc/wireguard
cd /usr/local/etc/wireguard
wg genkey | tee server.key | wg pubkey > server.pub
wg genkey | tee client.key | wg pubkey > client.pub
chmod 600 server.key client.key
```

Просматриваем ключи:

```sh
echo "=== SERVER PRIVATE ===" && cat server.key
echo "=== SERVER PUBLIC ===" && cat server.pub
echo "=== CLIENT PRIVATE ===" && cat client.key
echo "=== CLIENT PUBLIC ===" && cat client.pub
```

**![все четыре ключа на экране](images/serverPub.png)**

### 2.2 Конфигурационный файл шлюза

Файл `/usr/local/etc/wireguard/wg0.conf` на шлюзе:

```ini
[Interface]
PrivateKey = <server.key>
Address    = 10.10.0.1/24
ListenPort = 51820

[Peer]
PublicKey  = <client.pub>
AllowedIPs = 10.10.0.2/32
```

### 2.3 Запуск WireGuard на шлюзе

```sh
sysrc wireguard_enable="YES"
sysrc wireguard_interfaces="wg0"
service wireguard start
wg show
```

**![вывод wg show на шлюзе — interface wg0, listening port 51820](images/wgshowGW.png)**

---

## Этап 3. Настройка Unbound (DNS over TLS)

### 3.1 Генерация сертификатов управления

```sh
unbound-control-setup
```

### 3.2 Конфигурационный файл Unbound

Файл `/var/unbound/unbound.conf`:

```
server:
  verbosity: 1
  interface: 127.0.0.1
  port: 53
  access-control: 127.0.0.0/8 allow
  access-control: 10.10.0.0/24 allow
  access-control: 192.168.100.0/24 allow
  access-control: 0.0.0.0/0 refuse
  hide-identity: yes
  hide-version: yes
  harden-dnssec-stripped: yes
  prefetch: yes

forward-zone:
  name: "."
  forward-tls-upstream: yes
  forward-addr: 1.1.1.1@853#cloudflare-dns.com
  forward-addr: 1.0.0.1@853#cloudflare-dns.com
  forward-addr: 9.9.9.9@853#dns.quad9.net
```

**Ключевые параметры:**

- `interface: 127.0.0.1` — Unbound слушает только локально, снаружи недоступен
- `access-control` — разрешаем запросы только от VPN-клиентов и локальной сети
- `forward-tls-upstream: yes` — все запросы уходят зашифрованно через DoT
- `forward-addr: 1.1.1.1@853#cloudflare-dns.com` — Cloudflare DoT

### 3.3 Запуск и проверка Unbound

```sh
service local_unbound restart
sockstat -4 | grep unbound
drill @127.0.0.1 google.com
```

**![Unbound слушает на 127.0.0.1:53 && drill возвращает IP адреса google.com](images/sockstatGrep.png)**

---

## Этап 4. Настройка файрвола pf

### 4.1 Конфигурационный файл pf

Файл `/etc/pf.conf`:

```
ext_if  = "em0"
int_if  = "em1"
vpn_if  = "wg0"
vpn_net = "10.10.0.0/24"
lan_net = "192.168.100.0/24"

set skip on lo0
set block-policy drop
scrub in all

# rdr — перехватываем DNS от клиентов → Unbound
# Срабатывает независимо от того какой DNS указал клиент
rdr pass on $int_if proto { udp tcp } \
    from $lan_net to any port 53 \
    -> 127.0.0.1 port 53

rdr pass on $vpn_if proto { udp tcp } \
    from $vpn_net to any port 53 \
    -> 127.0.0.1 port 53

# NAT — клиенты выходят в интернет через em0
nat on $ext_if from $vpn_net to any -> ($ext_if)
nat on $ext_if from $lan_net to any -> ($ext_if)

# Политика по умолчанию
block in  all
block out all

# WireGuard
pass in on $ext_if proto udp to ($ext_if) port 51820 keep state

# SSH
pass in on $ext_if proto tcp to ($ext_if) port 22 keep state

# Исходящий трафик (кроме DNS)
pass out on $ext_if all keep state

# Трафик клиентов
pass in  on $int_if from $lan_net to any keep state
pass out on $int_if to $lan_net keep state
pass in  on $vpn_if from $vpn_net to any keep state
pass out on $vpn_if to $vpn_net keep state

# БЛОКИРУЕМ DNS порт 53 наружу
block out quick on $ext_if proto { udp tcp } from any to any port 53

# Разрешаем DoT порт 853 только для Unbound
pass out on $ext_if proto tcp \
    from ($ext_if) to { 1.1.1.1 1.0.0.1 9.9.9.9 149.112.112.112 } \
    port 853 keep state
```

**Логика правил pf:**

| Правило                             | Что делает                                  |
| ----------------------------------- | ------------------------------------------- |
| `rdr on vpn_if port 53 → 127.0.0.1` | Перехватывает DNS от VPN-клиентов в Unbound |
| `rdr on int_if port 53 → 127.0.0.1` | Перехватывает DNS от LAN-клиентов в Unbound |
| `nat on em0`                        | NAT для выхода клиентов в интернет          |
| `block out port 53`                 | Блокирует незашифрованный DNS наружу        |
| `pass out port 853`                 | Разрешает только DoT для Unbound            |

### 4.2 Применение правил

```sh
sysrc pf_enable="YES"
service pf start
pfctl -f /etc/pf.conf
pfctl -s rules
```

**![вывод pfctl -s rules](images/pfctlRules.png)**

**![вывод pfctl -s nat — rdr и nat правила](images/pfctlNat.png)**

---

## Этап 5. Настройка клиента (FreeBSD-Client)

### 5.1 Настройка сети

```sh
echo 'ifconfig_em0="inet 192.168.100.2 netmask 255.255.255.0"' >> /etc/rc.conf
echo 'defaultrouter="192.168.100.1"' >> /etc/rc.conf
service netif restart
service routing restart
echo "nameserver 192.168.100.1" > /etc/resolv.conf
```

Проверяем связь со шлюзом:

```sh
ping -c 3 192.168.100.1
```

**![пинг до шлюза проходит](images/pingClientGw.png)**

### 5.2 Установка WireGuard на клиенте

```sh
pkg update && pkg install -y wireguard-tools ldns-utils
kldload if_wg
echo 'if_wg_load="YES"' >> /boot/loader.conf
```

### 5.3 Конфигурационный файл клиента

Файл `/usr/local/etc/wireguard/wg0.conf` на клиенте:

```ini
[Interface]
PrivateKey = <client.key>
Address    = 10.10.0.2/32
DNS        = 10.10.0.1

[Peer]
PublicKey  = <server.pub>
Endpoint   = 192.168.100.1:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

**Параметр `AllowedIPs = 0.0.0.0/0`** означает что весь трафик клиента (включая DNS) идёт через туннель на шлюз.

### 5.4 Запуск WireGuard на клиенте

```sh
sysrc wireguard_enable="YES"
sysrc wireguard_interfaces="wg0"
service wireguard start
wg show
```

**![вывод wg show на клиенте — latest handshake показывает что туннель установлен](images/wgShowClient.png)**

---

## Этап 6. Проверка работоспособности

### Проверка 1 — Туннель WireGuard установлен

На **клиенте**:

```sh
wg show
```

Наличие строчки `latest handshake: XX seconds ago` означает что туннель работает.

**![wg show на клиенте с latest handshake](images/wgShowClient.png)**

На **шлюзе**:

```sh
wg show
```

**![wg show на шлюзе с активным пиром](images/wgshowGW.png)**

---

### Проверка 2 — Интернет через VPN туннель работает

На **клиенте**:

```sh
ping -c 4 1.1.1.1
```

**![пинги идут — 0% packet loss](images/ping1111Client.png)**

---

### Проверка 3 — DNS обрабатывается через Unbound на шлюзе

На **клиенте**:

```sh
drill google.com
```

В выводе находим строчку `SERVER:` — там должен быть адрес шлюза `10.10.0.1`. Это доказывает что DNS запрос обработал наш Unbound, а не внешний сервер.

**![вывод drill с SERVER: 10.10.0.1](images/drillGoogle.png)**

---

### Проверка 4 — Порт 53 наружу заблокирован (главная проверка)

На **шлюзе** запускаем прослушивание внешнего интерфейса:

```sh
tcpdump -i em0 port 53
```

На **клиенте** одновременно делаем DNS запросы к разным серверам:

```sh
drill @8.8.8.8 google.com
drill @1.1.1.1 google.com
drill @9.9.9.9 google.com
```

**Результат:** клиент получает ответы (Unbound отвечает вместо реального сервера), но `tcpdump` на шлюзе **молчит** — ни одного пакета на порт 53 наружу не уходит.

Это доказывает что клиент не может обратиться к внешнему DNS напрямую — все запросы перехватываются.

**![tcpdump на em0 молчит пока клиент делает DNS запросы](images/tcpdump.png)**

---

### Проверка 5 — DNS шифруется через DoT (порт 853)

На **шлюзе**:

```sh
tcpdump -i em0 port 853
```

На **клиенте**:

```sh
drill google.com
drill youtube.com
```

**Результат:** в tcpdump видны пакеты между шлюзом и Cloudflare по порту 853 — это зашифрованный DoT. Порт 53 при этом молчит.

**![tcpdump показывает трафик на порт 853 к 1.1.1.1](images/anotherDrill.png)**

## Вывод

В ходе работы был настроен FreeBSD как VPN-шлюз со следующими характеристиками:

- Развёрнут зашифрованный VPN-туннель на базе **WireGuard** между шлюзом и клиентом
- Настроен **Unbound** как локальный DNS-резолвер с пересылкой запросов через **DoT** (DNS over TLS) на Cloudflare (1.1.1.1) и Quad9 (9.9.9.9) по порту 853
- Правила **pf** перехватывают все DNS-запросы клиентов (порт 53) и принудительно направляют их в Unbound — независимо от того какой DNS-сервер указал клиент
- Незашифрованный DNS-трафик (порт 53) полностью заблокирован на внешнем интерфейсе
- Проверка через `tcpdump` подтвердила что ни один DNS-пакет не выходит наружу по порту 53 — все запросы обрабатываются локально через зашифрованный DoT

| Компонент | Порт       | Роль                                           |
| --------- | ---------- | ---------------------------------------------- |
| WireGuard | 51820/UDP  | Зашифрованный туннель клиент ↔ шлюз            |
| Unbound   | 53/TCP+UDP | Локальный DNS для клиентов                     |
| DoT       | 853/TCP    | Зашифрованная пересылка DNS → Cloudflare/Quad9 |
| pf rdr    | —          | Принудительный перехват DNS клиентов → Unbound |
| pf block  | 53         | Блокировка прямого DNS во внешнюю сеть         |
