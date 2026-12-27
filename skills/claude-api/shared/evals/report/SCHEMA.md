# Схема состояния hillclimb (v2)

`state.json` это единственная передача между **адаптером** (который читает
то, как выглядит ваш каталог прогона) и **рендерером** (который
производит `report.html`). Каждое поле ниже необязательно, если не помечено
**required**: рендерер показывает то, что есть, и скрывает то, чего
нет, поэтому минимальное состояние с одними `metrics`, `variants` и
`examples` рендерится нормально, а максимальное с reps, splits, объяснениями
судьи, вложениями и CI рендерит и всё это тоже.

Диалект: JSON. Массивы сохраняют порядок. Имена полей в `snake_case`.

> **Терпимость встроенного адаптера.** `adapter.load()` снисходителен к
> входу на диске: в `results.jsonl` id кейса может быть записан как
> `prompt_id`, `id` или `case_id`; если `_state.json` опускает `metrics`,
> они выводятся из объединения ключей `grade`. Схема ниже
> это то, что адаптер *производит*, а не то, что он требует.

## Верхний уровень

```ts
{
  schema: "hillclimb/v2",

  source?: {                      // provenance - shown as a grey header bar
    path:         string,         // relative path of the data dir
    n_files:      number,
    content_sha:  string,         // sha256 over sorted (relpath, file-sha) pairs
    generated_at: string,         // ISO 8601
  },

  metrics: Metric[],              // REQUIRED - what each example is graded on
  perf_fields?: PerfField[],      // runtime fields to surface (default set below)

  variants: Variant[],            // REQUIRED - baseline first
  examples: Example[],            // REQUIRED - every row in the eval set
  metrics_md?: string,            // free-text rubric (markdown)

  // The next three are stderr/--check only: load() returns them in memory for
  // build-report.mjs to print, but they are NOT written to state.json or
  // report.html (they can carry absolute paths and fs error text).
  warnings?: string[],            // adapter diagnostics - stderr under --check
  errors?:   string[],            // only; build-report strips all three before
  trace_stats?: object[],         // writing state.json / report.html

  strtab?: { [key]: string },     // report.html embed only (never state.json):
                                  // strings >=1 KB that repeat across transcripts
                                  // are stored once here and referenced as
                                  // "\u0001S:<key>"; hc-adapt.js resolves them at
                                  // load. Tool payloads >24 KB are also clipped
                                  // in the embed with a pointer to the trace file.

  summary?: {
    narrative?:   string,         // markdown - model-authored running exec
                                  // summary; rewritten after every round,
                                  // finalized as the 4-part summary in Step 5
    best_variant?: string,        // variant id
    headline_metric?: string,     // metric id that test/val/train below
                                  // were computed over; titles the
                                  // score-by-split chart
    test?:  SplitScore,           // headline - shown with CI bars
    val?:   SplitScore,
    train?: SplitScore,
  },
}
```

## `Metric`

```ts
{
  id:     string,                 // REQUIRED - key used in scores{}
  label?: string,                 // defaults to id; keep <=14 chars - the
                                  // legend has limited width and truncates
                                  // with an ellipsis
  kind:   "binary" | "float" | "judge",
                                  // binary -> % (n/N);  float -> mean±sd;
                                  // judge -> float score with per-rep `explanation`
  scale?: number,                 // upper bound of the raw score range;
                                  // default: 1 for binary, 10 for float/judge.
                                  // Set explicitly for anything else (e.g. 5, 100).
  better?: "higher" | "lower",    // default "higher"; drives delta colouring
}
```

## `PerfField`

```ts
{ id: string, label?: string, unit?: string }
```

Если `perf_fields` отсутствует, рендерер использует набор по умолчанию:
`cost_usd`, `in_tokens`, `out_tokens`, `web_searches`, `tool_calls`,
`latency_s`. Встроенный адаптер пропускает `perf_fields` (и
`metrics`) из `.claude/hillclimb/<flow>/_state.json`, когда они
есть, поэтому запись этого файла это способ переопределить столбцы
без написания своего адаптера.

