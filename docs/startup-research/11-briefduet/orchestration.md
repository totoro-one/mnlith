# BriefDuet · Как форк удерживает экспорт до решения пары

Прогон на [снимке форка](https://github.com/totoro-one/mnlith/tree/e54007686e4bfee316ea60c298c1656b5659e1d4) отрабатывает одну развилку. Где оранжевые наушники выглядят смелее — на светло-розовом фоне A или на насыщенно-фиолетовом B?

В памяти открывается настоящая [OrchestrationDb](../../../src/main/runtime/orchestration/db/orchestration-db.ts). [TaskStore](../../../src/main/runtime/orchestration/db/tasks/task-store.ts) определяет готовность задач. [unmetTaskDependencies](../../../src/main/runtime/orchestration/coordinator/dispatch/task-dispatch-refusal.ts) находит незавершённые зависимости. [DecisionGateStore](../../../src/main/runtime/orchestration/db/decision-gates/decision-gate-store.ts) удерживает согласование до ответов. Каждая попытка стартует с пустой базы.

## Что получилось

| Аргументы | Решение                          | Состояние экспорта    |
| --------- | -------------------------------- | --------------------- |
| `A`       | Ответил только дизайнер          | `pending`             |
| `A B`     | Мнения разошлись, ждём решения   | `pending`             |
| `A A`     | Оба выбрали светло-розовый       | `ready` → `completed` |
| `B B`     | Оба выбрали насыщенно-фиолетовый | `ready` → `completed` |
| `A B B`   | После обсуждения выбрали B       | `ready` → `completed` |

Первые две позиции — дизайнер и заказчик. Третья — их общее решение после разногласия. Две интерпретации одновременно становятся доступными. После завершения A проверка продолжает ждать B.

```text
Independent interpretations { ready: [ 'A', 'B' ], signoff: 'pending', export: 'pending' }
Check still needs [ 'B' ]
After votes { ready: [], signoff: 'blocked', export: 'pending' }
Workflow: active
```

При повторном запуске с аргументами `A B B` последняя часть вывода меняется.

```text
After votes { ready: [ 'signoff' ], signoff: 'ready', export: 'pending' }
Selected B { ready: [ 'export' ], signoff: 'completed', export: 'ready' }
Direction: Orange headphones | saturated purple background
Workflow: all-done
```

## Как воспроизвести

Выполните блок в Bash из корня форка. Проверено на Linux с Node.js 24.22.3 и встроенной SQLite. Нужны npm и запись в родительскую папку. Команды создают временный каталог рядом с репозиторием, ставят туда загрузчик TypeScript и Zod, подключают локальный пакет форка. Установленные зависимости и пример остаются в каталоге, путь к которому выводится в начале.

```bash
proof=$(mktemp -d ../briefduet.XXXXXX)
echo "$proof"
npm install --prefix "$proof" --no-save --ignore-scripts --no-fund --no-audit tsx@4.23.16 zod@4.6.7
mkdir -p "$proof/node_modules/@orca"
ln -s "$PWD/src/packages/process-host" "$proof/node_modules/@orca/process-host"

cat > "$proof/duet.cjs" <<'JS'
const { createRequire } = require('node:module')
const { resolve } = require('node:path')
const load = createRequire(resolve('src/main/runtime/orchestration/entry.cjs'))
const { OrchestrationDb } = load('./db/orchestration-db.ts')
const { unmetTaskDependencies } = load('./coordinator/dispatch/task-dispatch-refusal.ts')
const { evaluateDagConvergence } = load('./coordinator/coordinator-dag-convergence.ts')

const votes = process.argv.slice(2)
if (votes.length > 3 || votes.some((v) => v !== 'A' && v !== 'B')) {
  throw new Error('Expected up to three choices: designer, client, agreed choice. Each is A or B.')
}
const db = new OrchestrationDb(':memory:')
try {
  const { id: runId } = db.runs.createRun({
    objective: 'BriefDuet · bold',
    coordinatorHandle: null,
    coordinatorPaneKey: null
  })
  const add = (id, ...deps) => db.tasks.createTask({ runId, id, spec: id, deps })
  const read = (id) => db.tasks.getTask(id)
  function finish(id, result) {
    const task = read(id)
    if (task.status !== 'ready' || unmetTaskDependencies(db, task).length) {
      throw new Error('Task unavailable: ' + id)
    }
    db.taskStatus.updateTaskStatus(id, 'completed', result)
  }
  function snapshot(label) {
    const ready = db.tasks
      .listTasks({ runId, ready: true })
      .map((t) => t.id)
      .sort()
    console.log(label, { ready, signoff: read('signoff').status, export: read('export').status })
  }
  const gate = (question) =>
    db.decisionGates.createGate({ taskId: 'signoff', question, options: ['A', 'B'] }).id

  add('phrase')
  add('A', 'phrase')
  add('B', 'phrase')
  add('check', 'A', 'B')
  add('signoff', 'check')
  add('export', 'signoff')

  finish('phrase', 'Make it bold')
  snapshot('Independent interpretations')
  finish('A', 'Orange headphones | light pink background')
  console.log('Check still needs', unmetTaskDependencies(db, read('check')))
  finish('B', 'Orange headphones | saturated purple background')
  const [a, b] = ['A', 'B'].map((id) => read(id).result.split(' | '))
  if (a[0] !== b[0] || a[1] === b[1]) throw new Error('Pair must differ only by background')
  finish('check', 'One product, two backgrounds')

  const designer = gate('Designer')
  const client = gate('Client')
  for (const [n, id] of [designer, client].entries()) {
    if (votes[n]) db.decisionGates.resolveGate(id, votes[n])
  }
  const first = db.decisionGates.getGate(designer).resolution
  const second = db.decisionGates.getGate(client).resolution
  if (first && second && first !== second) {
    const agreement = gate('Different choices. Which background did you agree on?')
    if (votes[2]) db.decisionGates.resolveGate(agreement, votes[2])
  }
  snapshot('After votes')
  if (read('signoff').status === 'ready') {
    const choice = first === second ? first : votes[2]
    finish('signoff', choice)
    snapshot('Selected ' + choice)
    finish('export', read(choice).result)
    console.log('Direction:', read('export').result)
  }
  console.log('Workflow:', evaluateDagConvergence(db, console.log))
} finally {
  db.close()
}
JS

run_briefduet_example() {
  ORCA_BACKGROUND_LAUNCH=1 NODE_PATH="$proof/node_modules" \
    node --conditions=orca-source --require tsx/cjs "$proof/duet.cjs" "$@"
}

run_briefduet_example A B
run_briefduet_example A B B
```

## Граница доказательства

Демонстрация использует настоящие переходы задач форка. Фраза и две трактовки заданы заранее, проверка сравнивает поля двух строк, экспорт выводит выбранный вариант. Вызовов LLM, запуска терминалов, сети во время обработки, рендеринга макетов и записи ответов на диск здесь нет. Этот пример запускается отдельно от HTML-прототипа.

Важная тонкость для разработчика. После двух ответов движок снимает блокировку даже при расхождении. Само сравнение ответов и открытие дополнительного вопроса реализует пример. В нём один процесс и нет фонового исполнителя. В сервисе сравнение и открытие следующего вопроса должны происходить атомарно, а исполнитель должен повторно проверить версию, права, отсутствие нерешённых вопросов и содержимое разрешения перед экспортом. Статус готовности задачи сам по себе не удостоверяет согласие. Для изменения ответа потребуется новая версия, поскольку первый ответ на вопрос сохраняется.
