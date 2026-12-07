# Домашнее задание 5: Предсказание и выравнивание структур белка

## 1. Исходные данные и инструменты

**Первичная последовательность белка (FASTA):**
```fasta
>target_protein
MIPKLLSLLCFRLCVGQGDTRGDGSLPKPSLSAWPSSVVPANSNVTLRCWTPARGVSFVLRKGGIILESPKPLDSTEGAAEFHLNNLKVRNAGEYTCEYY
```

**Инструменты предсказания (Folding tools):**
1. ESMFold (запущен в Google Colab через Hugging Face, а также перепроверен через веб-сервис ESM Metagenomic Atlas от Meta AI — продукт компании Meta, признана экстремистской организацией и запрещена в РФ).
2. RoseTTAFold2 (запущен через облачный сервис Neurosnap из-за несовместимости оригинального ноутбука с Python 3.13 в Colab).

Инструмент выравнивания (Alignment tool) — jCE (веб-версия на RCSB PDB - https://www.rcsb.org/alignment).
