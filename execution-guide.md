
## Запуск smoke-test 

### Предварительно
Поместить в local.env.example:

```bash
MODEL_API_KEY=YmE3YmE0NzgtY2RkNi00YzE3LThiN2UtZTM2MDljMjVmYTMy.f247a72a303186cbdb14cef3df8908c9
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