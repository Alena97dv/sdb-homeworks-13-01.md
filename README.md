# Домашнее задание к занятию "`Уязвимости и атаки на информационные системы`" - `Павлова Алена`



---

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


1. Какие сетевые службы в ней разрешены?
```
21/tcp   open  ftp         vsftpd 2.3.4
22/tcp   open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
23/tcp   open  telnet      Linux telnetd
25/tcp   open  smtp        Postfix smtpd
53/tcp   open  domain      ISC BIND 9.4.2
80/tcp   open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
111/tcp  open  rpcbind     2 (RPC #100000)
139/tcp  open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
445/tcp  open  netbios-ssn Samba smbd 3.0.20-Debian (workgroup: WORKGROUP)
512/tcp  open  exec        netkit-rsh rexecd
513/tcp  open  login       OpenBSD or Solaris rlogind
514/tcp  open  shell       Netkit rshd
1099/tcp open  java-rmi    GNU Classpath grmiregistry
1524/tcp open  bindshell   Metasploitable root shell
2049/tcp open  nfs         2-4 (RPC #100003)
2121/tcp open  ftp         ProFTPD 1.3.1
3306/tcp open  mysql       MySQL 5.0.51a-3ubuntu5
5432/tcp open  postgresql  PostgreSQL DB 8.3.0 - 8.3.7
5900/tcp open  vnc         VNC (protocol 3.3)
6000/tcp open  X11         (access denied)
6667/tcp open  irc         UnrealIRCd
8009/tcp open  ajp13       Apache Jserv (Protocol v1.3)
8180/tcp open  http        Apache Tomcat/Coyote JSP engine 1.1
```




2. Какие уязвимости были вами обнаружены? (список со ссылками: достаточно трёх уязвимостей)

```
21/tcp   open  ftp         vsftpd 2.3.4 
vsftpd 2.3.4 - Backdoor Command Execution (Metasploit) - (Выполнение команды бэкдора)
```
[vsftpd 2.3.4 - Backdoor Command Execution](https://www.exploit-db.com/exploits/17491)


```
53/tcp   open  domain      ISC BIND 9.4.2 
ISC BIND 9.4.1 < 9.4.2 - Remote DNS Cache Poisoning (Metasploit) - (Удаленное отравление кэша DNS)
```
[ISC BIND 9.4.1 < 9.4.2 - Remote DNS Cache Poisoning](https://www.exploit-db.com/exploits/6122)

```
3306/tcp open  mysql       MySQL 5.0.51a-3ubuntu5 
Oracle MySQL 5.0.75 - 'sql_parse.cc' Multiple Format String Vulnerabilities -  (Множественные уязвимости строк формата)
```
[Oracle MySQL 5.0.75 - 'sql_parse.cc' Multiple Format String Vulnerabilities](https://www.exploit-db.com/exploits/33077)



![nmap](https://github.com/Alena97dv/sdb-homeworks-13-01.md/blob/main/Снимок%20экрана%202026-12-01%20152041.png)

![nmap](https://github.com/Alena97dv/sdb-homeworks-13-01.md/blob/main/Снимок%20экрана%202026-12-01%20152100.png)


---

### Задание 2

Проведите сканирование Metasploitable в режимах SYN, FIN, Xmas, UDP.
Запишите сеансы сканирования в Wireshark.
Ответьте на следующие вопросы:
Чем отличаются эти режимы сканирования с точки зрения сетевого трафика?
Как отвечает сервер?
Приведите ответ в свободной форме.

1. `Чем отличаются режимы сканирования с точки зрения сетевого трафика?`
- SYN (-sS): работает по протоколу TCP. Сканер отправляет стандартный пакет с флагом SYN (запрос на установку соединения), но не завершает рукопожатие, сбрасывая связь сразу после ответа сервера («полуоткрытое» сканирование).
  
- FIN (-sF): работает по протоколу TCP. Сканер отправляет нестандартный пакет только с флагом FIN (запрос на завершение сессии без её предварительного открытия), чтобы обойти простые межсетевые экраны.
  
- Xmas (-sX): работает по протоколу TCP. Сканер отправляет пакет с одновременно включёнными флагами FIN, PSH, URG (называется Xmas, так как множество флагов в заголовке «светится как рождественская ёлка»).
  
- UDP (-sU): работает по протоколу UDP без установления сессии. Сканер отправляет пустые UDP-пакеты либо стандартные запросы для конкретной службы (например, DNS-запрос на 53-й порт).

2. `Как отвечает сервер?`
- На SYN-сканирование:
  
 Открытый порт (21): отвечает пакетом [SYN, ACK] (готов к соединению), в Nmap статус open.
 Закрытый порт (9999): отвечает сбросом соединения [RST, ACK], в Nmap статус closed.
- На FIN и Xmas сканирование:
  
Открытый порт (21): сервер молчит (игнорирует пакет по стандарту RFC 793), в Nmap статус open|filtered.
Закрытый порт (9999): в обоих режимах сервер отвечает пакетом сброса [RST, ACK], в Nmap статус closed.
- На UDP-сканирование:
  
Открытый порт (53): служба DNS присылает ответ приложения (DNS Standard query response), в Nmap статус open (если служба не отвечает, порт помечается как open|filtered).
Закрытый порт (9999): сервер возвращает служебную ошибку ICMP Destination unreachable (Port unreachable), в Nmap статус closed.

![Название скриншота 2](https://github.com/Alena97dv/sdb-homeworks-13-01.md/blob/main/Снимок%20экрана%202026-12-01%20152759.png)

```
- SYN-сканирование:
21/tcp   open   ftp
9999/tcp closed abyss

- FIN-сканирование:
21/tcp   open|filtered ftp
9999/tcp closed        abyss

- Xmas-сканирование:
21/tcp   open|filtered ftp
9999/tcp closed        abyss

- UDP-сканирование: 
53/udp   open   domain
9999/udp closed distinct

```


---

