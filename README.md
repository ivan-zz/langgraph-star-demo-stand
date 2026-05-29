# LangGraph-STAR

Мультиагентная система автоматизированного ML-инжиниринга, построенная на графовом оркестраторе LangGraph. Реализует методологию Search & Targeted Refinement (MLE-STAR): поиск ML-моделей, абляционный анализ, итеративная доработка и ансамблирование — полностью автоматически по описанию задачи в формате Kaggle.

## Быстрый старт

### Установка

```bash
# Требуется Python >=3.11 и uv
uv venv && source .venv/bin/activate && uv pip install -e .
```

Скопируйте `.env.example` в `.env` и заполните ключи API (LLM-провайдер, Tavily, Langfuse и т.д.).

### Запуск

```bash
# Тестовый прогон (без реальных LLM-вызовов, ~1 мин)
python main.py --mock --fast

# Полный прогон
python main.py --task-desc input/description.md --fast

# С явными ограничениями
python main.py --task-desc input/description.md --num-parallel-solutions 2 --max-full-cycles 2
```

### Тесты

```bash
pytest tests/
```