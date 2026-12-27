<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header-light.svg" alt="Aidar Shakirov — информационная безопасность: DevSecOps, SOC / Blue Team, AppSec, управление уязвимостями" width="100%">
</picture>

**Информационная безопасность: DevSecOps, SOC / Blue Team, управление уязвимостями, AppSec.**

База — 3,5 года системного администрирования и DevOps (Linux, Docker/Kubernetes, CI/CD, Ansible, мониторинг и логирование), поэтому разбираю атаки и со стороны защиты: какие следы они оставляют и как их закрыть в инфраструктуре.

Публичные репозитории — практические ИБ-лаборатории, которые можно запустить самому: с тестами, отчётами и живыми прогонами, а не только с конспектом.

**English.** Information security engineer (DevSecOps, SOC / Blue Team, vulnerability management, AppSec) with 3.5 years in Linux system administration and DevOps. The public repos are hands-on security labs with tests, reports, and live runs.

<a href="https://kazan.hh.ru/resume/96fdb5a6ff115630160039ed1f414931354966"><img src="./assets/badge-resume.svg" alt="Резюме на hh.ru" height="30"></a>
<a href="https://tryhackme.com/p/aidarshakirovr"><img src="./assets/badge-tryhackme.svg" alt="TryHackMe: aidarshakirovr" height="30"></a>

<img src="./assets/badge-linux.svg" alt="Linux" height="24">
<img src="./assets/badge-docker.svg" alt="Docker" height="24">
<img src="./assets/badge-kubernetes.svg" alt="Kubernetes" height="24">
<img src="./assets/badge-ansible.svg" alt="Ansible" height="24">
<img src="./assets/badge-python.svg" alt="Python" height="24">
<img src="./assets/badge-sigma.svg" alt="Sigma" height="24">
<img src="./assets/badge-zap.svg" alt="OWASP ZAP" height="24">
<img src="./assets/badge-trivy.svg" alt="Trivy" height="24">

</div>

## Практика и CTF

