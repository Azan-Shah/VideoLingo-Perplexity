<div align="center">

<img src="/docs/logo.png" alt="VideoLingo Logo" height="140">

## VideoLingo - Perplexity API Fork

This fork modifies VideoLingo to enable compatibility with the Perplexity API by addressing base URL handling in the LLM interaction layer.

## Modification Details

The original implementation automatically appends /v1/chat/completions to base URLs, which conflicts with Perplexity's API structure. This fork resolves the issue by removing the automatic URL modification logic.

## Code Changes

Modified ask_gpt.py (lines 55-58) by removing the following URL transformation logic:

```
if 'ark' in base_url:
    base_url = "https://ark.cn-beijing.volces.com/api/v3" # huoshan base url
elif 'v1' not in base_url:
    base_url = base_url.strip('/') + '/v1'
```


## 📄 License

This project is licensed under the Apache 2.0 License. Special thanks to the following open source projects for their contributions:

[whisperX](https://github.com/m-bain/whisperX), [yt-dlp](https://github.com/yt-dlp/yt-dlp), [json_repair](https://github.com/mangiucugna/json_repair), [BELLE](https://github.com/LianjiaTech/BELLE)

## 📬 Contact Me

- Submit [Issues](https://github.com/Huanshere/VideoLingo/issues) or [Pull Requests](https://github.com/Huanshere/VideoLingo/pulls) on GitHub
- DM me on Twitter: [@Huanshere](https://twitter.com/Huanshere)
- Email me at: team@videolingo.io

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=Huanshere/VideoLingo&type=Timeline)](https://star-history.com/#Huanshere/VideoLingo&Timeline)

---

<p align="center">If you find VideoLingo helpful, please give me a ⭐️!</p>
