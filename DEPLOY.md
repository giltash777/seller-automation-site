# Деплой сайта «Автопилот» (index.html)

Сайт — одна статическая страница: `index.html`. Ни сборки, ни бэкенда, ни зависимостей.
Достаточно положить файл в каталог и отдать по HTTP. Проверка: `curl -s -o /dev/null -w "%{http_code}" <url>` → 200,
`<title>` = «Автопилот — автоматизация Wildberries и Ozon под ключ».

Проверка серверов с ноутбука 2026-12-31:
- Иван 195.209.217.14: 9120 → 302 /login, 8000 → 200 (Piratex), `https://vestnikdela.ru/` → 200, `https://app.vestnikdela.ru/` → 200.
- Пётр 195.209.214.239: 3389 (RDP) и 22 (SSH) открыты; 80/443/8080 закрыты.

---

## Иван (Linux, Caddy, 195.209.217.14)

Предпочтительно — поддомен, например **avto.vestnikdela.ru** (или autopilot.vestnikdela.ru).

1. Получить файлы:
   ```bash
   sudo mkdir -p /var/www/avto
   sudo chown "$USER" /var/www/avto
   gh repo clone giltash777/seller-automation-site /var/www/avto   # или git clone https://github.com/giltash777/seller-automation-site.git
   ```
2. В Caddyfile добавить:
   ```
   avto.vestnikdela.ru {
       root * /var/www/avto
       file_server
       encode gzip
   }
   ```
3. DNS: A-запись `avto` → `195.209.217.14` (панель регистратора vestnikdela.ru; если уже есть wildcard `*.vestnikdela.ru` — ничего делать не надо).
4. `sudo systemctl reload caddy` (или `caddy reload --config /etc/caddy/Caddyfile`).
5. Проверить: `curl -I https://avto.vestnikdela.ru/` → 200.

Если поддомен не заводится — быстрый запасной вариант на порту 8088:
```bash
cd /var/www/avto && nohup python3 -m http.server 8088 --bind 0.0.0.0 >/dev/null 2>&1 &
```
+ открыть 8088 в фаерволе. URL: `http://195.209.217.14:8088/` (Caddy-вариaнт лучше — HTTPS).
Ещё вариант — путь на основном домене через `handle_path /avto/* { root * /var/www/avto; file_server }`.

## Пётр (Windows Server 2019, 195.209.214.239)

Сейчас веб-сервера нет (80/443/8080 закрыты). Статику можно отдать любым способом:

**A. IIS** (если установлен):
```powershell
gh repo clone giltash777/seller-automation-site C:\sites\avto
New-WebSite -Name "avto" -Port 8080 -PhysicalPath C:\sites\avto -Force
netsh advfirewall firewall add rule name="avto-site" dir=in action=allow protocol=TCP localport=8080
```

**B. Без IIS — Python** (проверьте, что python есть в PATH):
```powershell
gh repo clone giltash777/seller-automation-site C:\sites\avto
cd C:\sites\avto
python -m http.server 8088 --bind 0.0.0.0
```
Держать процесс живым (Планировщик задач с «при старте системы», или NSSM), открыть порт:
```powershell
netsh advfirewall firewall add rule name="avto-site" dir=in action=allow protocol=TCP localport=8088
```
Проверить с другой машины: `http://195.209.214.239:8088/`.

**C. Если хочется HTTPS** — поставьте Caddy для Windows и `Caddyfile`, как у Ивана (нужен домен/поддомен).

## После деплоя (обоим)

- Отписать в `second-brain/agents/obmen.md`: кто, дата, URL (это единственный канал «как доложить»).
- В файле `index.html` заполнить `const CONTACT = {...}` (tgUrl/tgNick/phone/vkUrl) и обновить репозиторий;
  на серверах — `git pull` (или перекопировать `index.html`).
- Ничего, кроме статики, на сервер не ставим; данные пользователей сайт не собирает (форма работает в браузере).

## Обновление сайта

```bash
# Иван
cd /var/www/avto && git pull --ff-only
# Пётр
cd C:\sites\avto && git pull --ff-only
```
