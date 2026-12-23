# VAddy PrivateNet Tool Changelog
 

## [1.0.3] - 2026-12-14
 
### Security

vaddy_agent.jarがVAddyのAPIサーバとHTTPS通信する際に、証明書検証をスキップしていた問題を修正。   
Fixed an issue where certificate verification was skipped when vaddy_agent.jar communicated with the VAddy API server via HTTPS.

Thanks to [@kta1kri](https://github.com/kta1kri) for responsibly reporting this issue.

