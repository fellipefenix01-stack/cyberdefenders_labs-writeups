# 🌐 Network Forensics Track — CyberDefenders

Repositório de investigações e *write-ups* focados na trilha de **Network Forensics** do [CyberDefenders](https://cyberdefenders.org/tracks/network-forensics/). O objetivo desta seção é documentar a análise de capturas de tráfego de rede (`.pcap`), reconstrução de sessões, identificação de canais de Comando e Controle (C2), exfiltração de dados e extração de artefatos maliciosos em trânsito.

---

## 🛠️ Ferramentas e Protocolos Abordados

* **Análise de Pacotes e Fluxos:** Wireshark, TShark, NetworkMiner, Brim/Zui
* **IDS / Logs de Rede:** Zeek, Suricata, Snort
* **Decodificação e Triagem:** CyberChef, Python (`scapy` / `dpkt`), `tcpflow`
* **Protocolos Investigados:** HTTP/HTTPS, DNS, SMB, FTP, SMTP, ICMP, ARP

---

## 📋 Laboratórios Resolvidos

| # | Nome do Lab | Dificuldade | Protocolos / Foco Principal | Ferramentas | Relatório |
| :---: | :--- | :---: | :--- | :--- | :---: |
| 01 | *[PsExec Hunt Lab]* | `Easy` | Ex: `HTTP`, `FTP`, `Credenciais em texto claro` | `Wireshark` | [Ler Write-up](./nome-do-lab-01/README.md) |
| 02 | *[Nome do 2º Lab]* | `Medium` | Ex: `DNS Tunneling`, `C2`, `Exfiltração` | `Wireshark`, `CyberChef` | [Ler Write-up](./nome-do-lab-02/README.md) |
