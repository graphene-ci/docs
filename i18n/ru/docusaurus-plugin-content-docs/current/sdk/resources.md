---
sidebar_position: 4
title: Ресурсы и агенты
sidebar_label: Ресурсы и агенты
---

# Ресурсы и агенты

Объявление ресурса возвращает хэндл; выходы доступны только через
`Ready`. Механика — запись, фазы, дерево владения — в
[Концепциях](../concepts/resources.md); эта страница — кодовая
поверхность.

## Объявление агентов

```go
// Запись ждёт подключения агента (свежая VM приносит его
// через user-data).
vmAgent := pipeline.NewAgent(ctx, "edge-1",
	pipeline.WithLabels(map[string]string{"role": "edge"}))

// Машина уже существует: единственное касание системы — установка
// по ssh. Ключ — ИМЯ секрета; host key обязателен: control plane,
// открывающий root-шелл, не работает по trust-on-first-use без явной
// просьбы (ниже).
bareAgent := pipeline.NewAgentViaSSH(ctx, "bare-1", pipeline.SSHInstall{
	Address: params.BareHost,
	User:    params.BareUser,
	KeyRef:  pipeline.Secret(ctx, "bare-ssh-key"),
	HostKey: params.BareHostKey,
}, pipeline.WithLabels(map[string]string{"role": "edge"}))
```

Машине, чей host key заранее узнать нельзя (провайдер ставит ОС и ключа не
отдаёт), доверяют при первом подключении — явно:

```go
pipeline.NewAgentViaSSH(ctx, "metal-1", pipeline.SSHInstall{
	Address: params.Host, User: "root",
	KeyRef:  pipeline.Secret(ctx, "metal-ssh-key"),
	TrustFirstHostKey: true, // только без HostKey
})
```

Ключ читается по соединению, которое ничего не отправляет, закрепляется на
записи агента (`ssh.hostKey` в её состоянии) и сверяется установкой и любым
последующим ssh; другой ключ даёт `host_key_mismatch`. Перехват именно первого
соединения не обнаруживается — это цена опции, поэтому она не по умолчанию.

`vmAgent.CloudInit()` отдаёт identity для user-data свежей VM — так
агент попадает на машину, которую пайплайн вот-вот создаст:

```go
vm := k8slib.Resource(ctx, k8sClient, "vm-1", &compute.Instance{
	...
	Metadata: map[string]*string{"user-data": ptr(vmAgent.CloudInit())},
}, k8slib.WithResourceOption[compute.Instance](pipeline.Children(vmAgent)))
```

## Опции объявления

| Опция | Смысл |
|---|---|
| `Parent(h)` | ресурс умирает вместе с `h`, а не с раном |
| `Children(h...)` | ресурс забирает во владение уже существующие |
| `WithLabels(m)` | метки записи — выборка по равенству |
| `Need(name, WhereLabel(k,v), WhereIn(k, v...))` | требование возможности; готовность его ждёт |

## Выборка

```go
edges, err := pipeline.SelectAgents(ctx,
	pipeline.WithLabels(map[string]string{"role": "edge"}),
	pipeline.Need("docker"))
```

Снапшот подходящих агентов; выборка — чужая: владение не берётся.

## Чужие ресурсы

```go
foreign := pipeline.AttachAgent(ctx, "edge-1", pipeline.Need("marker"))
baseline := pipeline.AttachArtifact(ctx, "baseline-report")
```

Присоединённые читаются как свои; не могут быть родителем или
ребёнком.

## Пережить свой ран

Долгая жизнь — передача, не sleep: стенд пайплайна существует всегда:

```go
pipeline.ToStand(ctx, vm, pipeline.KeepFor(params.Keep)) // срок ограничивает пребывание
pipeline.ToStand(ctx, reportArtifact)                    // живёт до явного удаления
```

После завершения передачи workflow может вернуться; машина остаётся жить.
Передача владения отправляет heartbeat, пока ждёт готовности записи ресурса,
включая создание. Отмена и deadline activity ограничивают ожидание, ошибки
команды возвращаются вызывающему.

### Именованные стенды