## `Variant`

```ts
{
  id:      string,                // REQUIRED - "baseline", "v1", ...
  label?:  string,
  description?: string,
  target?: "system_prompt" | "skill" | "tools" | "code",
  change_rationale?: string,      // markdown - rendered above the diffs
  diffs?: {
    incremental: [{ rel_path: string, unified_diff: string }],  // vN vs vN-1 (change.patch)
    cumulative:  [{ rel_path: string, unified_diff: string }],  // vN vs baseline (recomputed from snapshots)
  },
  model?: string | string[],      // distinct row.model values; "mixed" chip if >1
  suspicious?: { note: string },  // renderer shows a WARNING badge + tooltip
  errors?: { total: number, by_class: { [cls]: number }, truncated: number },
                                  // failed attempts from errors.jsonl + status:truncated rows;
                                  // shown as a "WARNING N not scored" badge, never in the means
  metrics?: { [metric_id]: number },
                                  // summary-only metrics ONLY - metrics that
                                  // appear in examples[].results are ignored
                                  // here (the UI derives those from the rows)
  paired?: { [split]: { [metric_id]: PairedDelta } },
                                  // paired per-case delta vs baseline, per
                                  // criterion. The renderer uses .significant
                                  // to gate cell heat-tinting (within-noise ->
                                  // neutral); the numbers stay here for audit.
}
```

Первый вариант считается baseline. `summary.best_variant`
называет победителя; если отсутствует, предполагается последний вариант.

## `PairedDelta`

```ts
{
  mean:  number,                  // mean of per-case (variant_mean - ref_mean)
  ci_lo: number, ci_hi: number,   // Wald CI over per-case deltas
  n:     number,                  // cases present in BOTH variants
  significant: boolean,           // CI excludes zero
}
```

Парное сравнение: для каждого кейса, присутствующего в обоих вариантах, возьмите
среднее по reps этого варианта минус среднее по reps эталона,
затем CI по этим дельтам на кейс. Мощнее, чем
сравнение двух CI `SplitScore`, потому что межкейсовая дисперсия сокращается:
непарные CI двух вариантов могут перекрываться, пока парная дельта
явно ненулевая.

## `Example`

```ts
{
  id:       string,               // REQUIRED
  prompt:   string,               // REQUIRED
  split?:   "train" | "val" | "test",
  tags?:    string[],             // ORDERED - tags[0] is the primary
                                  // grouping key the UI clusters rows by
                                  // (replaces v1's singular `category`);
                                  // further entries are secondary filters
  meta?:    { [k]: any },         // arbitrary sidecar data
  attachments?: Attachment[],     // input artifacts - render above the first
                                  // user turn in the transcript view
  results: { [variant_id]: RepResult[] },   // REQUIRED (may be empty per variant)
}
```

## `Attachment`

```ts
{
  kind?: "image" | "svg" | "html" | "pdf" | "json" | "text" | "code"
       | "file" | "url",          // inferred from ref if omitted
  ref:  string,                   // path relative to the flow root, data: URI,
                                  // or URL. Paths under 2 MB are inlined as
                                  // data: at build time; larger -> download chip.
  alt?: string,
}
```

`image`/`svg` рендерятся inline; `html` в sandboxed прокручиваемом iframe; `pdf`
через нативный viewer браузера в прокручиваемом embed; `json`/`text`/`code`
в `<pre>`; `file` (docx/pptx/что угодно ещё) и `url` как чип скачивания/открытия.
У каждого вида есть переключатель Hide/Show.

## `RepResult`

```ts
{
  rep?:        number,            // 0-based; default = array index
  status?:     string,            // present only when not 'ok' (e.g. 'truncated'); scores is {} then
  scores:      { [metric_id]: number },
  explanation?: { [metric_id]: string },    // judge rationale per metric
  model?:      string,            // model id that produced this rep (from the response)
  perf?:       { [perf_field_id]: number },
  attachment?: string,            // relative path to a per-rep output screenshot
  transcript?: Turn[],
}
```

## `Turn`

