# scriptstestnet
Здесь просто выложены команды для проверки, диагностики VPS и простой настройки. Чисто для себя

## bbr3 google
оптимизирует использование пропускной способности сети, снижает задержки и может улучшить скорость передачи данных
Вот как загрузить:

```bash
curl -s https://api.github.com/repos/love4taylor/bbr3-kernel-pkg/releases/latest | grep "browser_download_url.*deb" | cut -d : -f 2,3 | tr -d \" | wget -qi -
```
или

```bash
wget $(curl -s https://api.github.com/repos/love4taylor/bbr3-kernel-pkg/releases/latest | jq -r '.assets[] | select(.name | contains ("deb")) | .browser_download_url')
```
Теперь надо установить пакет ядра bbr
```bash
dpkg -i linux-headers-*-l4t-bbr3*.deb && dpkg -i linux-image-*-l4t-bbr3*.deb
```
теперь делаем reboot сервера и включаем bbr3

```bash
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf && echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf && sysctl -p
```

## Тест системы
Yabs — это bash-скрипт, который прогоняет тесты дисков, сети и CPU за одну сессию

```bash
curl -sL https://yabs.sh | bash -s -- -4
```

следующий скрипт поможет понять ПРИМЕРНО какой процент CPU выделен:

```bash
# В threads писать количество ядер процессора
sysbench cpu run --threads=1
```

## Прочее для интернета
Проверка IP сервера на блокировку зарубежными сервисами и чистоту IP:

```bash
bash <(curl -Ls https://IP.Check.Place) -l en
```

Параметры сервера и проверка скорости к зарубежным провайдерам: 

```bash
bash <(curl -Ls https://bench.sh)
```

Гео тест IP (IP Region), проверка региона ютуба и т.д. :

```bash
bash <(wget -qO- https://github.com/Davoyan/ipregion/raw/main/ipregion.sh)
```