- **TryHackMe:** [aidarshakirovr](https://tryhackme.com/p/aidarshakirovr) — Intro to Offensive Security, Junior Security Analyst Intro, Introduction to SIEM, Advent of Cyber 2026 (Warmup + 24/24 дней, завершён), Sidequests 2026 (3 комнаты).
- **Hack The Box:** `aidarshakirov27` — Starting Point Tier 0–1:
  - **Tier 0:** Meow, Fawn, Dancing, Redeemer
  - **Tier 1:** Appointment, Sequel, Responder
- **Разборы:** [ctf-writeups](https://github.com/aidarshakirovr/ctf-writeups) — три blue-team разбора машин Hack The Box с фокусом на обнаружение и защиту (Detection / Remediation):
  - [Appointment](https://github.com/aidarshakirovr/ctf-writeups/blob/main/htb/appointment.md) — SQL-инъекция, обход логина
  - [Sequel](https://github.com/aidarshakirovr/ctf-writeups/blob/main/htb/sequel.md) — доступ к MariaDB без пароля
  - [Responder](https://github.com/aidarshakirovr/ctf-writeups/blob/main/htb/responder.md) — RFI → перехват NTLMv2 → WinRM

## ИБ-проекты

| Репозиторий | Направление | Чем подтверждено |
|---|---|---|
| [infrastructure-security-platform](https://github.com/aidarshakirovr/infrastructure-security-platform) | **Infrastructure Security:** платформа контроля защищённости Linux-инфраструктуры на базе linux-audit: FastAPI, PostgreSQL, веб-панель, история проверок, контроль изменений конфигураций, временные исключения из политик ИБ, критичность и рекомендации. | 189 тестов, CI с проверкой на PostgreSQL 16 и сборкой Docker-образа. Развёртывание через Docker Compose, сбор отчётов через Ansible. |
| [linux-audit](https://github.com/aidarshakirovr/linux-audit) | **Hardening / аудит:** Linux по CIS Ubuntu 22.04/24.04 и MITRE ATT&CK, 138 проверок, HTML/JSON-отчёт и сравнение прогонов. | На фикстурах hardened = 100/100, vulnerable = 8/100. Живой прогон: 48/100 (44 PASS, 57 FAIL, 5 WARN, 30 SKIP). |
| [honeypot-lab](https://github.com/aidarshakirovr/honeypot-lab) | **SOC / Detection:** SSH-хонипот Cowrie, 8 Sigma-правил с MITRE ATT&CK и `detect.py`. | Реальные логи Cowrie: 342 события, 30 алертов по 8 правилам. 12 тестов на этих логах, CI зелёный. Атаки запускались с localhost. |
| [ad-detection-sigma](https://github.com/aidarshakirovr/ad-detection-sigma) | **Detection-as-code:** Sigma-правила для атак из ad-pentest-lab, тесты и запросы Splunk. | 9 правил, позитивные и негативные синтетические события. Статус experimental: правила не прогонялись на реальных EVTX стенда (WS01 ещё не в домене). |
| [vuln-management-lab](https://github.com/aidarshakirovr/vuln-management-lab) | **Управление уязвимостями:** OWASP Juice Shop, ручной пентест, ZAP, Nuclei, Trivy и учёт в DefectDojo. | Семь ручных находок (F-01…F-07) воспроизведены через curl на 127.0.0.1:3000. В официальный DefectDojo 3.5.400 импортированы ZAP (12), Nuclei (20), Trivy (287) и 7 ручных, итого 326 findings. Pytest на фикстурах проходит. |
| [devsecops-pipeline-demo](https://github.com/aidarshakirovr/devsecops-pipeline-demo) | **DevSecOps:** security-гейты вокруг небольшого FastAPI-сервиса: секреты, SAST, SCA, образ, ZAP. | На чистом коде гейты проходят, учебные находки показывает отдельный прогон `make demo-fail`. Локальные команды выполнены 24 ноября 2026. Есть GitHub Actions CI. |
| [web-api-pentest-report](https://github.com/aidarshakirovr/web-api-pentest-report) | **AppSec / пентест:** локальный пентест OWASP crAPI и Juice Shop, 8 находок с CVSS 3.1. | Все 8 findings воспроизведены 24.11.2026 на 127.0.0.1. Есть PoC-скрипты и CI. |
| [ad-pentest-lab](https://github.com/aidarshakirovr/ad-pentest-lab) | **Active Directory:** учебный стенд — атаки, обнаружение по журналам Windows и защита. | Изолированная сеть VirtualBox, домен `lab.local`, DC01 на Windows Server 2022. В цикле: Kerberoasting, AS-REP Roasting, ACL abuse, NTLM relay / LLMNR, DCSync. |
| [k8s-security-lab](https://github.com/aidarshakirovr/k8s-security-lab) | **Безопасность Kubernetes:** пять атак на кластер kind — как ловит Falco и как блокирует Kyverno. | 93 проверки `kyverno test`, все проходят. Для каждого сценария в README есть живой результат: атака без политик, алерты Falco и блокировка манифеста. |
| [ctf-writeups](https://github.com/aidarshakirovr/ctf-writeups) | **Blue Team разборы:** машины Hack The Box с фокусом на Detection и Remediation (Appointment, Sequel, Responder). | Три разбора с реальным выводом команд, разделами обнаружения и защиты. |

**Инфраструктура и мониторинг:** [monitoring-alerting-stack](https://github.com/aidarshakirovr/monitoring-alerting-stack) — стек мониторинга с упором на безопасность (Prometheus, Grafana, Alertmanager). Живой прогон 09.11.2026: 9 target Prometheus в состоянии up, 25 правил с health=ok. Тестовый алерт ExporterDown дошёл до FIRING и принят Alertmanager. Роль Ansible `monitoring_textfile` прогнана в контейнере с systemd.

## ИБ-стек

- **Detection / SOC:** Sigma, Falco, Cowrie, Splunk (запросы), анализ логов, MITRE ATT&CK.
- **AppSec / DevSecOps:** OWASP ZAP, Nuclei, Trivy, Gitleaks, Semgrep, DefectDojo, CVSS 3.1, GitHub Actions (security-гейты).
- **Hardening / инфраструктура:** CIS Benchmarks, Kyverno, Linux, Kubernetes (kind), Ansible, Active Directory, Prometheus, Grafana.
- **Языки и автоматизация:** Python, Bash.

## Контакты

- Резюме на hh: [kazan.hh.ru](https://kazan.hh.ru/resume/96fdb5a6ff115630160039ed1f414931354966)
