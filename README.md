<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header-light.svg" alt="Айдар Шакиров — защита инфраструктуры, DevSecOps, SOC / Blue Team и AppSec" width="100%">
</picture>

**Айдар Шакиров · Защита инфраструктуры, DevSecOps, SOC и AppSec · Удалённо по РФ**

У меня 3,5 года опыта в системном администрировании и DevOps. Сейчас перехожу в информационную безопасность. Пишу на Python инструменты для аудита Linux и разбора событий ИБ. В учебных проектах показываю, как заметить изменение настроек, отследить исправление и проверить результат.

[Резюме на hh.ru](https://kazan.hh.ru/resume/96fdb5a6ff115630160039ed1f414931354966) · [Практика на TryHackMe](https://tryhackme.com/p/aidarshakirovr)

## Три проекта для знакомства

### [Infrastructure Security Platform](https://github.com/aidarshakirovr/infrastructure-security-platform)

Платформа собирает отчёты [linux-audit](https://github.com/aidarshakirovr/linux-audit) по 138 проверкам, показывает изменения конфигурации и помогает отслеживать сроки устранения нарушений. Можно увидеть, какие отклонения вернулись после исправления.

<a href="https://github.com/aidarshakirovr/infrastructure-security-platform"><img src="https://raw.githubusercontent.com/aidarshakirovr/infrastructure-security-platform/main/docs/dashboard.png" alt="Веб-панель Infrastructure Security Platform на демонстрационных данных" width="100%"></a>

[![CI](https://github.com/aidarshakirovr/infrastructure-security-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/aidarshakirovr/infrastructure-security-platform/actions/workflows/ci.yml) · [Запуск демо](https://github.com/aidarshakirovr/infrastructure-security-platform#демонстрационные-данные)

### [AI Security Gateway](https://github.com/aidarshakirovr/ai-security-gateway)

Шлюз проверяет доступ к моделям, маскирует персональные данные и блокирует запросы с секретами. В демо можно проверить поведение шлюза с имитатором модели или локальной Ollama.

[Быстрый старт](https://github.com/aidarshakirovr/ai-security-gateway#быстрый-старт) · [Результаты проверок](https://github.com/aidarshakirovr/ai-security-gateway/blob/main/FINAL_REPORT.md)

### [Mini SOC](https://github.com/aidarshakirovr/mini-soc)

Если Linux-сервер перестал присылать отчёты, приложение открывает карточку и объединяет повторы. После подтверждённого восстановления новая просрочка создаёт отдельный эпизод даже в тот же день.

[Демонстрация](https://github.com/aidarshakirovr/mini-soc#демонстрация) · [Патчи для интеграции с ISP](https://github.com/aidarshakirovr/mini-soc/tree/main/isp)

## Ещё два инженерных проекта

- [linux-audit](https://github.com/aidarshakirovr/linux-audit#быстрый-старт) — проверки конфигурации Linux, сравнение отчётов и воспроизводимые примеры на двух учебных конфигурациях.
- [DevSecOps Pipeline](https://github.com/aidarshakirovr/devsecops-pipeline-demo#локальный-запуск) — сравнение состава релизов по SBOM, контроль сроков исключений и автоматическое решение о выпуске.

<details>
<summary>Лаборатории и учебные отчёты</summary>

- [Sigma и синтетические события](https://github.com/aidarshakirovr/ad-detection-sigma)
- [Мониторинг и оповещения](https://github.com/aidarshakirovr/monitoring-alerting-stack)
- [Анализ событий Cowrie](https://github.com/aidarshakirovr/honeypot-lab)
- [Политики Kubernetes](https://github.com/aidarshakirovr/k8s-security-lab)
- [Учёт и отчётность](https://github.com/aidarshakirovr/vuln-management-lab)
- [Лаборатория Active Directory](https://github.com/aidarshakirovr/ad-pentest-lab)
- [Учебный отчёт по веб-API](https://github.com/aidarshakirovr/web-api-pentest-report)
- [Разборы CTF](https://github.com/aidarshakirovr/ctf-writeups)

</details>
