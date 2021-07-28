со_всех_интерфейсов от_ip_192.168.46.97 с_содержимым_пакетов сохранять_в_файл_traffic.pcap:

    tcpdump -i any src 192.168.46.97 -X -w /tmp/traffic.pcap
