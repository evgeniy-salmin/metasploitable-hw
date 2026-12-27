# Домашнее задание к занятию «Уязвимости и атаки на информационные системы» - `Салмин Евгений`


### Задание 1
Скачайте и установите виртуальную машину Metasploitable: https://sourceforge.net/projects/metasploitable/.

Это типовая ОС для экспериментов в области информационной безопасности, с которой следует начать при анализе уязвимостей.

Просканируйте эту виртуальную машину, используя nmap.

Попробуйте найти уязвимости, которым подвержена эта виртуальная машина.

Сами уязвимости можно поискать на сайте https://www.exploit-db.com/.

Для этого нужно в поиске ввести название сетевой службы, обнаруженной на атакуемой машине, и выбрать подходящие по версии уязвимости.

Ответьте на следующие вопросы:

Какие сетевые службы в ней разрешены?
Какие уязвимости были вами обнаружены? (список со ссылками: достаточно трёх уязвимостей)
Приведите ответ в свободной форме.

### Решение 1

Разрешённые службы  и открытые порты:

<img width="551" height="455" alt="1" src="https://github.com/user-attachments/assets/3069ab5c-e3da-482e-8cdb-c2dcb0e66a35" />

<img width="920" height="933" alt="2" src="https://github.com/user-attachments/assets/429c3911-6102-483d-8ba8-5f4d09938d60" />

По результатам сканирования `nmap -A 192.168.47.132` (Metasploitable 2)

```
21/tcp ftp (vsftpd 2.3.4)
22/tcp ssh (OpenSSH 4.7p1)
23/tcp telnet (Linux telnetd)
25/tcp smtp (Postfix smtpd)
53/tcp domain (ISC BIND 9.4.2)
80/tcp http (Apache httpd 2.2.8)
111/tcp rpcbind
139/445/tcp netbios-ssn (Samba smbd 3.0.20-Debian)
512/513/514/tcp rexec/rlogin/rsh
1099/tcp rmiregistry
1524/tcp ingreslock
2049/tcp nfs
2121/tcp ftp (ProFTPD)
3306/tcp mysql
5432/tcp postgresql
5900/tcp vnc
6000/tcp x11
6667/tcp irc (UnrealIRCd)
8180/tcp http (Tomcat)
```
Обнаруженные уязвимости:

1) vsftpd 2.3.4 — backdoor (CVE-2011-2523) — https://www.exploit-db.com/exploits/17491
2) Samba 3.0.20 — username map script RCE — https://www.exploit-db.com/exploits/16320
3) UnrealIRCd — backdoor — https://www.exploit-db.com/exploits/13853

### Задание 2
Проведите сканирование Metasploitable в режимах SYN, FIN, Xmas, UDP.

Запишите сеансы сканирования в Wireshark.

Ответьте на следующие вопросы:

Чем отличаются эти режимы сканирования с точки зрения сетевого трафика?
Как отвечает сервер?
Приведите ответ в свободной форме.

### Решение 2
