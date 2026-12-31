<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header-light.svg" alt="Aidar Shakirov — информационная безопасность: защита инфраструктуры, DevSecOps, автоматизация аудита, SOC / Blue Team" width="100%">
</picture>

**Защита инфраструктуры, DevSecOps и автоматизация проверок безопасности (Linux, CI/CD, SOC / Blue Team, управление уязвимостями).**

3,5 года в системном администрировании и DevOps (Linux, Docker/Kubernetes, Ansible, CI/CD, мониторинг), поэтому строю практические инструменты и лаборатории ИБ, которые можно воспроизвести локально: с автотестами, CI-гейтами и проверяемыми отчётами.

**English.** Infrastructure Security & DevSecOps engineer (audit automation, Linux hardening, CI/CD security gates, SOC / Blue Team) with 3.5 years in Linux sysadmin and DevOps. Public repos are reproducible security tools and labs with automated tests and live runs.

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

## Главный проект: Infrastructure Security Platform

[![CI](https://github.com/aidarshakirovr/infrastructure-security-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/aidarshakirovr/infrastructure-security-platform/actions/workflows/ci.yml) ![Version](https://img.shields.io/badge/version-1.2.0-blue) · [Быстрый старт и локальное демо](https://github.com/aidarshakirovr/infrastructure-security-platform#быстрый-старт) · [Движок linux-audit v1.0.0](https://github.com/aidarshakirovr/linux-audit)

<a href="https://github.com/aidarshakirovr/infrastructure-security-platform"><img src="https://raw.githubusercontent.com/aidarshakirovr/infrastructure-security-platform/main/docs/dashboard.png" alt="Веб-панель Infrastructure Security Platform (демонстрационные данные)" width="100%"></a>

*Снимок веб-панели на демонстрационных данных (`DEMO-ДАННЫЕ`). Тесты: платформа — **51** (50 проходят на SQLite, 1 тест изоляции PostgreSQL запускается только на отдельной тестовой БД), движок `linux-audit` — **180**.*

## ИБ-проекты

| Репозиторий | Направление | Чем подтверждено |
|---|---|---|
| [infrastructure-security-platform](https://github.com/aidarshakirovr/infrastructure-security-platform) | **Infrastructure Security:** веб-платформа контроля защищённости Linux-инфраструктуры поверх `linux-audit v1.0.0` (FastAPI, PostgreSQL 16, Alembic, дрейф конфигураций, временные исключения, Ansible). **v1.2.0:** RBAC для 5 ролей и вход через Keycloak OIDC, журнал действий, SLA и согласование исключений, панель с периодами 7/30/90 дней и ответственными за серверы, планировщик проверок и очередь задач, уведомления и интеграции (Telegram, Email, Webhook, Jira, SIEM), метрики Prometheus/Grafana, отчёты PDF/CSV/JSON. | **51 тест платформы** (отдельно от 180 тестов `linux-audit`), CI (ruff, mypy, pytest/coverage, Bandit, pip-audit, Gitleaks, Trivy, Syft SBOM, Docker + PostgreSQL 16). [Быстрый старт / демо](https://github.com/aidarshakirovr/infrastructure-security-platform#быстрый-старт). |
| [ai-security-gateway](https://github.com/aidarshakirovr/ai-security-gateway) | **AI Security:** локальный шлюз безопасности для доступа сотрудников к языковым моделям и MCP-инструментам (Python, FastAPI, PostgreSQL, Docker Compose). Проверка JWT Keycloak и RBAC, блокировка секретов, маскирование персональных данных, квоты, журнал аудита, подтверждение действий MCP пользователем, панель с версиями политик, метрики Prometheus/Grafana. | **64 теста** (62 основных + 2 интеграционных на PostgreSQL), демо на синтетических данных с имитатором и локальной моделью Ollama. [Быстрый старт](https://github.com/aidarshakirovr/ai-security-gateway#быстрый-старт). |
| [mini-soc](https://github.com/aidarshakirovr/mini-soc) | **SOC / Detection:** локальное учебное приложение для контроля просроченных отчётов Linux-аудита (Python, FastAPI, SQLite). Объединение событий в эпизоды, дедупликация, приоритеты, подтверждение восстановления оператором по зарегистрированному отчёту, разграничение доступа по ролям, веб-панель и патчи интеграции с Infrastructure Security Platform. | **45 тестов** на Python 3.12 и 3.13, офлайн-демо на синтетических данных. [Быстрый старт](https://github.com/aidarshakirovr/mini-soc#быстрый-старт). |
| [linux-audit](https://github.com/aidarshakirovr/linux-audit) | **Hardening / автоматизация аудита:** read-only аудит Linux (CIS Ubuntu 22.04/24.04 и MITRE ATT&CK), 138 проверок в 20 категориях, Python-пакет `v1.0.0` на stdlib. | **180 тестов движка**, фикстуры `hardened` = 100/100, `vulnerable` = 8/100; живой прогон: 48/100 (44 PASS, 57 FAIL, 5 WARN, 30 SKIP). |
| [devsecops-pipeline-demo](https://github.com/aidarshakirovr/devsecops-pipeline-demo) | **DevSecOps / Release Management:** единый отчёт безопасности релиза, авто-решение по выпуску, сравнение SBOM, контроль истечения исключений, подпись образа cosign. | CI GitHub Actions (Semgrep, Bandit, pip-audit, Trivy, Gitleaks, hadolint, Checkov, Syft, OWASP ZAP, cosign + GHCR), учебный прогон с блокировкой `make demo-fail`. |
| [ad-detection-sigma](https://github.com/aidarshakirovr/ad-detection-sigma) | **Detection-as-code:** Sigma-правила для атак из `ad-pentest-lab`, тесты и запросы Splunk. | 9 правил, позитивные и негативные синтетические события (статус experimental — без прогона на доменных EVTX). |
| [vuln-management-lab](https://github.com/aidarshakirovr/vuln-management-lab) | **Управление уязвимостями:** OWASP Juice Shop, ручной пентест, ZAP, Nuclei, Trivy и учёт в DefectDojo. | 7 ручных находок (F-01…F-07) воспроизведены локально; в DefectDojo 3.5.400 импортированы 326 findings (ZAP 12, Nuclei 20, Trivy 287, ручные 7). |
| [honeypot-lab](https://github.com/aidarshakirovr/honeypot-lab) | **SOC / Detection:** SSH-хонипот Cowrie, 8 Sigma-правил с MITRE ATT&CK и `detect.py`. | Реальные логи Cowrie (342 события, 30 алертов по 8 правилам), 12 тестов, зелёный CI. |
| [web-api-pentest-report](https://github.com/aidarshakirovr/web-api-pentest-report) | **AppSec / пентест:** локальный пентест OWASP crAPI и Juice Shop, 8 находок с CVSS 3.1. | Все 8 findings воспроизведены на `127.0.0.1`, есть PoC-скрипты и CI. |
| [ad-pentest-lab](https://github.com/aidarshakirovr/ad-pentest-lab) | **Active Directory:** стенд атак, обнаружения по журналам Windows и защиты. | Изолированная сеть VirtualBox (`lab.local`, Windows Server 2022 DC01): Kerberoasting, AS-REP Roasting, ACL abuse, NTLM relay / LLMNR, DCSync. |
| [k8s-security-lab](https://github.com/aidarshakirovr/k8s-security-lab) | **Безопасность Kubernetes:** 5 атак на кластер kind — обнаружение в Falco и блокировка в Kyverno. | 93 проверки `kyverno test`, живые результаты атак, алертов Falco и блокировок. |
| [ctf-writeups](https://github.com/aidarshakirovr/ctf-writeups) | **Blue Team разборы:** машины Hack The Box с фокусом на Detection и Remediation. | Три разбора (`Appointment`, `Sequel`, `Responder`) без флагов и спойлеров. |

**Инфраструктура и мониторинг:** [monitoring-alerting-stack](https://github.com/aidarshakirovr/monitoring-alerting-stack) — Prometheus, Grafana, Alertmanager (9 target up, 25 правил health=ok, тестовый алерт `ExporterDown`, Ansible-роль `monitoring_textfile`).

## Практика и CTF

- **TryHackMe:** [aidarshakirovr](https://tryhackme.com/p/aidarshakirovr) — Intro to Offensive Security, Junior Security Analyst Intro, Introduction to SIEM, Advent of Cyber 2026 (Warmup + 24/24 дней, завершён), Sidequests 2026 (3 комнаты).
- **Hack The Box:** `aidarshakirov27` — Starting Point Tier 0–1 (Meow, Fawn, Dancing, Redeemer, Appointment, Sequel, Responder).

## ИБ-стек

- **Hardening / инфраструктура:** CIS Benchmarks, Linux, Docker, Kubernetes (kind), Kyverno, Ansible, PostgreSQL, Prometheus, Grafana, Active Directory.
- **DevSecOps / AppSec:** GitHub Actions, Semgrep, Bandit, pip-audit, Trivy, Gitleaks, Syft (SBOM), cosign, OWASP ZAP, Nuclei, DefectDojo.
- **Detection / SOC:** Sigma, Falco, Cowrie, Splunk, анализ логов, MITRE ATT&CK.
- **Автоматизация:** Python, Bash.

## Контакты

- Резюме на hh: [kazan.hh.ru](https://kazan.hh.ru/resume/96fdb5a6ff115630160039ed1f414931354966)