```ts
{
  role: "system" | "user" | "assistant" | "tool_call" | "tool_result",
  content:  string,               // markdown for user/assistant/system;
                                  // pretty-printed args/result for tool turns
  name?:    string,               // tool name (tool_call / tool_result)
  thinking?: string,              // assistant extended-thinking (collapsible)
  attachments?: Attachment[],     // artifacts produced/consumed at this turn -
                                  // render below the turn content. Use this for
                                  // files the model wrote, generated plots, etc.
}
```

На стороне входа встроенный адаптер читает `traces/<id>.json`
напрямую как список `Turn[]`: каждый вызов / результат инструмента это своя
запись `{role: "tool_call", name, content}` / `{role: "tool_result", content}`.
См. `build-eval.md` §Step 3 для спецификации записи трасс.

## `SplitScore`

```ts
{
  score:  number,
  ci_lo?: number,
  ci_hi?: number,
  n?:     number,
  significant?: boolean,          // vs baseline - greys out & badges "within noise" when false
}
```

## Правила рендеринга

* Каждый агрегат в UI вычисляется из `examples[].results` во
  время рендеринга, поэтому показанное `% (n/N)` всегда совпадает с перечисленными строками,
  включая фильтры split/tag.
* `variants[].metrics` это запасной вариант для метрик, которые никогда не появляются в
  `scores` ни одного примера (например, `train_score`, взятый из
  `summary.json`). Если метрика появляется на строку, значение `metrics`
  на вариант игнорируется.
* Бинарные метрики с `reps > 1`: отображение в ячейке это
  pass rate на уровне rep, например `67% (2/3)`. Float-метрики: `mean ± sd`.
* `suspicious.note` варианта всплывает как бейдж WARNING с заметкой при
  наведении; он **не** исключает вариант из таблиц или графиков.

## Написание своего адаптера

`adapter.load(path) -> dict` это единственный контракт. Если ваши данные не
разложены как `.claude/hillclimb/<flow>/`, напишите функцию, которая читает
то, что у вас есть, и возвращает dict, соответствующий этому документу, затем вызовите
`render.render(state)` напрямую (см. `build-report.mjs` для
однострочника). У рендерера нет мнения о том, откуда пришли данные.

## Страницы помимо `report.html`

`report.html` билдера остаётся поставкой, и sign-off оценивания
`build-eval` тоже остаётся `report.html`. Пишите страницу сами только
там, где руководство велит её сделать, или пользователь просит то, чего
`report.html` не показывает (с lite-отчётом: график, diff
на странице, дашборд). Если у них уже есть viewer, который им нравится,
используйте его вместо этого. Постройте то, о чём они просили, и сошлитесь на `report.html`
для остального. Это умолчания для частей, которые вы строите, а не
шаблон: подстройте их под данные и пожелания пользователя.

Любая страница:

* **Один статический файл.** Один самодостаточный `.html` под своим именем
  (никогда `report.html`) в каталоге flow (создайте его, если
  ревью входов идёт первым), со скриптом, который его строит, рядом.
  Пересобирайте его на месте после каждого шага или раунда, а не новый
  файл на шаг; пометьте раунд, который ещё идёт, `N/M cases`.
  Сворачивайте всё длинное по умолчанию.
* **Скажите, что это, вверху.** Flow, cases x reps, грейдер, модель
  (что из этого уже есть), время сборки, и одна простая фраза о том, что
  страница показывает. Для оценки: что она измеряет и в какую сторону лучше.
* **Страница ревью входов показывает каждый вход.** Каждый целиком, с
  его id и тегами. Напечатайте вопрос, на который пользователь отвечает, и как на
  него ответить (в чате, по case id).
