
Добавляем доверенный источник `kit`

```shell
sbx settings set kit.allowedSources '["docker.io/","github.com/akrugru/"]'
```

Запуск одного kit sbx

```shell
sbx run shell --name ai-agent --kit "git+https://github.com/akrugru/sbx-kits.git#dir=opencode"
sbx run shell --name ai-agent --kit "git+https://github.com/akrugru/sbx-kits.git#dir=pi"
sbx run shell --name ai-agent --kit "git+https://github.com/akrugru/sbx-kits.git#dir=oh-my-pi"

sbx run shell --name flutter-android --kit "git+https://github.com/akrugru/sbx-kits.git#dir=flutter-kit"
sbx run shell --name go-nodejs-kit --kit "git+https://github.com/akrugru/sbx-kits.git#dir=go-nodejs-kit"
```

Запуск связки из kit

```shell
sbx run shell --name ai-agent-flutter --kit "git+https://github.com/akrugru/sbx-kits.git#dir=opencode" --kit "git+https://github.com/akrugru/sbx-kits.git#dir=flutter-kit"

sbx run shell --name ai-agent-go-nodejs --kit "git+https://github.com/akrugru/sbx-kits.git#dir=go-nodejs-kit" --kit "git+https://github.com/akrugru/sbx-kits.git#dir=opencode"
```
