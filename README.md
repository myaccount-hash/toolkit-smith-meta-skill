# toolkit-smith

名前が`-toolkit`で終わるスキル（toolkit）を作り，直し，拡張する．toolkitは，対象ごとにスクリプトとレシピをまとめ，次回以降の作業で消費するコンテキストを減らし，速度と正確性を上げる．

> **English summary:** toolkit-smith is a meta-skill for Claude Code that creates, fixes, and extends `<target>-toolkit` skills. A toolkit is a general-purpose pattern that works for any target, such as a service, a device, or a data source. It collects scripts and step-by-step recipes for that target, so later tasks use less context and run faster and more accurately. The toolkits it builds are standalone agent skills: they report inconsistencies and propose extensions instead of rewriting themselves.

## インストール（Claude Code）

```
/plugin marketplace add myaccount-hash/myaccount-hash-skills
/plugin install toolkit-smith@myaccount-hash-skills
```

## インストール（claude.ai）

リポジトリのルートで`(cd skills && zip -r ../toolkit-smith.skill toolkit-smith)`を実行して`toolkit-smith.skill`を作り，Customize > Skillsからアップロードする．

## 使い方

- 「`<対象>-toolkit`を作って」と頼む．置き場所を聞かれ，追加するツールを確かめてから作られる．
- toolkitが不整合を報告したり拡張を提案したりしたら，続けて「修正して」と頼む．
