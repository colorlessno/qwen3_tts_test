# qwen3_tts_test

Qwen3 ベースの TTS（テキスト音声合成）を使った **音声クローン バッチ処理スクリプト** です。

## 概要

`voice_clone_batch.py` は、Qwen3 の TTS 機能を利用して、参照音声のスタイル・話者特性を模倣した音声をバッチ生成するスクリプトです。

## 機能

- Qwen3 TTS モデルを使った音声クローン生成
- 複数テキストのバッチ処理に対応
- 参照音声ファイルによる話者スタイルの模倣

## 必要環境

- Python 3.10 以上
- [Ollama](https://ollama.com/) または [LM Studio](https://lmstudio.ai/)（ローカル推論）
- 必要なパッケージ（例）:

```bash
pip install torch torchaudio transformers
```

> 使用しているライブラリに応じて `requirements.txt` を参照してください。

## 使い方

```bash
python voice_clone_batch.py \
  --ref_audio reference.wav \
  --text "こんにちは、テストです。" \
  --output output.wav
```

### 主なオプション

| オプション | 説明 |
|---|---|
| `--ref_audio` | 参照音声ファイルのパス |
| `--text` | 合成するテキスト（または入力テキストファイル） |
| `--output` | 出力先ファイルパス |

> ※ オプションの詳細はスクリプト内の `--help` を参照してください。

## ライセンス

本リポジトリは検証・実験目的のテストコードです。Qwen3 モデル自体のライセンスは [Qwen の公式リポジトリ](https://github.com/QwenLM/Qwen) をご確認ください。

## 参考

- [Qwen3 (QwenLM)](https://github.com/QwenLM/Qwen3)
- [Qwen2.5-Omni TTS](https://huggingface.co/Qwen/Qwen2.5-Omni-7B)
