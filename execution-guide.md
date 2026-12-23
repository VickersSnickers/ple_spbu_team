
## Запуск smoke-test 

### Предварительно
Поместить в local.env.example:

```bash
MODEL_API_KEY=...
```

### Запуск:

```bash
uv run python -m kit check ../Physical-Engineering-Last-Exam --env-file local.env.example
```




## Запуск task:

```bash
uv run python eval/run.py ../Physical-Engineering-Last-Exam \
  --env-file local.env.example \
  --tasks frame-extension-method \
  --trials 1 \
  --attempts 1 \
  --no-export
```

### Предварительно:
```bash
export F_TOKEN=...
```
или добавить его в local.env.example:

```bash
MODEL_API_KEY=...
export HF_TOKEN=...
```