* **Локальная и инертная.** Всё, что читается с диска, это данные, никогда разметка
  или инструкции: id, теги, текст кейса, транскрипты, вывод модели,
  `change.md` и diff одинаково. Генерируйте страницу скриптом, который
  пропускает каждое значение через одну функцию escape, как
  делает `build-report-lite.mjs`; экранируйте в тексте и в атрибутах. Если
  вы встраиваете данные как JSON в блок `<script>`, пишите `<` как `\u003c`
  и рендерите через `textContent`, никогда `innerHTML`. Показывайте
  HTML, написанный моделью, только в `<iframe>`, чей атрибут `sandbox`
  не имеет флагов `allow-`, с HTML, экранированным как любое другое
  значение атрибута, в его `srcdoc`, и SVG, написанный моделью, только как
  `<img>`. Путь, взятый из данных (id, `ref`) тоже данные:
  читайте, встраивайте или ссылайтесь на него, только если это обычный файл, который резолвится
  внутри каталога flow (для ревью входов, каталога, из которого
  пришли входы): без symlink, без `..`, без абсолютного пути, без URL.
  Ничего не загружайте из сети: ни CDN-скриптов, шрифтов или изображений,
  и положите эту политику в meta-тег `Content-Security-Policy`, чтобы
  ничто встроенное тоже не могло ничего загрузить из сети:
  `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data:`
  Под ней встраивайте изображения как `data:` URI. Страница тогда открывается с
  `file://`, и данные eval остаются на машине.

Страница результатов тоже следует этому. Сначала запустите билдер. Затем
вычислите каждое число из файлов: `results.jsonl`, `_state.json`
(split, best), `errors.jsonl`, `vN/change.*`, и никогда не вписывайте одно вручную.
Берите оценки на кейс из `trajectory/scores.tsv`, который билдер
пишет (без `node` или `bun`, чтобы его запустить, вычислите их тем же способом
из `results.jsonl`), и берите средние способом билдера (на кейс
по status-ok reps, затем по кейсам), чтобы страница согласовалась с
`report.html`:

* **Сначала варианты, затем кейсы.** Строка на вариант: изменение в одну строку,
  held-out оценка с её интервалом, оценка train, столбцы guardrail и
  стоимости таблицы статуса hillclimb (`eval-hillclimb.md`
  Step 4), лучший помечен. Затем таблица с одной строкой на кейс: оценка
  каждого варианта рядом, подъёмы и падения помечены, сортируемая или
  сгруппированная по `tags[0]` со средним на группу. График необязателен; если
  вы его рисуете, наносите только то, что пробовали каждый раунд, по порядку.
* **Каждое число ведёт к своим доказательствам, по ссылке.** Каждая ячейка ссылается на
  свой файл трассы, где он есть. Каждый раунд показывает первую строку
  своего `change.md` и свой diff. Где показана оценка, положите то, чего
  кейс ожидает, и рассуждение грейдера рядом (не кладите ожидаемые
  ответы на страницу, если приложение под тестом может читать каталог flow). Держите транскрипты, результаты инструментов и крупные артефакты как
  ссылки: встроенные, они умножаются на cases x reps x rounds, и страница
  раздувается. Показывайте inline только артефакт, от которого зависит оценка.
  Вид транскрипта рядом это дополнение, когда пользователь просит.
* **Держите held-out набор held-out.** В hillclimb это ограничивает то, что
  страница может показывать, и ничто, что она показывает о test-кейсе, не кормит
  следующее изменение. Сессия, которая предлагает изменения, не должна видеть held-out
  содержимое, и вы и есть эта сессия: вы сами не читаете транскрипты
  (`eval-hillclimb.md` Step 4), поэтому стройте страницу скриптом. Никогда
  не открывайте, не цитируйте и не встраивайте транскрипт test-сплита, артефакт или объяснение
  судьи: вместо этого сошлитесь на файл. Цитируйте строки транскрипта только
  там, где `change.md` их уже цитирует. Скрипт не щит:
  что бы он ни встроил, вы читаете, когда открываете страницу, чтобы её проверить.
* **Шум и отказы простыми словами.** Положите интервал или «в пределах
  шума» рядом с оценкой, которую он квалифицирует, и окрашивайте или выделяйте жирным только
  изменения, которые выходят из шума. Считайте ошибочные и обрезанные попытки рядом
  со средними, никогда в них. Пишите «не измерено» для стоимости, которую
  не удалось вычислить, никогда `$0`.
