# Aidar Shakirov

Сисадмин и DevOps, перехожу в информационную безопасность: AppSec, управление уязвимостями, SOC и пентест. Публичные репозитории — учебные лаборатории, которые можно запустить самому: с тестами, отчётами и живыми прогонами, а не только с конспектом.

**English.** Systems administrator and DevOps engineer moving into security (AppSec, vulnerability management, SOC, and pentest). The public repos are hands-on labs with tests, reports, and live runs.

## Проекты

| Репозиторий | О чём | Чем подтверждено |
|---|---|---|
| [linux-audit](https://github.com/aidarshakirovr/linux-audit) | Аудит Linux по CIS Ubuntu 22.04/24.04 и MITRE ATT&CK: 138 проверок, HTML/JSON-отчёт и сравнение прогонов. | На фикстурах hardened = 100/100, vulnerable = 8/100. Живой прогон: 48/100 (44 PASS, 57 FAIL, 5 WARN, 30 SKIP). |
| [honeypot-lab](https://github.com/aidarshakirovr/honeypot-lab) | SOC-лаба: SSH-хонипот Cowrie, 8 Sigma-правил с MITRE ATT&CK и `detect.py`. | Реальные логи Cowrie: 342 события, 30 алертов по 8 правилам. 12 тестов на этих логах, CI зелёный. Атаки запускались с localhost. |
| [vuln-management-lab](https://github.com/aidarshakirovr/vuln-management-lab) | Управление уязвимостями: OWASP Juice Shop, ручной пентест, ZAP, Nuclei, Trivy и учёт в DefectDojo. | Семь ручных находок (F-01…F-07) воспроизведены через curl на 127.0.0.1:3000. В официальный DefectDojo 3.5.400 импортированы ZAP (12), Nuclei (20), Trivy (287) и 7 ручных, итого 326 findings. Pytest на фикстурах проходит. |
| [k8s-security-lab](https://github.com/aidarshakirovr/k8s-security-lab) | Пять атак на кластер kind: как ловит Falco и как блокирует Kyverno. | 93 проверки `kyverno test`, все проходят. Для каждого сценария в README есть живой результат: атака без политик, алерты Falco и блокировка манифеста. |
| [ad-pentest-lab](https://github.com/aidarshakirovr/ad-pentest-lab) | Учебный стенд Active Directory: атаки, обнаружение по журналам Windows и защита. | Изолированная сеть VirtualBox, домен `lab.local`, DC01 на Windows Server 2022. В цикле: Kerberoasting, AS-REP Roasting, ACL abuse, NTLM relay / LLMNR, DCSync. |
| [ad-detection-sigma](https://github.com/aidarshakirovr/ad-detection-sigma) | Sigma-правила как код для атак из ad-pentest-lab, тесты и запросы Splunk. | 9 правил, позитивные и негативные синтетические события. Статус experimental: правила не прогонялись на реальных EVTX стенда (WS01 ещё не в домене). |
| [devsecops-pipeline-demo](https://github.com/aidarshakirovr/devsecops-pipeline-demo) | Security-гейты вокруг небольшого FastAPI-сервиса: секреты, SAST, SCA, образ, ZAP. | На чистом коде гейты проходят, учебные находки показывает отдельный прогон `make demo-fail`. Локальные команды выполнены 24 ноября 2026. Есть GitHub Actions CI. |
| [ctf-writeups](https://github.com/aidarshakirovr/ctf-writeups) | Разборы машин Hack The Box с фокусом на Detection и Remediation (Appointment, Sequel, Responder). | Три разбора с реальным выводом команд, разделами обнаружения и защиты. |
| [web-api-pentest-report](https://github.com/aidarshakirovr/web-api-pentest-report) | Локальный пентест OWASP crAPI и Juice Shop: 8 находок с CVSS 3.1. | Все 8 findings воспроизведены 24.11.2026 на 127.0.0.1. Есть PoC-скрипты и CI. |
| [monitoring-alerting-stack](https://github.com/aidarshakirovr/monitoring-alerting-stack) | Стек мониторинга с упором на безопасность: Prometheus, Grafana, Alertmanager. | Живой прогон 09.11.2026: 9 target Prometheus в состоянии up, 25 правил с health=ok. Тестовый алерт ExporterDown дошёл до FIRING и принят Alertmanager. Роль Ansible `monitoring_textfile` прогнана в контейнере с systemd. |

## Стек

Python, Bash, Ansible, Linux, Kubernetes (kind), Falco, Kyverno, Sigma, OWASP ZAP, Nuclei, Trivy, DefectDojo, CIS Benchmarks, MITRE ATT&CK, CVSS 3.1, Prometheus, Grafana, GitHub Actions.

## Практика

- [ctf-writeups](https://github.com/aidarshakirovr/ctf-writeups) — разборы практических машин Hack The Box с фокусом на обнаружение и защиту (Detection / Remediation).

Разборы:

- [Appointment](https://github.com/aidarshakirovr/ctf-writeups/blob/main/htb/appointment.md) — SQL-инъекция, обход логина
- [Sequel](https://github.com/aidarshakirovr/ctf-writeups/blob/main/htb/sequel.md) — доступ к MariaDB без пароля
- [Responder](https://github.com/aidarshakirovr/ctf-writeups/blob/main/htb/responder.md) — RFI → перехват NTLMv2 → WinRM

Пройденные машины Hack The Box Starting Point:

- **Tier 0:** Meow, Fawn, Dancing, Redeemer
- **Tier 1:** Appointment, Sequel, Responder

## Контакты

- Резюме на hh: [kazan.hh.ru](https://kazan.hh.ru/resume/96fdb5a6ff115630160039ed1f414931354966)
