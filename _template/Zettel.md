---
type: zettel
title: <% tp.system.prompt('短いタイトル') %>
summary: <% tp.system.prompt('1行サマリー（140字以内）') %>
refs: []
tags: []
created: <% tp.date.now("YYYY-MM-DD") %>
status: draft
id: <% tp.file.title %> 
aliases:
  - <% tp.frontmatter.title %>
---

## 主張（1〜2文）

<% tp.file.cursor() %>
  
## 理由（2〜4文）

- 
- 

## 関連（最低3本＋理由1行）

- [[ ]] — なぜ関連か: 
- [[ ]] — なぜ関連か: 
- [[ ]] — なぜ関連か: 

> チェック  

- [ ] 1ノート=1アイデアか  
- [ ] 300〜700字に収まっているか  
- [ ] リンクが3本以上あるか（理由を1行添えたか）