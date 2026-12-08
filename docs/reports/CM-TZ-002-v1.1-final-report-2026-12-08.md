# Итоговый отчёт CM-TZ-002

Этап CM-00 · ТЗ редакции 1.1 · Отчёт редакции 1.0 от 8 декабря 2026 г. · Статус: **на приёмке**

Адресат — [«Документация Coldmap»](https://chatgpt.com/c/6b17edd8-b7a8-83ed-904e-2c79e4eecce5). Результат — рабочее дерево на Admin поверх `c00102b11c6bfa7dfc383e72c0a077ba182ccdf0` с 25 изменениями из перечня ниже. Валентин принимает этот результат явно.

> Редакционная адаптация для репозитория. 25 абсолютных ссылок на файлы Admin заменены относительными. Дата, редакция, статус и результаты оригинала сохранены. SHA-256 исходника — 0d53c04de47c75188c25fdb5c02649057aba82ad747f8ebdf3f620d7ea54ae30. [Неизменённый оригинал](https://chatgpt.com/library?file_id=libfile_efb15041949881918853bd4e9cf7a021&account_id=personal).

## Основание и исполнение

- Применено [CM-TZ-002 v1.1](https://chatgpt.com/library?file_id=libfile_5da73eb8d7208191b426bc3f1cfb703d&account_id=personal). SHA‑256 локальной копии `C:\workspace\coldmap-deliverables\CM-TZ-002-v1.1.md` — `6617a71cb138ddcd9f37944f45fb30ae52e88a31fbb6ea019ad7e69ca4f26692`.
- Источник текста — [ColdMap-Project-Structure-v0.1.md](https://chatgpt.com/library?file_id=libfile_3e07de3b9f2481919381f267d49e4fae&account_id=personal). SHA‑256 локальной копии `C:\workspace\coldmap-deliverables\ColdMap-Project-Structure-v0.1.md` — `376b3271e176673ef79b74014480da56df8c3c02ec5dd618410afe4541449d04`. Происхождение и два согласованных уточнения отмечены в истории изменений документа. [Word 0.1](https://chatgpt.com/library?file_id=libfile_2533f72dbd4881918b022dcc6f4d6739&account_id=personal) указан как справочная копия.
- Базовые нормы прочитаны из Git на согласованном коммите. Сверка GitHub `main` с базой в ходе предварительного этапа дала `identical`, 0 коммитов впереди и позади. При возобновлении HEAD и локальная ссылка `origin/main` подтвердили ту же базу. [Сравнение с main](https://github.com/softqwak/coldmap/compare/c00102b11c6bfa7dfc383e72c0a077ba182ccdf0...main)
- Переключение каталогов выполнил Отти. Исполнитель подтвердил его результат чтением до разметки и повторно после неё. [Предварительный отчёт о блокировке](https://chatgpt.com/library?file_id=libfile_449918c9a8148191930a832a4b158ef2&account_id=personal)

| Роль | Абсолютный путь |
| --- | --- |
| Целевой Git-корень на Admin | `C:\Users\Valentin\alldocs\study\coldmap\coldmap` |
| Сохранённая исходная папка | `C:\Users\Valentin\alldocs\study\coldmap\coldmap-original` |
| Отдельная резервная копия | `C:\Users\Valentin\alldocs\study\coldmap\coldmap-pre-cm00-2026-12-08` |
| Эталонный клон | `C:\workspace\coldmap` |

## Критерии приёмки

| Критерий | Результат статической проверки |
| --- | --- |
| К1. Клон и сохранение исходной папки | Подтверждён на Admin. Origin — `https://github.com/softqwak/coldmap.git`, ветка `main`, HEAD — `c00102b11c6bfa7dfc383e72c0a077ba182ccdf0`, shallow — `false`. `git fsck --full --no-dangling` завершился с кодом 0. В обеих папках вне Git совпали набор каталогов, 12 относительных путей, размеры и SHA‑256. |
| К2. Каркас и рабочие пути | Документ структуры, README и шаблон ADR сверены по перечню ТЗ и назначению. Проверены 77 локальных ссылок в 27 действующих документах с учётом регистра путей, Unicode и якорей. Действующие технические файлы совпадают с эталонной рабочей копией побайтно. |
| К3. Архив | Индекс содержит две редакции, даты из источников, неизменяемые ссылки, идентификаторы Git-объектов и рабочие пути. Для двух копий подтверждены побайтовое равенство с `git cat-file blob` и точные `git hash-object --no-filters` и `git hash-object`. Исторические ссылки читаются в контексте исходного коммита, указанного в индексе. |
| К4. Границы изменений | Два отслеживаемых Markdown-файла обновлены, 23 Markdown-файла добавлены в рабочее дерево. Индекс Git пуст в части изменений, неожиданных и игнорируемых файлов нет. `git diff --check` прошёл. В перечне нет данных, весов, секретов, логов и резервных копий. Сервисы, тесты и пайплайны не запускались. Коммит и push не выполнялись. |

## Полный перечень результата

Пути в таблице отсчитываются от целевого Git-корня на Admin. SHA‑256 рассчитан по фактическим байтам файлов.

| Путь | Изменение | SHA‑256 |
| --- | --- | --- |
| [contracts/README.md](../../contracts/README.md) | Создан | `a020b367148a969c2704c91d216ceba98db4da4bcaf259533e15e9e0626e05aa` |
| [deploy/environments/README.md](../../deploy/environments/README.md) | Создан | `0c8667a226a850f13b25bf2f979bacafb60900f2e375d4c5e783bcc89da5d7a5` |
| [deploy/README.md](../../deploy/README.md) | Создан | `1f5346f1a19a628f5e6656ba0e56a958a98c1d251d2299deb4dc3d1fea2d60d5` |
| [docs/adr/README.md](../adr/README.md) | Создан | `2751b4a294bbf3aefd48d60eeb2e2c615c2317e9cb7f52ce512bad13ffa555d1` |
| [docs/adr/template.md](../adr/template.md) | Создан | `05647966b733a969c0cce4590d49d5645a9646d89b8d318b5c6b9bc7099a5edc` |
| [docs/architecture/project-structure.md](../architecture/project-structure.md) | Создан | `92c4b2fcb11c31b77f9d8f47a394af935faf1fefb2c70f4ccc2b9032b9ae754f` |
| [docs/architecture/README.md](../architecture/README.md) | Создан | `6a7c364f3a7b3e0bd8965bea294248e6608739b70c69aac43470bbc11077ad98` |
| [docs/archive/agents__v0.3__2026-12-08.md](../archive/agents__v0.3__2026-12-08.md) | Создан | `eeb03febab5d0c5b0bf10f188ab6eb5e9734c1f1bbeb6d628175131e0d8475a9` |
| [docs/archive/governance__v0.4__2026-12-08.md](../archive/governance__v0.4__2026-12-08.md) | Создан | `43762b70bff397cde35940a727694f159ea99e014a848d1d74fb43a8d6f568a1` |
| [docs/archive/README.md](../archive/README.md) | Создан | `f1d607c88a9a503b6ad2dd918ac4fb791586eb95239ac4d0883be429096b68ca` |
| [docs/README.md](../README.md) | Обновлён | `9b91cc677e570199518e9a6cc2c953479271ee9cafee73a8183034c88cc9dd48` |
| [docs/reports/README.md](README.md) | Создан | `5601bf29127f64fa275bcb6a27aa009734177f410a74da50cbddb1906d70b304` |
| [docs/runbooks/README.md](../runbooks/README.md) | Создан | `79090304a443c97d1d4029fe1d1795d8c95ceaaaea7bdfe30b1bb49957c9c3a0` |
| [docs/specs/README.md](../specs/README.md) | Создан | `e9b828999f1f69e64dbb45f28f1332fe308c90ca207fb79c2d6323c1705af144` |
| [evals/README.md](../../evals/README.md) | Создан | `350b063bbdccefb583310a66b26dace5046e51b951da58c5c72e7dbd3bec4d97` |
| [migrations/README.md](../../migrations/README.md) | Создан | `fc9690b502880fd310326dfb236db23fd0025b1302845b13d0ea6ee66ecb6b40` |
| [ops/README.md](../../ops/README.md) | Создан | `f84b6e9080c7fd8a100b0f8f0b2876b9930edc729dea92afebf3acc580fce03d` |
| [README.md](../../README.md) | Обновлён | `7c07fbfb08957e6d0d336b0240b8d2c343d0b47a99626e672108bd52fc0abd5d` |
| [scripts/README.md](../../scripts/README.md) | Создан | `013025c8fe86fa60766f4e2e2fb2807a82dd27c6bbb96a6bc25873c573ecab63` |
| [src/coldmap/README.md](../../src/coldmap/README.md) | Создан | `d61129676a8b6d23760409695d4ca8d002c36e6b6172f1beec6c086e55a141fd` |
| [tests/e2e/README.md](../../tests/e2e/README.md) | Создан | `63094d8be5bc40471f1e6f30647c038bf294c27729b5ee03507c94b5ba2e211f` |
| [tests/fixtures/README.md](../../tests/fixtures/README.md) | Создан | `6b74fbb2d1cf77f26dadff577b4e9729ae92650e56ae2327d1ca54b034e34d00` |
| [tests/integration/README.md](../../tests/integration/README.md) | Создан | `36d3a0a3ccbebe69c914a60aa0c4613dbfe6d06a56d2b3892adb1b738c7aa057` |
| [tests/README.md](../../tests/README.md) | Создан | `bf4a8a26417c3a06d8788af55a72e532f3d557a662bd903802e73fc8d63c10f7` |
| [tests/unit/README.md](../../tests/unit/README.md) | Создан | `d8b3cd61773e906d734fabd091bba0415c2d1a96298eee6bb7e3f6d92d2b2e6b` |

## Архивные Git-объекты

| Копия | Источник от 8 декабря 2026 г. | Git blob |
| --- | --- | --- |
| `docs/archive/agents__v0.3__2026-12-08.md` | [AGENTS.md 0.3](https://github.com/softqwak/coldmap/blob/e938f16ec1714865f88e183853456afd8cb30f8e/AGENTS.md) | `810d2b40359a5cc94e584151a9950db896000706` |
| `docs/archive/governance__v0.4__2026-12-08.md` | [governance.md 0.4](https://github.com/softqwak/coldmap/blob/e938f16ec1714865f88e183853456afd8cb30f8e/docs/governance.md) | `e3e6c4369e8434364779e8b6ae8cb1ead1f69109` |

## Сохранённая папка и резервная копия

Каждый SHA‑256 подтверждён в обоих деревьях. Исходные `docs/ColdMap-Plan.md` и `docs/ColdMap-Reglament.md` находятся в этих папках. Дальнейший учёт спорных копий относится к документации.

| Относительный путь | Байт | SHA‑256 |
| --- | ---: | --- |
| `backup-qdrant.sh` | 0 | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `config/config.yaml` | 501 | `a81f509718100f75c45eb17cb751b41015578f53c2593db003c94c14fd436ca8` |
| `config/storage.yaml` | 502 | `da0f69f9e4265c43cdf9425d56acbae9cadcfbcede679688a256c4c6ebdd8cc3` |
| `docker-compose.storage.yml` | 633 | `385f83bc6d7b62ad79ff674bf02b706765fec1fb7bf2b6ef665924a62a503b71` |
| `docker-compose.yml` | 1233 | `ad283a8fa3deeb34d33147d7be1435f5c58ff807f2bc7cc111b72793ac54f4ca` |
| `docs/AGENTS.md` | 5712 | `b709d39a4bcb1de33f2c30d19556b24f231ef750bbffbb8395c02d536ec9ee07` |
| `docs/ColdMap-Plan.md` | 6376 | `4467f1509d7b996d83e4e6fef2a0d463b46a8985e29c73dc9087fb7e7a4aa7d9` |
| `docs/ColdMap-Reglament.md` | 6464 | `5c0d61dad6f0645ef2987473601e7e214aaa4ebdd3e76151eb8ca63e5ec619c8` |
| `docs/governance.md` | 8864 | `0d69e7835c039dc02ee73c0aa9ef10d0833d3a4bba4fe9e9c04939914c84917d` |
| `docs/roadmap.md` | 6118 | `ab7beb8186a57623b8c797ced103c29f0bfaa5a0ac66c9123cc81967e38e57d3` |
| `docs/workflow.md` | 8672 | `57f32f7f4ab0c39490123521f3979f377e800788fb8b5443f67251190f7723c5` |
| `nginx.conf` | 537 | `9dfbbc06625db1e6af08863857b20482d8fd5cbae97d9a0a0a04b3e02208446d` |

## Рабочие технические файлы

| Путь | SHA‑256 на Admin и в эталонном клоне | Совпадение с байтами Git blob |
| --- | --- | --- |
| `backup-qdrant.sh` | `842cbc5cb603bf2e3b00d7b5fcccc0d2698d958a6c288a9d13149ad4f066b6ff` | После нормализации CRLF в LF |
| `config/config.yaml` | `a81f509718100f75c45eb17cb751b41015578f53c2593db003c94c14fd436ca8` | Побайтно |
| `config/storage.yaml` | `da0f69f9e4265c43cdf9425d56acbae9cadcfbcede679688a256c4c6ebdd8cc3` | Побайтно |
| `docker-compose.monitoring.yml` | `fd877cba9bc344f0b33dbd883cea5f0ef9bd4e53ad8c274371d7261049d63c5f` | Побайтно |
| `docker-compose.storage.yml` | `9f50a0ce382669a81ce2fb0f58647dc9e0a149903f3cf4312a529aaac6022894` | Побайтно |
| `docker-compose.yml` | `e0b0a14b4df8b7d90791404830cba4c2445529907969d7673982b35eb22eda08` | Побайтно |
| `nginx.conf` | `9dfbbc06625db1e6af08863857b20482d8fd5cbae97d9a0a0a04b3e02208446d` | Побайтно |
| `prometheus.yml` | `495ce96546bbd125d8ac70a9a2997a7baced04d698b6989e5f29319a760d0dcc` | Побайтно |
| `src/basicConnect.py` | `e02a3c549f74b3472c02adf4fc1271af98e289ca403be601261a8145091631c0` | Побайтно |

Исходные локальные `docker-compose.yml` и `docker-compose.storage.yml` отличаются от базовых версий, а исходный `backup-qdrant.sh` пуст. Эти три экземпляра сохранены вне Git, их SHA‑256 указаны выше. Исходные `nginx.conf` и два YAML в `config/` совпадают с базой побайтно. Для рабочего `backup-qdrant.sh` SHA‑256 Git blob с LF — `540a4a75648238da2aad4a15b521b063a4f4ba472c01fba4e3a3880fbbcc2137`. CRLF присутствовал в клоне до разметки и совпадает с эталонной рабочей копией.

## Отклонения и дальнейший статус

Отклонений от согласованного результата разметки не выявлено. В предварительной попытке локальный `git ls-remote` не разрешил имя GitHub. Базу сверили через GitHub и повторно подтвердили по локальному HEAD и `origin/main` при возобновлении. Предварительная блокировка переключения закрыта выполненной Отти операцией. Для результата ожидается явная приёмка Валентина.

## Повторная статическая проверка

```powershell
$repo = 'C:\Users\Valentin\alldocs\study\coldmap\coldmap'
git -C $repo rev-parse --show-toplevel HEAD --is-shallow-repository
git -C $repo remote get-url origin
git -C $repo fsck --full --no-dangling
git -C $repo --no-optional-locks status --short --untracked-files=all --ignored
git -C $repo diff --check
git -C $repo diff --cached --name-only
git -C $repo hash-object --no-filters -- docs/archive/agents__v0.3__2026-12-08.md docs/archive/governance__v0.4__2026-12-08.md
```
