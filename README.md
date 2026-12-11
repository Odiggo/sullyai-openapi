# Sully.ai OpenAPI Spec

This repository contains the public OpenAPI definition for the Sully API.

## Transcription Notes

The v2 upload language catalog is defined by `V2LanguageCode` in [openapi.yaml](openapi.yaml). It includes locales and mixed-language modes from [Speechmatics](https://docs.speechmatics.com/speech-to-text/languages) and [Deepgram](https://developers.deepgram.com/docs/models-languages-overview).

- For `POST /v2/audio/transcriptions`, use `language=ar_en` for mixed Arabic–English audio or `language=ar` for Arabic. `multi` requests Deepgram multilingual recognition. Availability depends on the account and the requested options.
- `POST /v2/audio/transcriptions` accepts optional multipart field `dictation`. Default: `false`.
- `/v1/audio/transcriptions/stream` accepts optional query parameter `dictation=true|false`.
- Malformed or non-audio websocket messages are ignored so later valid audio can still stream.
- Runtime stream errors may be surfaced to the client without always closing the session immediately.