Ран создаёт только стенд своего пайплайна. Стенд, общий для нескольких
пайплайнов или ранов, — **именованный**: он применяется как запись со своим
владельцем и временем жизни, а передаётся в него через `OnStand`:

```yaml
# stand.yaml — graphenectl apply -f stand.yaml
kind: stand
id: tpcc-lab
spec:
  owner: pipeline/stroppy-stand   # или пусто: владелец — namespace
  ttl: 168h                       # пусто: живёт до удаления
  idleTimeout: 72h                # пусто: не истекает по простою
```

```go
pipeline.ToStand(ctx, vm, pipeline.OnStand("tpcc-lab"))
```

Стенд, который не применяли или который удаляется, отказывает в передаче с
`stand_missing` до смены владельца ресурса. Когда истекает TTL стенда или его
простой, стенд удаляет себя и отпускает всё, что держит. `set-ttl` и `set-idle`
меняют их позже; любая команда стенду считается использованием:

```bash
graphenectl invoke stand tpcc-lab set-ttl --data '{"ttl":"336h"}'
graphenectl invoke stand tpcc-lab set-idle --data '{}'     # не истекать по простою
graphenectl invoke stand tpcc-lab release --data '{"ref":"yc.vm/db-2"}'
```

### Сохранить развёртывание между ранами

Запись библиотеки называется тем, что она объявляет (`docker/pg`, путь на
хосте), поэтому более поздний ран, объявивший то же имя, подключается к живой
записи, а не создаёт вторую. Запись хранит spec, с которым создана: повторное
объявление с другим spec — другим образом, другим конфигом — отвергается с
`spec_mismatch`, а не тихо запускает старое. Чтобы заменить запись, её удаляют
(`graphenectl delete docker pg`, это закрыто правами инсталляции); следующее
объявление создаёт её заново. То же для артефакта: живая запись, объявленная
снова с другим содержимым, отвергается с `spec_mismatch`, а не тихо отдаёт
старое. Имена артефактов общие для всех ранов пайплайна в namespace — отчёт,
который хранится на ран, должен нести id рана в имени.

Ран, который должен переиспользовать и не должен разворачивать, подключается
без объявления:

```go
pg := dockerlib.AttachContainer(ctx, agent, "pg").Ready(ctx)   // никогда не создаёт
data := hostlib.AttachDir(ctx, agent, "/data/pg").Ready(ctx)
```

Имя, которое не объявляли, даёт `record_missing`, упавшая или удаляемая запись —
`record_gone`. Ран не владеет тем, к чему подключился.

### Один ран за раз: блокировка

Стенд обслуживает один ран за раз. Ран берёт его командой `acquire` — до или
после старта; id рана — тот, с которым ран запускается:

```bash
graphenectl invoke stand tpcc-lab acquire --data '{"run":"tpcc-42"}'
graphenectl invoke stand tpcc-lab release-lease --data '{"run":"tpcc-42"}'
```

Блокировка снимается сама, когда ран завершается. Ран, не стартовавший за 15
минут после `acquire`, её теряет. Пока стенд заблокирован, с него ничего не
уходит: `release`, удаление стенда или любой записи на нём, собственные TTL и
таймаут простоя стенда ждут конца рана. Отказы несут стабильный код в
`ErrorInfo` (домен `graphene.io`) ответа `failed_precondition`:

| Код | Значение |
|---|---|
| `busy` | блокировку держит другой ран |
| `dirty` | у агента на стенде есть [утечки](../concepts/agents.md#утечки-грязная-машина) |
| `stand_leased` | стенд в работе: holdings, записи и сам стенд остаются |
| `not_holder` | `release-lease` от рана, который блокировку не держит |
| `stand_missing` | `OnStand` называет стенд, который не применяли |
| `transfer_refused` | цель переноса закрыта или запрос неверен: отказ финальный, без повторов |
| `spec_mismatch` | живая запись с таким именем объявлена с другим spec |

Ожидание занятого стенда — очередь вызывающего: `acquire` отвечает сразу.

Закрытый ран можно удалить через API: `graphenectl delete run/<id>` дорезает
оставленное после рана.

Готовые реализации описаны в разделе
[Библиотеки ресурсов](../libraries/index.md).
