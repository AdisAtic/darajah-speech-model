# Speech model for Darajah

`tarteel-base-q8_0.bin` is a copy of [tarteel-ai/whisper-base-ar-quran](https://huggingface.co/tarteel-ai/whisper-base-ar-quran), a Whisper model that Tarteel trained on Quran recitation. All credit for the model goes to Tarteel. This copy is not made or endorsed by Tarteel.

Tarteel describes the original as old and archived. It is not the model in the Tarteel app, and Tarteel does not recommend it for app development.

## What was changed

- Converted from the original format to the ggml format used by [whisper.cpp](https://github.com/ggml-org/whisper.cpp).
- Weights rounded to 8 bits (`q8_0`), which makes the file smaller.
- The maximum text length in the file header is set to 448, which whisper.cpp needs to load it.

The model was not trained further.

## Check the file

| | |
|---|---|
| Size | 81 768 585 bytes |
| SHA-256 | `72194195f7d280adebec57acf2c6e01e209484322ec1cec21c275a3c0b1e3d77` |

## License

Apache License 2.0, the same as the original. See [LICENSE](LICENSE).
